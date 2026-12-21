# ADR proposta — Product Experience V2, PWA e concierge multicanal

Data: 21 dezembro 2026. Direção de produto solicitada pelo proprietário. Complementa AC-D03/D04/D05/D06/D07/D08/D09/D10, sem as substituir. Não ratifica operação financeira, custódia, prestador externo, orçamento, API pública ou autorização de execução.

## Direção ratificada — lançamento conjunto dos três produtos

Em 21 dezembro 2026 o proprietário corrigiu a prioridade: **AtlasWallet, PagarPiX e DePiX formam um único bloco P0**, desenvolvido e homologado em paralelo, com lançamento coordenado. Nenhum é produto comercial prioritário isolado. A AtlasWallet é um produto autónomo e uma infraestrutura de suporte para os outros dois quando o fluxo autorizado exigir carteira, destino verificado ou telemetria. Não há exigência de custódia, nem obrigação de usar apenas AtlasWallet: manter compatibilidade com carteira externa autorizada. A prioridade técnica de uma dependência ou adapter não define ordem comercial. Esta direção não altera AC-D01–D10, não encerra D11–D16, não autoriza movimento de ativos ou operação live.

| Frente P0 | Entrega alvo | Evidência necessária |
|---|---|---|
| AtlasWallet | App/PWA, registo e observação watch-only, referência de carteira/destino verificado, preparação de assinatura externa, rede Liquid de teste | Core e adapter isolados; validação rede/asset/destino, isolamento, consentimento, reorg, rejeição de replay e fluxo externo de assinatura; sem seeds/chaves de clientes no servidor |
| PagarPiX | App/PWA, recebimento/cobrança, checkout multimarcas, links, contrato API merchant, envio/payout elegível | BFF autenticado, checkout sintético sem fundos reais, estados de Engine, idempotência, expiração, webhook e reconciliação; referência de carteira autorizada quando aplicável |
| DePiX | App/PWA, conversões Pix↔DePiX, cotação/expiração, destino autorizado e histórico | BFF autenticado, lifecycle sintético de entrada/saída, identidade de asset/rede, estado e reconciliação; referência de carteira autorizada quando aplicável |
| Base transversal | Atlas ID, Engine, routing, Console, ledger, políticas, componentes PWA, design e concierge | Sessões e autorização por produto/tenant testadas de forma independente; lifecycle cross-product isolado, evidências rastreáveis; limites e rollback |

**Gate comum:** as três aplicações passam aceitação desktop/mobile/PWA, sessões positivas e negativas, contratos e isolamento, jornadas sintéticas individuais e integração transversal com a AtlasWallet. Preparar releases com commit/digest, CI, runtime, flags, dependências, backup/restauro e rollback identificados por origem. Publicar as versões alvo na mesma janela coordenada, uma vez aceitas as três; um produto pronto não encerra o bloco. Publicação web não implica ativação de capacidades financeiras: estas continuam dependentes de gates operacionais, segurança, autorização de providers e aprovação humana explícita. Em caso de falha, registar blocker por produto, impacto transversal e rollback, sem avançar isoladamente por princípio.

## Complemento ratificado de integração

A especificação [Bloco P0 integrado](PRODUCT-BLOCK-INTEGRATION.md) é a referência mais recente para adesão Atlas ID transversal, seletor de produto, onboarding de carteira AtlasWallet nativa/externa no DePiX, capacidades Pix/BRL e Loja/Negócio em ambos os produtos, segmentação, tarifário e fase 2 multi-rede. Esta direção complementa os mapas e gates abaixo (que descrevem também a experiência demonstrativa atual).

## Experiência de aplicação

