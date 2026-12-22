# AC-EXEC-001 — Handoff de Segurança Backend P0 & Achados de Runtime EC2 (Para Hermes)

- **Destinatário:** **Hermes** (proprietário exclusivo de `atlascore-engine`, `atlaswallet-core`, `atlascore-operations`, `atlascore-workforce` e migrações PostgreSQL).
- **Origem:** Auditoria forense `AC-AUDIT-001` + `AC-EXEC-001` (somente leitura sobre código e runtime).
- **Segurança deste documento:** zero segredos, zero PATs, zero IPs/hostnames internos não mascarados.
- **Execução de testes:** exclusivamente em **banco descartável** (PGlite / container efêmero) — **jamais** produção ou piloto partilhado.
- **Kill-switch:** manter `REAL_OPS_ENABLED=false` até sign-off formal do Gate MVP 1.

---

## 1. Fila P0 de Correções de Código (`atlascore-engine` @ `6b17300`)

| Ordem | Achado | Gravidade | Classificação | Ficheiros-Alvo | Impacto ao Fechar |
| :---: | :--- | :---: | :--- | :--- | :--- |
| **1** | **SEC-15** | Alta | Falha confirmada no código | `src/service.ts:L40-L41,L120-L122` | Fecha bypass do kill-switch `REAL_OPS_ENABLED=false` via `REAL_OPS_TENANTS` |
| **2** | **SEC-01 & SEC-04** | Crítica / Alta | Falha confirmada no código | `src/routing/routes.ts:L37,L149-L168,L183,L204-L250`; `src/middleware/internal-auth.ts` | Fecha IDOR cross-tenant no Routing, impõe scopes `routing:read`/`routing:admin` e sanitiza erros |
| **3** | **SEC-16 & SEC-06** | Crítica / Alta | Falha confirmada no código | `src/service.ts:L172,L318-L346`; nova migração `db/012_security_hardening.sql` | Corrige crash UUID/FK em `provider_webhook_receipts.charge_id`, replay `23505` e swap `$2/$3` em `provider_charge_intents` |
| **4** | **SEC-17** | Alta | Falha confirmada no código | `src/service.ts:L74-L93` | Inclui os 9 campos omitidos no `requestHash` de idempotência (`liquidAddressId`, `pixKey`, `pixKeyType`, `passFeesToPayer`, etc.) |
| **5** | **SEC-18 & SEC-10** | Alta | Falha confirmada no código | `db/012_security_hardening.sql`; `ops/sandbox/grant-runtime.mjs`; `src/db.ts` | Revoga `UPDATE`/`DELETE` em tabelas append-only (`011:L33`), habilita `FORCE ROW LEVEL SECURITY` e alinha `atlas_runtime` |
| **6** | **SEC-02, SEC-03 & Wallet SDK** | Crítica | Falha confirmada no código | `src/wallets/registry.ts:L84-L102,L159-L247`; `src/wallets/sdk.ts:L142-L410`; `src/adapters/flipdepix-adapter.ts:L210` | Corrige regex Liquid invertida (`^ql` → Blech32 real), IDORs cross-tenant, colunas SQL inexistentes (`006/007/010`), `DEPIX` ausente e `BigInt` em `JSON.stringify` |
| **7** | **DX-01, SEC-07 & CHK-04** | Alta / Média | Falha confirmada no código | `src/domain.ts:L4`; `db/schema.sql:L34`; `src/service.ts:L260-L275`; outbox | Sincroniza `'depix'`/`'atlaswallet'` (migration 011 já inclui), remove vazamento de `id`/`provider`/`providerChargeId` em checkout live e cria outbox HMAC anti-SSRF |

---

## 2. Detalhamento Cirúrgico

### 2.1 SEC-15 — Kill-Switch Fail-Closed (`src/service.ts:L120-L122`)
```ts
if (isReal) {
  if (!this.realOpsEnabled) throw new AppError(403, 'real_operations_disabled');
  if (this.realOpsTenants.size > 0 && !this.realOpsTenants.has(tenantId)) {
    throw new AppError(403, 'tenant_real_operations_disabled');
  }
}
```
- **Testes negativos:** (`REAL_OPS_ENABLED=false`, tenant na allowlist → `403`); (`REAL_OPS_ENABLED=true`, tenant fora da allowlist → `403`).

### 2.2 SEC-01 & SEC-04 — Isolamento Cross-Tenant & RBAC (`src/routing/routes.ts`)
- Carregar `i.scopes` em `internal-auth.ts` (`res.locals.brainScopes`) e exportar `requireScope`.
- Exigir `routing:read` (GET) e `routing:admin` (POST).
- Rejeitar `req.query.tenantId !== res.locals.tenant` com `403 tenant_mismatch`.
- Em `POST /api/routing/policies/:id/versions` e `/activate`, filtrar `WHERE id=$1 AND tenant_id=$2`.
- Encaminhar erros via `next(error)` (remover `message: String(error)`).

