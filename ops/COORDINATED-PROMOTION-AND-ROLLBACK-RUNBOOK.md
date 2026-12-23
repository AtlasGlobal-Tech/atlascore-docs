# AtlasCore — Coordinated Promotion & Rollback Runbook (MVP 1A)

- **Escopo:** Promoção coordenada dos três produtos prioritários (`atlaswallet-frontend`, `depix-frontend`, `pagarpix-platform`) na equipa proprietária Vercel `orbia7` (`team_yf6TRvRYbnzyLRaujutMffT7`), Engine publicado em `https://api.atlascore.lat` (`AtlasGlobal-Tech/atlascore-engine#17` @ `deab98e`, imagem `atlascore-engine:mvp1a-deab98e`, schema `014`, Commit Status `atlascore/local-ci-pg16-verified = success`) e documentação/contratos (`atlascore-docs#10`).
- **Política de segurança:** `ATLASCORE_FINANCIAL_ENABLED=false` e `REAL_OPS_ENABLED=false` permanecem desligados durante a promoção até ao fecho e assinatura formal do Gate Operacional Final.

## 0. Estado Live Atual (MVP 1A Integrado em Preview — AC-LAUNCH-001)

- **Engine (`https://api.atlascore.lat`):** imagem `atlascore-engine:mvp1a-deab98e` (`commit: "deab98e"`, `schemaVersion: "014"`, `realOpsEnabled: false`, `bffContextRequired: true`, `/readyz` `200 ready`, `/v1/*` sem auth `401`).
  - **Backup pré-lançamento:** `/opt/atlascore/backups/atlascore_pilot_pre_launch_20261223T152917Z.dump` (154 954 bytes, `pg_restore --list` 352 linhas OK · SHA-256 `29b21458823803297707a9605c5b49f647afef333313ae9e651c46688ec6eb69`).
  - **Backup pré-migração anterior:** `/opt/atlascore/backups/atlascore_pilot_pre_mvp1a_20261223T051757Z.dump` (SHA-256 `60f04827c3bc6725abc4fe728185bc8d4dc4d60c76d47c8df287914e231794d6`).
  - **Rollback Engine preservado:** `/opt/atlascore/runtime/engine-375b9ae` (`atlascore-engine:pilot-5d9fbcf-fix-routing-uuid`) e `/opt/atlascore/runtime/engine-mvp1a-5e1e764` (`atlascore-engine:mvp1a-5e1e764`).
- **Previews protegidos `orbia7` ligados ao Atlas ID (`configured: true`, `signup: false`) + Engine `/v1` live (`engineConfigured: true`, `contextSigningConfigured: true`, `health: 200 ok ready`, `POST charge` / `GET wallets|links|activity` sem sessão `401`):**
  - AtlasWallet (`128e5da`): `https://atlaswallet-frontend-4q1kuckyf-orbia7.vercel.app`
  - DePiX.Center (`7e45b27`): `https://depix-frontend-hiuvrazhv-orbia7.vercel.app`
  - PagarPiX (`2f71b2b`): `https://pagarpix-platform-ecr16pz6x-orbia7.vercel.app`
- **CI Independente a Custo Zero (`$0`):** `scripts/ci-verify-local.sh deab98e` → `99/99` PASS em PostgreSQL 16 real (`0` skipped, `brain-postgres.test.js` PASS, `FORCE RLS` fail-closed `0 -> 1`, replay nonce `1 -> 0`, `ac003-sandbox` + `pg_dump/pg_restore` `001..014` PASS). Ver `ops/ZERO-COST-INDEPENDENT-CI-AND-GOVERNANCE.md`.
- **Rollback rápido do Engine (Atlas-VPS):**
  ```bash
  sudo docker compose -p atlascore-pilot --env-file /opt/atlascore/config/production/engine.env --env-file /opt/atlascore/config/production/pixgo.env --env-file /opt/atlascore/config/production/flipdepix.env -f /opt/atlascore/runtime/engine-375b9ae/ops/pilot/compose.pilot.yaml up -d --no-deps --force-recreate engine ingress
  sudo docker network connect gwd_gwd-net atlascore-pilot-ingress-1 2>/dev/null || true
  ```

