# Baseline de evidências — 15 dezembro 2026
| Repo | Estado observado | Evidência |
|---|---|---|
| atlascore-engine | main: sandbox BRL, sem live | [09e8af8](https://github.com/AtlasGlobal-Tech/atlascore-engine/commit/09e8af82e8a5db2bfe8306da56cabad4f9a9d818), [CI base](https://github.com/AtlasGlobal-Tech/atlascore-engine/actions/runs/49242261875) |
| BRAIN | feat/brain-core, PR #1 aberto; build e 10 testes documentados | [PR](https://github.com/AtlasGlobal-Tech/atlascore-engine/pull/1), [CI head](https://github.com/AtlasGlobal-Tech/atlascore-engine/actions/runs/49353328618) |
| atlaswallet-core | primitives de endereço e metadata, sem adapter real | [6d104c9](https://github.com/AtlasGlobal-Tech/atlaswallet-core/commit/6d104c9f75ee76597e88043200ec5e53ad71775e) |
| checkout-multi-brand | viewer sandbox, sem deploy verificado | [609f2be](https://github.com/AtlasGlobal-Tech/checkout-multi-brand/commit/609f2bedae13fe3fab823d87228b3bf3d936f959) |
| atlascore-landingpage | site estático em main; deploy Vercel READY reportado na auditoria anterior | [03a4ea8](https://github.com/AtlasGlobal-Tech/atlascore-landingpage/commit/03a4ea839a7fadd3f8c719ed096663cce18824d6), [CI](https://github.com/AtlasGlobal-Tech/atlascore-landingpage/actions/runs/49377768933) |
| atlascore-console | DEMO estática read-only e especificação; sem runtime integrado; CI estática aprovada; validação visual pendente | [8e4a0cc](https://github.com/AtlasGlobal-Tech/atlascore-console/commit/8e4a0cce2dc87ea023fa6ba82b1ee69fdaccc95c), [CI](https://github.com/AtlasGlobal-Tech/atlascore-console/actions/runs/49663630794) |
| atlascore-docs | repo novo público; esta baseline | índice |
| .GitHub | manifesto institucional v1.0 publicado | [manifesto](https://github.com/AtlasGlobal-Tech/.GitHub/blob/main/MANIFESTO.md), [auditor guide](https://github.com/AtlasGlobal-Tech/.GitHub/blob/main/AUDIT-AND-PARTNERS.md) |

CI é evidência de testes da revisão indicada, não auditoria externa. Visual acceptance de landing/checkout, domínio oficial, DB dedicada, VPS, isolamento runtime, provider real, chain telemetry, reconciliação, agent executor e produção não verificados/implementados conforme aplicável. Não repetir como facts as intenções de arquitetura. Atualizar por PR e evidência, não estimativas percentuais.
