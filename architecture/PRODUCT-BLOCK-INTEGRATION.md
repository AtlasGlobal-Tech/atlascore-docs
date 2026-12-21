# Bloco P0 — Produtos integrados, identidade transversal e perfis de cliente

**Direção de produto ratificada pelo proprietário em 21 dezembro 2026.** AtlasWallet, PagarPiX e DePiX formam um único bloco prioritário, com desenvolvimento paralelo e lançamento conjunto. Este documento especifica o alvo e os critérios de engenharia; não é evidência de implementação, deploy, homologação financeira, custódia, licença ou aprovação de preços. Complementa [decisões](DECISIONS.md), [Experience V2](PRODUCT-APP-V2.md) e [Atlas ID](../identity/ACCESS.md).

## 1. Uma conta Atlas ID, três produtos

- A adesão aprovada ao ecossistema concede acesso base aos três ambientes (AtlasWallet, PagarPiX e DePiX), sem três inscrições, três convites ou três logins repetidos na navegação normal. Um identificador estável de pessoa autenticada, com contexto de organização, conta e papel selecionável. Contas empresariais e lojas têm identidades e membros próprias; não tratar o utilizador como o merchant.
- Acesso base significa entrar nas aplicações e ver as funcionalidades próprias da conta, **não** direito ilimitado a pagamentos, conversões, API, dados de outros membros, assinatura ou execução. Habilitar capacidades separadamente por identidade, tenant, conta, operação, elegibilidade, risco, política e produto. Uma identidade pode ter espaço particular e participar em vários negócios autorizados. O Command Center gere adesão, revogação, memberships, níveis e capacidades com auditoria.
- Manter o projeto Auth central aprovado. Implementar/validar SSO com serviço de identidade central, redirecionamentos apenas para origens/retornos autorizados, authorization-code de uso único e curta duração, PKCE/state/nonce conforme fluxo suportado e troca no servidor. Sessão própria por origem com cookie seguro HttpOnly/SameSite adequado; nunca entregar bearer tokens, segredos ou dados pessoais em URL/deep link, usar iframe de login ou cookies partilhados entre domínios. Exigir reautenticação/step-up quando necessário. Logout global/revogação verificáveis, retorno seguro à ação original.
- Novas adesões gerais aprovadas usam bundle base dos três produtos. Registos legados, convites por produto e identidades QA restritas não são ampliados silenciosamente: mapear, revisar e migrar conforme política aprovada; manter bloqueios/revogação. Signup público, migração privilegiada, alteração das flags ou ampliação real de permissões não decorrem automaticamente desta especificação.
- Em todas as apps: seletor de produto persistente no header/desktop e menu mobile; mostrar conta/negócio e perfil ativo; preservar jornada com deep links opacos, voltar ao contexto de origem, sem transferir valores/credenciais por link. O status de acesso e as ações elegíveis vêm do backend. Se função não estiver disponível, explicar o requisito preciso sem expulsar o utilizador da sua conta.

## 2. DePiX com carteira AtlasWallet nativa e opção externa

Primeira experiência após login/aprovação:
1. Propor **Criar carteira integrada AtlasWallet** como opção recomendada, não criar carteira ou ativar custódia automaticamente. Explicar a autocustódia/dispositivo ou signer externo, recuperação e confirmação antes de gerar; chaves/seeds permanecem exclusivamente sob controlo do utilizador, fora do servidor, BRAIN, logs e concierge. Usar SDK e primitives maduras, componente de assinatura protegido; o backend privado mantém somente referência e material de observação consentido, minimizado e protegido.
2. Alternativa igualmente funcional **Usar carteira externa**: registar/validar endereço ou carteira compatível, rede/asset, capacidade de receber; distinguir endereço observado de prova de controlo; solicitar link/declaração/prova de controlo quando o fluxo exigir. Suportar múltiplas referências, etiquetas, escolher carteira padrão e destino por operação, revogar/desvincular referência sem apagar fundos externos. Não pedir seed de carteira externa.
3. No dashboard DePiX: carteira/ativos, receber, cobrar, enviar/transferir se permitido, converter, histórico e gerir carteiras. A carteira integrada aparece também na AtlasWallet.org com a mesma referência autorizada; não uma segunda carteira gerada por app. Gestão avançada e outros ativos na AtlasWallet, voltar ao DePiX sem novo login normal.
4. Operações Pix↔DePiX usam cotação com expiração, montante, rede, asset e referência de destino verificados; estado e conclusão derivados de evidência canónica; apresentar taxas/prazos antes de confirmação. Entrega para carteira própria ou externa elegível, conforme contrato/provider, sem inferir custódia ou titularidade. Não contabilizar simples observação de transferência como liquidação final sem evidência exigida.

MVP 1: Liquid é rede inicial de avaliação e homologação; suporte integrado e externo fazem parte do mesmo gate. Manter AC-D03 (watch-only servidor e assinatura fora do backend). Em test fixtures usar somente chaves descartáveis em ambiente isolado/regtest e operações simuladas; eventual broadcast testnet exige autorização operacional específica.

