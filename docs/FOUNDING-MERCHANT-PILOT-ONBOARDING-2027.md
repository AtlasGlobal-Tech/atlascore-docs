# AtlasCore — Onboarding Guiado: Programa de Comerciantes Fundadores (Piloto 2027)

- **Alvo comercial:** Início de atividade comercial em **1 de janeiro de 2027**
- **Candidatos-piloto prioritários:** **XPLAY.ORBIA.LIVE** e **UltraPiXel.Digital**
- **Produtos do bloco:** PagarPiX (`https://pagarpix.org`), DePiX.Center (`https://depix.center`), AtlasWallet (`https://atlaswallet.org`)

---

## 1. Transparência sobre Custódia & Modelo MVP 1A

Durante o MVP 1A (Provider-First):
- As cobranças PIX e conversões DePiX operam com **FlipDePix como provider preferencial** (liquidação Liquid Network) e **PixGo como alternativa compatível** quando conta, limites e destino forem autorizados.
- O modelo inicial pode utilizar **carteira institucional fixa** sob controlo da direção (`liquidAddressId` registado na FlipDePix) com **contabilidade individualizada por organização** (`ledger_entries` com PostgreSQL `FORCE ROW LEVEL SECURITY`) e reconciliação por operação (`settlement_reconciliation`).
- **Regra obrigatória de comunicação:** este modelo é apresentado com transparência como *liquidação provider-first / custódia institucional*, **nunca** como autocustódia. A autocustódia nativa (enclave signer) pertence ao MVP 1B.

---

## 2. Passo-a-Passo de Onboarding do Comerciante Fundador

### Passo 1 — Pré-inscrição & Intake AtlasDesk
- O comerciante preenche o formulário do **Programa de Comerciantes Fundadores** diretamente em PagarPiX, DePiX.Center ou AtlasWallet (selecionando os produtos de interesse: PagarPiX, DePiX.Center, AtlasWallet) com **consentimento explícito de contacto**.
- O pedido entra automaticamente no **AtlasDesk** com atribuição à equipa comercial (`source_product`, `products_of_interest`, `program: founding_merchant_2027`).

### Passo 2 — Identidade Atlas ID & Organização
- Convite emitido pela equipa comercial (`ATLAS_ID_OPEN_SIGNUP=false`).
- O comerciante ativa a sua conta **Atlas ID** (acesso transversal aos 3 produtos) e confirma a organização e papéis (`owner`, `admin`, `operator`, `finance_viewer`, `auditor`).

### Passo 3 — Validação em Sandbox (`REAL_OPS_ENABLED=false`)
- Testes sem movimentação de fundos reais:
  1. Criar cobrança PIX e validar QR Code + Checkout neutro.
  2. Criar Link de Pagamento fixo/temporário.
  3. Registar endpoint Webhook Merchant e validar assinatura `X-Atlas-Webhook-Signature`.
  4. (Opcional AtlasWallet) Registar carteira Liquid externa Blech32 (`lq1...`) em modo *watch-only* (nunca introduzir seed phrases ou chaves privadas).

### Passo 4 — Ativação Controlada do Piloto (Gate Financeiro)
Só após aprovação formal da Direção e validação contratual dos providers:
1. Inclusão explícita do `tenant_id` da organização piloto em `REAL_OPS_TENANTS` (allowlist vazia bloqueia sempre).
2. Definição dos limites operacionais do piloto (`PILOT_MAX_CHARGE_MINOR` por operação e `PILOT_DAILY_VOLUME_MINOR` por 24h; saques bloqueados por defeito via `REAL_OPS_WITHDRAWALS_ENABLED=false`).
3. Execução de 1 transação piloto de montante mínimo autorizado (`>= R$ 2,00` FlipDePix / `>= R$ 10,00` PixGo) com verificação completa: **Cobrança → QR persistido → Pagamento PIX → Webhook real assinado → Ledger imutável → Extrato → Reconciliação → Observação Liquid**.
4. Somente após fecho bem-sucedido deste ciclo piloto se avalia expansão de limites e abertura a novos comerciantes fundadores.