---

## 1. Gate de Pré-Promoção (Obrigatório antes de qualquer merge)

- [ ] CI remota verde nos 3 PRs de frontend (`atlaswallet-frontend#2`, `depix-frontend#5`, `pagarpix-platform#6`).
- [ ] Testes de autorização BFF `/api/engine` (401 sem sessão, 403 sem aprovação/org/papel/permissão, `503 context_signing_unconfigured` sem segredo HMAC, sanitização SEC-07, origem de preview sem wildcard, compatibilidade `/v1`) a 100% PASS nos 3 repositórios.
- [ ] 3 previews protegidos na `orbia7` validados: `ANON 302`, `/app/ 200`, `/api/engine?action=capabilities 200` (`financialEnabled: false`, `authzRequired: true`), `POST /api/engine?action=charge` sem sessão `401 unauthenticated`.
- [ ] Verificação visual Desktop (1440×900) e Mobile (390×844): `0px` overflow, `0` erros JS, `0` imagens partidas, zero regressão visual face à produção publicada.
- [ ] Revisão mútua com o Hermes concluída no `atlascore-docs#10` (validação de `X-Atlas-Context-Signature` e endpoints operacionais `/v1` do Engine).
- [ ] `0` fugas de segredos/tokens/IPs nos diffs dos 4 PRs.

---

## 2. Ordem Exata de Merge Coordenado (AC-LAUNCH-002)

1. **Contratos, Onboarding & Runbook:** `AtlasGlobal-Tech/atlascore-docs#10` (`docs/ac-exec-001-contracts-v1-hermes-handoff` → `main`) — estado `MERGEABLE / CLEAN`.
2. **Backend Engine (com revisão independente substituta do Hermes + CI `$0` PG16 verde):** `AtlasGlobal-Tech/atlascore-engine#17` (`feat/ac-exec-001-mvp1a-engine` → `main`) — Commit Status `atlascore/local-ci-pg16-verified = success` sobre o SHA final.
3. **Bloco de Produtos (em paralelo / janela única coordenada, `ATLASCORE_FINANCIAL_ENABLED=false`):**
   - `GenesisAlpha/atlaswallet-frontend#2` (`feat/ac-exec-001-mvp1-structural` → `main`)
   - `GenesisAlpha/depix-frontend#5` (`feat/ac-exec-001-mvp1-structural` → `main`)
   - `GenesisAlpha/pagarpix-platform#6` (`feat/ac-exec-001-mvp1-structural` → `main`)

---

## 2B. Piloto de Comerciantes Fundadores (Pós-Promoção, Gate Separado)

- **Candidatos prioritários:** `XPLAY.ORBIA.LIVE` e `UltraPiXel.Digital` (início comercial previsto: 1 de janeiro de 2027).
- **Providers verificados (sonda read-only live):**
  - **FlipDePix (preferencial):** `GET /v1/api/fees` HTTP `200` (`accountVerified: true`, mín. `R$ 2,00`, máx. 1º depósito `R$ 500,00`); `GET /v1/api/wallets` HTTP `200` com carteira institucional Liquid registada (`liquidAddressId: "cmxqa7rwd031101lrikjyglln"`, `label: "PC_WIN"`, `isDefault: true`).
  - **PixGo (alternativa compatível):** `GET /payments?external_id=...` autenticado (`404 PAYMENT_NOT_FOUND` / `400 MISSING_FILTER` sem `external_id`, confirmando reachability + auth); mín. `R$ 10,00`.
- **Regras obrigatórias do piloto:** `REAL_OPS_ENABLED=true` **exige** `REAL_OPS_TENANTS` não vazia (allowlist vazia falha fechado com `403`), limites `PILOT_MAX_CHARGE_MINOR` e `PILOT_DAILY_VOLUME_MINOR` ativos, saques bloqueados (`REAL_OPS_WITHDRAWALS_ENABLED=false`), e comunicação explícita de custódia institucional provider-first (nunca autocustódia). Ver `docs/FOUNDING-MERCHANT-PILOT-ONBOARDING-2027.md`.

