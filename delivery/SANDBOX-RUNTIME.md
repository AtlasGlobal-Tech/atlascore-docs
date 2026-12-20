# AC-003 — Plano de runtime sandbox isolado
Estado (20 dezembro 2026): o incremento de Engine AC-003 foi integrado em `main` pelo [PR #11](https://github.com/AtlasGlobal-Tech/atlascore-engine/pull/11); os checks de CI passaram para migrations 001–010. Isto é evidência de implementação/teste, não de deploy da revisão atual. O [PR #12](https://github.com/AtlasGlobal-Tech/atlascore-engine/pull/12) tem CI verde mas continua aberto à espera de revisão humana; o seu Compose de piloto ainda não está integrado. Esta página continua a descrever o alvo e os gates, não o estado exato da VPS, TLS ou ingress. Ver [estado de evidências](STATUS.md).

```mermaid
flowchart LR
  C["Backend cliente sandbox"] --> G["Ingress TLS / rotas allowlist"]
  U["Checkout sandbox"] --> G
  P["Simulador de provider"] --> G
  G --> E["Engine sandbox"]
  H["Serviços privados BRAIN"] --> I["Ingress privado"]
  I --> B["BRAIN / API interna"]
  E --> DB[("PostgreSQL dedicado")]
  B --> DB
  M["Migrator temporário"] --> DB
  DB --> R["Backup cifrado / restore isolado"]
```
A separação E/B é a topologia alvo: primeiro release pode partilhar código, mas precisa limitar recursos, conexões, ingress e privilégios; rotas de pagamento não dependem de BRAIN. Não publicar /api/brain no ingress externo. Se apenas um processo for validado inicialmente, documentar o risco residual e não alegar isolamento de falhas.

## Entregáveis propostos
1. Dockerfile multi-stage Node 24, dependências lockfile, runtime sem root, imagem verificável; Compose de sandbox com redes privadas, DB persistente e volumes. Sem portas públicas de Postgres.
2. Job de migração separado com 001–003 e lock; roles migrator/runtime com grants mínimos e evidência de permissões. Se roles distintas por módulo ainda não forem suportadas, explicitar a limitação e bloquear a promessa de segregação completa.
3. Configuração de ambiente privada: DATABASE_URL e SANDBOX_WEBHOOK_SECRET; INTERNAL_API_KEY e chaves scoped BRAIN quando aplicável. Sem credenciais reais no repositório, sem chaves de assinatura de clientes.
4. Liveness, readiness e verificação de versões de schema; restart, timeout, limites de pool, quotas/limites ingress, métricas sem PII. Validar que indisponibilidade BRAIN não impede lifecycle sintético de pagamentos.
5. HTTPS, autenticação de administração e allowlist por host/path; validar checkout de origem autorizada, negar outros origins sem confundir CORS com autorização. Sem abrir portas ou DNS por inferência.
6. Backups e restauração para DB descartável; documentar RPO/RTO após medição, rollback sem destruição de journal, runbook de incidentes e responsável.

## Aceitação
- imagem e Compose reproduzíveis, nenhuma chave real, schema 003 verificado, health/readyz em sandbox;
- dois tenants sintéticos, idempotência, pagamento/webhook/ledger e checkout sem código pagável;
- isolamento credenciais merchant/BRAIN, revogação e conflito dedup; tráfego BRAIN não acessível por ingress público;
- teste de reinício e restore; métricas e logs sanitizados; evidência de acesso least privilege;
- nenhuma ligação a provider real nem ativação do guard de produção.

Antes de executar em infraestrutura existente, confirmar acesso, portas/rede, recursos, DB dedicada, responsável, backup e autorização operacional. Não reutilizar credenciais ou bases de dados dos clientes.
