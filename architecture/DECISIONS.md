# Registo de decisões · AC-ADR-001
Ratificação: 15 dezembro 2026, pelo proprietário do projeto, em alinhamento com a revisão GPT/Gemini. Estado: **aceite** para direção de arquitetura, não para release live.

| ID | Decisão ratificada | Consequência |
|---|---|---|
| AC-D01 | AtlasCore é infraestrutura AI-Native (opção C) | Pagamentos são primeira vertical; núcleo reutilizável |
| AC-D02 | Engine e BRAIN complementares e separados logicamente | BRAIN não bloqueia pagamento nem altera estados financeiros diretamente |
| AC-D03 | AtlasWallet especializado em watch-only e assinatura externa | Sem seed/chave privada de cliente no servidor; PSET é objetivo futuro |
| AC-D04 | Frentes comerciais distintas sobre recursos partilhados | Tenant, aplicação, merchant e marca são conceitos distintos |
| AC-D05 | Hermes/OHM como workforce governada | Leitura primeiro; propostas e executor autorizado depois |
| AC-D06 | Console privado de operação humana | Repositório dedicado; sem acesso direto à DB a partir do browser |
| AC-D07 | VPS privada para runtime e agentes; Vercel para interfaces | Topologia alvo, não prova de infraestrutura configurada |
| AC-D08 | XPAY.Expert, MBWAY.PRO e restantes plataformas próprias atuam como clientes/parceiros potenciais | Não são módulos internos; contratos API, isolamento e onboarding equivalentes aos de terceiros |
| AC-D09 | DePix.Center e PagarPix.org, em GenesisAlpha, são os dois primeiros pilotos selecionados | Um trilho e uma jornada por piloto; nenhuma ligação/produção presumida |
| AC-D10 | Segregação societária, contabilística e operacional | Titularidade, controlo, licenças e fluxos sujeitos à validação responsável |

**Decisão organizacional adicional:** .GitHub é manifesto público para parceiros/auditores; atlascore-docs é Bíblia técnica; atlascore-console é cockpit privado.

## Regras imutáveis sem nova ADR
1. Autenticação determina tenant; nunca confiar em tenantId ou marca fornecidos como autorização.
2. Estado financeiro provém de evidência validada pelo Engine; memória, LLM e telemetria não são prova de pagamento.
3. Fail closed em autenticação, políticas e aprovações; falha do BRAIN não interrompe o processamento determinístico.
4. Separar desenvolvimento, sandbox, staging e produção; nenhum segredo real no Git.
5. Independência de provider, neutralidade de marcas e autorização explícita por cliente.
6. Não fundir plataformas GenesisAlpha no AtlasCore nem mudar os seus contratos sem ADR e autorização.

## Decisões pendentes
D11: ordem técnica dos dois pilotos e primeiro contrato de provider/rail; D12: infraestrutura concreta, DB e domínios de API/console; D13: identidade/scopes de agentes e aprovação persistente; D14: classificação legal e modelo de fluxo por jurisdição; D15: billing SaaS e regras de settlement; D16: redes/ativos e signer escolhido. A sequência PagarPix sandbox antes de DePix testnet é recomendação de engenharia, não decisão comercial já ratificada.

## Estratégia de produto V2.0 — 16 dezembro 2026
Aprovada pelo proprietário: [visão](../strategy/VISION.md), [portfólio](../strategy/PRODUCT-PORTFOLIO.md) e [MVP](../delivery/MVP-PRODUCTION.md). AC-D03 mantém a fronteira de assinatura externa, agora com objetivo de produto AtlasWallet Personal/Business/SDK e infraestrutura própria; AC-D09 mantém os dois pilotos, DePix.Center especializado em rampas e PagarPix wallet-first. Liquid é a primeira rede de avaliação; LWK é candidato técnico, não seleção final certificada. AC-D08 mantém PiXBrasil/XPAY como consumidores independentes. Ordem sugerida: runtime, carteira testnet e diligência de providers em paralelo; rota e live dependem de evidência e autorização. Sem alteração às regras de segurança ou autorização live.

## Direção operacional — 16 dezembro 2026 (AC-D12 parcial)
O proprietário solicitou separar a presença institucional `atlascore.digital` da zona operacional `atlascore.lat`. Alvos: `api.atlascore.lat` (ingress API limitado), `console.atlascore.lat` (proposta, Console privado e autenticado). Outros hosts e topologia final dependem de validação da VPS, TLS, políticas de acesso e DB. Não há autorização implícita de live, custódia, mudança de DNS ou exposição do Console/BRAIN. A separação DNS é adicional a controlos efetivos, não os substitui.

