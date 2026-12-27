# AtlasCore Webhook Standard V1

**Versão:** 1.0 (Norma Oficial Canónica)  
**Engine Base URL:** `https://api.atlascore.lat` (`schemaVersion: "016"`)  
**Governança & Replay:** `https://console.atlascore.lat`  
**Princípio Arquitetural:** Webhooks financeiros (PSP → Engine e Engine → Merchants) são estritamente isolados de webhooks de comunicações/email (**Resend**, WhatsApp, CRM).

---

## 1. Rotas de Entrada (Providers → AtlasCore Engine)

Todas as rotas de entrada autenticam obrigatoriamente por assinatura criptográfica **HMAC-SHA256 sobre os raw bytes** (`${timestamp}.${rawBody}`) **antes** de qualquer resolução de tenant ou leitura/escrita em base de dados (`401 invalid_signature` fail-closed).

| Fornecedor | URL Canónica V1 (Recomendada) | Rotas de Compatibilidade Preservadas | Método | Autenticação | Resolução Multi-Tenant |
|---|---|---|---|---|---|
| **FlipDePiX** | `https://api.atlascore.lat/v1/webhooks/incoming/flipdepix` | `https://api.atlascore.lat/webhooks/flipdepix` *(callback ativo `cmxskeixw001901pell4dzini`)* · `https://api.atlascore.lat/api/webhooks/{accountId}` | `POST` | `x-webhook-timestamp` + `x-webhook-signature` (HMAC-SHA256 com `FLIPDEPIX_WEBHOOK_SECRET`) | Resolução por `provider_charge_id` sob `FORCE RLS` (ou `x-provider-account-id` explícito) |
| **PixGo** | `https://api.atlascore.lat/v1/webhooks/incoming/pixgo` | `https://api.atlascore.lat/webhooks/pixgo` · `https://api.atlascore.lat/api/webhooks/{accountId}` | `POST` | `x-webhook-timestamp` + `x-webhook-signature` (HMAC-SHA256 com `PIXGO_WEBHOOK_SECRET`) | Resolução por `provider_charge_id` sob `FORCE RLS` (configuração no painel PixGo) |
| **Sandbox Engine** | `https://api.atlascore.lat/v1/webhooks/incoming/sandbox` | `https://api.atlascore.lat/webhooks/sandbox` · `https://api.atlascore.lat/api/webhooks/{accountId}` · `/api/webhooks/incoming` | `POST` | `x-webhook-timestamp` + `x-webhook-signature` (HMAC-SHA256 com `SANDBOX_WEBHOOK_SECRET`) | Resolução por `provider_charge_id` ou `{accountId}` sob `FORCE RLS` |

### Garantias de Entrada
- **Idempotência & Conflitos:** recibos armazenados em `provider_webhook_receipts` por `(provider, event_key)`. Reentrega idêntica devolve `200 duplicate:true`; payload divergente devolve `409 webhook_payload_conflict`.
- **Quarentena Segura:** eventos não mapeados (ex.: `withdrawal.*`, `MED`, eventos incompletos) nunca alteram cobranças — são armazenados com `quarantined=true` para auditoria.
- **Retryable Race Protection:** se um webhook chegar antes da persistência local da cobrança, o Engine devolve `503 charge_not_ready` sem gravar recibo para permitir retry limpo pelo PSP.

---

## 2. Catálogo Canónico de Eventos Financeiros (Engine → Merchants)

| Evento Canónico | Descrição | Enfileiramento |
|---|---|---|
| `charge.created` | Cobrança criada e persistida (`pending`) | Atómico em `POST /v1/charges` |
| `charge.paid` | Pagamento confirmado e contabilizado no ledger | Atómico na transição `service.event()` |
| `charge.expired` | Cobrança expirada sem pagamento | Atómico na transição `service.event()` |
| `charge.cancelled` | Cobrança cancelada | Atómico na transição `service.event()` |
| `charge.failed` | Cobrança falhada no provider | Atómico na transição `service.event()` |
| `charge.refunded` | Estorno integral contabilizado no ledger | Atómico na transição `service.event()` |
| `payment_link.created` | Novo link fixo/temporário emitido | Reservado ao contrato `/v1/payment-links` |
| `settlement.updated` | Atualização do estado de liquidação/reconciliação | Reservado ao módulo `settlement_reconciliation` |

