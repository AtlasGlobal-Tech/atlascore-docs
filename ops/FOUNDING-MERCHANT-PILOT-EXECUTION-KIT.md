# AtlasCore — Founding Merchant Pilot Execution Kit (AC-LAUNCH-003)

- **Coorte de Pilotos Internos (Família Merchants / Comerciantes / Business):**
  1. **Piloto #1 (Prioritário):** `XPLAY.ORBIA.LIVE` (`slug: xplay-orbia-live`, `tenant_id: a1000001-0001-4000-8000-000000000001`) — streaming / plataforma (Merchant API + links fixos).
  2. **Piloto #2:** `UltraPiXel.Digital` (`slug: ultrapixel-digital`, `tenant_id: a1000002-0002-4000-8000-000000000002`) — serviços digitais / infoprodutos (Merchant API + links fixos).
  3. **Piloto #3:** `AtlasClub (Club.AtlasHub.SI)` (`slug: atlasclub-atlashub-si`, `tenant_id: a1000003-0003-4000-8000-000000000003`) — formações, infoprodutos digitais e eventos/workshops (**PagarPiX** + conta **AtlasWallet**, links fixos + Merchant API).
  4. **Piloto #4:** `MyPets (Projeto Social)` (`slug: mypets-social`, `tenant_id: a1000004-0004-4000-8000-000000000004`) — projeto social animal/pets: doações e infoprodutos (**PagarPiX** + links fixos + Merchant API).
  5. **Piloto #5 (Plataforma em Preparação):** `Agora (Crowdfunding & Solidariedade)` (`slug: agora-crowdfunding`, `tenant_id: a1000005-0005-4000-8000-000000000005`) — plataforma de gestão de projetos de crowdfunding e solidariedade (fluxos **PagarPiX** integrados via API + wallets na **AtlasWallet**).
- **Engine Live:** `https://api.atlascore.lat` (`atlascore-engine:mvp1a-3a2c548`, schema `015`)
- **Estado Atual:** `REAL_OPS_ENABLED=false`, `REAL_OPS_WITHDRAWALS_ENABLED=false`, `ATLASCORE_FINANCIAL_ENABLED=false` (todos os 5 tenants provisionados com contas `flipdepix`, `pixgo` e `sandbox`, mas fora da allowlist real até aprovação individual de cada piloto).

---

## 0. Matriz de Fluxos a Validar por Piloto Interno (Família Merchants / Business)

