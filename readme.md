# CHIP-2026-12-11: Bitcoin Cash Post-Quantum Readiness Roadmap

        Title: CHIP-2026-12-11: Bitcoin Cash Post-Quantum Readiness Roadmap
        First Submission Date: 2026-12-11
        Owners: bitcoincashautist (ac-A60AB5450353F40E)
        Type: Informational
        Layers: Consensus, Applications, Wallet Standards
        Version: 0.5 (Draft — Live Progress Tracker)
        Status: Draft

## Summary

`secp256k1` remains secure today, and preparing Bitcoin Cash (BCH) for cryptographic longevity is about **being prepared, not panicking**. Across the industry, major chains and custodians are proactively hardening against both future Cryptographically Relevant Quantum Computers (CRQCs) and any unexpected classical or AI-assisted break of elliptic-curve cryptography.

Thanks to BCH's May 2025 and May 2026 virtual machine upgrades, Bitcoin Cash does not need to rush a monolithic hard fork or lock into a single long-term post-quantum (PQ) scheme today. BCH already holds two major advantages:

- **Proactive PQ vaults work on mainnet today** in pure Script with zero consensus changes, giving active holders, exchanges, and treasuries full post-quantum protection now.
- **Unlinkable pre-commitments can begin aging on-chain today** via standard bare Pay-to-Script (P2S) outputs (already allowed since May 2026), establishing ownership priority for dormant, cold-storage, multisig, and covenant keys well ahead of any consensus upgrade.

This Informational CHIP is a **lightweight coordination roadmap and live progress tracker**. It separates immediate zero-fork work (Track A: Steps 1–5) from parallel consensus upgrades (Track B: Steps 6 and 7, which can ship in either order) leading to a full quantum-proof, crypto-agile final state (Step 8). The tracks are designed to support clear division of labor across teams, audits, bounties, and public ecosystem statements.

## Core Principle: Start the Clock Early, Finalize Details Deliberately

Quantum defense has one asymmetric rule: **on-chain commitment age cannot be backdated.** Starting pre-commitments early builds permanent pre-quantum proof of ownership for exposed keys, while buying calm review time to finalize consensus migration rules and native PQ signature registries.

![Bitcoin Cash Post-Quantum Readiness Roadmap](assets/pq-roadmap.png)

## Live Progress Tracker

This tracker maps completed work and immediate next steps, and can serve as a shared community board for division of labor, bounties, audits, and stakeholder sign-offs.

