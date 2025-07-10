# CertiKad Technical Documentation

## 1. Introduction

**CertiKad** is a decentralized standard and protocol for establishing a system-of-record for verifiable professional merit. It aggregates and unifies disparate credential types—both institutional and experiential—into a single, user-owned, on-chain ledger. CertiKad empowers individuals with a portable, holistic, and immutable professional record, while enabling recruiters and organizations to verify merit with cryptographic proof.

---

## 2. Protocol Architecture

### 2.1 Core Entities

- **UniversalProfessionalLedger (UPL):**  
  A self-sovereign, ERC-721-based identity contract representing a user’s unified professional record.
- **Credential Types:**  
  - *Institutional Credentials:* Issued by universities, corporations, or certification authorities as SBTs (Soulbound Tokens) or ERC-1155 tokens.
  - *Experiential Credentials:* Signed attestations from clients, employers, or DAOs, often linked to on-chain contract completions.
- **CertiKadScore:**  
  A dynamic, on-chain reputation metric calculated from all verified credentials.

### 2.2 Data Flow

1. **Credential Issuance:**  
   - Institutional issuers mint SBT/ERC-1155 credentials to a user’s UPL.
   - Experiential credentials are submitted as signed attestations, verified by oracles or contract events.
2. **Aggregation:**  
   - All credentials are indexed and referenced in the user’s UPL.
3. **Verification:**  
   - Recruiters or third parties can query the UPL for cryptographic proof of credentials.
4. **Reputation Calculation:**  
   - The CertiKadScore is updated dynamically as new credentials are added or revoked.

---

## 3. Smart Contract Design

### 3.1 Identity Layer

- **ERC-721 UPL Contract:**  
  - Each user mints a unique, non-transferable ERC-721 token representing their ledger.
  - Ownership is self-sovereign; only the user can manage their ledger.

### 3.2 Credential Layer

- **ERC-1155 Credential Contracts:**  
  - Institutional issuers deploy ERC-1155 contracts for various credential types.
  - Credentials are minted to the user’s UPL address.
- **Signed Attestation Contracts:**  
  - Experiential credentials are submitted as EIP-712 signed messages.
  - Attestations are stored on-chain or referenced via IPFS/Arweave.

### 3.3 Account Abstraction

- **EIP-4337 Integration:**  
  - Enables smart contract wallets for users, allowing gasless transactions, meta-transactions, and programmable account logic.

### 3.4 Oracles & Verification

- **Chainlink Oracles:**  
  - Used for off-chain verification (e.g., confirming off-chain certifications, validating contract completions).
  - Oracles can trigger credential minting or attestation validation.

### 3.5 Storage

- **On-Chain:**  
  - Minimal metadata (hashes, pointers, credential IDs).
- **Off-Chain:**  
  - Credential documents, detailed metadata, and attestations stored on IPFS or Arweave.
  - On-chain references ensure immutability and verifiability.

---

## 4. Credential Types & Flows

### 4.1 Institutional Credentials

- **Format:** ERC-1155 or SBT
- **Issuers:** Universities, corporations, certification authorities
- **Process:**
  1. Issuer verifies user identity (off-chain KYC or on-chain proof).
  2. Credential minted to user’s UPL.
  3. Metadata includes issuer, credential type, date, and proof link.

### 4.2 Experiential Credentials

- **Format:** SignedAttestation (EIP-712)
- **Issuers:** Clients, employers, DAOs
- **Process:**
  1. Issuer signs an attestation referencing a completed contract or project.
  2. Attestation submitted to CertiKad contract.
  3. Oracle (if needed) verifies completion.
  4. Attestation is stored and referenced in the UPL.

---

## 5. CertiKadScore: Dynamic Reputation Metric

### 5.1 Calculation Logic

- **Inputs:**  
  - Institutional credentials (weight by issuer reputation, recency, type)
  - Experiential credentials (weight by issuer, project size, endorsements)
- **Algorithm:**  
  - Weighted sum with decay for outdated credentials.
  - Optional: ZK-proofs for privacy-preserving scoring.
- **Output:**  
  - Single score (0–1000), updated on-chain.

### 5.2 Privacy

- Users can choose to hide or reveal specific credentials.
- ZK-proofs (future roadmap) for selective disclosure.

---

## 6. Tokenomics

### 6.1 KAD Token

- **Standard:** ERC-20
- **Utilities:**
  - *Staking Access:* Stake KAD to unlock advanced features or credential slots.
  - *Governance Voting:* Participate in protocol upgrades and parameter changes.
  - *Dispute Resolution Bond:* Stake KAD to initiate or arbitrate disputes.
  - *Protocol Fee Payment:* Pay for premium services (e.g., advanced analytics, credential notarization).

---

## 7. APIs & SDKs

### 7.1 Public APIs

- **Query UPL:**  
  - Fetch all credentials, CertiKadScore, and metadata for a given address.
- **Verify Credential:**  
  - Validate credential authenticity and issuer signature.
- **Search Talent:**  
  - Filter users by skill, score, credential type, etc.

### 7.2 SDKs

- **JavaScript/TypeScript SDK:**  
  - For dApp integration, wallet plugins, and recruiter tools.
- **REST API:**  
  - For off-chain applications and enterprise integrations.

---

## 8. Security & Privacy

### 8.1 Threat Model

- **Credential Forgery:**  
  - Mitigated by cryptographic signatures and on-chain verification.
- **Sybil Attacks:**  
  - Mitigated by issuer whitelisting, KYC for institutional issuers, and staking requirements.
- **Data Leakage:**  
  - Minimal on-chain data; sensitive info stored off-chain with user-controlled access.

### 8.2 Audits

- All smart contracts to be audited by reputable third parties before mainnet launch.
- Ongoing bug bounty program.

---

## 9. Governance

- **DAO Structure:**  
  - KAD holders can propose and vote on protocol upgrades, parameter changes, and dispute resolutions.
- **Proposal Process:**  
  - Submit proposal → community discussion → on-chain vote → implementation.

---

## 10. Roadmap

- **Phase 1:** Protocol MVP, UPL contract, basic credential aggregation, KAD token launch
- **Phase 2:** Recruiter portal, advanced scoring, Chainlink oracle integration
- **Phase 3:** ZK-privacy features, enterprise integrations, DAO governance
- **Phase 4:** Global expansion, multi-chain support, open ecosystem

---

## 11. Community & Support

- **Website:** [certikad.io](https://certikad.io)
- **Litepaper:** [Mirror.xyz](https://mirror.xyz/ironmikej.eth/0tWgRW3-Hb_DfXkZwCSJybtaNo03lWNW2oIRusrD4fw)
- **GitHub:** [#]
- **Discord:** [Discord](https://discord.com/invite/eyT2k2Ex)
- **Socials:** [Twitter/LinkedIn/etc.](https://x.com/CertiKad)

---

## 12. Appendix

- **Standards Used:** ERC-721, ERC-1155, EIP-4337, EIP-712
- **Glossary:**  
  - *UPL:* UniversalProfessionalLedger  
  - *SBT:* Soulbound Token  
  - *KAD:* CertiKad protocol token  
  - *DAO:* Decentralized Autonomous Organization

---

**For further technical details, integration guides, or to contribute, visit our [GitHub](#) or join the community on [Discord](https://discord.com/invite/eyT2k2Ex).**
