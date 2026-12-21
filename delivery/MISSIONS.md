# Mission board — active work packages

Canonical priorities and acceptance criteria: [ROADMAP.md](ROADMAP.md). No assignment is implied by creating an issue. Claim a mission and coordinate paths before coding.

| Mission | Issue | State |
|---|---|---|
| AC-000 | Architecture baseline v1.0 | Published |
| AC-001 | [Engine #2](https://github.com/AtlasGlobal-Tech/atlascore-engine/issues/2) | Completed — PR #1 merged; CI 49729311694 passed |
| AC-002 | [Landing #2](https://github.com/AtlasGlobal-Tech/atlascore-landingpage/issues/2) | In progress — PR #3 merged, CI passed, Vercel READY; visual/domain and verified contact pending |
| AC-003 | [Engine #3](https://github.com/AtlasGlobal-Tech/atlascore-engine/issues/3) | Open — PRs #11/#12 merged and CI green; external health/readiness verified; current-revision rollout and operational gates pending |
| AC-004 | [Console #1](https://github.com/AtlasGlobal-Tech/atlascore-console/issues/1) | Open — DEMO validation/BFF |
| AC-005 | [Engine #4](https://github.com/AtlasGlobal-Tech/atlascore-engine/issues/4) | Open — client contract |
| AC-006 | [Checkout #1](https://github.com/AtlasGlobal-Tech/checkout-multi-brand/issues/1) | Open — first sandbox lifecycle |
| AC-008 | [Wallet #1](https://github.com/AtlasGlobal-Tech/atlaswallet-core/issues/1) | Open — LWK/Elements technology evaluation and testnet proof |

AC-007/009–013 remain future work packages pending prerequisites; no work or release claimed. Private repository issues require authorized access. Status as recorded 2026-12-16; use live issues for current state.

## Client-side coordination (GenesisAlpha)
- [PagarPix pilot #1](https://github.com/GenesisAlpha/pagarpix-platform/issues/1): sandbox client contract.
- [DePix backend pilot #1](https://github.com/GenesisAlpha/depix-backend/issues/1): testnet watch-only integration.

No product code or deployment in GenesisAlpha was changed by these issue creations.

### Execução 16 dezembro — próximos incrementos
- AC-003: [PR #5](https://github.com/AtlasGlobal-Tech/atlascore-engine/pull/5), branch `ac-003/runtime-sandbox`. Merged e CI runtime + canónico aprovados; deployment VPS/TLS e aceitação ainda pendentes.
- AC-005: [PR #6](https://github.com/AtlasGlobal-Tech/atlascore-engine/pull/6), branch `ac-005/route-contract`. Merged; 11 testes locais e CI aprovados; persistência/integração ainda pendentes.
- AC-007: FlipDePix prioritário para homologação, PixGo em paralelo; preparar contratos, sem ativar contas ou rotas; dependência AC-006 e gates de settlement/identidade.
- AC-008: Liquid testnet e carteira externa como primeiro percurso de prova; não depender de UI AtlasWallet completa.