---

## 3. Promoção Definitiva na Vercel (`orbia7`)

Registar previamente os IDs das deployments atuais em produção para rollback imediato:

```powershell
vercel ls atlaswallet-frontend --scope orbia7 --environment production
vercel ls depix-frontend --scope orbia7 --environment production
vercel ls pagarpix-platform --scope orbia7 --environment production
```

Promover cada projeto (via build `--prebuilt --prod` a partir de staging limpo após merge em `main`, mantendo `ATLASCORE_FINANCIAL_ENABLED=false`):

```powershell
# 1. AtlasWallet (prj_vy8iNzVfJ8rXJSX1WthwM4JYgqC2) -> https://atlaswallet.org
vercel deploy --prebuilt --prod --scope orbia7 --yes

# 2. DePiX.Center (prj_AVyzInO48gQYaWp4t3gl6SlnEFZ8) -> https://depix.center
vercel deploy --prebuilt --prod --scope orbia7 --yes

# 3. PagarPiX (prj_AcwGtwGvhD3ypok8CvJ71CvWHyHn) -> https://pagarpix.org
vercel deploy --prebuilt --prod --scope orbia7 --yes
```

---

## 4. Smoke Checks Pós-Promoção (Obrigatórios em ≤ 5 min)

Para cada domínio (`https://atlaswallet.org`, `https://depix.center`, `https://pagarpix.org`):

1. `GET /` e `GET /app/` → HTTP `200`.
2. `GET /api/engine?action=capabilities` → HTTP `200` com `financialEnabled: false`, `authzRequired: true`.
3. `GET /api/engine?action=capabilities` com origem `*.vercel.app` (via cabeçalho/URL de preview contra produção) → HTTP `403 invalid_origin` (confirma zero relaxamento em produção).
4. `POST /api/engine?action=charge` sem cookie `__Host-atlas_id` → HTTP `401 unauthenticated`.
5. Cabeçalhos CSP (`script-src 'self'`, sem `unsafe-inline`, sem beacons externos) e `Cache-Control: no-store` em `/api/*`.

---

## 5. Procedimento de Rollback Imediato (< 2 min)

### A. Rollback instantâneo na Vercel (sem aguardar rebuild)

```powershell
# Reverter instantaneamente cada projeto para a deployment anterior validada:
vercel rollback <PREVIOUS_ATLASWALLET_DEPLOYMENT_URL> --scope orbia7 --yes
vercel rollback <PREVIOUS_DEPIX_DEPLOYMENT_URL> --scope orbia7 --yes
vercel rollback <PREVIOUS_PAGARPIX_DEPLOYMENT_URL> --scope orbia7 --yes
```

### B. Rollback em Git (se necessário reverter o merge em `main`)

```powershell
git checkout main && git pull origin main
git revert -m 1 <MERGE_COMMIT_SHA> --no-edit
git push origin main
```

---

## 6. Gate Final para Ativação Financeira (Pós-Promoção)

A ativação de `ATLASCORE_FINANCIAL_ENABLED=true` (frontends) e `REAL_OPS_ENABLED=true` (Engine) é um **gate separado**, que só pode ocorrer após:
- Sign-off explícito da Direção + Hermes;
- Configuração de `ATLASCORE_CONTEXT_SIGNING_SECRET` (≥ 32 chars) idêntico entre BFF e Engine;
- Verificação `v1-request-bound` (`BffEngineContextContract v1.2`) de `X-Atlas-Context-Signature`, `X-Atlas-Body-Sha256`, expiração (`±60s`) e anti-replay `(tenant_id, nonce)` TTL ≥ `180s` ativa no Engine (mantendo `Idempotency-Key` estável entre retries), e switch `ATLASCORE_ENGINE_API_VERSION=v1` validado após publicação dos endpoints `/v1` pelo Hermes;
- Validação em sandbox/piloto com tenant allowlistado de cobrança real, checkout neutro, webhook assinado e reconciliação de ledger.