## 3. DePiX não deve obrigar o cliente a ir ao PagarPiX

DePiX.Center integra as mesmas capacidades elegíveis de pagamentos BRL via Pix e cobrança da PagarPiX como módulos nativos, **sem** iframe de outra app, cópia de motor financeiro, duplo ledger ou chamadas do browser a provider. Pix é meio de pagamento; BRL é a moeda fiduciária; DePiX é ativo distinto. Disponibilidade de movimentação/saldo BRL depende do contrato/arranjo autorizado, não de um campo de UI.

| Capacidade comum | PagarPiX | DePiX | AtlasWallet |
|---|---|---|---|
| Receber / cobrança Pix | Nativa | Nativa (mesmo contrato) | Entrada/rampa elegível quando aprovado |
| Links permanentes/temporários e checkout neutro | Nativa | Nativa | Contexto de pagamento quando elegível |
| Loja/Negócio, API merchant e webhooks | Nativa | Nativa | API de carteira/SDK distinta, não credencial merchant universal |
| Transferir / payout BRL | Segundo autorização | Segundo autorização | Rampa/saída elegível, não conta bancária presumida |
| Carteira integrada/externa, ativos e conversões | Destino e rampa quando elegível | Nativa | Gestão de carteiras e ativos |
| Histórico, taxas, limites, prazos e exportações | Operações autorizadas | Operações autorizadas | Operações autorizadas |

PagarPiX e DePiX chamam BFFs autenticados, contratos privados comuns no Engine e serviço merchant/checkout compartilhado. Preservar marca de origem para retorno e apresentação, loja/conta/merchant para autorização, ledger/evento canónico para reconciliação e segregação por arranjo/tenant. Uma cobrança criada no DePiX pode usar o checkout multimarcas e o mesmo routing/serviço, mas não muda de dono ou recebe permissões de outra marca. Históricos transversais são projeções autorizadas do mesmo evento, com origem e dedup; não somar duas vezes. Experiência não expõe provider nem credenciais. XPAY Checkout continua independente.

## 4. Particular, Comerciante e Business

Proposta de segmentação inicial comum, sujeita a validação de política, contrato, custo, jurisdição, risco e capacidade dos providers. Separar **tipo de relacionamento**, **papel do utilizador** e **plano tarifário**; evitar que uma alteração comercial vire privilégio técnico. Particular pode solicitar ativação de negócio mantendo a sua carteira pessoal; uma pessoa pode gerir várias lojas/empresas se autorizada.

| Perfil | Necessidade | Ativação e política proposta |
|---|---|---|
| Particular | Carteira, receber/enviar/converter, cobrança avulsa quando elegível | onboarding individual, elegibilidade por capacidade, limites iniciais e tarifa padrão parametrizáveis |
| Comerciante | Lojas/Negócios, cobranças, QR, links, checkout com logo, API/webhooks, relatórios | onboarding de atividade, conta merchant, identificação/diligência conforme requisito, volumes, limites, tarifas e prazos por plano e rota; vários estabelecimentos se elegível |
| Business | Organizações, múltiplas lojas, equipas, papéis, integrações e reconciliação | onboarding empresarial e responsáveis, segregação e revisão de permissões, multiutilizador, limites, preços/prazos negociados ou por plano, SLA somente se contratado |

Sem valores inventados. Tarifário versionado: moeda/asset, operação, rail, provider/rota, perfil/plano, taxa fixa em unidade mínima, percentual em pontos base, mínimo/máximo (quando aplicável), bandas de volume, limites por operação/dia/mês, prazo de disponibilização/liquidação, exceções contratuais e vigência. Custos/provider e preço final não são a mesma coisa. Prazos como D0/D1/D3 são parâmetros condicionais, não promessas; distinguir liquidação, disponibilidade, payout e conversão. Mostrar custo total, taxa efetiva, valor líquido, destino, disponibilidade estimada, validade da cotação e regras antes da confirmação. Guardar snapshot da política e cotação aplicada para reconciliação/auditoria. Não inferir autorização, titularidade, risco ou plano por campo vindo do cliente. Command Center controla catálogo, propostas, aprovações, auditoria, simulação e vigência; alteração do tarifário não modifica retroativamente operações. Nenhuma comissão, limite numérico ou prazo comercial é ratificado aqui.

## 5. Loja / Negócio e API de cobranças