### 2.3 SEC-16 & SEC-06 — Webhooks & `provider_charge_intents`
- Corrigir ordem de parâmetros em `service.ts:L172` para `[tenantId, sandboxProviderId, externalId]`.
- Adicionar `provider_charge_id text` em `provider_webhook_receipts`, manter `charge_id = NULL` até lookup `(provider_account_id, provider_charge_id)` e usar `ON CONFLICT (provider, event_key) DO NOTHING RETURNING id`.

### 2.4 SEC-17 — `requestHash` Completo (`src/service.ts:L93`)
- Incluir `liquidAddressId`, `pixKey`, `pixKeyType`, `passFeesToPayer`, `description` e hash canónico de dados do pagador.

### 2.5 SEC-18 & SEC-10 — Append-Only + `FORCE ROW LEVEL SECURITY`
- Revogar `UPDATE, DELETE` de `atlas_runtime` em `ledger_entries`, `charge_status_history`, `webhook_events`, `provider_webhook_receipts` (excesso introduzido em `011:L33`).
- Habilitar `ENABLE` + `FORCE ROW LEVEL SECURITY` nas tabelas multi-tenant e expor `transactionForTenant(tenantId, fn)` com `set_config('app.tenant_id', $1, true)`.

### 2.6 SEC-02, SEC-03 & Wallet SDK vs. SQL (`006`/`007`/`010`)
- Substituir regex `^ql` (`registry.ts:L89`) e `startsWith('lq1')` (`flipdepix-adapter.ts:L210`) por validação criptográfica Blech32/Bech32/Base58Check/EIP-55 com separação mainnet/testnet.
- Exigir `tenantId` em `getWallet`, `updateWallet`, `deactivateWallet`, `registerDestination`, `getUnsignedIntent` e `listTransactions`.
- Alinhar colunas de `transaction_observer`, expandir `unsigned_transaction_intents.currency` (`010:L24`) para incluir `'DEPIX'` e `'BTC'`, separar `network_code` por rede+ambiente (evitando colisão de PK em testnets), corrigir `asset_id` de L-BTC mainnet e serializar `amountMinor.toString()` em `sdk.ts:L368`.

### 2.7 DX-01, SEC-07 & CHK-04
- Incluir `'depix'` e `'atlaswallet'` em `src/domain.ts:L4` e `db/schema.sql:L34` (alinhando com `011_ops005_statuses.sql:L13-L15`).
- Remover `id`, `provider` e `providerChargeId` da projeção pública `GET /api/checkouts/:token` (`service.ts:L269-L274`).
- Implementar `merchant_webhook_endpoints` + `merchant_outbox_events` transacional com `X-Atlas-Signature: v1=<HMAC-SHA256>`, retry exponencial, DLQ e bloqueio anti-SSRF.

---

## 3. Achados Comprovados no Runtime EC2 (Read-Only, `2026-12-21`)

Inspeção somente leitura no host EC2 de operações (`atlasdesk-aws`, IP/hostname internos omitidos):

- **`RT-01` (Alta — Drift de imagem & `NODE_ENV=development`):**
  - `atlascore-pilot-engine-1` executa `atlascore-engine:pilot-5d9fbcf-fix-routing-uuid` (`NODE_ENV=development`).
  - `atlascore-sandbox-engine-1` executa `atlascore-engine:ac003-sandbox` (`NODE_ENV=development`).
  - Ambos divergem de `main` (`6b17300`). `REAL_OPS_*` **não** estão ativas em nenhum container (fail-safe confirmado).
- **`RT-02` (Alta — Saturação e co-tenancy):** 35 containers partilham um host de 2 vCPU / 7,6 GiB RAM (2,4 GiB / 4,0 GiB de swap em uso; disco `/` a 73%). Recomenda-se isolar o runtime financeiro de produção antes do Go-Live.
- **`RT-03` (Média — Bind `0.0.0.0`):** `hermes-agent.service` (`:9119`) e `hermes-dashboard.service` (`:9120`) escutam em `0.0.0.0`; restringir a `127.0.0.1` ou interface Tailscale.
- **`RT-04` (Média — Higiene operacional):** scripts ad-hoc na home operacional e working trees `dirty` em repositórios adjacentes em `/opt/`; migrar rotinas para runbooks versionados.

---

## 4. Critérios de Sign-Off (Hermes → Direção)

1. `npm test` 100% PASS sob `atlas_runtime` (sem `SUPERUSER`/`BYPASSRLS`) em banco descartável no CI.
2. 100% dos testes negativos acima (`SEC-01..04`, `SEC-06..07`, `SEC-10`, `SEC-15..18`, Wallet SDK, SSRF) PASS.
3. Zero segredos, chaves ou IPs internos nos commits (`gitleaks` PASS).
4. `REAL_OPS_ENABLED` mantido em `false` até aprovação formal de Go-Live pela Direção.
5. Validação mútua dos 6 contratos congelados em `contracts/v1/AC-EXEC-001-FROZEN-CONTRACTS-V1.md`.
