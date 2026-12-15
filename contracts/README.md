# Contratos de integração
## Implementação atual
Fonte executável: [API main](https://github.com/AtlasGlobal-Tech/atlascore-engine/blob/main/docs/API.md), [BRAIN PR](https://github.com/AtlasGlobal-Tech/atlascore-engine/pull/1). Rotas main: GET /health, GET /readyz, POST /api/charges, GET /api/checkouts/{token}, POST /api/webhooks/{accountId}. POST /api/charges recebe externalId, providerAccountId, amountMinor (safe integer positivo até 1e12), currency=BRL, brandSlug; auth merchant server-side. Repetição igual 200, novo 201, divergente 409. O token de checkout é uma capability de leitura, não bearer merchant.
PR adiciona GET /api/checkout/{token}, POST /api/checkout/{token}/generate (sem QR), POST /api/webhooks/incoming (header x-provider-account-id) e POST /api/brain/streams, POST /api/brain/memory, GET /api/brain/memory/{tenantId}. BRAIN exige internal key + tenant bearer. Nenhum endpoint de execução de agentes.
Webhooks sandbox: HMAC-SHA256 sobre timestamp + ponto + bytes brutos, tolerância 300s, dedup por conta. Providers reais podem ter protocolos distintos; não presumir HMAC universal.

## Proposta v1 — schemas de referência
- [event-envelope.schema.json](event-envelope.schema.json): evento normalizado assíncrono.
- [agent-intent.schema.json](agent-intent.schema.json): proposta imutável, não autorização.
- [client-registration.schema.json](client-registration.schema.json): onboarding lógico de aplicação.
Todos são JSON Schema draft 2020-12, **propostos**, não contratos aceites pelo runtime atual. Validar fixtures em implementação e incluir versionamento/compatibilidade. Nenhuma credencial ou documento real em exemplos.
## Regras
API versionada, erros sem PII, idempotência scoped, correlationId, TLS, no-store para checkout, scopes de serviço, limites por tenant. Eventos e webhooks de entrega a clientes requerem autenticação, retry e validação contratual. Nunca expor internal key a browser. O core não conhece regras comerciais de cada marca; configuração de entitlement é privada.
