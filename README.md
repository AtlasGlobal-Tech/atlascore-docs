# AtlasCore — Architecture Bible
**Baseline técnica v1.0.1 · estratégia de produto V2.0 aprovada em 16 dezembro 2026.**

AtlasCore é uma infraestrutura tecnológica privada AI-Native para orquestração de dados e operações, inteligência operacional, telemetria watch-only e execução agêntica governada. Pagamentos são a primeira vertical, não a identidade exclusiva do produto.

![Mapa de arquitetura](assets/atlascore-system.svg)

## Índice de referência
| Documento | Finalidade |
|---|---|
| [Visão estratégica V2.0](strategy/VISION.md) | Portfólio e valor comercial |
| [Build vs reuse](strategy/PRODUCT-PORTFOLIO.md) | Prioridades e limites de engenharia |
| [Parceiros e tecnologias](strategy/PARTNER-MATRIX.md) | Avaliação pública sem dados de contas |
| [Modelo operacional](strategy/LEGAL-OPERATING-MODEL.md) | Diligência e responsabilidades |
| [AtlasWallet](architecture/WALLET-INFRASTRUCTURE.md) | LWK, node e prova testnet |
| [MVP e gates](delivery/MVP-PRODUCTION.md) | Caminho para primeiro fluxo homologado |
| [Decisões AC-D01–D10](architecture/DECISIONS.md) | Regras ratificadas e decisões ainda pendentes |
| [Arquitetura de sistema](architecture/SYSTEM.md) | Fronteiras, componentes, dependências, deployment |
| [Fluxos](architecture/FLOWS.md) | Pagamentos, telemetria, agentes e recuperação |
| [Modelo de dados](architecture/DATA.md) | Modelo físico existente e extensão lógica futura |
| [Contratos](contracts/README.md) | API atual, contratos propostos e schemas |
| [Segurança e governança](governance/SECURITY.md) | Ameaças, controlos, segregação e auditoria |
| [Pilotos e clientes](delivery/CLIENTS.md) | DePix.Center, PagarPix.org e consumidores externos |
| [Runtime sandbox](delivery/SANDBOX-RUNTIME.md) | Plano AC-003 de isolamento, deployment e aceitação |
| [Roadmap e gates](delivery/ROADMAP.md) | Missões, dependências, evidências e critérios |
| [Quadro de missões](delivery/MISSIONS.md) | Issues de execução e estado inicial |
| [Estado verificado](delivery/STATUS.md) | Código, CI, limites e lacunas |
| [Protocolo de agentes](AGENTS.md) | Coordenação GPT/Gemini e engenharia |
| [Glossário](GLOSSARY.md) | Vocabulário comum |
| [Changelog](CHANGELOG.md) | Histórico da documentação |

## Fonte de verdade
- [.GitHub](https://github.com/AtlasGlobal-Tech/.GitHub): manifesto público e governança institucional.
- Este repositório: arquitetura transversal, decisões, interfaces e critérios. Não contém dados de produção.
- Cada repositório de software: contrato executável, migrações reais, testes e evidência da versão.
- Em divergência, declarar o desvio: o contrato em execução não muda por alteração documental. Decisões aprovadas orientam o alvo; não provam implementação.

**Classificação:** público e sanitizado. Nada de segredos, dados de clientes, contas, endereços de carteira reais, configuração privada, preços negociados ou dossiers KYB. Evidências sensíveis ficam em ambiente privado, com referência opaca no registo autorizado.

## Estado
Fundação sandbox, sem serviço financeiro live. A arquitetura alvo inclui funcionalidades ainda não entregues. Aprovação arquitetural não autoriza produção, assinatura, movimentação de ativos, despesa ou migração de clientes.

## Phase II — fonte oficial de verdade
A direção ratificada e o índice de integração estão em [PHASE-II.md](PHASE-II.md). Consultar [roadmap Phase II](delivery/PHASE-II.md), [Routing](providers/ROUTING.md), [Routing Studio](command-center/ROUTING-STUDIO.md), [Identity](identity/ACCESS.md) e [Blockchain](architecture/BLOCKCHAIN-PHASE-II.md). A baseline anterior permanece como histórico.

## Release pública de apresentação — Experience V1.0
Consultar [AtlasCore Experience V1.0](delivery/EXPERIENCE-V1.md) para evidências, domínios, commits e limites de DePiX.Center, AtlasWallet e PagarPix.

## Brand & Communications
Consultar [governança de marca e versões oficiais](governance/BRAND.md). A baseline criativa V0.1 dos três produtos está aprovada; os originais e os ativos de marca ficam exclusivamente no repositório privado [atlascore-communications](https://github.com/AtlasGlobal-Tech/atlascore-communications). As animações em desenvolvimento são uma frente separada. A implementação pública continua identificada em [Experience V1.0](delivery/EXPERIENCE-V1.md).

## MVP operacional — acesso e captação
Consultar [Release de onboarding](delivery/MVP-ONBOARDING.md): produção web verificada nos três produtos, serviços de identidade e CRM ainda fechados por configuração; ativação financeira independente.

## Product Experience V2 — bloco P0
AtlasWallet, PagarPiX e DePiX desenvolvidos em paralelo e lançados de forma coordenada, conforme direção ratificada pelo proprietário em 21 dezembro 2026. AtlasWallet é também suporte de carteira para as outras aplicações, com assinatura externa e fronteiras preservadas. Consultar [PWA, produto, gates conjuntos e concierge multicanal](architecture/PRODUCT-APP-V2.md). A V2 não autoriza live.
