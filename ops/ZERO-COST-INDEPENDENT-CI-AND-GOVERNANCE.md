# AtlasCore — Zero-Cost Independent CI & Commit Status Governance (AC-LAUNCH-001)

- **Data:** 2026-12-23
- **Decisão Executiva:** Zero custos adicionais de GitHub Actions (sem upgrades de plano, sem aumento de limites de faturação e preservando todos os repositórios privados, organizações, PRs e histórico Git).
- **Aplicação:** `AtlasGlobal-Tech/atlascore-engine` (e demais repositórios privados sob a organização `AtlasGlobal-Tech` afetados por bloqueio de billing no GitHub Actions).

---

## 1. Diagnóstico Verificado (GitHub Actions & Self-Hosted Runners)

1. **Bloqueio de Billing na Organização `AtlasGlobal-Tech`:**
   - O GitHub Actions hosted retorna bloqueio imediato de despacho (`recent account payments have failed or your spending limit needs to be increased`).
   - Os 3 repositórios de frontend sob a conta `GenesisAlpha` (`atlaswallet-frontend#2`, `depix-frontend#5`, `pagarpix-platform#6`) permanecem com CI remota **GREEN**.
2. **Avaliação de Self-Hosted Runners Gratuitos:**
   - Inventário verificado via API: `total_count: 0` self-hosted runners registados na organização.
   - Sob bloqueio de billing da organização, o GitHub impede o despacho de **todos** os jobs de GitHub Actions — incluindo self-hosted runners — até regularização de faturação.
   - **Regra de isolamento:** Nunca instalar um GitHub Actions runner na VPS financeira (`Atlas-VPS`). Quando o billing for regularizado e se optar por self-hosted runners, o runner deve residir numa máquina de desenvolvimento/CI isolada (VM dedicada ou workstation dedicada, sem acesso a chaves de produção, `atlascore_pilot` ou segredos de providers).

---

## 2. Arquitetura de CI Independente a Custo Zero (`$0`)

Enquanto o GitHub Actions da org estiver bloqueado, a verificação obrigatória do `atlascore-engine` é executada por um script versionado e auditável diretamente no repositório:

- **Script canónico:** `scripts/ci-verify-local.sh <SHORT_SHA>`
- **Isolamento estrito:**
  1. Extrai um **checkout limpo** do commit exato (`git archive --format=tar.gz <SHA>`).
  2. Sobe um container **PostgreSQL 16 descartável** (`postgres:16-bookworm`) numa rede Docker isolada (`atlascore-ci-net-<SHA>`), nunca tocando `atlascore_pilot` nem `atlascore_sandbox`.
  3. Reproduz integralmente `ci.yml` em `node:24-bookworm`:
     - `npm ci --ignore-scripts`
     - `npm run build` (`tsc`)
     - Double `node dist/src/migrate.js` (idempotência `001..014`)
     - `node dist/src/provision.js ci-smoke` (sem imprimir segredos)
     - `npm test` com `DATABASE_URL`, `DATABASE_TEST_URL` e `BRAIN_PG_TEST_URL` apontados ao **PostgreSQL 16 real** (`99/99` testes, `0` falhas, `0` skipped — incluindo `brain-postgres.test.js` e `routing-http.test.js`)
     - `env -u DATABASE_TEST_URL node --test dist/tests/integration.test.js` (paridade embedded PG lifecycle)
     - `node --test dist/tests/brain-postgres.test.js` (concorrência PG16 real)
  4. Valida `FORCE ROW LEVEL SECURITY` com role não-superuser `atlas_runtime` (`NOSUPERUSER NOBYPASSRLS`): `unset=0`, `tenantA=1`, e rejeição durável de replay em `bff_request_nonces` (`1 -> 0`).
  5. Reproduz integralmente `ac003-sandbox.yml` numa porta e projeto Compose isolados (`13099`, `atlascore-ci-local-<SHA>`):
     - `docker build` com `--build-arg BUILD_COMMIT=<SHA>`
     - Validação `compose.yaml`, `compose.shared-host.yaml` e `compose.pilot.yaml`
     - `ops/sandbox/check-runtime.mjs` (`001..014`, escopo da role runtime)
     - `ops/sandbox/smoke.mjs` antes e depois de `docker compose restart engine`
     - `pg_dump -Fc` → `pg_restore --exit-on-error` em `atlascore_restore_test` (`schema_migrations = 001..014` e `ledger_entries` payment count `= 2`)
  6. Emite evidência JSON rastreável por commit SHA (`ci-local-verification-<SHA>.json`) com `0` segredos e executa teardown completo (`trap cleanup EXIT`) de containers, volumes, redes e imagens descartáveis.

---

## 3. Governança de Commit Status API (Sem Falsificação)

- **Contexto oficial:** `atlascore/local-ci-pg16-verified`
- **Regras obrigatórias de integridade:**
  1. O status `success` **só pode ser publicado** via GitHub Commit Status API (`POST /repos/{owner}/{repo}/statuses/{full_sha}`) após saída `0` de `scripts/ci-verify-local.sh` sobre o **SHA exato** do commit.
  2. É estritamente proibido publicar status `success` sem execução real, omitindo falhas, ou substituindo testes de PostgreSQL real por skips/fallbacks.
  3. Toda publicação deve preservar a evidência JSON correspondente (`AC-EXEC-001/implementation-evidence/ci-local-verification-<SHORT_SHA>.json`) e referenciar o PR alvo.
  4. **Branch protection (`main`):** A inspeção via GitHub API confirmou ausência de regras de branch protection ativas atualmente. Ao ativar branch protection em `main`, recomenda-se exigir o check `atlascore/local-ci-pg16-verified` (enquanto o billing da org estiver pausado) ou o par `verify` + `docker-build` (após reativação do GitHub Actions), nunca desativando salvaguardas de revisão ou verificação.
