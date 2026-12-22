# AC-EXEC-001 — Matriz RACI, Fronteiras de Código e Diretiva Zero Regressão Visual

- **Programa:** AC-EXEC-001 — Product Engineering
- **Data:** 2026-12-21
- **Status:** Vigente (aprovado pela Direção do Projeto)

---

## 1. Matriz RACI (Hermes vs. Antigravity vs. Direção)

Legenda: **R** = Responsável (executa) | **A** = Aprovador (owner final) | **C** = Consultado | **I** = Informado.

| Domínio / Entregável | Hermes | Antigravity | Direção / Segurança |
|---|:---:|:---:|:---:|
| `atlascore-engine` (API, Ledger, Routing, Reconciliação, Outbox Webhooks) | **R / A** | C (consumo contrato) | A (release gates) |
| Provedores upstream (`FlipDePix`, `PixGo`, `Eulen`, futuros PSPs) e Runtime VPS | **R / A** | I | A (contratos comerciais) |
| Wallet SDK backend, LWK real, validação Blech32/multirrede e `atlaswallet-core` criptografia | **R / A** | C (contratos UI/PSET) | A (modelo de ameaças) |
| Segurança de Backend (`SEC-01`..`SEC-18`, RLS, rate limit, RBAC, anti-SSRF) | **R / A** | C (headers/CSP) | A (sign-off segurança) |
| `atlascore-workforce` & Concierge Tool Gateway (`AI-01`/`AI-02`) | **R / A** | C (payloads UI) | A (política de IA) |
| Engenharia Frontend dos 3 produtos (`AtlasWallet`, `DePiX.Center`, `PagarPiX`) | C (contratos API) | **R / A** | A (aceite produto/UX) |
| Pacotes partilhados (`tokens`, `ui`, `app-shell`, `sdk`, `bff`, `motion`) | C (contratos SDK/BFF) | **R / A** | A (direção criativa) |
| `checkout-multi-brand` UI (QR, timer, identidade do lojista, CSP limpa) | C (API checkout) | **R / A** | A (aceite visual/sec) |
| `atlascore-console` UI (Command Center mínimo + Routing Studio v1) | C (APIs admin/RBAC) | **R / A** | A (governança) |
| PWA (`manifest`, `sw.js`, offline seguro, performance mobile) e Comparativo A/B/C | I | **R / A** | A (aceite visual) |
| Contratos Congelados (`atlascore-docs/contracts/v1/`) | **R** (API/Server) | **R** (Client/BFF) | **A** (versionamento) |
| Ativação Financeira (`REAL_OPS_ENABLED`, `financialEnabled`) | C (evidências) | C (evidências) | **A (exclusivo, dupla assinatura)** |

---

## 2. Mapa Exclusivo de Fronteiras (Zero Edições Concorrentes)

| Repositório / Diretório | Owner Exclusivo de Escrita | Regra de Fronteira |
|---|---|---|
| `AtlasGlobal-Tech/atlascore-engine/**` | **Hermes** | Antigravity **somente leitura**. |
| `AtlasGlobal-Tech/atlaswallet-core/src/**`, `tests/**` | **Hermes** | Antigravity consome interface publicada; não altera criptografia. |
| `AtlasGlobal-Tech/atlascore-operations/**` | **Hermes** | Infraestrutura, deploy VPS, Caddy, backups e observabilidade. |
| `AtlasGlobal-Tech/atlascore-workforce/**` | **Hermes** | Runtime de agentes, Tool Gateway e políticas `agent_policies`. |
| `AtlasGlobal-Tech/atlascore-console/packages/mvp-onboarding/packages/atlas-id/migrations/**` | **Hermes** | Migrações SQL, RLS e funções Atlas ID. |
| `GenesisAlpha/atlaswallet-frontend/**` | **Antigravity** | Hermes não edita UI/assets/PWA. |
| `GenesisAlpha/depix-frontend/**` | **Antigravity** | Hermes não edita UI/assets/PWA. |
| `GenesisAlpha/pagarpix-platform/**` | **Antigravity** | Hermes não edita UI/assets/PWA. |
| `AtlasGlobal-Tech/checkout-multi-brand/**` | **Antigravity** | Consome exclusivamente `GET /v1/checkout-sessions/:token`. |
| `AtlasGlobal-Tech/atlascore-docs/contracts/**` | **Conjunto (PR com revisão mútua)** | Alteração exige revisão Hermes + Antigravity + bump semântico. |
| `AtlasGlobal-Tech/atlascore-communications/**` | **Direção Criativa (somente leitura)** | Fonte canônica de logos, Brand V0.1 e Motion RC3. |

---

## 3. Diretiva Obrigatória de Zero Regressão Visual (5 Camadas)

1. **Protótipos são referência funcional/estrutural** — não substituem automaticamente a identidade visual publicada nem os ativos oficiais.
2. **Separação estrita em 5 camadas:**
   - Camada 1 — Arquitetura & Segurança (`bff`, `sdk`, CSP, cookies `__Host-*`, `financialEnabled=false`)
   - Camada 2 — Lógica Funcional & Domínio (`BigInt`/centavos, Blech32, máquina de estados)
   - Camada 3 — Componentes Headless (estado, teclado, ARIA, zero opinião estética)
   - Camada 4 — Design System (`tokens` por marca, `tabular-nums`, WCAG 2.2 AA+, `>= 44×44px`, safe-areas, `0px` overflow)
   - Camada 5 — Direção Artística & Motion (`atlas-rc3-baseline` padrão + adaptadores `react-bits`, `solid-bits`, `atlas-si-studio`)
3. **Preservação integral de `atlascore-communications`:** logotipos, Brand V0.1, `Core Signature` e motores RC3 (tubos/partículas/`hero.webp`) permanecem como baseline mínima obrigatória.
4. **Identidades distintas dentro da família:** AtlasWallet (Midnight Navy + Ciano Elétrico), DePiX.Center (Abyssal Teal + Turquesa) e PagarPiX.org (Marfim/Linen claro empresarial restaurado de Brand V0.1 + Esmeralda, com opção dark). Proibido uniformizar as 3 marcas em template SaaS genérico.
5. **Fallback determinístico & clareza financeira:** adaptadores visuais avançados (`react-bits`, `solid-bits`, `atlas-si-studio`) revertem automaticamente para `atlas-rc3-baseline` sob `prefers-reduced-motion`, `saveData` ou GPU limitada, com `neverObscureCriticalFinanceUI: true`.
6. **Gate Desktop (1440×900) & Mobile (390×844):** toda evolução visual é comparada contra a baseline publicada A antes de promoção.
7. **Deploys privados Vercel:** builds independentes por produto, sem transferência de repositórios e sem alteração de visibilidade.