O objetivo imediato é a máquina reutilizável, não uma campanha: Agora.Charity é um cliente exemplo; DePix.Center expõe rampas por API e UI, PagarPix consome as rotas de cobrança/rampa aprovadas do mesmo core, AtlasWallet suporta carteira própria ou externa compatível, com assinatura do titular. Outros providers e conectores de dados entram por catálogo e contratos tipados, não por um proxy arbitrário. AC-D01–D10 permanecem válidas. D11/execução live mantém gates próprios.

AC-D11 (direção parcial): proprietário confirmou FlipDePix como primeiro candidato de homologação, carteira Liquid externa de teste, PixGo em paralelo. Não confirma permissão da conta para terceiros, ambiente sandbox do fornecedor nem release live. A validação do destino por conta/carteira e KYB precede qualquer pagamento real.

## AC-D12 — execução transitória ratificada (17 dezembro 2026)
O proprietário aprovou reutilizar a VPS existente exclusivamente para a homologação sandbox, sem adquirir uma segunda EC2 nesta fase. PostgreSQL próprio, dados/configuração/backups/source em volume EBS cifrado dedicado de 50 GiB, sem partilha de bancos, credenciais ou redes de produtos. A infraestrutura física é partilhada; limites de CPU/RAM/log e verificação fail-closed da montagem são obrigatórios. Acesso operador por SSM/Tailscale; não alterar DNS, IP, ingress ou outros produtos nesta etapa. A decisão de ambiente de produção dedicado continua pendente; sandbox não autoriza integração live ou custódia. Supabase poderá permanecer independente nos produtos comerciais. Migrar por backup/snapshot verificado e transferência do volume após parar apenas o sandbox; dependências de imagem podem ser reconstruídas.

## Ratificação Phase II — 18–19 dezembro 2026
A direção em [PHASE-II](../PHASE-II.md) complementa as decisões existentes. A prioridade de integração do próximo adapter não define prioridade global de execução. Políticas por produto, tenant, segmento, rota, valor, volume e capacidade são governadas pelo Console; fallback exige certeza de não criação ou encerramento definitivo da tentativa anterior. Avaliação de parceiros diretos e rails bancários autorizados, Wallet e Blockchain em paralelo. Identidade de execução documental autorizada pelo proprietário. Não renumerar D11–D16 nem considerar decisões pendentes automaticamente encerradas. Nenhuma autorização live.

## Direção de lançamento conjunto — 21 dezembro 2026
O proprietário ratificou o bloco prioritário AtlasWallet + PagarPiX + DePiX: desenvolvimento e homologação paralelos, lançamento coordenado dos três. AtlasWallet é também produto de suporte de destino/observação/assinatura externa elegível para as restantes aplicações; preserva AC-D03 e compatibilidade com carteiras externas. A direção substitui a recomendação de priorizar PagarPix como produto isolado, não a ordem técnica de teste de dependências. [Plano de integração e gates comuns](PRODUCT-APP-V2.md). AC-D09 mantém a definição dos pilotos comerciais, sem excluir AtlasWallet do bloco de lançamento. Não é autorização de custódia, live, alteração DNS ou movimentação de fundos.

## Complemento de direção do proprietário — 21 dezembro 2026
A direção do bloco P0 é ampliada: Atlas ID com adesão geral aprovada aos três produtos e navegação SSO transversal; AtlasWallet nativa e proposta de geração consentida no DePiX com alternativa de carteiras externas; recebimento/cobrança Pix e gestão de operações BRL nativos no DePiX através dos contratos comuns do PagarPiX/Engine (sem ledger duplicado); Loja/Negócio e API merchant em ambos. Perfis Particular, Comerciante e Business previstos desde MVP 1, com tarifas, limites de volume e prazos parametrizados, números e condições por definir. Estrutura de rede/asset/adapters desde MVP 1, implementação das redes adicionais na fase imediatamente posterior. Ver [especificação alvo e aceitação](PRODUCT-BLOCK-INTEGRATION.md). Preservar AC-D03/D04/D10 e guards financeiros; não conceder automaticamente permissões financeiras/tenant, não ampliar contas legadas ou QA restritas, não presumir custódia. D11–D16 não encerradas; nenhuma alteração live.
