# EncryptVault — Secure Seed Phrase & Private Key Storage

**Safely, digitally, store all your crypto wallet seed phrases and private keys.**

**Website**: [EncryptVault.io](https://EncryptVault.io)  
**Company**: [EnterpriseZK Labs LLC](https://enterprisezk.com)  
**License**: Open Source  
**Status**: Utility — Active

---

## The Problem

Self-custody is the promise of cryptocurrency — but it comes with a terrifying catch: **lose your seed phrase, lose everything.**

- The average crypto user manages 5-20+ wallets across different chains
- Each wallet has a 12-24 word seed phrase that must be stored perfectly
- Paper backups degrade, get lost in fires/floods, or are found by the wrong person
- Hardware wallets protect one key but don't solve multi-wallet management
- Password managers weren't designed for seed phrases and don't address crypto-specific threats
- An estimated **$140 billion in Bitcoin alone** is permanently locked in lost wallets

## The Solution

EncryptVault is a protocol and hardware device system designed to **drastically reduce the complexity and risk** of cryptocurrency seed phrase storage and protection.

### Core Capabilities

- **Multi-wallet management** — Store seed phrases for all your wallets in one encrypted vault
- **Hardware-backed security** — Physical device component prevents remote-only attacks
- **Encryption protocol** — Purpose-built encryption for seed phrase storage (not repurposed password management)
- **Recovery mechanism** — Designed with recovery paths that don't compromise security

---

## Origin Story

EncryptVault was born from firsthand experience. In 2022, after accumulating nearly 20 cryptocurrency wallets, the founder experienced the overwhelming complexity and danger of trying to safely store all those seed phrases. This wasn't a theoretical problem — it was a daily anxiety shared by millions of crypto holders.

The vision: What if storing crypto keys was as safe and simple as using a bank vault — but without trusting any third party?

This initial work on EncryptVault directly led to the broader identity vision that became [DIDz.io](https://github.com/bytewizard42i/didz-dapp-system) — because the problem of "proving you are you" extends far beyond crypto wallets.

> For the full founder's story in John's own words (the Shamir m of n social recovery, the private-state side effect, Catalyst, and the patent to open-source turn), see [`docs/FOUNDER_STORY.md`](docs/FOUNDER_STORY.md).

---

## Evolution Into the Ecosystem

EncryptVault represents the **earliest product** in the EnterpriseZK portfolio. The identity and security concepts explored here evolved into:

- **[DIDz.io](https://github.com/bytewizard42i/didz-dapp-system)** — The "Soul-Token" concept from EncryptVault became the foundation for DIDz's biometric-bound digital identity
- **[LegacyKey](https://github.com/bytewizard42i/LegacyKey)** — The estate planning concern ("what happens to my crypto when I die?") became its own protocol with Shamir's Secret Sharing + PGP dead-man's switch
- **[KYCz](https://github.com/bytewizard42i/KYCz_us_app)** — The identity verification concepts evolved into zero-knowledge KYC

---

## Technology

- **Current**: Python-based encryption utility (v2-H4)
- **Future**: Integration with Midnight Network — now concretely specified: see [`docs/SLAM_INHERITANCE.md`](docs/SLAM_INHERITANCE.md) for how the 2026 SLAM/contract-layer architecture inherits this repo's Shamir splitting and what it replaces
- **Hardware**: Hardware device component in planning

---

## Related Reading

- [DeltaKey.io article (Medium, Oct 2023)](https://medium.com/@johnmsanti) — Early exploration of cryptographic key estate planning, the conceptual precursor to LegacyKey

---

*EnterpriseZK Labs LLC — [enterprisezk.com](https://enterprisezk.com)*  
*The project that started it all.*

---

## The Existential Threat

![The Existential Threat](docs/media/existential-threat.jpg)

The convergence of autonomous Ai, mass surveillance, and centralized identity databases creates an existential threat to human autonomy. Every digital interaction becomes a data point in someone else's database. Every Ai agent operates without verifiable accountability. Every centralized identity system is a breach waiting to happen.

**DIDzMonolith is the architectural answer.** Four engines, one ecosystem, zero-knowledge proofs on Midnight Network:

| Engine | Role | What It Proves |
|--------|------|----------------|
| **DIDz** | Root identity layer | Who you are, without revealing who you are |
| **AgenticDID** | Agent authority layer | That an Ai agent is authorized, without revealing by whom |
| **RWAz** | Object/asset identity layer | What an asset is and who owns it, without exposing ownership data |
| **HelixCTW** | Privacy-preserving data plane | Query and manage private data, without exposing raw facts |

**This project** is part of the DIDzMonolith ecosystem, built on these four engines. The existential threat is real. The architecture is ready.

---

## Regulatory Compliance

This project is part of the DIDzMonolith ecosystem and inherits the four-engine ZK architecture (DIDz + AgenticDID + RWAz + HelixCTW) that provides privacy-by-design advantages for regulatory compliance.

**Applicable frameworks**: SOC 2, ISO 27001, PCI DSS, HIPAA, MiCA — depending on product function and jurisdiction.

**Full compliance deep dive**: [`DIDzMonolith-docs/compliance/REGULATORY_COMPLIANCE_DEEP_DIVE.md`](../../DIDzMonolith-docs/compliance/REGULATORY_COMPLIANCE_DEEP_DIVE.md) — engine-by-engine control mappings, product compliance matrix, and implementation roadmap.

**MiCA regulatory notes**: [`DIDzMonolith-docs/compliance/MICA_REGULATORY_NOTES.md`](../../DIDzMonolith-docs/compliance/MICA_REGULATORY_NOTES.md) — EU crypto-asset regulation product-by-product matrix.

---


## Shared sign-in options

See [the shared sign-in module pointer](SIGN_IN_SELECTIONS.md) for reusable choice
configuration and this repository's integration boundaries. This documentation
pointer does not activate authentication.