| # | Projeto Piloto | `tenant_id` | Produtos AtlasCore | Fluxos Prioritários a Validar | Credenciais VPS (`0600`) |
|---|---|---|---|---|---|
| 1 | **XPLAY.ORBIA.LIVE** | `a1000001-0001-4000-8000-000000000001` | PagarPiX, DePiX, AtlasWallet | Merchant API (`/v1/charges`, webhooks), Checkout neutro, Links fixos | `/opt/atlascore/config/production/pilot-xplay.env` |
| 2 | **UltraPiXel.Digital** | `a1000002-0002-4000-8000-000000000002` | PagarPiX, DePiX, AtlasWallet | Merchant API, Links fixos, Extrato & Reconciliação | ⚠️ Sem API key ativa em `tenant_api_keys` (provisionar antes do Piloto #2) |
| 3 | **AtlasClub (`Club.AtlasHub.SI`)** | `a1000003-0003-4000-8000-000000000003` | PagarPiX + AtlasWallet | Links fixos (formações/eventos/workshops), Merchant API (infoprodutos), conta AtlasWallet | `/opt/atlascore/config/production/pilot-internal-merchants.env` |
| 4 | **MyPets (Projeto Social)** | `a1000004-0004-4000-8000-000000000004` | PagarPiX + AtlasWallet | Links fixos de doação & infoprodutos, Merchant API, extrato transparente | `/opt/atlascore/config/production/pilot-internal-merchants.env` |
| 5 | **Agora (Crowdfunding)** | `a1000005-0005-4000-8000-000000000005` | PagarPiX + AtlasWallet + DePiX | Integração plataforma via Merchant API + webhooks + wallets watch-only AtlasWallet | `/opt/atlascore/config/production/pilot-internal-merchants.env` |

---

## 1. Inventário Verificado do Piloto

| Item | Valor Verificado | Estado |
|---|---|---|
| Tenant Piloto 1 (`XPLAY.ORBIA.LIVE`) | `a1000001-0001-4000-8000-000000000001` | Provisionado em `atlascore_pilot` (`active`), credencial root-only `0600` em `/opt/atlascore/config/production/pilot-xplay.env` |
| Conta Provider Preferencial (`FlipDePix`) | `b1000001-0001-4000-8000-000000000001` (`https://flipdepix.net`) | `healthy: true` (HTTP `200`, `575ms`), `feesVerified: true`, mín. `R$ 2,00` (`200` centavos), taxa `2% + R$ 0,99` |
| Conta Provider Alternativa (`PixGo`) | `b1000001-0002-4000-8000-000000000002` (`https://pixgo.org/api/v1`) | `healthy: true` (HTTP `200`, `155ms`), mín. `R$ 10,00` (`1000` centavos) |
| Carteira Liquid Institucional (Titularidade Direção) | `liquidAddressId: "cmxqa7rwd031101lrikjyglln"` (`label: "PC_WIN"`, `isDefault: true`) | Endereço Blech32 mainnet `lq1qq2kjzlluxnh9973pc9rp7udywyz4ygsthjtjyxknc0ut0np4r5hxepw2tyw6k75nea6zgd0uwur7r9c03eckjpekxeh47fnms` |
| Política de Custódia | **Provider-first / Custódia Institucional** | Contabilidade individualizada por `tenant_id` (`FORCE RLS`) + reconciliação por operação; **nunca** apresentado como autocustódia |
| Limites Operacionais do Piloto | `REAL_OPS_TENANTS=a1000001-0001-4000-8000-000000000001` · `PILOT_MAX_CHARGE_MINOR=50000` (R\$ 500) · `PILOT_DAILY_VOLUME_MINOR=500000` (R\$ 5.000/24h) · `REAL_OPS_WITHDRAWALS_ENABLED=false` | Allowlist vazia bloqueia (`403`); tenants não autorizados bloqueados (`403`); saques bloqueados (`403`); ambíguo nunca troca de PSP |

---

## 2. Ativação Controlada do Piloto (Somente Após Aprovação Formal)

1. Atualizar `/opt/atlascore/config/production/bff-context.env` (root-only `0600`) apenas com o tenant `XPLAY.ORBIA.LIVE`:
   ```bash
   REAL_OPS_ENABLED=true
   REAL_OPS_TENANTS=a1000001-0001-4000-8000-000000000001
   PILOT_MAX_CHARGE_MINOR=50000
   PILOT_DAILY_VOLUME_MINOR=500000
   REAL_OPS_WITHDRAWALS_ENABLED=false
   ```
2. Recriar apenas `engine` (`db` intocada) e verificar `GET /health` (`realOpsEnabled: true`) e bloqueio `403` para `UltraPiXel.Digital` (não allowlistado).

---

## 3. Protocolo da 1ª Operação Real (Montante Mínimo Aprovado)

1. **Rota Preferencial FlipDePix (mín. R\$ 2,00 = `200` centavos):**
   - Criar cobrança `POST /v1/charges` com `brandSlug: "depix"`, `amountMinor: 200`, `liquidAddressId: "cmxqa7rwd031101lrikjyglln"`, `externalId: "xplay-pilot-flip-001"`.
   - Verificar QR Code / copia-e-cola e `expiresAt` persistidos em `charges` e devolvidos no checkout neutro `GET /v1/checkout-sessions/:token` (sem `tenantId`/`providerChargeId`) e no retry idempotente.
   - Efetuar pagamento PIX real de R\$ 2,00 → confirmar webhook assinado em `provider_webhook_receipts` (UUID FK interno `charge_id`), transição `paid` em `charges`, registo imutável em `ledger_entries`, extrato `GET /v1/ledger/statements`, entrega de webhook Merchant em `webhook_outbox` (`delivered`), e liquidação Liquid observável na carteira `PC_WIN`.
2. **Rota Alternativa PixGo (mín. R\$ 10,00 = `1000` centavos):**
   - Validar cobrança PIX pura `POST /v1/charges` com `brandSlug: "pagarpix"`, `amountMinor: 1000`, `externalId: "xplay-pilot-pixgo-001"` (sem `liquidAddressId`).
   - Confirmar que qualquer timeout/erro ambíguo marca `status = 'ambiguous'` (`202`) sem trocar automaticamente de PSP.
3. **Desligamento Instantâneo (Rollback do Gate Financeiro < 10s):**
   - Repor `REAL_OPS_ENABLED=false` em `/opt/atlascore/config/production/bff-context.env` e executar `docker compose -p atlascore-pilot up -d --no-deps --force-recreate engine`.

---

## 4. Pré-Condições Operacionais Verificadas (`AC-OPS-006`, 2026-12-26)

Antes de ativar `REAL_OPS_ENABLED=true` para `XPLAY.ORBIA.LIVE`, concluir e validar as 5 pré-condições comprovadas no tour operacional:

1. **Engine P0 (`fix/ac-ops-006-flipdepix-wallets-and-outbox`):** integrar e publicar a imagem do Engine com a correção do parser `FlipDePixAdapter.listWallets()` (`{ addresses: [{ id, liquidAddress, ... }], otpRequired }`) e o agendamento do worker `startOutboxWorker()` em `src/server.ts` para entrega efetiva da tabela `webhook_outbox`.
2. **Routing & Webhooks por Piloto:** os 5 tenants pilotos possuem `provider_accounts` ativos (`flipdepix`, `pixgo`, `sandbox`), mas têm atualmente **`0` linhas** em `routing_policies`, `merchant_webhook_endpoints`, `payment_links` e `wallets` — configurar pelo menos `routing_policies` e `merchant_webhook_endpoints` para `XPLAY.ORBIA.LIVE` antes da 1ª cobrança real.
3. **API Key `UltraPiXel.Digital`:** `ultrapixel-digital` possui `0` chaves ativas em `tenant_api_keys` (os outros 4 pilotos têm 1 chave cada); provisionar credencial `0600` antes de iniciar o Piloto #2.
4. **Supabase `AtlasCore-db` (`qqirtbbqtaecbohuourk`) RBAC:** atribuir `organization_id`/`tenant_id`/`role` em `raw_app_meta_data` (server-side) e aprovação `atlaswallet` em `public.atlas_product_access_requests` para que o BFF (`lib/engine.mjs`) autorize chamadas autenticadas da UI ao Engine.
5. **Saúde de Disco & Backups (`Atlas-VPS`):** limpar os `21,4 GiB` de tarballs recursivos obsoletos de `2026-12-18` em `/opt/atlascore/backups/daily/` (disco a `84%`) mediante autorização da Direção e agendar cron/timer diário de `pg_dump` com retenção e exclusão do diretório `backups/`.
