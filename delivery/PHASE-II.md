# Phase II roadmap and gates
Direction approved; mission labels below are coordination aliases, not replacements for existing issues.
| Workstream | Owner | Gate |
|---|---|---|
| Canonical docs and repository pointers | Coordination | links, preserved history, verified commits |
| AC-OPS-004 Engine consolidation | Hermes | build, migrations, isolation, CI, runtime evidence |
| Provider adapters and routing | Hermes | mocks, policy versions, safe fallback, reconciliation |
| Routing Studio and identity specification | Coordination | read-only contract, scopes, simulation, approvals |
| Wallet/Liquid observer | Hermes | testnet evidence, confidentiality, reorg and reconciliation |
| Direct partner/rail evaluation | Hermes + coordination | official contracts, eligibility and diligence |
| Workforce deployment | Hermes | private pack, scoped tools, tests, handover |
| Product integration — AtlasWallet + PagarPiX + DePiX (P0, parallel) | Hermes (Engine/wallet/runtime) + coordination (cross-product UX/contracts) | authenticated sandbox E2E per product plus cross-product wallet reference/observation; coordinated launch gate |
No production release until responsible human approval, provider authorization, TLS, backups, security, settlement and rollback evidence. Keep private implementation details in private repos. Report VERIFIED / IMPLEMENTED_NOT_VERIFIED / IN_PROGRESS / BLOCKED / READY_FOR_HUMAN / NOT_STARTED. One writer per path.

## 21 dezembro — bloco de lançamento P0 ratificado
O proprietário determinou desenvolvimento simultâneo dos três produtos e lançamento conjunto. AtlasWallet é produto autónomo e componente de suporte de carteira/destino/observação para PagarPiX e DePiX, sem alteração da fronteira watch-only/assinatura externa. Ordem técnica de adapter não é prioridade comercial. Ver [direção e critérios comuns](../architecture/PRODUCT-APP-V2.md). As frentes são simultâneas, não uma fila após Engine; contrato/fixtures permitem trabalho paralelo mesmo quando runtime está bloqueado. Nenhum lançamento isolado por prioridade; manter flags financeiras desativadas até autorização específica e gates individuais + transversais.

### Complemento de produto: MVP 1 e fase 2
[Especificação integrada](../architecture/PRODUCT-BLOCK-INTEGRATION.md): incorporar no gate MVP 1 adesão e SSO Atlas ID transversal, seletor nos três apps, carteira nativa e externa no DePiX, cobrança/checkout/Loja/API comuns em DePiX e PagarPiX, perfis e políticas tarifárias versionadas. Não definir preços ou abrir flags por inferência. Estruturar rede/asset/adapters no MVP 1; investigação/implementação de redes adicionais inicia imediatamente após o lançamento coordenado, sem bloqueá-lo. Se alguma capacidade financeira não estiver homologada, não anunciá-la como operativa; evidência por frente e autorização explícita.
