# MVP gates — technology and partner route
Target: first end-to-end eligible Business collection (PagarPix or existing authorized PiXBrasil integration), verified delivery to customer-controlled compatible wallet, audit and reconciliation. No funds handled by AtlasCore outside approved scope. Direct Eulen onboarding proceeds in parallel with existing candidate route evaluation.

| Gate | Acceptance |
|---|---|
| Institutional | Site and public repos accurate, corporate and contact facts verified privately, partner review pack ready |
| AC-003 | Isolated sandbox runtime, secrets, restore, TLS, roles and health |
| AC-005 | Application/tenant/merchant/route identity and grants |
| AC-008 | Wallet testnet proof; external compatible wallet supported |
| AC-006/007 | Provider-specific contract, signed event verification, idempotency, recovery after timeout and exact reconciliation |
| Commercial | Merchant eligibility, KYB, fees, consent and responsibilities explicitly approved |
| Live | Separate authorization after test evidence, approved limits, operator and rollback; no customer funds before gate |

Do not require full AtlasWallet UI before testing a compatible external test wallet. Do not require direct Eulen onboarding before synthetic integration work. Do not use a provider account as proof of authorization to aggregate unrelated merchants. No financial production deployment approved by this roadmap.
