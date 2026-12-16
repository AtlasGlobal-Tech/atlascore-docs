# Partner and technology evaluation (public, sanitized)
Candidates are not represented as contracted partners. Account eligibility, approvals, KYB records, credentials and pricing are private. Public documentation consulted 16 December 2026.

| Candidate | Documented scope / question | Dependency / gate |
|---|---|---|
| PixGo | PIX collections and DePix delivery; public terms describe temporary provider custody and D+1 settlement | Confirm merchant eligibility, beneficiary wallet rules, terms, webhook and settlement evidence |
| FlipDepix | PIX-to-DePix gateway, API and signed webhooks; documentation identifies Eulen as partner | Confirm destination wallet rules, settlement, contract, permitted client segments |
| Eulen | Pix2DePix deposits and withdrawals, Liquid first; Arkade/Spark deposits documented as beta | Partner onboarding, precise entity and flow, permissions, test and release |
| SideSwap | Candidate Liquid swaps / liquidity | Verify exact API, network, asset IDs, quotes, fees and permissions |
| Blockstream LWK / Elements | Open-source wallet toolkit / node software | Pin versions and review licenses, dependency chain, security and performance |
| Other PSPs / banks / NOWPayments / Bitibridge | Candidates only | Independently validate capabilities and eligibility before proposing routes |

References: [PixGo API](https://pixgo.org/api-pix), [PixGo terms](https://pixgo.org/termos?lang=en), [FlipDepix API](https://flipdepix.net/docs/api), [Eulen docs](https://docs.eulen.app/), [Liquid guide](https://docs.eulen.app/liquid-network-guide-2411355m0), [LWK](https://github.com/Blockstream/lwk), [Elements](https://github.com/ElementsProject/elements).

Routing must filter by legal/contractual eligibility, recipient, network and asset before cost and reliability. Shared upstream providers are correlated failure domains. Fallback after ambiguous acceptance is forbidden until reconciled. No live keys or commercial terms in public code.
