# Segurança, governance e auditoria
## Limites de confiança
| Ameaça | Controlo atual / gate |
|---|---|
| Acesso cross-tenant | Bearer hash, account ownership; AC-001 introduz identidade BRAIN dedicada e scopes no PR; entitlements e scopes comerciais ainda gates |
| Replay/forgery | HMAC sandbox, timestamp, dedup; adaptar protocolo real por provider |
| Dupla cobrança / race | Locks e idempotência sandbox; outbox e recovery em falta |
| Prompt injection / agent abuse | Input não confiável; deny-by-default e identidade BRAIN scoped no PR; executor e approvals em falta |
| Exfiltração via checkout | Capacidade opaca, projeção mínima, no-store; revisão CSP/logs/expiry |
| PII/segredos | Sem dados reais em Git; sanitização antes de streams; secret manager e rotação |
| Manipulação de audit | Journal transacional; grants append-only, trilha e backup/restore ainda gates |
| Falsa confirmação on-chain | Observação separada do pagamento; finality, asset e reconciliação necessários |
| Falha de provider | Retry com idempotency, reconciliação e circuito de recuperação a implementar |

## Princípios de operação
Isolar tenants e ambientes; roles distintas de migrator e runtime; limitar e rotacionar credenciais; acesso administrativo autenticado e auditado; sem acesso direto de agentes à DB. Aprovação humana é específica à ação e expira; revalidar à execução. Negar operações desconhecidas. Logs e métricas não expõem tokens, endereços sensíveis ou documentos. Incident response: detetar, isolar, preservar evidência, pausar ações, recuperar, rever. Contacto privado e responsável por incidente precisam ser definidos.

## Segregação institucional e financeira
AtlasCore fornece tecnologia; atividades reais, fluxos, controlo de fundos, titularidade, contratos e responsabilidades determinam obrigações. Não há conclusão jurídica, KYB aprovado ou certificação implícita. Separar faturação SaaS, volume transacionado, valores de terceiros, comissões e tesouraria própria; validar entidades e contas com responsáveis. GoWorld é canal de marketing desacoplado, sem DB transacional. Não divulgar parceiros, contas ou acordos privados. Não utilizar comunicação institucional para omitir funções relevantes perante parceiros ou autoridades.

## Evidência mínima de release
Revision SHA, suite CI, resultados reproduzíveis, threat review, responsável, autorização de ambiente, migração/rollback, teste de restore, verificação de limites e registo de incidentes. Aprovar arquitetura não equivale a autorização live. Guard production permanece até conclusão de gates.

## AC-001 — identidade de serviço e memória
Credenciais de pagamento e BRAIN ficam separadas: a chave de ingresso interno por si só não autoriza, e a identidade BRAIN deriva o tenant da sua chave própria. A atribuição de verificação a um curador e uma referência de evidência não constitui prova independente da evidência. A gestão de revisão, rotação, isolamento de runtime, grants, origem específica de stream e aprovação humana persistente continuam requisitos. Não habilitar executor financeiro.