> **Separação Pagamento vs Liquidação:** `charge.paid` confirma o recebimento PIX (e atualiza o ledger), mas **não** equivale a confirmação on-chain Liquid DePix; a liquidação é rastreada separadamente em `settlement_reconciliation` e `GET /v1/wallets?observe=true`.

---

## 3. Contrato de Saída (Merchant Outbox Worker)

### 3.1 Headers HTTP Oficiais (Enviados em Todo `POST` ao Merchant)
- `Content-Type: application/json`
- `X-Atlas-Webhook-Id`: identificador único e idempotente do evento (ex.: `evt_paid_...`)
- `X-Atlas-Webhook-Event`: tipo canónico (ex.: `charge.paid`)
- `X-Atlas-Webhook-Timestamp`: Unix epoch em segundos (string)
- `X-Atlas-Webhook-Signature`: `v1=<hex_hmac_sha256>`

### 3.2 Algoritmo de Assinatura & Verificação Obrigatória
```js
import crypto from 'node:crypto';

function verifyAtlasWebhook(rawBody, headers, secret) {
  const ts = String(headers['x-atlas-webhook-timestamp'] || '');
  const sig = String(headers['x-atlas-webhook-signature'] || '');
  const ageSec = Math.abs(Math.floor(Date.now() / 1000) - Number(ts));
  if (!ts || !Number.isFinite(ageSec) || ageSec > 300) return false;
  const expected = 'v1=' + crypto.createHmac('sha256', secret).update(`${ts}.${rawBody}`).digest('hex');
  const a = Buffer.from(sig, 'utf8');
  const b = Buffer.from(expected, 'utf8');
  return a.length === b.length && crypto.timingSafeEqual(a, b);
}
```

### 3.3 Payload Canónico
```json
{
  "eventId": "evt_paid_...",
  "eventType": "charge.paid",
  "timestamp": 1798330600,
  "data": {
    "chargeId": "uuid",
    "checkoutToken": "chk_...",
    "externalId": "order-2027-0001",
    "brandSlug": "pagarpix",
    "status": "paid",
    "amountMinor": 1500,
    "feeMinor": 0,
    "netMinor": 1500,
    "currency": "BRL",
    "mode": "sandbox"
  }
}
```

### 3.4 Retries, Anti-SSRF, Dead-Letter & Reenvio Autorizado
- **Polling & Isolamento:** `outboxWorker` executa a cada `15s` por tenant sob `FORCE RLS` (`FOR UPDATE SKIP LOCKED`), com recuperação automática de leases bloqueados (`300s`).
- **Proteção SSRF em cada tentativa:** exige HTTPS porta `443`, bloqueia IPs privados/loopback/RFC1918/link-local/IPv6-mapped e segue `redirect: 'error'`.
- **Backoff Exponencial:** `min(3600, 2^attempt * 5)` segundos até `max_attempts` (padrão `5`). Excedido o limite (ou endpoint inativo), o registo transita para `dead_letter`.
- **Gestão no Command Center (`https://console.atlascore.lat`):** administradores institucionais consultam endpoints, histórico de entregas, falhas e executam **Ativar/Desativar Endpoint** ou **Reenviar (Replay)** de itens `failed`/`dead_letter` com justificação obrigatória gravada em `public.console_audit_log`.

---

## 4. Separação de Webhooks de Comunicações (Resend / WhatsApp / CRM)

Webhooks de email transacional (**Resend** — `agora.charity`, `ajudar.charity`, `atlascore.digital`), WhatsApp e AtlasDesk CRM **não entram nem saem pelo AtlasCore Engine financeiro** (`api.atlascore.lat`). Permanecem isolados nos respetivos serviços de aplicação (`api.agora.charity`, `desk.atlashub.si`) com credenciais e filas independentes, impedindo qualquer contaminação entre o plano de comunicações e o ledger financeiro.