Área nativa em DePiX e PagarPiX, com ativação elegível a partir da conta do utilizador:
- Criar negócio/merchant e uma ou mais lojas (nome, identidade visual, origem/retorno permitidos, responsável); pedido e revisão de habilitação, sem assumir cadastro ativo. Separar entidade, tenant, store, membros, credenciais e referências de liquidação.
- Cada loja: links fixos e temporários, criação de cobrança avulsa e por API, catálogo de métodos autorizados, checkout neutro com branding validado, webhooks assinados, extrato, estado, relatórios e conciliação. Pagador é cliente do merchant, não membro da conta do merchant; checkout público tem token opaco de scope mínimo, sem exigir conta Atlas ID por padrão quando o arranjo autorizar.
- Contrato alvo (não afirmar API implementada): criar/consultar/cancelar cobrança permitida, consultar/listar transações e eventos, manter links, gestão de credenciais e destinos mediante autorização distinta. Usar API key/service identity por loja e scopes explícitos, segredo exibido uma vez em canal seguro, hashing/rotacionar/revogar, rate limit, idempotency key, menor privilégio. Credenciais nunca no browser, URL ou IA; ambiente sandbox separado de produção. Validação de webhook com assinatura, timestamp, dedup, replay rejection, reentrega, evento monotónico e assinatura de corpo bruto. Links fixos geram ordens individuais; temporários expiram. Pagamento recebido/reconciliado conforme evento confirmado, nenhum QR pagável em fixtures.
- Merchant autorizado pode utilizar o mesmo motor nos canais e marcas elegíveis. API e UX devem apresentar as capacidades e tarifas em vigor, independentemente de o merchant iniciar no DePiX ou no PagarPiX; não criar conta duplicada só pela origem. Antes de integração verificar contrato atual do Engine, checkout e BFF; estender de forma compatível e testar casos negativos. Reutilizar checkout-multi-brand; não fundir repositórios.

## 6. AtlasWallet multi-rede — Phase 2 logo após MVP 1

Preparar estrutura desde MVP 1, mas não atrasar lançamento conjunto para adicionar redes. Identidade independente de rede: wallet account/descriptor/ref, rede canónica (chain namespace + chain reference + ambiente), asset canónico por rede (não símbolo textual), precisão/amount inteiro, fee asset, política de confirmação/finalização, fonte de observação, capacidade de endereço e assinatura. Utilizar registry e contrato versionado de adapter: validate/derive address, observe/sync, balance/activity, estimate fee, prepare unsigned intent, external-signing capability, verify signed intent, reconcile/confirm/reorg; execução ou broadcast separado e autorizado. Isolar credenciais, nodes, rate limits e drivers por rede.

Phase 2 começa imediatamente após aceitação do MVP 1. Seleção de redes/ativos segundo procura, bibliotecas auditáveis, infraestrutura, suporte de assinatura, risco, custo, elegibilidade e testes; candidatas para avaliação: Bitcoin, EVM (rede e tokens explícitos), Solana e outras conforme análise. Não afirmar suporte nem criar seed universal no backend. UX agrupa contas/ativos por rede, mostra rede do endereço, taxas e avisos de incompatibilidade; nunca converter/bridge implicitamente ou reutilizar saldo entre redes. Multichain requer PoC, isolamento e gate por rede; D16 permanece pendente de escolha específica.

## 7. Work packages simultâneos / aceitação

| Frente | Responsável conforme protocolo | Gate testável MVP 1 |
|---|---|---|
| Identity/Console | coordenação + implementação autorizada | criar conta de teste geral → aceder aos três produtos → mudar contexto → logout/revogar; negar token errado, sessão expirada, antigo QA restrito e escalada de privilégios |
| Wallet/Engine | Hermes | criação consentida de carteira descartável no cliente, mesma referência em DePiX/AtlasWallet, alternativa externa e troca de destino; teste wrong network, asset, assinatura e duplicidade; sem chaves no backend |
| PagarPiX + checkout | Hermes (contratos/Engine), coordenação frontend | cobrança sandbox em loja autorizada, link fixo cria ordens distintas, temporário expira, webhook/dedup, histórico e marca de origem |
| DePiX UI/API | coordenação frontend + Hermes | mesma capacidade de cobrança Pix/checkout dentro do DePiX sem redirecionar ao PagarPiX; fluxo sintético Pix↔DePiX com carteira integrada e externa; estado/reconciliação sem duplicidade |
| Perfil/Loja/Política | coordenação/Console + Hermes | pessoa e organização separadas, perfil Particular/Comerciante/Business, loja e membros; negar acesso cross-store; tarifário sintético versionado aplicado server-side com snapshot; sem números comerciais reais |
| PWA/UX/Concierge | coordenação frontend + workforce | seletor de produto em desktop/mobile e PWA, retorno e contexto seguros, status real; ferramentas read-only e propostas sem execução, handoff humano, nenhum cache privado |

Gates comuns de runtime, CI, backup/restore, rollback, autorização operacional e aceite visual permanecem. Todas as migrações/contratos novos devem ser aditivos quando viável, isolados e revisados. Testar em ambiente descartável/mock; não usar piloto/prod para suites que mutam dados. Atualizar evidência por frente: implementado/testado/deployed/blocked. Nenhuma autorização de login geral em produção, acesso financeiro, assinatura, funds, preço final, parceiro ou provider é inferida deste plano. A aprovação de produto orienta a construção, não executa uma mudança de privilégios agora.
