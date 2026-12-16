# Baseline de evidências — 16 dezembro 2026
| Repo | Estado observado | Evidência |
|---|---|---|
| atlascore-engine | main: sandbox BRL + BRAIN consolidado, sem live | [merge 2538d1e](https://github.com/AtlasGlobal-Tech/atlascore-engine/commit/2538d1eef8c90f4a3ffcb42171444eb0b52a0847), [CI base](https://github.com/AtlasGlobal-Tech/atlascore-engine/actions/runs/49242261875) |
| BRAIN | PR #1 merged; AC-001: identidade de serviço, proveniência e dedup reforçados; CI aprovada | [PR](https://github.com/AtlasGlobal-Tech/atlascore-engine/pull/1), [CI primeiro incremento aprovado](https://github.com/AtlasGlobal-Tech/atlascore-engine/actions/runs/49729163125), [CI final aprovada](https://github.com/AtlasGlobal-Tech/atlascore-engine/actions/runs/49729311694) |
| atlaswallet-core | primitives de endereço e metadata, sem adapter real | [6d104c9](https://github.com/AtlasGlobal-Tech/atlaswallet-core/commit/6d104c9f75ee76597e88043200ec5e53ad71775e) |
| checkout-multi-brand | viewer sandbox, sem deploy verificado | [609f2be](https://github.com/AtlasGlobal-Tech/checkout-multi-brand/commit/609f2bedae13fe3fab823d87228b3bf3d936f959) |
| atlascore-landingpage | site institucional V2 em main; páginas Ecosystem e Partners; Vercel production READY; domínio oficial e inspeção visual não verificados | [b3c56e7](https://github.com/AtlasGlobal-Tech/atlascore-landingpage/commit/b3c56e792d2226caef30ee3dfd592adcd94bd7d2), [CI](https://github.com/AtlasGlobal-Tech/atlascore-landingpage/actions/runs/49865495766), [Vercel](https://atlascore-landingpage-gules.vercel.app) |
| atlascore-console | DEMO estática read-only e especificação; sem runtime integrado; CI estática aprovada; validação visual pendente | [8e4a0cc](https://github.com/AtlasGlobal-Tech/atlascore-console/commit/8e4a0cce2dc87ea023fa6ba82b1ee69fdaccc95c), [CI](https://github.com/AtlasGlobal-Tech/atlascore-console/actions/runs/49663630794) |
| atlascore-docs | repo novo público; esta baseline | índice |
| .GitHub | manifesto institucional v1.0 publicado | [manifesto](https://github.com/AtlasGlobal-Tech/.GitHub/blob/main/MANIFESTO.md), [auditor guide](https://github.com/AtlasGlobal-Tech/.GitHub/blob/main/AUDIT-AND-PARTNERS.md) |

CI é evidência de testes da revisão indicada, não auditoria externa. Visual acceptance de landing/checkout, domínio oficial, DB dedicada, VPS, isolamento runtime, provider real, chain telemetry, reconciliação, agent executor e produção não verificados/implementados conforme aplicável. Não repetir como facts as intenções de arquitetura. Atualizar por PR e evidência, não estimativas percentuais.

### AC-001 — 16 dezembro
Commits 7165e9b (hardening), 300241e (isolamento de credenciais de pagamento), 03301b7 (concorrência PostgreSQL). Migração 003 aditiva. Nenhum deploy, migração de DB real, serviço live ou ação financeira. O contrato de autenticação BRAIN da branch de desenvolvimento mudou antes do release; clientes sandbox de pagamentos mantêm o contrato. Atribuição de curador não valida a evidência de forma independente. CI final 49729311694 aprovada, incluindo build, testes, lifecycle embedded, migrations e concorrência PostgreSQL 16. PR #1 merged em 2538d1e; Issue #2 fechada. AC-003 é o próximo gate de runtime.

### Revisão estratégica V2.0
Direção de produto aprovada, documentos strategy/ e avaliação LWK/Elements publicados. Site institucional PR #3 merged; Vercel deployment dpl_CABakEYyxXdbdTHir6ttc6uEFkjL confirmou READY para b3c56e7. Apenas alias Vercel verificado no projeto; AtlasCore.Digital não consta dos domínios associados na consulta. Verificação HTTP externa indisponível nesta sessão; revisão desktop/mobile e dados oficiais de entidade/contacto pendentes. Não há onboarding Eulen, wallet runtime ou operações reais autorizadas por este incremento.
