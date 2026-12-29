# AtlasClub (`Club.AtlasHub.SI`) — AtlasCore / PagarPiX Integration Kit (V1)

> **Estado:** Provisionado em produção (`api.atlascore.lat`, schema `017`) para cobranças de formações, infoprodutos digitais, workshops e eventos, com libertação automática de acesso via webhook assinado.  
> **Segurança:** Sem segredos neste documento. A credencial `ATLASCLUB_DIRECT_MERCHANT_API_KEY` (`atm_test_...`) reside em `0600` na `Atlas-VPS` (`/opt/atlascore/config/production/merchant-kits-secrets.env`) e no [PagarPiX Developer Center](https://pagarpix.org/developers/).

---

## 1. Identidade & Política Comercial V1

| Parâmetro | Valor |
|---|---|
| **Tenant Slug** | `atlasclub-atlashub-si` |
| **Base URL** | `https://api.atlascore.lat` |
| **Autenticação Externa** | `Authorization: Bearer atm_test_<56_hex>` / `atm_live_<56_hex>` |
| **Tarifa Base** | `6,90%` + `R$ 0,00` fixo · Libertação `D+1 calendário` (`America/Sao_Paulo`) |
| **Links Suportados** | `fixed` (preço fixo reutilizável), `temporary` (workshop/lote com expiração), `permanent` (inscrição contínua) |
| **Carteira Liquid Atribuída** | Watch-only individual (`assigned_watch_only`, zero chaves privadas armazenadas — *Gate de Recuperabilidade do Signer:* endereço `ex1q...` de homologação **não deve receber depósitos reais**; liquidação real DePiX usa exclusivamente endereço com signer recuperável verificado como `PC_WIN` via FlipDePiX; PixGo API apenas BRL) |

---

## 2. Links de Pagamento (Formações, Workshops & Infoprodutos)

### 2.1 Criar Link Permanente ou Fixo
```bash
curl -sS -X POST "https://api.atlascore.lat/v1/payment-links" \
  -H "Authorization: Bearer $ATLASCLUB_DIRECT_MERCHANT_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "title": "AtlasClub — Formação IA Aplicada (Turma 2027)",
    "amountMinor": 19700,
    "currency": "BRL",
    "mode": "permanent",
    "brandSlug": "pagarpix"
  }'
```

### 2.2 Criar Cobrança Direta com `externalId` de Matrícula
```bash
curl -sS -X POST "https://api.atlascore.lat/v1/charges" \
  -H "Authorization: Bearer $ATLASCLUB_DIRECT_MERCHANT_API_KEY" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: atlasclub-enroll-2027-0042" \
  -d '{
    "externalId": "atlasclub-enroll-2027-0042",
    "amountMinor": 19700,
    "currency": "BRL",
    "brandSlug": "pagarpix",
    "description": "Matrícula Formação IA Aplicada"
  }'
```

---

## 3. Contrato de Libertação Idempotente de Acesso (Entitlements)

1. O backend do AtlasClub regista o pedido de matrícula em estado `pending_payment` com `external_id = "atlasclub-enroll-..."`.
2. Quando o AtlasCore Engine envia `POST https://club.atlashub.si/api/webhooks/pagarpix`:
   - Verificar `X-Atlas-Webhook-Signature` (`v1=HMAC_SHA256(secret, "${timestamp}.${rawBody}")`) usando `timingSafeEqual` e janela `<= 300s`.
   - Persistir `X-Atlas-Webhook-Id` numa tabela `processed_webhooks (event_id PRIMARY KEY)` na **mesma transação SQL** que marca a matrícula como `paid` e ativa o acesso do aluno ao curso/infoproduto/evento.
   - Se `event_id` já existir → responder `200 OK` imediatamente sem duplicar convites nem emails.
   - Em `charge.refunded` → revogar entitlement e registar auditoria.
   - **Nunca** conceder acesso ao curso apenas com base no parâmetro de retorno da URL no browser.

---

## 4. Prompt Pronto para Agente IA do AtlasClub

```text
Integra o Club.AtlasHub.SI com a PagarPiX / AtlasCore API (https://api.atlascore.lat):
1. Autentica com Authorization: Bearer ${process.env.ATLASCLUB_DIRECT_MERCHANT_API_KEY}.
2. Suporta links fixos/permanentes (POST /v1/payment-links com mode fixed/temporary/permanent) e cobranças diretas (POST /v1/charges, mínimo R$ 10,00, Idempotency-Key === externalId).
3. Implementa POST /api/webhooks/pagarpix com validação HMAC-SHA256 (X-Atlas-Webhook-Signature + X-Atlas-Webhook-Timestamp <= 300s) e idempotência por X-Atlas-Webhook-Id.
4. Apenas no evento charge.paid verificado, marca a encomenda paga e liberta o acesso ao curso/evento/infoproduto; em charge.refunded revoga o acesso.
```