| Step | Track | Milestone | Consensus Change? | Status | Reference / Next Step |
| --- | --- | --- | --- | --- | --- |
| 1 | Track A | Single-Use Addresses & Balance Splitting | None (live today) | Active / Industry Underway | Standard wallet practice; Coinbase BCH migration Dec 2026-Feb 2027 |
| 2 | Track A | Pure-Script PQ Vaults + Full-Node Wallet Support | None (live today) | Mainnet Live (Apps); Design/Audit Needed (BCHN) | Universal Hybrid Wrapper (rev 3.1), PQVault, Quantumroot; BCHN integration TBD |
| 3 | Track A | Freeze Minimal Pre-Commitment Format (secp -> secp) | Opcode reservation only | Proposed | Spin off minimal freeze spec from CHIP-2026-12 |
| 4 | Track A | Hardened HD Derivation & Recovery Standard | None | Proposed | Spin off alongside Step 3 (coordinating with m/20561' conventions) |
| 5 | Track A | Wallet Auto-Commit Rollout (1:1 Exposed Keys) | None (P2S live today) | Pending Steps 3-4 | Standard 34B bare P2S outputs already relayable and mineable today |
| 6 | Track B2 | Activate secp -> secp Migration (depends on 3) | Yes (consensus upgrade) | Draft | CHIP-2026-12 (PQKM) — target ready on "prefire" |
| 7 | Track B1 | Native PQ OP_CHECKSIG Overload (independent) | Yes (consensus upgrade) | Draft | CHIP-2026-06 — can ship before or after Step 6 |
| 8 | Final State | Full Quantum-Proof & Crypto-Agile BCH (6 + 7) | Step 6 extended to Step 7 | Target State | CHIP-2026-06 + CHIP-2026-12 unified |

## The Eight Steps

### Track A: Zero Consensus Changes (Start Today)

#### Step 1: Single-Use Addresses and Balance Splitting

Eliminating address reuse is the fastest, zero-cost baseline defense. Standard BCH addresses (`P2PKH`, `P2SH20`, `P2SH32`) keep public keys hidden behind hashes until an output is spent.

- **Broad industry baseline:** Major custodians are already rolling this out—for example, [Coinbase announced](https://www.coinbase.com/blog/coinbases-product-readiness-for-post-quantum-and-other-cryptography-updates) on December 10, 2026 that it is migrating its UTXO cold storage, including **BCH starting December 14, 2026**, to single-use keys by February 28, 2027.
- **Buys real time and kills attacker ROI:** Single-use hashed addresses stay safe against any slow classical or early quantum break that cannot crack a key inside BCH's ~10-minute confirmation window. Splitting large balances across multiple smaller single-use UTXOs forces an attacker to pay the full cracking cost per key rather than harvesting one big target.
- **Know the limit:** Recent fault-tolerant quantum estimates ([Khattar et al., Dec 2026](https://arxiv.org/pdf/2612.13694)) show that while slow early hardware threatens exposed/reused keys in under a day, fast or parallelized machines could eventually threaten **in-flight spends within a single block**—and hashing never protects already-exposed keys (reused addresses, P2PK, multisigs, covenants). Steps 2–8 close both gaps.

#### Step 2: Pure-Script PQ Vaults and Full-Node Wallet Support

Because BCH's current VM already supports full post-quantum verification in Script with **zero consensus changes**, active treasuries do not have to stop at hash-at-rest protection:

- **Live mainnet options:** The [Universal Hybrid Post-Quantum Wrapper](https://bitcoincashresearch.org/t/universal-hybrid-post-quantum-wrapper-and-slh-dsa-sha2-128s-verifier-in-bitcoin-cash-script/2745) (`secp256k1 AND FIPS 205 SLH-DSA-128s`, with a pure-PQ escape path and exact `CHIP-2026-06` wire parity) is live on mainnet today via [PQVault](https://pqvault.cash) with formal Lean 4, Z3, and BCHN differential testing. High-fan-in vaults (`HYB-AGG\x01`) and [Quantumroot](https://blog.bitjson.com/quantumroot/) cover large treasuries and 30+ signer multisigs, and modular wrappers allow swapping in lighter audited PQ schemes (such as LMS, FN-DSA, or [SHRINCS](https://github.com/SHRINCS/shrincs-bip)) later.
- **Primary ecosystem focus — shipping in full-node wallets:** Exchanges, mining pools, and institutional backends largely rely on full-node wallets (starting with BCHN) rather than standalone web apps. Designing, auditing, and shipping a **vetted PQ P2SH vault profile directly inside BCHN and peer full-node wallets** is the top Track A priority for credible, turnkey custody.

#### Step 3: Freeze the Minimal `secp -> secp` Pre-Commitment Format

Active holders can move funds into Step 2 vaults, but dormant cold storage, air-gapped backups, tax-sensitive holdings, and immutable covenants with exposed keys need a way to anchor ownership priority today without moving coins.

Stakeholders only need to freeze two minimal items (to be spun off from [CHIP-2026-12](https://bitcoincashresearch.org/t/chip-2026-12-post-quantum-key-migration-pqkm-for-bitcoin-cash-bch/2732) into a short dedicated spec):

1. **Directional commitment** to a commit-reveal-delay-challenge migration rule where older on-chain commitments always outrank younger ones.
2. **Minimal commitment format:** Reserve one disabled opcode byte (`OP_CRYPTOCOMMIT`) and freeze the 34-byte bare P2S commitment template linking an exposed `old_pk` to `SHA256(fresh_secp_pk)`.

Targeting a fresh `secp256k1` "staging" key requires **zero agreement on PQ algorithms today**. That staging key stays hidden behind SHA-256 and can later chain cleanly (`old_pk -> staging_pk -> pq_pk`) to whatever PQ scheme activates in Step 7.

#### Step 4: Standardize Hardened HD Recovery

Alongside Step 3, wallet and hardware-signer developers should agree on a minimal standard for a **hardened BIP-32 derivation path** (coordinating with `m/20561'`) and deterministic nonces. This guarantees that a user's existing seed phrase alone can recover secrets, staging keys, and commitments years later—with no extra backup files and no non-hardened key-leakage risk.

#### Step 5: Roll Out Wallet Auto-Commit

Because bare P2S outputs are already valid and standard to relay and mine under [CHIP-2024-12](https://bitcoincashresearch.org/t/chip-2024-12-p2s-pay-to-script/1451), wallets can ship pre-commitments as soon as Steps 3 and 4 are frozen:

- Scan wallet history for exposed public keys (reused addresses, P2PK, multisig/contract keys).
- With user approval, broadcast ~600 sat dust `OP_CRYPTOCOMMIT` outputs 1:1 from regular change without touching the protected coins.

As these unlinkable commitments age on-chain, they build pre-quantum provenance and herd-immunity deterrence across the UTXO set.

### Track B: Parallel Consensus Upgrades (Either Order)

#### Step 6 (Track B2 — Depends on Step 3): Activate `secp -> secp` Migration

Activates the consensus reveal, delay/challenge windows, and migration-spend rules drafted in [CHIP-2026-12](https://bitcoincashresearch.org/t/chip-2026-12-post-quantum-key-migration-pqkm-for-bitcoin-cash-bch/2732).

- **Decoupled from PQ algorithm debates:** Ships on its own schedule without blocking on native PQ signature selection.
- **Keeps compact `secp256k1` safe as a daily driver:** Even reused addresses, multisigs, or immutable covenants stay shielded behind SHA-256 once committed. Under a slow break, users can still make lightweight `secp256k1` spends; under a fast break, they never expose the staging key and instead chain straight into a PQ key (Step 7/8).
- **Early-commit fast track:** Commitments aged early enough that no quantum attacker could have created them can sweep immediately without waiting out the 3–36 month challenge window.

#### Step 7 (Track B1 — Independent; Can Ship First): Native PQ `OP_CHECKSIG`

In parallel with Steps 3–6—and potentially activating first—[CHIP-2026-06](https://bitcoincashresearch.org/t/chip-2026-06-post-quantum-and-hybrid-signatures/1864) overloads `OP_CHECKSIG`, `OP_CHECKMULTISIG`, and `OP_CHECKDATASIG` with native PQ and hybrid schemes (starting with FIPS 205 SLH-DSA, with an extensible registry for lighter future schemes). Step 2 hybrid vaults graduate directly to native spends using the exact same keypairs.

### Final State

#### Step 8: Full Quantum-Proof and Crypto-Agile Bitcoin Cash

Once **both Step 6 and Step 7 are active** and migration supports Step 7's native PQ schemes, BCH reaches a complete, future-proof steady state:

- Active users and infrastructure transact with native PQ/hybrid `OP_CHECKSIG`.
- Dormant coins, multisigs, and covenants migrate safely without touching compromised keys, chaining aged staging commits seamlessly (`old_pk -> staging_pk -> pq_pk`).
- Multi-hop migration gives BCH permanent **cryptographic agility** to survive any future break of *any* signature scheme—and provides a safe foundation if the network ever chooses to deprecate standalone `secp256k1`.

## How Pre-Commitments Work (In Plain English)

Creating a pre-commitment **does not move or lock up your coins**. Your funds stay untouched until you choose to spend them later.

![How Pre-Commitments and Commit-Reveal-Delay-Challenge Work](assets/commit-reveal-timeline.png)

1. **Seal a time-stamped envelope today:** For any exposed key, your wallet combines four items locally—the exposed `old_pk`, a seed-derived random secret, `SHA256(new_pk)`, and a signature from `old_sk` proving you own it today—hashes them into 32 bytes, and anchors that fingerprint in a ~600 sat dust output. On-chain it looks like random noise, permanently stamped with today's block height.
2. **Reveal later (older block always wins):** Years later—whether upgrading calmly or responding to an attacker—you spend the dust output to reveal the rule *"Old Key is replaced by New Key."* Post-Q-day claims must wait through a **3–36 month challenge window**. Even if an attacker cracks your key and reveals first, their envelope is always from a newer block than yours; revealing your older envelope during the window automatically cancels theirs. (Early pre-cutoff commitments qualify to skip the delay and sweep immediately.)
3. **Spend safely with the new key:** Your original coins never moved during Steps 1 or 2. When spending them, you leave a blank placeholder for the old signature and attach a detached signature from your new key. If your original envelope used a fresh `secp256k1` staging key and Q-day has since arrived, you chain one quick hop (`staging -> PQ`) and spend quantum-safely without ever exposing the staging key.

## Security Audits, Trust Boundaries, and Node-Wallet Credibility

To make it crystal clear where trust sits—and how community funding should be scoped—Track A separates security review into two distinct layers:

- **Layer 1 — On-Chain Script Contracts (Public Good):** The underlying PQ vault contracts (locking/unlocking bytecode) are shared infrastructure for the entire ecosystem. Once the contract and wallet profile design is finalized, the contracts themselves should be the primary scope of a **public-good security audit and peer review**.
- **Layer 2 — Wallet and Signing Stack:** Any wallet wrapping those contracts adds its own key-management, UI, and signing surface. Standalone open-source apps (such as PQVault) own the audit scope for their wallet stack (self-funded or community-funded), while **the ecosystem's headline milestone is auditing and shipping a vetted PQ vault directly inside reference full-node wallets (starting with BCHN)**.

External markets, exchanges, and skeptics will not view BCH as truly quantum-ready based on third-party web apps alone. The clear execution sequence is: **finalize contract + wallet design -> define audit scope -> audit contracts -> integrate into BCHN -> audit the BCHN wallet integration.**

## Normal Upgrade Cycle vs. Emergency Readiness ("On Prefire")

- **Default path (calm annual upgrades):** Consensus changes (Track B) follow Bitcoin Cash's standard, predictable May upgrade cycle, giving node teams, wallets, and businesses ample review and testing time.
- **Emergency path ("on prefire"):** By completing specification, peer review, and reference implementation work ahead of schedule, BCH keeps the migration and PQ upgrades ready to deploy on an **accelerated emergency timeline** if a sudden cryptographic breakthrough ever makes waiting for May untenable.
- **Credibility requires ecosystem backing:** An emergency plan only sends a strong market signal when backed by **public statements of alignment** from node teams, miners, exchanges, and wallet maintainers—not a single proposal author. Gathering those official statements is a core goal of this roadmap.

## Decision Boundary: Now vs. Later

Only the left column needs agreement to unlock Step 5 wallet rollouts and BCHN vault work:

| Must Be Agreed Now (Steps 2-4) | Safely Deferred to Consensus Upgrades (Steps 6-8) |
| --- | --- |
| Commitment in principle to commit-reveal-delay-challenge migration | Exact reveal rules, state-bloat burns, and undo storage |
| Reserved disabled opcode byte for OP_CRYPTOCOMMIT | Challenge-window lengths, fast-track cutoff, and reset constants |
| Exact 34B P2S template and C envelope + signing modes (incl. HW wallets) | Spend transaction extension format |
| Hardened BIP-32 path and deterministic recovery standard | Exact PQ schemes and sigcheck weights in CHIP-2026-06 |
| Vetted PQ P2SH vault design & audit scope for full-node wallets | Activation order of Track B1/B2 and any future secp256k1 deprecation |

## Division of Labor: How Stakeholders Can Help

- **Exchanges, Mining Pools, and Custodians:** Enforce single-use addresses and split large UTXOs now (Step 1), evaluate pure-Script PQ vaults (Step 2), and state requirements for built-in full-node wallet support.
- **Node Maintainers (BCHN, Knuth, peers):** Co-design and ship audited PQ P2SH vault support in node wallets (Step 2), reserve `OP_CRYPTOCOMMIT` (Step 3), advance Track B1/B2 in parallel, and publish official alignment statements on emergency readiness.
- **Wallet & Hardware-Signer Developers:** Enforce no address reuse (Step 1), co-author the Step 3–4 freeze & HD standard, and prepare user-approved 1:1 auto-commit tooling (Step 5).
- **Security Researchers & Community Funders:** Peer-review vault contracts and CHIPs, coordinate public-good audit scopes, and organize bounties or Flipstarters mapped to the Live Progress Tracker.

## References

- Khattar, T., Zalcman, A., Ekerå, M., Babbush, R., & Gidney, C. (2026-12-09). [Quantum attacks on elliptic curve cryptography within the block times of most cryptocurrencies](https://arxiv.org/pdf/2612.13694) (`arXiv:2612.13694`, Google Quantum AI / KTH).
- Coinbase (2026-12-10). [Coinbase's product readiness for post quantum and other cryptography updates](https://www.coinbase.com/blog/coinbases-product-readiness-for-post-quantum-and-other-cryptography-updates).
- bitcoincashautist & mainnet_pat (2026). [Universal Hybrid Post-Quantum Wrapper and SLH-DSA-SHA2-128s Verifier in Bitcoin Cash Script](https://bitcoincashresearch.org/t/universal-hybrid-post-quantum-wrapper-and-slh-dsa-sha2-128s-verifier-in-bitcoin-cash-script/2745) (rev 3.1) and [PQVault](https://pqvault.cash).
- Dreyzehner, J. (2025). [Quantumroot: Quantum-Secure Vaults for Bitcoin Cash](https://blog.bitjson.com/quantumroot/).
- Dreyzehner, J. (2024–2025). [CHIP-2024-12: Pay to Script (P2S)](https://bitcoincashresearch.org/t/chip-2024-12-p2s-pay-to-script/1451) (Active May 2026).
- mainnet_pat & bitcoincashautist (2026). [CHIP-2026-06: Post-Quantum and Hybrid Signatures](https://bitcoincashresearch.org/t/chip-2026-06-post-quantum-and-hybrid-signatures/1864) (Draft).
- bitcoincashautist (2026). [CHIP-2026-12: Post-Quantum Key Migration (PQKM) for Bitcoin Cash](https://bitcoincashresearch.org/t/chip-2026-12-post-quantum-key-migration-pqkm-for-bitcoin-cash-bch/2732) (Draft).
- conduition, Heilman, E., Nick, J., et al. (2026). [SHRINCS: Shrunken SPHINCS Draft BIP](https://github.com/SHRINCS/shrincs-bip).

## Copyright

This document is placed in the public domain / MIT-0.
