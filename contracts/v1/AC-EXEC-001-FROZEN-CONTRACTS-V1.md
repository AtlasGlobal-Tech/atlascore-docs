# AC-EXEC-001 — Contratos Congelados v1.0 (MVP 1)

- **Programa:** AC-EXEC-001 — Product Engineering
- **Data:** 2026-12-21
- **Status:** Congelado para validação mútua **Hermes** ↔ **Antigravity**
- **Regra de versionamento:** Todos os contratos abaixo operam sob `/v1/`. Mudanças incompatíveis exigem nova versão (`/v2/`), PR com revisão mútua (Hermes + Antigravity) e bump semântico.
- **Regra monetária:** Valores monetários trafegam **exclusivamente** em inteiros menores (`amountMinor: number` para BRL) ou strings atómicas (`amountAtomic: string` para ativos Liquid/cripto), **nunca em ponto flutuante**.
- **Regra operacional:** `financialEnabled` / `REAL_OPS_ENABLED` permanecem `false` (fail-closed) até aprovação formal do Gate MVP 1 pela Direção.

---

## 1. Contrato de Identidade — Atlas ID (`IdentityContract v1.0`)

```ts
export type ProductCode = 'atlaswallet' | 'depix' | 'pagarpix' | 'console';

export interface IdentitySessionResponse {
  readonly schemaVersion: '1.0';
  readonly authenticated: boolean;
  readonly product: ProductCode;
  readonly financialEnabled: boolean; // fail-closed: false até gate formal
  readonly user: {
    readonly id: string;              // UUID
    readonly email: string;
    readonly displayName: string | null;
    readonly mfaVerified: boolean;
  } | null;
  readonly activeOrganizationId: string | null;
  readonly entitlements: ReadonlyArray<{
    readonly product: ProductCode;
    readonly status: 'approved' | 'pending' | 'rejected' | 'revoked';
  }>;
}
```

- **Endpoints BFF obrigatórios:** `GET /api/identity?action=status`, `GET /api/identity?action=me`, `POST /api/identity?action=logout` (com propagação `scope=global` no IdP) e callback OIDC `GET /api/auth/callback` (PKCE S256 + `state` + `nonce`).
- **Invariante:** Cookie `__Host-<produto>_sid` (`HttpOnly; Secure; SameSite=Lax` ou `Strict`), zero token em `localStorage`/URL.

---

## 2. Contrato de Organizações & RBAC (`OrgRbacContract v1.0`)

```ts
export type OrgRole = 'owner' | 'admin' | 'operator' | 'finance_viewer' | 'developer' | 'auditor';
export type AccountSegment = 'PARTICULAR' | 'COMERCIANTE' | 'BUSINESS';

export interface OrganizationContext {
  readonly schemaVersion: '1.0';
  readonly organizationId: string;   // mapeia 1:1 para tenant_id no Engine
  readonly name: string;
  readonly segment: AccountSegment;
  readonly role: OrgRole;
  readonly permissions: readonly string[]; // ex.: ['charges:create', 'charges:read', 'links:manage']
  readonly stores: ReadonlyArray<{
    readonly storeId: string;
    readonly name: string;
    readonly brandSlug: 'pagarpix' | 'depix' | 'pixbrasil' | 'nexpay' | 'atlaspay';
    readonly status: 'active' | 'suspended';
  }>;
}
```

- **Invariante:** `organizationId` / `tenant_id` é **sempre derivado da sessão/credencial autenticada no servidor**; qualquer `tenantId` em query/body divergente retorna `403 tenant_mismatch` (`SEC-01`).

---

## 3. Contrato da Merchant Charging API (`MerchantApiContract v1.0`)

| Método e Rota | Escopo Mínimo | Comportamento Congelado |
|---|---|---|
| `POST /v1/charges` | `charges:create` | Requer `Idempotency-Key` / `externalId`, `amountMinor` (int > 0), `currency: 'BRL'`, `brandSlug` (inclui `'depix'`), `operationType` (`pix_collection` \| `depix_collection`), `storeId`. Retorna `201`, `202` (ambíguo) ou `200` (replay idêntico). |
| `GET /v1/charges` | `charges:read` | Listagem paginada por cursor filtrada por `tenant_id` (RLS), `storeId`, `status`, `from`/`to`. |
| `GET /v1/charges/:chargeId` | `charges:read` | Detalhe completo da cobrança + estado de reconciliação (`EXPECTED..RECONCILED`). |
| `POST /v1/payment-links` | `links:manage` | Cria link fixo ou temporário (`mode: 'fixed' \| 'temporary'`, `expiresAt`, `amountMinor?`, `storeId`). Retorna URL pública neutra. |
| `GET /v1/ledger/statements` | `finance:read` | Extrato paginado (`grossMinor`, `providerFeeMinor`, `platformFeeMinor`, `netMinor`) + exportação CSV/JSON. |
| `POST /v1/webhooks/endpoints` | `webhooks:manage` | Registra URL HTTPS (validada anti-SSRF, bloqueio de IPs privados/loopback/metadata) e segredo HMAC-SHA256 rotacionável. |

