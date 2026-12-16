# Fluxos de referência
## 1. Cobrança e checkout — alvo
```mermaid
sequenceDiagram
  participant M as Backend cliente
  participant E as Engine
  participant DB as PostgreSQL
  participant P as Provider autorizado
  participant C as Checkout
  participant B as BRAIN
  M->>E: Criar cobrança / idempotency + bearer
  E->>DB: Validar tenant, criar pending e outbox
  E-->>M: Identificador + token de sessão
  E->>P: Worker cria cobrança recuperável
  P-->>E: ID e instrução de pagamento
  C->>E: Ler sessão por token opaco
  E-->>C: Projeção mínima e método permitido
  P->>E: Webhook autenticado conforme contrato
  E->>DB: Dedup + transição + journal + outbox atómicos
  E-->>P: Ack após commit
  E-->>B: Evento normalizado (assíncrono)
  E->>P: Reconciliação independente
```
Hoje: sandbox sintético retorna paymentCode=null, expiresAt=null, não há provider real, outbox, pagador form ou settlement. Alias generate consolidado em main apenas retorna a sessão. Não prometer QR pagável. Quando o provider exigir dados de pagador, definir campos mínimos, consentimento/base aplicável, retenção e transmissão segura; CPF não fica em URLs.

## 2. Telemetria e fundos
```mermaid
sequenceDiagram
  participant R as Rede / indexador
  participant W as AtlasWallet
  participant B as BRAIN
  participant O as Operador
  participant S as Signer externo
  R-->>W: Observação e confirmação de rede
  W-->>B: Referência, asset, unidade e evidência
  B-->>O: Contexto / alerta
  O->>W: Solicitar intenção não assinada (futuro)
  W-->>S: Proposta específica, sujeita a confirmação
  S-->>R: Ação do titular após revisão (fora do core)
```
Watch-only não comprova titularidade nem settlement por si. Em redes confidenciais, endereço público ou xpub pode não bastar para ler valores; decidir requisitos de privacidade e dados de visualização específicos sem chaves de assinatura. EVM, Liquid, BTC e outros adapters ainda não implementados. Não há broadcast pelo Engine na baseline.

## 3. Agente e aprovação
```mermaid
sequenceDiagram
  participant H as Hermes
  participant G as Gateway
  participant A as Auditoria
  participant O as Humano
  participant X as Executor
  H->>G: Proposta + identidade + tenant + ação
  G->>A: Guardar decisão e versão da política
  alt Negado
    G-->>H: Deny
  else Aprovação exigida
    G-->>O: Proposta imutável e prazo
    O->>G: Aprovação vinculada à proposta
    G->>X: Revalidar / executar uma vez
    X->>A: Resultado ou estado desconhecido
  else Permitido e executor habilitado
    G->>X: Revalidar / executar uma vez
    X->>A: Resultado
  end
```
Hoje: BRAIN em main avalia regras para identidades scoped e grava log; não possui executor nem aprovação humana persistente. O booleano approved existente significa permissão da avaliação, não ação concluída. Níveis: leitura, proposta, reversível limitada, financeiro sujeito a autorização. Conteúdo de notícias, GitHub, chat e webhooks é input não confiável, nunca instrução privilegiada.

## 4. Estados e reconciliação
```mermaid
stateDiagram-v2
  [*] --> pending
  pending --> paid
  pending --> failed
  pending --> expired
  pending --> cancelled
  paid --> refunded
```
Esta é a máquina sandbox atual. Contradições são auditadas/ignoradas conforme contrato. Settlement e reconciliação serão dimensões independentes (não substituir status de cobrança). Pagamento tardio, parcial, chargeback e reembolso parcial requerem política e testes próprios. Exemplo sintético em minor units: gross=10000, fee_provider=100, fee_platform=200, net=9700. Não prova transferência nem receita reconhecida. A reconciliação compara IDs, moeda/asset, valor, evidência, confirmação e titularidade; exceções vão para revisão.
