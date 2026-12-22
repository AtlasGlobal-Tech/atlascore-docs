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
