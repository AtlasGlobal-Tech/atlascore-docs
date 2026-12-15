# Clientes, parceiros e pilotos
AC-D08/D09: plataformas comerciais, mesmo quando próprias, são clientes/consumidores potenciais do AtlasCore. Não são filiais técnicas do Engine. O mesmo onboarding aplica-se a clientes internos e externos.
| Plataforma | Repositório conhecido | Papel / estado |
|---|---|---|
| DePix.Center | [depix-frontend](https://github.com/GenesisAlpha/depix-frontend), [depix-backend](https://github.com/GenesisAlpha/depix-backend) | Piloto selecionado; repos vazios no levantamento; contrato e jornada por definir |
| PagarPix.org | [pagarpix-platform](https://github.com/GenesisAlpha/pagarpix-platform) | Piloto selecionado; estrutura inicial; integração por definir |
| XPAY.Expert | GenesisAlpha/xpay-frontend, xpay-backend, xpay-checkout | Cliente/parceiro potencial; sem migração automática |
| MBWAY.PRO | GenesisAlpha/mbway.pro-frontend, mbway.pro-backend | Cliente potencial; preservar lojas/licenças e contratos próprios |
| PixBrasil.org | GenesisAlpha/pixbrasil-platform | Cliente potencial; preservar dados e backend atuais |
| NexPay / AtlasPay | Marcas previstas no sandbox checkout | Sem onboarding confirmado |
Os pilotos são escolha estratégica, não prova de integração, parceria ou contrato ativo.

```mermaid
flowchart LR
  D["DePix.Center"] --> A["API client / tenant dedicado"]
  P["PagarPix.org"] --> B["API client / tenant dedicado"]
  X["Outros clientes"] --> C["Onboarding independente"]
  A --> E["AtlasCore"]
  B --> E
  C --> E
  E --> R["Adapters autorizados"]
  E --> W["Wallet / telemetria"]
```

## PagarPix — hipótese de primeira jornada técnica
Merchant cria cobrança BRL sandbox, pagador consulta checkout, evento sintético confirmado, journal, alerta e reconciliação demonstráveis. Depois contrato real de sandbox provider, geração PIX, webhooks e recovery sob validação; não ligar real antes dos gates.

## DePix.Center — hipótese de jornada
Referência de endereço / asset e observação testnet, correlação com uma intenção, controlo do titular e evidência de liquidação; não converter, transferir, custodiar ou prometer liquidação real. Exigir contrato explícito de trilho e ativo, precisão, titularidade e modelo de assinatura. O actual Engine BRL não é um motor multi-asset.

## Onboarding de qualquer plataforma
1. Definir caso, owner, fronteira tenant/merchant, dados e papéis.
2. Registar aplicação, brand entitlement, host e scopes; credenciais separadas por ambiente.
3. Mapear provider/rail autorizado e regras; testes de isolamento e duplicação.
4. Integração server-side; browser só sessão opaca ou autenticação própria.
5. Demonstrar jornada em sandbox, reversão, observabilidade, reconciliation.
6. Autorizações independentes antes de staging/live. Nenhum repo cliente recebe segredos core ou acesso SQL.
