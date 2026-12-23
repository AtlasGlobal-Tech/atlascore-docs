# AC-EXEC-001 — Runbook Reproduzível de Deployment Privado Vercel (`orbia7`)

- **Equipa proprietária confirmada:** `https://vercel.com/orbia7`
- **Data:** 2026-12-22
- **Regras obrigatórias:**
  - **Não** criar projetos duplicados.
  - **Não** transferir repositórios nem alterar visibilidade (privado).
  - **Não** modificar os 3 domínios oficiais existentes.
  - **Não** partilhar `VERCEL_TOKEN` em código, commits, logs ou mensagens.
  - Manter `financialEnabled: false` até ao sign-off final do Gate MVP 1.

---

## 1. Inventário dos Projetos Existentes em `orbia7`

| Produto | Repositório GitHub | Web Root | Projeto Vercel Existente (`orbia7`) | Estado Atual Confirmado | PR Aberto |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **AtlasWallet** | `GenesisAlpha/atlaswallet-frontend` | `.` | `atlaswallet-frontend` | Git ligado · preview do commit `59364edf` **BLOCKED** por colaboração/conta | `GenesisAlpha/atlaswallet-frontend#2` |
| **DePiX.Center** | `GenesisAlpha/depix-frontend` | `apps/web` | `depix-frontend` | Sem ligação Git no inventário consultado | `GenesisAlpha/depix-frontend#5` |
| **PagarPiX** | `GenesisAlpha/pagarpix-platform` | `apps/web` | `pagarpix-platform` | Sem ligação Git no inventário consultado | `GenesisAlpha/pagarpix-platform#6` |

---

## 2. Causa-Raiz e Regularização

### 2.1 `atlaswallet-frontend` (`BLOCKED`)
Na Vercel (planos com proteção de colaboração/Hobby/Team), um commit cujo `author.email` não pertence a um membro verificado da equipa `orbia7` gera status `BLOCKED` no Preview automático via Git.
- **Opção A (recomendada — CI/CD externo com `--prebuilt`):** o build é executado no GitHub Actions (`ubuntu-latest`, Node 24) e apenas o artefacto verificado é enviado via `vercel deploy --prebuilt` usando um `VERCEL_TOKEN` emitido pela conta proprietária `orbia7`. **Contorna integralmente o bloqueio de autor Git sem alterar membros do plano nem transferir repositórios.**
- **Opção B (alternativa via Git oficial):** adicionar/aprovar o autor de commit ou membro GitHub autorizado nas definições de equipa `orbia7` e clicar *Redeploy* no preview do PR `#2`.

### 2.2 `depix-frontend` e `pagarpix-platform` (Sem ligação Git)
Ambos suportam o **mesmo** workflow reproduzível CI/CD externo `--prebuilt` sem precisar religar ou recriar o projeto (ou, alternativamente, ligar o repositório Git existente em *Project Settings → Git* definindo `Root Directory = apps/web`, `Build Command = npm test && npm run build`, `Output Directory = dist`).

---

## 3. Configuração dos Segredos de Repositório (Apenas na Conta Proprietária)

Em cada um dos 3 repositórios GitHub (`Settings → Secrets and variables → Actions`), configurar:

| Secret | Origem | Escopo |
| :--- | :--- | :--- |
| `VERCEL_TOKEN` | Vercel `orbia7` → *Account Settings → Tokens* (escopo limitado ao team `orbia7`) | Preview deploy only |
| `VERCEL_ORG_ID` | `team_...` de `https://vercel.com/orbia7` (via `.vercel/project.json` local do owner) | Org target |
| `VERCEL_PROJECT_ID` | ID exato do projeto existente (`atlaswallet-frontend`, `depix-frontend` ou `pagarpix-platform`) | Projeto exato (zero duplicação) |

> **Nota sobre proteção dos previews:** confirmar em *Project Settings → Deployment Protection* que *Vercel Authentication* está ativo para *Preview Deployments*, garantindo URLs acessíveis apenas a utilizadores autorizados.

---

## 4. Pipeline Reproduzível (`--prebuilt`, Nunca `--prod` em PRs)

Template canónico (`ac-exec-001-ci-preview.yml`):

1. **Job `ci-verify` (obrigatório em todos os PRs):**
   - Node 24 (`actions/setup-node@v4`)
   - `npm test` (inclui validação anti-divergência SHA-256 de `shared/manifest.json`)
   - `npm run build`
   - Asserção: `dist/shared/manifest.json` presente e `vercel.json` sem `unsafe-inline`/`unsafe-eval`.
2. **Job `vercel-orbia7-preview` (apenas PRs / branches `feat/**`, quando `VERCEL_TOKEN` está definido):**
   - `npx vercel pull --yes --environment=preview --token="$VERCEL_TOKEN"`
   - `npx vercel build --token="$VERCEL_TOKEN"`
   - `npx vercel deploy --prebuilt --token="$VERCEL_TOKEN"` *(sem `--prod`!)*
   - Publica a URL do preview no *Job Summary* do GitHub Actions e/ou comentário do PR.

---

## 5. Checklist de Validação Pós-Preview

- [ ] 3 URLs de preview respondem sob proteção de autenticação `orbia7` (nunca indexáveis: `X-Robots-Tag: noindex, nofollow`).
- [ ] `GET /app/` exibe `financialEnabled: false`, `<h1>` semântico, `tabular-nums` e `0px` de overflow horizontal em `1440×900` e `390×844`.
- [ ] `GET /app/shared/manifest.json` retorna `version: "1.0.0"` com os 6 checksums SHA-256 exatos.
- [ ] CSP ativo sem violações de console nem beacons de terceiros não autorizados (`ECO-01`).
- [ ] **Nenhum PR promovido para produção** antes de fechar os gates de `AC-AUDIT-001/18-ACCEPTANCE-CRITERIA.md`.

## 6. Atualização — Regularização In-Place Concluída (2026-12-22)

Projetos renomeados in-place na equipa `orbia7` (IDs preservados, domínios HTTP 200 ininterruptos, zero duplicações):
- `atlaswallet-frontend` (`prj_vy8iNzVfJ8rXJSX1WthwM4JYgqC2`) → `https://atlaswallet.org`
- `depix-frontend` (antes `depix-center-sandbox`, `prj_AVyzInO48gQYaWp4t3gl6SlnEFZ8`) → `https://depix.center`
- `pagarpix-platform` (antes `pagarpix-natal-sandbox`, `prj_AcwGtwGvhD3ypok8CvJ71CvWHyHn`) → `https://pagarpix.org`