**Envelope de Webhook de Saída Assinado (`Outbox`):**
- Headers obrigatórios: `X-Atlas-Timestamp` (Unix seconds), `X-Atlas-Signature` (`v1=<hmac_sha256(timestamp + "." + raw_body)>`), `X-Atlas-Event-Id` (UUID imutável para idempotência).
- Eventos v1: `charge.created`, `charge.paid`, `charge.expired`, `charge.cancelled`, `charge.refunded`, `settlement.reconciled`.

---

## 4. Contrato do Checkout Multi-Brand Neutro (`CheckoutContract v1.0`)

```ts
export interface PublicCheckoutSession {
  readonly schemaVersion: '1.0';
  readonly mode: 'sandbox' | 'live';
  readonly status: 'pending' | 'paid' | 'expired' | 'cancelled' | 'failed' | 'refunded';
  readonly amountMinor: number;
  readonly currency: 'BRL';
  readonly brandSlug: 'pagarpix' | 'depix' | 'pixbrasil' | 'nexpay' | 'atlaspay';
  readonly merchantDisplay: {
    readonly tradeName: string;
    readonly logoUrl: string | null;
    readonly orderReference: string | null;
  };
  readonly payment: {
    readonly method: 'pix';
    readonly emvCopyPaste: string | null; // null em sandbox sem payload real
    readonly expiresAt: string | null;    // ISO-8601
  };
  readonly returnUrl: string | null;      // allowlist validada no servidor (anti-Open-Redirect)
}
```

- **Invariante (`SEC-07`/`CHK-02`):** A projeção pública **jamais** contém `id` interno, `tenantId`, `provider`, `providerChargeId` ou CPF/CNPJ completo do pagador.

---

## 5. Contrato do Wallet SDK — Liquid MVP 1 & Multirrede Ready (`WalletSdkContract v1.0`)

```ts
export type NetworkId =
  | 'liquid-mainnet' | 'liquid-testnet'   // Ativas no MVP 1
  | 'bitcoin-mainnet' | 'bitcoin-testnet' // Preparadas — Fase 2
  | 'lightning'                           // Preparada — Fase 2
  | 'ethereum-mainnet'                    // Preparada — Fase 2/3
  | 'solana-mainnet';                     // Preparada — Fase 2/3 (feature-flagged OFF)

export interface WalletWatchRegistration {
  readonly schemaVersion: '1.0';
  readonly network: NetworkId;
  readonly mode: 'watch_only_address' | 'watch_only_ct_descriptor' | 'external_signer';
  readonly publicReference: string;       // validado criptograficamente (Blech32/Bech32/Base58)
  readonly label: string;
}

export interface UnsignedPsetIntent {
  readonly schemaVersion: '1.0';
  readonly network: NetworkId;
  readonly assetId: string;               // 64 hex na Liquid (ex.: DePiX, L-BTC, L-USDT)
  readonly destination: string;
  readonly amountAtomic: string;          // BigInt serializado em string decimal
  readonly estimatedFeeAtomic: string;
  readonly feeAssetId: string;
  readonly psetBase64: string | null;     // construído para assinatura externa (hardware/app nativo)
  readonly requiresExternalSigning: true;
}
```

- **Invariante (`SEC-02`/`SEC-03`):** Zero seed/mnemônico/chave privada aceita em qualquer payload HTTP ou banco; todo endereço passa por validador criptográfico estrito por rede antes de persistir ou rotear.

---

## 6. Contrato do Atlas Concierge AI (`ConciergeContract v1.0`)

