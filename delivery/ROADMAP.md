# Roadmap de execução
Sem datas de lançamento fictícias. Ordem proposta por dependências; os dois pilotos são ratificados, prioridade técnica é recomendação.
| Missão | Entrega | Dependência | Critério de aceitação |
|---|---|---|---|
| AC-000 | Baseline documental v1.0 | ratificação | manifesto, decisões, diagramas, schemas, índice |
| AC-001 | Revisar BRAIN PR #1 | AC-000 | provenance de verified, divergência dedup, scopes, CI, review e merge controlado |
| AC-002 | Validar landing/domínio | independente | desktop/mobile, conteúdo fiel, DNS/TLS e health |
| AC-003 | Infra sandbox isolada | AC-001 | Docker, DB migrations 001–003, TLS, secrets, backup/restore, readiness |
| AC-004 | Console DEMO privado | AC-000 | dados sintéticos, páginas, RBAC design, sem DB/bearer no browser |
| AC-005 | Contratos clientes | AC-000 | registry, tenant/merchant/application/brand, token scopes e testes |
| AC-006 | PagarPix sandbox E2E | AC-003/005 | cobrança, checkout, webhook, journal, replay e dois tenants |
| AC-007 | Primeiro adapter provider sandbox | AC-006 | outbox, timeout/restart recovery, dedup, reconciliation, fixtures |
| AC-008 | DePix watch-only testnet | AC-003/005 | network/asset vectors, finality, privacidade e não custódia por desenho |
| AC-009 | BRAIN/Console + Hermes leitura | AC-001/004/006 | streams minimizados, contexto com provenance, alertas, métricas |
| AC-010 | Policy executor não financeiro | AC-009 | identidade, approval digest, idempotency, revogação e auditoria |
| AC-011 | Staging review | anteriores necessários | threat model, quotas, TLS, restore, isolamento, incident runbook |
| AC-012 | Release controlado | AC-011 + autorização própria | responsável, rail/merchant/limites, evidências e rollback |
| AC-013 | Expansão de clientes e assets | gates próprios | integração contratual sem presumir migração |

Produção não é desbloqueada pelo roadmap. Rever [gates reais](https://github.com/AtlasGlobal-Tech/atlascore-engine/blob/main/docs/RELEASE_GATES.md). Critérios incluem provider contract, outbox/recovery, least privilege, settlement, quotas, incident response, restore, policy executor review e autorização. Cada missão é uma issue com owner explícito, paths, branch, dependency, evidência e estado; um escritor por componente.

## Phase II
Consultar [roadmap complementar](PHASE-II.md). A sequência atual privilegia consolidação Engine, adapters e routing, em paralelo com identidade, Console e Wallet/Liquid. Gates de produção anteriores permanecem obrigatórios.
