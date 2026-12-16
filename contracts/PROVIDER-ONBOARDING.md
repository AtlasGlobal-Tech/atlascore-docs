# Onboarding de conectores e rotas — AC-005 / AC-007
**Alvo e contratos candidatos**, não prova de acordo ou integração. A aplicação cliente usa uma capability; o Engine decide uma rota elegível e um adapter de conta. Nenhuma aplicação comercial recebe credencial de provider ou acesso ao DB core.

## Modelo lógico
Provider catalogue → provider account (tenant, ambiente, referência opaca de secret, estado) → route (capability, rail, entrada/saída, limites, prioridade, elegibilidade, evidence/expiry) → grant (app, merchant, brand, scopes). Candidatura, revisão contratual, configuração, verificação e ativação são etapas distintas. Suspensão imediata. Sem fallback automático após criação ambígua: consultar/reconciliar primeiro. Uma rota não é autorização de execução. Referência provisória de seleção sandbox: [PR #6](https://github.com/AtlasGlobal-Tech/atlascore-engine/pull/6).

## Primeiras capacidades
| Capability | Jornada | Gate |
|---|---|---|
| payment.collect | Checkout/link BRL ou outro rail futuramente | Estado validado, idempotência, journal |
| ramp.on | PIX → DePix Liquid | Identidade, quote, titular/destino, confirmação PIX distinta da entrega on-chain |
| ramp.off | DePix Liquid → PIX | Prova do ativo, quote, assinatura fora do servidor, payee validado |
| data.ingest | Evento de dados por schema versionado | Tenant, finalidade, minimização e retenção; não muda estado financeiro |

## Candidatos prioritários — documentação pública (16 dezembro)
| Provider | Contrato a validar | Ref |
|---|---|---|
| PixGo | Criação/consulta BRL, payer CPF/CNPJ do titular que paga, mínimo R$10, conta autorizada e settlement. Testes sem real funds até gate. | [API](https://pixgo.org/api/v1/docs) |
| FlipDePix | PIX→DePix, REST, status, wallet registration, webhook e eventual off-ramp. A documentação pública e exemplo de landing variam em path/campos; confirmar OpenAPI/conta antes de adapter executável. Separar PIX confirmado de DePix entregue; validar limites e atrasos. | [developers](https://flipdepix.net/en/developers), [Postman](https://flipdepix.net/postman/flipdepix-api.json) |
| Eulen | Onboarding, contrato e escopo a validar | [matriz de parceiros](../strategy/PARTNER-MATRIX.md) |
| Stripe, Mercado Pago, Adyen, MBWAY e outros | Futuras capacidades conforme contrato/país/canal/provider; sem presume disponibilidade | Diligência futura |

Antes de habilitar qualquer adapter real: confirmação documentada de conta/merchant e jurisdição, scopes, destinos e taxas; schema e idempotência; verificação do webhook com protocolo específico, bytes brutos e replay; consulta independente, reconhecimento de timeout, reconciliação; testes de concorrência, reorg quando aplicável, restore e rollback; autorização explícita live. Não misturar dinheiro de clientes ou assumir que a presença de uma conta autoriza agregação de merchants.

## Sequência
DePix.Center e PagarPix são consumidores separados das mesmas rotas do Engine; AtlasWallet permite controlo do titular e integração destas capacidades. Primeira prova pode usar carteira Liquid externa de teste. Agora.Charity é exemplo comercial, não dependência do core. Generalização para data streams reutiliza envelope e auditoria, sem converter eventos de dados em autorização financeira. Sem chaves privadas no servidor.

**Prioridade aprovada:** FlipDePix primeiro para homologação, PixGo em paralelo. A coleção Postman pública sugere cadastro prévio de endereços e seleção por referência `liquidAddressId`, mas [documentação de integração autenticada](https://flipdepix.net/integrations/docs) requer login e não foi verificada nesta sessão. Não presumir que a conta pode enviar para carteiras de terceiros ou que o destino é alterável por cobrança. Confirmar ambiente, scopes, restrições, default wallet vs ID por depósito, cotação e regras de settlement em conta, sem transmitir secrets em mensagens ou Git. Carteira externa compatível de teste antes de considerar a AtlasWallet completa.