```ts
export type ConciergeLayer = 'L1_GUIDANCE' | 'L2_AUTHORIZED_READ' | 'L3_PREPARE_DRAFT' | 'L4_HUMAN_APPROVAL' | 'L5_EXECUTED';

export interface ConciergeMessageResponse {
  readonly schemaVersion: '1.0';
  readonly conversationId: string;
  readonly layer: ConciergeLayer;
  readonly replyMarkdown: string;
  readonly structuredCards?: ReadonlyArray<{
    readonly type: 'charge_status' | 'navigation_link' | 'draft_preview' | 'handoff_ticket';
    readonly payload: Record<string, unknown>;
  }>;
  readonly requiresHumanApproval: boolean;
  readonly handoffAvailable: boolean;     // botão direto para atendente AtlasDesk/WhatsApp
}
```

- **Invariante (`AI-01`/`AI-02`):** MVP 1 habilita exclusivamente `L1_GUIDANCE`, `L2_AUTHORIZED_READ` (com token escopado da sessão do usuário, nunca memória compartilhada entre tenants) e handoff humano. Ações financeiras (`L4`→`L5`) exigem aprovação explícita do usuário + step-up fora do LLM.

---

## 7. Propagação Segura BFF → Engine e Sanitização de Respostas (`BffEngineContextContract v1.2` / `v1-request-bound`)

Em coordenação com o Hermes, toda operação protegida ou financeira mediada pelo BFF (`/api/engine`) nos três frontends (`atlaswallet-frontend`, `depix-frontend`, `pagarpix-platform`) obedece às seguintes regras invioláveis:

1. **Autorização obrigatória antes do Engine:** O token servidor-servidor (`ATLASCORE_ENGINE_TOKEN`) **nunca substitui** a autorização do utilizador. O BFF valida obrigatoriamente, nesta ordem:
   - Cookie `__Host-atlas_id` verificado em `GET /auth/v1/user` (e-mail confirmado, não anónimo);
   - Aprovação do produto em `atlas_product_access_requests` (`status === 'approved'`);
   - Organização/tenant autorizado e papel reconhecido (`owner`, `admin`, `operator`, `developer`, `finance_viewer`, `auditor`) derivados exclusivamente de fontes verificadas no servidor (`atlas_product_access_requests` / `user.app_metadata`, nunca `user_metadata` ou body do cliente);
   - Permissão efetiva para a ação (`charges:create`, `links:read`, `links:manage`, `wallets:read`, `wallets:write`, `finance:read`);
   - Rejeição imediata (`403 organization_forbidden`) se o cliente enviar `X-Atlas-Organization-Id`/`tenantId` fora do conjunto autorizado.
2. **Assinatura HMAC-SHA256 vinculada à requisição (`v1-request-bound`) — zero contexto não assinado:**
   - Nenhuma chamada protegida (`POST charge`, `GET activity`, `GET/POST links`, `GET/POST wallets`) é enviada ao Engine sem `ATLASCORE_CONTEXT_SIGNING_SECRET` (mínimo 32 caracteres). Na ausência do segredo, o BFF falha fechado com `503 context_signing_unconfigured` e mantém `financialEnabled: false`.
   - Headers propagados do BFF para o Engine (9 headers obrigatórios):
     - `X-Atlas-User-Id`: UUID verificado do utilizador
     - `X-Atlas-Tenant-Id`: `tenant_id` verificado no servidor
     - `X-Atlas-Organization-Id`: `organization_id` verificado no servidor
     - `X-Atlas-Role`: papel efetivo validado
     - `X-Atlas-Product`: `atlaswallet` | `depix` | `pagarpix`
     - `X-Atlas-Context-Timestamp`: Unix epoch em segundos
     - `X-Atlas-Context-Nonce`: 16–32 bytes aleatórios em hex (`^[a-f0-9]{32,64}$`), único por tentativa HTTP
     - `X-Atlas-Body-Sha256`: SHA-256 hex em minúsculas dos bytes exatos do body (`e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855` para body vazio)
     - `X-Atlas-Context-Signature`: `v1=<hmac_sha256(ATLASCORE_CONTEXT_SIGNING_SECRET, canonicalString)>`
   - **String canónica (`canonicalString`, 12 linhas separadas por `\n`, sem `\r`/`\n` nos componentes):**
     ```text
     v1
     <METHOD_UPPER>
     <PATH>
     <CANONICAL_QUERY>
     <BODY_SHA256_HEX>
     <PRODUCT>
     <USER_ID>
     <TENANT_ID>
     <ORGANIZATION_ID>
     <ROLE>
     <TIMESTAMP_SECONDS>
     <NONCE_HEX>
     ```
     onde `<CANONICAL_QUERY>` ordena pares `(key, value)` lexicograficamente por `key` e depois `value` e aplica `encodeURIComponent(k)=encodeURIComponent(v)` unidos por `&` (`''` se ausente).
   - **Sequência obrigatória de validação no Engine (implementação Hermes):**
     1. Rejeitar headers ausentes/malformados (`401 context_headers_invalid`).
     2. Validar `X-Atlas-Body-Sha256 === sha256(rawBody)` via `timingSafeEqual` (`401 context_body_hash_mismatch`).
     3. Validar expiração / clock skew `|now - ts| <= 60s` (`401 context_signature_expired`).
     4. Validar `X-Atlas-Context-Signature` sobre `canonicalString` via `timingSafeEqual` (`401 context_signature_invalid`).
     5. Consumir atomicamente `(tenant_id, nonce)` em replay store (Redis/Postgres) com TTL ≥ `180s` (`3 * maxSkew`) **somente após** o passo 4 passar, impedindo poluição/exaustão por tráfego não autenticado (`401 context_replay_detected`).
   - **Preservação da idempotência financeira (regra de separação):**
     - `X-Atlas-Context-Nonce` protege o envelope HTTP e **deve ser renovado a cada tentativa/retry**.
     - `Idempotency-Key` / `externalId` identifica a intenção financeira e **permanece estável entre retries** (com o mesmo payload), garantindo que retries legítimos após timeout passem na verificação anti-replay e sejam deduplicados normalmente pelo Engine em `(tenant_id, external_id, request_hash)`.
   - Quaisquer campos `tenantId`, `organizationId`, `userId`, `role`, `provider` ou `providerAccountId` enviados no body pelo cliente são removidos antes da serialização (`rawBody`) e assinatura.