- Uma aplicação responsiva por origem: PagarPix.org, DePiX.Center, AtlasWallet.org. Consistência visual e navegação desktop/móvel; identidade de cada marca preservada. Entrada pelo Atlas ID; sessão verificada no servidor e autorizações separadas por produto.
- PWA por origem com manifesto, ícones próprios, start_url e scope /app/. Não criar SSO por cookies entre domínios. A versão offline deve apresentar indisponibilidade, não dados financeiros, saldos, identidade ou autorizações em cache. Service worker não intercepta /api, /acesso ou login; nunca enfileira comandos financeiros offline.
- Assets: usar originais aprovados das marcas próprias; Pix é um meio de pagamento, BRL uma moeda. Usar ficheiros originais disponibilizados pelo Banco Central, observando proporções, fundos e paridade. Não desenhar imitação de símbolo Pix nem representar instituição participante/licenciada sem comprovação. [Manual oficial da marca](https://www.bcb.gov.br/content/estabilidadefinanceira/pix/Regulamento_Pix/I_manual_uso_marca_pix.pdf). Fiat: código ISO e símbolo monetário com locale; ativos digitais: marca e rede somente quando verificados. A V2 usa Pix em texto até ficheiro original aprovado.

## PagarPix: mapa de produto

| Área | Jornada de produto | Release atual / gate |
|---|---|---|
| Receber | Pedido avulso de recebimento; escolher destino autorizado no backend | rascunho local, sem QR pagável |
| Cobrar | Cobrança com valor, referência, merchant e estado canónico | rascunho e prévia sintética; BFF integrado pendente |
| Transferir / enviar | Envio ou payout de conta elegível; confirmar destino e autorização distinta | rascunho sem destino; não confundir com cobrança |
| Links fixos | Template reutilizável com preço fixo ou variável previsto, visibilidade e regras; cada acesso autorizado cria uma ordem distinta | modelo fixo local gera rascunhos distintos; URL pública pendente |
| Links temporários | Sessão limitada por validade, uso e revogação; checkout opaco | expiração local; sessão real pendente |
| Lojas / API | Merchant autenticado; criar pedido idempotente, consultar estado, verificar webhook e reconciliar | contrato do Engine, BFF e SDK/documentação de merchant pendentes |
| Redes sociais | Link opaco compartilhável, sem credencial ou dado pessoal no URL, destino checkout neutro | modelo local; emissão e publicação pendentes |
| Atividade / extrato | Estados confirmados pelo Engine e conciliação; nenhum saldo inventado | histórico da sessão com rótulos explícitos de simulação |

A criação de cobrança não concede direito a transferir ou custodiar recursos. No Engine, marca PagarPix identifica apresentação; tenant e provider são determinados por identidade e routing, nunca por campos arbitrários do cliente. O checkout multimarcas apresenta somente métodos habilitados na sessão, logotipo do merchant validado (sem HTML arbitrário), prazo, valor e estado. XPAY checkout permanece separado.

## DePiX e AtlasWallet: frentes P0

DePiX: converter Pix ↔ DePiX, critérios de cotação/expiração e destino, carteira/ativos, estado e extrato. A experiência presente simula localmente; não emite cotação ou converte ativos. AtlasWallet: watch-only, redes/ativos, receber com endereço verificado e assinatura externa para enviar; experiência não recolhe seeds/chaves ou conecta carteira real. Manter core privado e separado.

## Concierge AI-native — arquitetura proposta

Um concierge por produto com experiência comum e contexto determinístico, conectado ao serviço de agentes aprovado do AtlasCore. Não atribuir ao LLM autoridade sobre identidade, routing, saldo, liquidação, estado da cobrança ou execução. O modelo recebe resultados mínimos de ferramentas tipadas; BFF valida identidade, merchant/tenant, produto, scopes, consentimento, rate limits e audit. Inputs de chat e webhooks são não confiáveis. Nunca pedir códigos OTP, seed, senha, chaves Pix privadas ou credenciais.

| Ferramenta candidata | Efeito | Controlo |
|---|---|---|
| product.help / navigation | orientação e links da própria aplicação | pública, sem dados da conta |
| access.status | mostrar se acesso ao produto foi autorizado | sessão verificada no BFF |
| charge.status / activity.list | consulta read-only de sessão/tenant | identidade merchant e scope, minimizar resposta |
| charge.prepare / link.prepare | preparar rascunho tipado, prévia de valor/merchant/validade | sem execução; requer confirmação estruturada na aplicação |
| support.handoff | abrir atendimento humano, transferir contexto mínimo com consentimento | usuário escolhe canal e dados |
| payment.execute / transfer.execute / wallet.sign | **não conceder ao concierge V2** | executor independente, política e aprovação durável separada |

### WhatsApp

Reutilizar atendimento BR/PT já publicado por cada produto como handoff manual, sem envio automatizado. Próximo incremento: canal oficial/business verificado com consentimento e política de templates, webhook validado, replay/dedup, limites e fila de escalonamento humano. Vincular a conversa a uma identidade do produto por jornada no domínio oficial (não pedir OTP ou credenciais por chat); escopo curto, revogação e revalidação. Uma mensagem não prova autorização financeira. Mapeamento de tenant no servidor; contatos e chaves em configuração privada. Qualquer rascunho sensível depende de revisão/confirmacão autenticada na aplicação; nenhuma transação pode decorrer só de uma instrução em WhatsApp ou de texto produzido por IA.

### Incrementos

1. V2 visual/PWA e assistente de navegação determinístico; teste de desktop/móvel, instalação, app offline, identidade aprovada versus acesso anónimo, logout e exclusão de caches.
2. P0C em paralelo: PagarPiX (merchant sintético, BFF → Engine → Checkout Multi-Brand → evento assinado → dashboard); DePiX (BFF → cotação/ordem sintética → destino autorizado → evento e reconciliação); AtlasWallet (registry/observer isolados → referência de carteira validada → estado de observação e preparação de assinatura externa). Exercitar integração transversal de destino/telemetria de carteira, sem supor custódia ou saldo. Testes isolados sem providers/fundos reais; configuração e deploy sandbox escopados.
3. Links e API merchant: armazenamento próprio, isolamento, idempotência, expiração/revogação, webhook assinado e auditoria. Definir contrato e repo privado de implementação antes de ativar.
4. Concierge conectado: ferramentas read-only e guias, primeiro ambiente isolado; avaliação de prompt injection, PII, fail-closed, testes de política/instrumentação. Depois rascunhos e handoff. WhatsApp automação após canal verificado, consentimento e autorização operacional específica.
5. Gate conjunto: preparar os três releases em paralelo e avaliar evidências individuais e transversais. Uma única janela de lançamento das versões aceitas; não promover um produto isolado como prioridade. Não ativar flags financeiras ou criar provider/credencial automaticamente.

## Evidência e limites

A V2 é uma proposta implementada nas branches de frontend para revisão, não um serviço financeiro. Testes locais: experiência, Atlas ID/intake, centavos, links fixos/temporários, simulação explícita e limites, orientação e SW sem cache de dados privados. Previews e teste real de instalação são gates independentes; não inferir acesso cross-product nem estado financeiro. Registo de evidência operacional no repositório privado de operações. PagarPix P0B login positivo reportado pelo proprietário; ausência de acesso transversal ainda não verificada independentemente. A CI Engine sandbox validou o contrato HTTP sintético, não o BFF em execução.
