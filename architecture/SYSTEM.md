# Arquitetura de sistema — v1.0
**Alvo aprovado; implementação parcial.** Ver [estado](../delivery/STATUS.md).

![Arquitetura](../assets/atlascore-system.svg)

## Contexto e fronteiras
```mermaid
flowchart LR
  subgraph CLIENTS["Plataformas clientes — fora de AtlasCore"]
    P["PagarPix.org"]
    D["DePix.Center"]
    X["XPAY / MBWAY.PRO / PixBrasil / terceiros"]
    U["Pagador"]
  end
  subgraph EDGE["Interfaces"]
    SITE["Landing institucional"]
    CHECK["Checkout multi-brand"]
    UI["Console privado"]
  end
  subgraph CORE["Runtime privado AtlasCore"]
    E["Engine — API, estados, journal"]
    O["Outbox / workers — alvo"]
    B["BRAIN — streams, memória"]
    G["Policy gateway + executor — alvo"]
    W["AtlasWallet — watch-only"]
    H["Hermes / OHM — alvo"]
    DB[("PostgreSQL isolado")]
  end
  R["Providers / trilhos"]
  N["Redes e indexadores"]
  S["Signer controlado pelo titular"]
  P --> E
  D --> E
  X --> E
  U --> CHECK --> E
  UI --> E
  UI --> B
  E <--> R
  E --> DB
  E -. "eventos comprometidos" .-> O -.-> B
  N --> W --> B
  B --> H --> G --> E
  G -. "pedido aprovado" .-> S
  B --> DB
  SITE -. "documentação pública" .-> P
```

Setas mostram dados/solicitações, não movimento de fundos. Ligações tracejadas são alvo, não integração atual. A malha externa de assinatura não recebe chaves do titular.

## Responsabilidades
| Componente | Autoridade | Proibido |
|---|---|---|
| Engine | Identidade, cobrança, validação de eventos, estado, journal | Confiar em output de IA para confirmar pagamento |
| BRAIN | Eventos normalizados, contexto, correlação, recomendações | Mutar ledger, conceder permissões a partir de memória |
| Policy gateway | Decisão por identidade, tenant, ação e limites | Tratar avaliação como execução ou aprovação humana |
| Executor (futuro) | Revalidar autorização e executar ação idempotente pela API | Executar com credenciais amplas ou repetir ação incerta |
| Wallet | Referências públicas, observações de redes e propostas não assinadas | Armazenar chaves de clientes; inferir settlement sem evidência |
| Console | Visibilidade, triagem, aprovação quando implementada | Acesso SQL no browser; expor credenciais internas |
| Checkout | Sessão opaca minimizada, branding autorizado | Criar cobrança sem credencial, guardar bearer de merchant |
| Landing | Informação institucional verificável | Afirmar capacidades não implementadas |
| Clients | Produtos, UX, relação comercial e seus dados | Acesso cruzado a tenants ou base de dados core |

## Topologia de deployment — proposta
```mermaid
flowchart TB
  I["Internet"] --> V["Vercel: site e checkout"]
  I --> TLS["Ingress TLS / rate limits"]
  V --> TLS
  C["Console autenticado / BFF"] --> TLS
  TLS --> API["Engine API"]
  API --> PG[("Postgres dedicado")]
  API --> Q["Outbox / worker"]
  Q --> P["Provider adapter isolado"]
  Q --> B["BRAIN privado"]
  B --> H["Hermes isolado"]
  H --> G["Policy + executor"]
  G --> API
  W["Wallet / indexer"] --> B
```
Proposta: containers separados por rede/credencial, PostgreSQL dedicado ou projeto dedicado, TLS, secrets runtime, backups/restore. API ingress é limitado às rotas públicas; BRAIN privado e Console por BFF. A VPS existente é candidata, não infraestrutura confirmada. Redis apenas se requisito de fila justificar; PostgreSQL outbox é a primeira opção. Evitar acoplamento a ambientes comerciais. Nenhuma migração de DB em produção nesta baseline.

## Falhas e degradação
BRAIN, Hermes, notícias, indexadores e Console podem estar indisponíveis sem impedir um webhook válido. No alvo, outbox persistirá no mesmo commit que o evento de domínio; worker usará retry com backoff e quarentena. Ainda não implementado. Se provider falhar, criação fica recuperável e sem duplicação; se DB falhar, não confirmar alteração. Não assumir sucesso perante timeout; reconciliar. Observabilidade sem PII. O journal não constitui prova de settlement nem é um razão geral de dupla entrada.

## Domínios propostos / direção de produto (16 dezembro)
- atlascore.digital: comunicação institucional, sem segredos e sem serviço financeiro.
- api.atlascore.lat: alvo de ingress de API, allowlist de rotas públicas e autenticação por credencial scoped. DNS existente não equivale a runtime pronto; smoke externo encontra falha TLS na origem (525).
- console.atlascore.lat: nome proposto para operação humana autenticada por BFF/RBAC; não expor DEMO privada como controlo operacional. BRAIN e PostgreSQL ficam fora do ingress público.

A biblioteca de conectores/rotas partilha identidade, contrato, auditoria e correlação. Mantém handlers financeiros determinísticos separados do processamento geral de dados. Ver [contrato de onboarding de providers](../contracts/PROVIDER-ONBOARDING.md).