3. **Sanitização estrita das respostas do BFF (zero fuga interna/provider):**
   - `checkout`, `charge`, `links`, `wallets`, `activity` e erros upstream passam por sanitizadores explícitos que removem `id` interno, `tenantId`, `provider`, `providerChargeId`, `providerAccountId`, `failure_code` e stack/mensagens brutas do Engine.
4. **Validação de origens de preview protegido:**
   - Em produção (`VERCEL_ENV !== 'preview'`), apenas as origens canónicas de cada produto são aceites (zero relaxamento).
   - Em preview protegido (`VERCEL_ENV === 'preview'`), apenas `https://${VERCEL_URL}`, `https://${VERCEL_BRANCH_URL}` (regex estrita `^[a-z0-9-]+\.vercel\.app$`) e entradas exatas sem wildcard (`*`) de `ATLASCORE_PREVIEW_ORIGINS` são aceites.
5. **Compatibilidade `/api` ↔ `/v1` e Inventário de Endpoints do Engine (`main@6b173007`):**
   - O BFF seleciona o prefixo de rota via `ATLASCORE_ENGINE_API_VERSION` (`'api'` por defeito para compatibilidade imediata com `atlascore-engine@main`, ou `'v1'` assim que o Hermes publicar os contratos `/v1`).

| Capacidade BFF | Rota atual (`api`) | Rota alvo (`v1`) | Estado em `atlascore-engine@main` (`6b173007`) |
|---|---|---|---|
| Saúde / Prontidão | `GET /health`, `GET /readyz` | `GET /health`, `GET /readyz` | **Disponível** |
| Checkout público | `GET /api/checkouts/:token` | `GET /v1/checkout-sessions/:token` | `/api` **disponível** · `/v1` aguarda Hermes |
| Criar cobrança | `POST /api/charges` | `POST /v1/charges` | `/api` **disponível** · `/v1` aguarda Hermes |
| Listar cobranças | — | `GET /v1/charges` | **Aguarda Hermes** |
| Links de pagamento | `GET/POST /api/links` | `GET/POST /v1/payment-links` | **Aguarda Hermes** (BFF devolve `501` honesto) |
| Atividade / Extrato | `GET /api/activity` | `GET /v1/ledger/statements` | **Aguarda Hermes** (BFF devolve `501` honesto) |
| Carteiras watch-only | `GET/POST /api/wallets` | `GET/POST /v1/wallets` | **Aguarda Hermes** (BFF devolve `501` honesto) |
| Webhooks Merchant | — | `POST /v1/webhooks/endpoints` | **Aguarda Hermes** |
| Verificação `X-Atlas-Context-Signature` | Middleware Engine | Middleware Engine | **Aguarda Hermes** (BFF já exige e assina) |
