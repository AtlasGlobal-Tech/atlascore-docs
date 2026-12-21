# AtlasWallet — AC-008 technology evaluation
Target: our self-hosted wallet infrastructure, not a proprietary cryptographic implementation. Initial network Liquid; no customer signing keys on server. Existing atlaswallet-core is watch-only metadata only.

```mermaid
flowchart LR
  U["User device / hardware signer"] -->|"Public reference / consented descriptor"| W["AtlasWallet private API + registry"]
  W --> L["LWK watch-only service"]
  L --> N["Isolated Liquid node / indexer"]
  W -->|"Unsigned PSET proposal"| U
  U -->|"Signed transaction"| B["Controlled broadcast interface"]
  B --> N
  N -->|"Minimized observation"| E["AtlasCore Engine / BRAIN"]
  R["Authorized ramp provider"] -->|"Delivery"| A["Recipient wallet address"]
  A --> N
```

## Technology shortlist
- LWK: Rust toolkit, CT descriptors and separate signer/watch-only wallet, PSET, WASM and language bindings. Preferred evaluation candidate for backend sidecar and client SDK. [Repository](https://github.com/Blockstream/lwk), [documentation](https://blockstream.github.io/lwk/), [Liquid examples](https://docs.liquid.net/v1/docs/lwk-overview-and-examples).
- GDK: alternative mature cross-platform Bitcoin/Liquid wallet SDK; evaluate if client UX/hardware support merits it. [Repository](https://github.com/Blockstream/gdk).
- Elements Core: self-hosted Liquid node software; validate sync, storage, RPC isolation and indexer requirements. [Repository](https://github.com/ElementsProject/elements).
- Existing client wallet / hardware signer: independent option for first recipient proof; not required to use AtlasWallet.

## Testnet proof of concept
1. Pin release/commit and review licenses, maintenance, supply chain, threat model and security history. No fork unless modifications justify maintenance.
2. Reuse current TS service boundary; isolated Rust sidecar or supported binding chosen after build benchmark. Separate networks, databases, runtime roles, RPC credentials and quotas.
3. Test disposable local/regtest or Liquid testnet: create test wallet on client, recover on client, derive/validate address, receive synthetic asset, verify network and asset ID, sync, observe confirmations and reorg behavior. No real funds.
4. Build unsigned PSET, show destination/asset/amount/fee to user, sign outside backend, verify signed transaction matches intent, broadcast only on explicit test authorization. Test wrong network, wrong asset, malformed descriptor, replay and cross-tenant denial.
5. Confidential amounts need consented viewing/blinding material. Treat it as sensitive even when it cannot spend. Minimize, encrypt, restrict, redact and never expose through BRAIN or logs. Public address alone does not establish value or ownership.
6. Report benchmark, test vectors, restore, dependency licenses, API contract and reproducible CI. No production wallet claim until gates pass.

Liquid network fees use L-BTC; user experience must handle fee asset availability. The registry does not hold funds, and operating a node is not owning the network or fiat conversion. Future corporate treasury signing and custody require separate isolated signer/security and legal approval. Never share client seeds with providers, agents or servers.

## Complemento do proprietário — 21 dezembro 2026
AtlasWallet é opção nativa proposta na entrada do DePiX, com criação consentida no dispositivo/signer e referência watch-only compartilhada mediante autorização; alternativa de gestão de carteiras externas compatíveis, múltiplas referências, seleção de destino. O core privado não recebe chaves de gasto. MVP 1 Liquid com rede/asset/adapters explícitos; fase 2 multi-rede imediatamente após aceitação do MVP 1, seleção de redes condicionada a avaliação e gate de segurança. Ver [integração nativa, contrato multi-rede e critérios](PRODUCT-BLOCK-INTEGRATION.md). Não é suporte multi-rede implementado nem autorização de broadcast/custódia.
