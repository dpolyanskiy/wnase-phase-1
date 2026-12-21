# WNASE — Canonical Logical Data Model & Specifications (`v0.1`)

**Wildlife & Nature Abundance Stock Exchange (WNASE)** is an outcome-anchored verification and milestone-financing protocol for wild biodiversity conservation. It bridges multi-channel field telemetry (bioacoustics, camera traps, SMART ranger patrols, satellite EO) with independent ground-truthing audits, cryptographic indigenous/local guardian consent, and deterministic payment gateway disbursements.

---

## Release Artifacts (`Version 0.1 — 2026-12-21`)

| Artifact | Format | Scope & Contents |
| :--- | :---: | :--- |
| **`The WNASE - The Canonical Logical Data Model. Version 0.1 (21.12.2026).xlsx`** | Excel (`.xlsx`) | **4-sheet canonical specification:**<br>1. `The List of Tables in the Data Model & Schema` (**32 tables**)<br>2. `The Data Model` (**168 attributes**, PK/FK/XOR/Self-FK rules & DDL notes)<br>3. `The Directories and Enumerators` (**22 lookup directories**, **90 enum codes**)<br>4. `The Gateway Release Matrix` (**10 deterministic decision rules** `GRM-01`–`GRM-10`) |
| **`The WNASE - The Canonical Logical Data Schema. Version 0.1 (21.12.2026).pdf`** | Vector PDF | **Full Entity-Relationship (ER) diagram** mapping all 32 tables (`[CORE]`, `[OPS]`, `[LKP]`), cross-domain cardinalities, and constraint notes on a single architectural sheet. |

---

## Architectural Overview (32 Tables, 168 Attributes)

1. **4 Primary Core Entities (`[CORE]`):**
   * `1. ProjectBaselineProfile` *(SCD Type 2 versioned project boundaries, biome classification, and target ecological metrics)*
   * `2. MonitoringEvidencePacket` *(immutable telemetry packets with confidence bounds and SHA-256 raw artifact hashes)*
   * `3. FieldAuditReport` *(three-axis ground-truthing evaluation protocol with immutable retroactive correction chain)*
   * `4. PaymentGatewayDecisionLog` *(deterministic disbursement, emergency bridge, hold/freeze, and token lifecycle log)*
2. **6 Operational Registries, Logs & Bridges (`[OPS]`):**
   * `5. WNASEPersonnel`, `7. ProjectStakeholders` *(enforcing mandatory `Local_Guardian` representation)*, `9. ConsentAndSignoffReceipts` *(cryptographic `XOR` consent receipts)*, `15. SensorNodes`, `18. SensorOutageLog`, and `21. AuditEvidenceLink` *(N:M audit-to-packet verification bridge)*.
3. **22 Lookup Directories (`[LKP]` — 90 Standardized Codes):**
   * Governance roles, two-axis process maturity scales (`Level 1`–`Level 5`), monitoring methods & source channels, hardware health/outage taxonomies, three-axis audit scoring rubrics, settlement rails (`Phase1_MilestoneEscrow` vs. `Full_TokenLifecycle`), and biome classifications.

---

## 🔗 Discussion & Community Review

* **Gitcoin Governance Thread:** [WNASE: Anchoring Funding for Wild Biodiversity to Verified Field Outcomes](https://gov.gitcoin.co/t/wnase-anchoring-funding-for-wild-biodiversity-to-verified-field-outcomes)
* **Status:** Draft specification (`Version 0.1`) published for open technical and ecological peer review ahead of Phase 1 pilot prototyping.
