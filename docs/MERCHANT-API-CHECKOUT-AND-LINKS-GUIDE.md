# AtlasCore — Merchant API, Checkout & Payment Links Integration Guide (MVP 1A)

- **Versão do Contrato:** `/v1` (`schemaVersion: "015"`, `BffEngineContextContract v1.2`)
- **Base URL do Engine (server-to-server / BFF):** `https://api.atlascore.lat`
- **Produtos cobertos:** PagarPiX (`pagarpix.org`), DePiX.Center (`depix.center`), AtlasWallet (`atlaswallet.org`)
- **Transparência MVP 1A vs MVP 1B:**
  - **Operacional no MVP 1A (Provider-First):** Autenticação Atlas ID, organizações & RBAC, cobranças PIX (PagarPiX / DePiX), Checkout Multi-Brand neutro (SEC-07), Links de Pagamento (fixo/temporário), Extrato/Ledger imutável, Webhooks Merchant assinados (HMAC-SHA256 com entrega outbox + retries), Carteira Liquid externa em modo *watch-only* (validação Blech32, bloqueio de seeds/chaves).
  - **Reservado ao MVP 1B:** Autocustódia nativa / signer enclave e redes multichain (Bitcoin, Lightning, EVM, Solana).

---

## 1. Autenticação & Assinatura de Contexto (`v1-request-bound`)

Todas as operações protegidas exigem:
1. `Authorization: Bearer at_<64_hex>` (chave da organização/tenant provisionada no Engine).
2. `Idempotency-Key` / `externalId` estável entre retries em operações de escrita.
3. Os 9 headers assinados `X-Atlas-*` (`X-Atlas-Context-Signature: v1=<hmac_sha256_hex>`) vinculados a método, rota, query canónica, `sha256(rawBody)`, produto, utilizador, tenant, organização, papel, timestamp (`±60s`) e nonce único (anti-replay `180s`).

---

## 2. Cobranças PIX (`/v1/charges`)

### Criar cobrança
`POST /v1/charges`
```json
{
  "externalId": "order-2027-0001",
  "amountMinor": 2500,
  "currency": "BRL",
  "brandSlug": "pagarpix",
  "description": "Plano Mensal XPLAY",
  "liquidAddressId": "cmxqa7rwd031101lrikjyglln"
}
```
- **Idempotência:** repetir o mesmo `externalId` com o mesmo payload devolve `200` com o **mesmo** `checkoutToken`, `paymentCode` (QR/copia-e-cola persistido) e `expiresAt`, sem gerar nova cobrança. Payload divergente devolve `409 idempotency_conflict`.
- **Resiliência (sem duplicação):** em timeout ou resultado ambíguo do PSP, o Engine regista `status: "ambiguous"` (`202`) e **nunca** reencaminha automaticamente para outro PSP; reconcilie pela mesma chave de idempotência.
- **Limites do Piloto:** exige `REAL_OPS_ENABLED=true` + organização explicitamente na allowlist `REAL_OPS_TENANTS` + respeito aos tetos `PILOT_MAX_CHARGE_MINOR` (por operação) e `PILOT_DAILY_VOLUME_MINOR` (24h por tenant).

---

## 3. Checkout Multi-Brand Neutro (`/v1/checkout-sessions/:token`)

`GET /v1/checkout-sessions/chk_<64_hex>` (público, sem exposição de identificadores internos — regra SEC-07):
```json
{
  "schemaVersion": "1.0",
  "mode": "live",
  "status": "pending",
  "amountMinor": 2500,
  "currency": "BRL",
  "brandSlug": "pagarpix",
  "expiresAt": "2027-01-01T12:15:00.000Z",
  "payment": {
    "method": "pix",
    "emvCopyPaste": "000201...",
    "qrImageUrl": "https://...",
    "expiresAt": "2027-01-01T12:15:00.000Z"
  }
}
```
Refresh da página devolve exatamente o mesmo QR Code, copia-e-cola e validade persistidos na base de dados.

---

## 4. Links de Pagamento (`/v1/payment-links`)

- `POST /v1/payment-links`: cria link `fixed` ou `temporary` (`title`, `amountMinor`, `currency: "BRL"`, `mode`, `brandSlug`).
- `GET /v1/payment-links`: lista links isolados por `tenant_id` (`FORCE ROW LEVEL SECURITY`).

---

## 5. Webhooks Merchant Assinados (`/v1/webhooks/endpoints`)

1. Registe o seu endpoint HTTPS público (porta 443, validado contra SSRF) via `POST /v1/webhooks/endpoints`. O segredo de assinatura é devolvido **apenas na criação** (mascarado em `GET`).
2. Cada evento (`charge.created`, `charge.paid`, `charge.expired`, `charge.refunded`) é entregue pelo outbox worker com retry exponencial e os headers:
   - `X-Atlas-Webhook-Id`
   - `X-Atlas-Webhook-Event`
   - `X-Atlas-Webhook-Timestamp`
   - `X-Atlas-Webhook-Signature: v1=<hex>`
3. **Verificação obrigatória no Merchant:**
   ```js
   const expected = 'v1=' + crypto.createHmac('sha256', WEBHOOK_SECRET)
     .update(`${headers['x-atlas-webhook-timestamp']}.${rawBody}`)
     .digest('hex');
   // comparar com crypto.timingSafeEqual e validar janela <= 300s
   ```

---

## 6. Extrato & Reconciliação (`/v1/ledger/statements`, `/v1/settlements/reconciliations`)

- `GET /v1/ledger/statements`: movimentos financeiros imutáveis (`payment` / `refund`, bruto, taxas verificadas e líquido).
- `GET /v1/settlements/reconciliations`: estado de liquidação por operação, confirmações Liquid e referência reconciliada.
