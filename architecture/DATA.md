# Modelo de dados e ownership
O schema real vive no Engine: [main](https://github.com/AtlasGlobal-Tech/atlascore-engine/tree/main/db) e [PR BRAIN](https://github.com/AtlasGlobal-Tech/atlascore-engine/pull/1). Esta página é mapa lógico, não migração SQL.

```mermaid
erDiagram
  TENANTS ||--o{ TENANT_API_KEYS : authorizes
  TENANTS ||--o{ PROVIDER_ACCOUNTS : owns
  TENANTS ||--o{ CHARGES : owns
  PROVIDER_ACCOUNTS ||--o{ CHARGES : processes
  CHARGES ||--o{ WEBHOOK_EVENTS : receives
  CHARGES ||--o{ CHARGE_STATUS_HISTORY : tracks
  CHARGES ||--o{ LEDGER_ENTRIES : allocates
  TENANTS ||--o{ DATA_STREAMS : scopes
  TENANTS ||--o{ BRAIN_MEMORY_NODES : scopes
  TENANTS ||--o{ BRAIN_SERVICE_IDENTITIES : scopes
  BRAIN_SERVICE_IDENTITIES o|--o{ BRAIN_MEMORY_NODES : verifies
  TENANTS ||--o{ AGENT_POLICIES : scopes
  TENANTS ||--o{ AGENT_ACTION_LOGS : audits
```
As estruturas data_streams, brain_memory_nodes e agent_policies foram introduzidas na migration 002. A migration 003 consolidada em main por AC-001 adiciona brain_service_identities e proveniência de memória. agent_action_logs existe já no schema base. Consultar STATUS e o schema executável para a revisão e evidências.

| Entidade | Regra |
|---|---|
| tenants / tenant_api_keys | Identidade ativa, token hash; rotação/scopes futuro |
| provider_accounts | Conta autorizada ao tenant; provider sandbox no schema atual |
| charges | amount_minor inteiro BRL, external_id único por tenant, token opaco |
| webhook_events | Dedup por conta/event ID, hash de payload; assinatura antes de persistência |
| charge_status_history | Origem e transição, append-only operacional a reforçar |
| ledger_entries | Uma alocação por charge/kind; igualdade gross=fees+net |
| data_streams | Dedup por tenant/key; replay normalizado idêntico aceite; divergência de tipo, origem, JSONB ou tags retorna 409 (AC-001) |
| brain_memory_nodes | Identidade tenant/type/key; pending_review por defeito; verified exige identidade curadora e referência opaca de evidência (AC-001) |
| brain_service_identities | Hash de credencial independente de merchant, tenant, agent_id, scopes explícitos, revogação (AC-001) |
| agent_policies | Allowlist, teto unitário, aprovação bloqueante |
| agent_action_logs | Decisão auditada; não é prova de execução |

## Extensões alvo (não implementadas)
- client_applications, merchants, brand_entitlements: entidade cliente, aplicação e merchant separados; hostname validado. Tenant é fronteira, não mero brand slug.
- provider_attempts, domain_outbox, settlement_records, reconciliation_cases: recuperação, efeitos externos, evidência e exceções.
- identidade federada/gestão avançada de agentes, action_intents, approvals, execution_receipts: versão da política, digest da proposta, expiry, limites agregados e revogação.
- wallet_references, chain_observations: referência mínima, network, asset ID, unidade/decimals e finality; segredos fora.
- billing_accounts / invoices: faturação de software separada do journal de pagamentos.
- Retenção e classificação: dados de operações em runtime autorizado, nunca Git; minimização e eliminação controlada. Isolamento por tenant em queries e chaves compostas; runtime DB least privilege e backup verificado.

Quantias: usar inteiros ou strings decimais exatas; para multi-asset definir asset ID e escala por contrato, nunca float. Uma moeda não é substituível por outra sem conversão explícita e evidência. Schema JSON proposto descreve envelopes, não cria tabelas.
