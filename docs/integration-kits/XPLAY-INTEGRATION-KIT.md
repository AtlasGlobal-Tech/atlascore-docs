# XPLAY.ORBIA.LIVE — AtlasCore / PagarPiX Integration Kit (V1)

> **Estado:** Provisionado em produção (`api.atlascore.lat`, schema `017`) em modo de homologação seguro (`REAL_OPS_ENABLED=false`).  
> **Segurança:** Este kit **não** contém segredos. A chave direta `XPLAY_DIRECT_MERCHANT_API_KEY` (`atm_test_...`) encontra-se armazenada exclusivamente no cofre `0600` da `Atlas-VPS` (`/opt/atlascore/config/production/merchant-kits-secrets.env`) e pode ser rodada/emitida no [PagarPiX Developer Center](https://pagarpix.org/developers/).

---

## 1. Identidade & Política Comercial V1

| Parâmetro | Valor |
|---|---|
| **Tenant Slug** | `xplay-orbia-live` |
| **Base URL** | `https://api.atlascore.lat` |
| **Autenticação Externa** | `Authorization: Bearer atm_test_<56_hex>` (homologação) / `atm_live_<56_hex>` (produção) — **zero segredo BFF necessário** |
| **Tarifa Comercial Base** | `6,90%` + `R$ 0,00` fixo (editável no Command Center sem redeploy; snapshot guardado em cada entrada do ledger) |
| **Mínimos** | `R$ 10,00` (FlipDePiX) · `R$ 10,00` (PixGo) |
| **Teto Novo Utilizador** | `R$ 200,00` por transação (`payerTier: "new_user"`) |
| **Limite Diário CPF/CNPJ** | `R$ 6.000,00/dia` (controlo atómico concorrente, `America/Sao_Paulo`) |
| **Libertação de Fundos** | `D+1 calendário` (inclui fins de semana e feriados, sujeito a liquidação reconciliada e fundos efetivos) |
| **Carteira Liquid Atribuída** | Watch-only individual (`custodyModel: assigned_watch_only`, **zero chaves privadas no backend** — *Gate de Recuperabilidade do Signer:* endereço `ex1q...` de homologação **não deve receber depósitos reais**; liquidação real DePiX usa exclusivamente endereço com signer recuperável verificado como `PC_WIN`) |
| **Master Reception Wallet (Institucional)** | `PC_WIN` (`cmxqa7rwd031101lrikjyglln`, Liquid Mainnet, ativo DePix `02f22f8d9c76ab41661a2729e4752e2c5d1a263012141b86ea98af5472df5189` · FlipDePiX primário; PixGo API apenas BRL, sem DePiX automático via API) |

---

## 2. Fluxo de Integração (Planos, Créditos & Assinaturas XPLAY)

### 2.1 Simular tarifa antes de apresentar ao cliente
```bash
curl -sS "https://api.atlascore.lat/v1/pricing/quote?amountMinor=4990&product=pagarpix" \
  -H "Authorization: Bearer $XPLAY_DIRECT_MERCHANT_API_KEY"
```

### 2.2 Criar cobrança PIX (idempotente)
```bash
curl -sS -X POST "https://api.atlascore.lat/v1/charges" \
  -H "Authorization: Bearer $XPLAY_DIRECT_MERCHANT_API_KEY" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: xplay-order-2027-0001" \
  -d '{
    "externalId": "xplay-order-2027-0001",
    "amountMinor": 4990,
    "currency": "BRL",
    "brandSlug": "pagarpix",
    "description": "Plano XPLAY Mensal",
    "payerDocument": "12345678909",
    "payerTier": "verified_user"
  }'
```
- **Regra de resiliência:** Se devolver `202` com `status: "ambiguous"`, **NÃO** criar nova cobrança nem trocar de provider — consultar novamente com o mesmo `externalId` ou aguardar reconciliação/webhook.

### 2.3 Abrir Checkout Hospedado Neutro (SEC-07)
Use o `checkoutToken` (`chk_<64_hex>`) devolvido para apresentar o QR Code e PIX copia-e-cola:
```bash
curl -sS "https://api.atlascore.lat/v1/checkout-sessions/${CHECKOUT_TOKEN}"
```

### 2.4 Registar Webhook HTTPS & Verificar Assinatura HMAC-SHA256
```bash
curl -sS -X POST "https://api.atlascore.lat/v1/webhooks/endpoints" \
  -H "Authorization: Bearer $XPLAY_DIRECT_MERCHANT_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "url": "https://xplay.orbia.live/api/webhooks/pagarpix",
    "events": ["charge.created", "charge.paid", "charge.expired", "charge.refunded"]
  }'
```
Verificação obrigatória no receptor XPLAY (nunca confiar no retorno do browser):
```js
import { createHmac, timingSafeEqual } from 'node:crypto';

export function verifyAtlasWebhook(rawBody, headers, secret) {
  const ts = String(headers['x-atlas-webhook-timestamp'] || '');
  const sig = String(headers['x-atlas-webhook-signature'] || '');
  if (!ts || !sig.startsWith('v1=')) return false;
  if (Math.abs(Math.floor(Date.now() / 1000) - Number(ts)) > 300) return false;
  const expected = 'v1=' + createHmac('sha256', secret).update(`${ts}.${rawBody}`).digest('hex');
  const a = Buffer.from(expected, 'utf8');
  const b = Buffer.from(sig, 'utf8');
  return a.length === b.length && timingSafeEqual(a, b);
}
```

### 2.5 Consultar Saldos D+1 & Solicitar Levantamento (Manual ou Automático)
```bash
# Saldo contabilístico separado de saldo on-chain
curl -sS "https://api.atlascore.lat/v1/balances" \
  -H "Authorization: Bearer $XPLAY_DIRECT_MERCHANT_API_KEY"

# Levantamento manual (cria ticket operacional no Command Center)
curl -sS -X POST "https://api.atlascore.lat/v1/withdrawals" \
  -H "Authorization: Bearer $XPLAY_DIRECT_MERCHANT_API_KEY" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: xplay-wd-2027-0001" \
  -d '{
    "mode": "manual",
    "destinationType": "liquid",
    "destinationValue": "<ENDERECO_LIQUID_AUTORIZADO>",
    "amountMinor": 5000
  }'
```

---

## 3. Prompt Pronto para Agente IA da XPLAY

```text
Integra o backend da XPLAY.ORBIA.LIVE com a AtlasCore Merchant API (https://api.atlascore.lat):
1. Usa Authorization: Bearer ${process.env.XPLAY_DIRECT_MERCHANT_API_KEY} (nunca pedir segredos internos BFF).
2. Cria cobranças via POST /v1/charges com Idempotency-Key === externalId (mínimo R$ 10,00; respeita 403/409 e trata 202 ambiguous sem duplicar).
3. Expõe checkout via GET /v1/checkout-sessions/:token.
4. Implementa POST /api/webhooks/pagarpix verificando X-Atlas-Webhook-Signature (HMAC-SHA256 com timingSafeEqual, janela <= 300s) e deduplicando por X-Atlas-Webhook-Id antes de ativar o plano do utilizador.
5. Nunca ativa plano por redirect de browser — exclusivamente após webhook charge.paid verificado.
```
