# AtlasCore — Command Center
Versão documental proposta 0.1 · 17 dezembro 2026 · escopo de coordenação, não autorização live.

## Mandato
O Command Center integra conhecimento, evidências, missões e supervisão humana. Não substitui contratos executáveis nem une plataformas independentes. Mantém [AC-D01–D12](../architecture/DECISIONS.md), [roadmap](ROADMAP.md) e [critérios de produção](MVP-PRODUCTION.md).

| Área | Fonte de verdade | Estado documental / operacional |
|---|---|---|
| Knowledge | atlascore-docs | Architecture Bible existente |
| Control plane | atlascore-console (privado) | DEMO sintética; AC-004 BFF autenticado e integração por validar |
| Engine / BRAIN | atlascore-engine (privado) | Sandbox previamente validado; verificar evidência operacional atual antes de publicar estados |
| Workforce | atlascore-workforce (privado) | Repositório identificado; perfis, escopos, runtime e canais por validar |
| Comunicação | atlascore-communications (privado) | Área dedicada; integração operacional a validar |
| Produtos e clientes | Repositórios de cada plataforma | Integrações por contrato e gates próprios; sem fusão de tenants |

## Operação
- O quadro [MISSIONS.md](MISSIONS.md) é canónico para pacotes de engenharia AC-000–013; manter identificadores.
- Pacotes transversais operacionais usam AC-OPS-NNN para não colidir com engenharia. Evidências e tickets operacionais privados ficam no control plane / registo autorizado.
- Estado: `planned`, `in_progress`, `verified`, `degraded`, `blocked`, `unknown`. Separar implementado, testado e implantado. Uma declaração de operador não substitui prova de aceitação.
- Para cada serviço: owner, revisão/digest, ambiente, health, último check UTC, evidência, dependências, incidente, risco, rollback. Não apresentar fixtures como telemetria real.
- Para cada ação: missão, aprovação quando necessária, identidade e escopo, resultado, timestamp, evidência, próximo passo.
- Cadência de incidente P0: notificação imediata ao responsável, checkpoints curtos, critério de encerramento e retrospectiva. Não esperar reunião periódica para resolver bloqueio confirmado.

## Sequência operacional
1. Proteger continuidade, recuperação e capacidade; confirmar inventário e gaps em registo privado.
2. Validar runtime sandbox e isolamento, gates de TLS/acesso e telemetria privada; preservar serviços existentes.
3. Evoluir AC-004 para BFF autenticado com read-only, RBAC e testes negativos, sem credenciais internas no browser.
4. Executar contratos e pilotos sintéticos AC-005/006/007/008 conforme dependências. Em paralelo, preparar perfis Hermes e rotinas de leitura.
5. Validar observabilidade, reconciliação, políticas e release gates AC-009–012. Operação financeira live só sob autorização específica e requisitos aplicáveis.

## Escopo e proteção
AtlasCore.Digital é institucional; AtlasCore.lat é zona operacional alvo. Console privada e autenticada; dados das plataformas comercialmente independentes são segregados. Não registrar topologia privada, endereços, segredos, vulnerabilidades não remediadas, dados de clientes, credenciais ou evidências operacionais sensíveis neste repositório público. A equipa deve seguir [AGENTS.md](../AGENTS.md).

**Estado:** especificação documental; implantação e ligação de dados da Console não confirmadas. O [STATUS.md](STATUS.md) conserva evidência histórica por componente; usar fonte privada atual para status de infraestrutura.
