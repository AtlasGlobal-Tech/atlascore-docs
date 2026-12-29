# AGORA.Charity & AJUDAR.Charity — AtlasCore / PagarPiX Integration Kit (V1)

> **Estado:** Backend partilhado multi-brand **LIVE** em `https://api.agora.charity` (`agora-api`, `agora-worker`, `agora-db` saudáveis) + Resend `agora.charity` validado + integração nativa Engine ↔ AGORA (`charge.paid` HMAC-SHA256 outbox E2E `delivered | 1 | 200` verificada!).  
> **Segurança:** Zero segredos neste kit. A credencial direta `AGORA_DIRECT_MERCHANT_API_KEY` (`atm_test_...`) encontra-se em `0600` na `Atlas-VPS` (`/opt/atlascore/config/production/merchant-kits-secrets.env`) e o segredo de webhook em `/opt/agora/.env`.

---

## 1. Arquitetura Multi-Brand (Um Único Backend, Duas Marcas)

| Marca | Domínio Público | Backend API | Remetente Email (Resend) | Estado Domínio |
|---|---|---|---|---|
| **AGORA** | `https://agora.charity` | `https://api.agora.charity` | `AGORA Charity <noreply@agora.charity>` | Verificado & Live (SPF/DKIM/DMARC `_dmarc.agora.charity` ativos) |
| **AJUDAR** | `https://ajudar.charity` | `https://api.agora.charity` (mesmo backend!) | `AJUDAR Charity <noreply@ajudar.charity>` | DNS SPF/DKIM/DMARC ativos; pendente registo/verificação do domínio na conta Resend + preservação obrigatória da campanha Micaela antes de migrar domínio Vercel |

> **Regra de preservação `ajudar.charity/micaela`:** Antes de apontar `ajudar.charity` para o novo projeto Vercel `orbia7/agora-platform`, preservar integralmente o conteúdo, história, 7 imagens Google Drive e URL `/micaela` atualmente ativos em `https://www.ajudar.charity/micaela` (*"Micaela & Elisa — juntas por um sonho"*). Não eliminar o projeto legado antes da migração verificada.

---

## 2. Fluxo Canónico de Contribuição Solidária (Merchant API Padrão)

1. Contribuinte seleciona campanha em `agora.charity` (ou `ajudar.charity`).
2. `agora-api` cria contribuição em `pending` com `externalId = "agora-contrib-<uuid>"`.
3. `agora-api` chama `POST https://api.atlascore.lat/v1/charges` usando `Authorization: Bearer $AGORA_DIRECT_MERCHANT_API_KEY` + `Idempotency-Key === externalId` (política V1: mínimo `R$ 10,00`, tarifa `6,9%`, `D+1` calendário `America/Sao_Paulo`).
4. Frontend apresenta QR Code / PIX copia-e-cola a partir do `checkoutToken` neutro (`GET /v1/checkout-sessions/:token`).
5. Provider confirma pagamento → Engine atualiza ledger (`gross_minor`, `commercial_fee_minor`, `merchant_net_minor`, `release_at` D+1) → Outbox Worker envia `charge.paid` assinado para `https://api.agora.charity/api/v1/webhooks/pagarpix` (alias compatível: `/webhooks/atlascore`).
6. `agora-api` verifica `X-Atlas-Webhook-Signature` (`timingSafeEqual`), deduplica por `X-Atlas-Webhook-Id`, confirma a contribuição de forma idempotente, soma o montante à campanha e dispara o email transacional Resend *"Contribuição confirmada"*.
7. **Separação obrigatória:** campanhas demonstrativas/mock da interface nunca são misturadas com contribuições financeiras reais; estado de pagamento (`paid`) permanece separado do estado de liquidação (`settled` / `available`).

---

## 3. Endpoints & Configuração em Produção

- **Tenant Engine:** `agora-crowdfunding`
- **Webhook Endpoint Registado:** `https://api.agora.charity/api/v1/webhooks/pagarpix` (ativo no Engine DB, `whsec_…0d10`, eventos `charge.created`, `charge.paid`, `charge.expired`, `charge.refunded`; alias compatível `/webhooks/atlascore`)
- **Carteira Liquid Institucional (Master Reception Wallet):** `PC_WIN` (`institutional_settlement_vault_not_self_custody`, zero chaves privadas no servidor). Os 3 endereços `ex1q...` derivados por hash SHA-256 foram **invalidados** e o gerador desativado — depósitos reais usam exclusivamente `PC_WIN` (FlipDePiX) ou signer externo recuperável verificado (PixGo API é apenas BRL e exige painel + OTP para DePiX).
- **Política de Levantamentos:** Modo A (Direto Assistido com reserva atómica, ticket operacional e alerta sanitizado Telegram) e Modo B (Análise Manual via Command Center `https://console.atlascore.lat`)
