# CHIP-2026-12-11: Bitcoin Cash Post-Quantum Readiness Roadmap

        Title: CHIP-2026-12-11: Bitcoin Cash Post-Quantum Readiness Roadmap
        First Submission Date: 2026-12-11
        Owners: bitcoincashautist (ac-A60AB5450353F40E)
        Type: Informational
        Layers: Consensus, Applications, Wallet Standards
        Version: 0.4 (Draft — Live Progress Tracker)
        Status: Draft

## Summary

Preparing Bitcoin Cash (BCH) for a Cryptographically Relevant Quantum Computer (CRQC)—or any unexpected classical or AI-assisted break of `secp256k1`—does not require rushing a monolithic hard fork or prematurely locking into a single long-term post-quantum signature scheme. Thanks to Bitcoin Cash's May 2025 and May 2026 virtual machine upgrades, BCH already holds two decisive advantages:

- **Proactive post-quantum custody works on mainnet today** in pure Script with zero consensus changes, giving exchanges, mining pools, treasuries, and active holders immediate end-to-end protection—not just hash-at-rest mitigation.
- **Unlinkable pre-commitments can begin aging on-chain today** via standard bare Pay-to-Script (P2S) outputs (already allowed by consensus and standard relay since May 2026), preserving ownership priority for dormant, cold-storage, multisig, and covenant keys years before any consensus migration rules activate.

This Informational CHIP serves as a **minimal executive coordination roadmap and live progress tracker** for BCH stakeholders. It separates immediate, zero-fork actions (Track A: Steps 1–5) from parallel consensus upgrades (Track B: Steps 6 and 7, which can ship in either order) converging on a full quantum-proof, crypto-agile final state (Step 8).

## Guiding Principle: Start the Clock Early, Finalize Details Deliberately

Quantum defense has one asymmetric constraint: **on-chain commitment age cannot be backdated.** Every month spent without an agreed minimal pre-commitment format is lost pre-quantum proof-of-ownership history for exposed keys—and lost eligibility for early-commitment fast-track sweeps. Conversely, finalizing reveal rules, challenge-window constants, transaction extensions, and native post-quantum signature registries benefits from deliberate review and maturing cryptography.

![Bitcoin Cash Post-Quantum Readiness Roadmap](assets/pq-roadmap.png)

## Live Progress Tracker

| Step | Track | Milestone | Consensus Change? | Status | Reference / Tracking |
| --- | --- | --- | --- | --- | --- |
| 1 | Track A | Disciplined Single-Use Addresses & Balance Splitting | None (live today) | Active / Industry Underway | Standard BCH wallet practice; Coinbase BCH rollout Dec 2026-Feb 2027 |
| 2 | Track A | Proactive Script PQ Vaults + Full-Node Wallet Support | None (live today) | Mainnet Live (Wallets); Planned (Node Wallets) | Universal Hybrid Wrapper (rev 3.1), PQVault, Quantumroot; node wallet integration TBD |
| 3 | Track A | Minimal Commit-Reveal-Delay-Challenge Freeze (secp -> secp) | Opcode reservation only | Proposed (Spin-Off Spec TBD) | Concept in CHIP-2026-12; minimal freeze CHIP to be spun off |
| 4 | Track A | Hardened HD Derivation & Migration Wallet Standard | None | Proposed (Spin-Off Spec TBD) | To be spun off alongside Step 3 (coordinating with m/20561' PQ conventions) |
| 5 | Track A | Wallet Auto-Commit Rollout (1:1 Exposed Keys) | None (P2S live today) | Pending Steps 3-4 | Standard 34B bare P2S outputs already relayable and mineable today |
| 6 | Track B2 | Activate secp256k1 -> secp256k1 Migration CHIP (depends on 3) | Yes (consensus upgrade) | Draft | CHIP-2026-12 (PQKM) |
| 7 | Track B1 | Native PQ OP_CHECKSIG Overload (independent; can ship first) | Yes (consensus upgrade) | Draft | CHIP-2026-06 |
| 8 | Final State | Full Quantum-Proof & Crypto-Agile BCH (6 + 7 combined) | Step 6 extended to Step 7 schemes | Target State | CHIP-2026-06 + CHIP-2026-12 unified |

## The Eight Steps

### Step 1: Disciplined Single-Use Addresses (No Reuse) and Balance Splitting

The fastest zero-cost risk reduction across the ecosystem is strictly eliminating address reuse. On Bitcoin Cash, standard `P2PKH`, `P2SH20`, and `P2SH32` addresses commit only to the hash of a public key or script—keeping elliptic-curve public keys hidden at rest until an output is spent.

- **Industry momentum:** Following the December 2, 2026 [NSA](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/)/CISA/[White House](https://www.whitehouse.gov/wp-content/uploads/2026/12/Encryption-Statement.pdf) advisories, major custodians are already executing on this baseline. On December 10, 2026, [Coinbase announced](https://www.coinbase.com/blog/coinbases-product-readiness-for-post-quantum-and-other-cryptography-updates) it is migrating its UTXO cold storage—explicitly including **BCH starting December 14, 2026**, targeting completion on or before **February 28, 2027**—from reusable wallets to single-use keys so public keys remain undisclosed behind hashes.
- **Resilience against slow crackers (classical or quantum) and ROI defense:** Single-use hashed addresses remain safe even after a partial classical or early quantum break of `secp256k1`, as long as an attacker cannot recover a private key faster than block confirmation (~10 minutes) or at a cost lower than the UTXO's value:
    - **Classical break threshold:** `secp256k1` currently has ~128-bit classical security (Pollard's rho). At industrial ASIC farm scales, cracking a single exposed key in **under 1 day** would require a cryptanalytic breakthrough reducing ECDLP complexity to roughly $2^{64}$–$2^{72}$ operations—and roughly $2^{56}$–$2^{64}$ to reliably threaten a 10-minute confirmation window. Against slower classical breaks (e.g., $2^{75}$–$2^{85}$), unexposed keys stay safe both at rest and in flight.
    - **Quantum break threshold:** Recent fault-tolerant resource estimates ([Khattar et al., Dec 2026](https://arxiv.org/pdf/2612.13694), building on ~1,457 logical qubits and ~39M Toffoli gates) sharpen the boundary between *sub-day* and *in-flight* quantum attacks:
        - **Sub-day offline cracking (< 1 day):** Even a single **slow-clock** fault-tolerant quantum computer (neutral-atom or trapped-ion, ~100x slower than superconducting) can recover an exposed `secp256k1` key in **under a day** (~8 hours primed post-key; ~16–18 hours unprimed)—making exposed or reused addresses vulnerable immediately once ~1,500 logical qubits arrive.
        - **In-flight on-spend attacks (< 10 min):** A single primed **fast-clock** superconducting machine cuts post-key latency to ~292 seconds (~61.4% theft probability on 600-second BCH blocks), and a parallelized fleet of **13 quantumly networked** (or **37 classically networked**) fast-clock machines drops post-key latency to **~21 seconds (~96.6% theft probability)**—while even a parallelized slow-clock fleet (~35 minutes post-key) reaches >3% success on slow blocks.
    - **Destroying attacker ROI via balance splitting:** Early classical clusters and fault-tolerant quantum machines carry high per-key capital, energy, and opportunity costs. Spreading large treasuries across **multiple smaller-value single-use UTXOs** forces an adversary to pay the full cracking cost per key rather than harvesting one consolidated balance—removing positive ROI long after single mega-UTXOs become profitable targets.
- **Why Step 1 alone is not enough:** As [Khattar et al. (2026)](https://arxiv.org/pdf/2612.13694) emphasize, once fast-clock or parallelized quantum hardware exists, single-use addresses and at-rest hashing cannot prevent **in-flight on-spend attacks** during mempool confirmation, nor do they protect already-exposed keys (P2PK, reused addresses, multisigs, covenants). Steps 2–8 close both gaps.

**Action:** Wallets, exchanges, mining pools, merchants, and users should immediately enforce single-use deposit/change addresses, avoid concentrating large balances on a single key, and sweep reused addresses to fresh single-use keys (or directly into Step 2 PQ vaults).

### Step 2: Proactive Script PQ Vaults and Built-In Full-Node Wallet Support

Unlike networks that must wait for a hard fork to move beyond hash-at-rest mitigation, Bitcoin Cash's May 2025 and May 2026 VM upgrades (Targeted VM Limits, BigInt, Loops, Functions, Bitwise, and P2S) already enable full post-quantum verification—closing in-flight on-spend attacks as well—in pure `BCH_2026_05` Script within standard relay limits with **zero consensus changes**.

Because Script provides architectural flexibility, the ecosystem does not need to bet on a single vault design:

- **Stateless Hybrid Vaults (Mainnet Live):** The [Universal Hybrid Post-Quantum Wrapper](https://bitcoincashresearch.org/t/universal-hybrid-post-quantum-wrapper-and-slh-dsa-sha2-128s-verifier-in-bitcoin-cash-script/2745) (`317B` `P2SH32`/`P2SH20`) enforces `secp256k1 AND FIPS 205 SLH-DSA-128s` on routine spends with exact `CHIP-2026-06` wire parity, plus a hidden zero-`OP_CHECKSIG` pure-PQ escape path that survives future `secp256k1` deprecation. It is live on mainnet today via [PQVault](https://pqvault.cash) with formal Lean 4, Z3 SMT, and BCHN C++20 differential verification.
- **High-Fan-In and Large-Treasury Architectures:** Pure-Script designs already cover heavy operational profiles, including the `231B` Aggregating Receiver Vault (`HYB-AGG\x01`, consolidating ~75–90+ SLH-DSA inputs per transaction) and [Quantumroot](https://blog.bitjson.com/quantumroot/) (CashToken-delegated vaults for mass sweeping and 30+ signer quantum multisig—which can also lock its authority token inside a stateless hybrid wrapper).
- **Pluggable Future Schemes:** Modular MAST wrappers allow wallets to swap in lighter audited PQ schemes (such as LMS, FN-DSA, or maturing candidates like [SHRINCS](https://github.com/SHRINCS/shrincs-bip)) without waiting for consensus changes.
- **Full-Node Wallet Support for Infrastructure Operators:** Many exchanges, mining pools, payment processors, and institutional backends rely directly on full-node wallets (e.g., BCHN, Knuth, and peer implementations) rather than standalone web or mobile wallets. Baking a **vetted, audited QC-proof P2SH vault scheme** directly into full-node wallets (native address generation, UTXO tracking, signing, and RPCs) gives infrastructure operators turnkey, full-PQ treasury custody—going well beyond single-use `P2PKH`—without requiring every operator to implement custom Script contracts.

**Action:** Audit and deploy pure-Script PQ vaults for active treasuries and reserves today, and coordinate with full-node maintainers to integrate a vetted P2SH PQ vault profile into node wallets for CEXs, pools, and institutional backends.

### Step 3: Commit to Commit-Reveal-Delay-Challenge and Freeze the Minimal `secp256k1 -> secp256k1` Commitment Shape

Steps 1 and 2 protect active holders who can move funds, but they cannot protect dormant cold storage, air-gapped backups, tax-sensitive holdings, uncoordinated multisigs, or immutable covenants whose `secp256k1` public keys are already exposed.

To let those keys begin aging cryptographic protection immediately without blocking on full consensus design, stakeholders only need to agree on two minimal foundations (to be spun off into a small dedicated freeze specification and linked here):

1. **Directional agreement:** BCH commits to adopting a consensus **commit-reveal-delay-challenge** key-migration protocol in which strictly older on-chain pre-commitments outrank younger claims (preventing first-reveal theft by a quantum adversary).
2. **Minimal `secp256k1 -> secp256k1` commitment shape:**
    - Reserve one disabled/unassigned opcode byte (`OP_CRYPTOCOMMIT`, explicitly not `OP_NOP`, so outputs remain unspendable by miners prior to activation and no future upgrade repurposes the byte).
    - Freeze the minimal 34-byte bare P2S output template (`0x20 <32-byte C> OP_CRYPTOCOMMIT`) and the signature-authenticated envelope `C` committing `(old_pk, secret, SHA256(new_pk), sig_payload)` across software, `signmessage`, and hardware-wallet signing modes (as drafted in [CHIP-2026-12](https://bitcoincashresearch.org/t/chip-2026-12-post-quantum-key-migration-pqkm-for-bitcoin-cash-bch/2732)).

**Why `secp256k1 -> secp256k1` is enough right now:** Committing an exposed `old_pk` to `SHA256(fresh_secp256k1_pk)` requires zero agreement on PQ key encodings today. That fresh "staging" key stays hidden behind SHA-256 (128-bit quantum preimage security) and can later chain seamlessly (`old_pk -> staging_pk -> pq_pk`) to whichever PQ scheme activates in Step 7—even if Q-day arrives unexpectedly.

### Step 4: Standardize a Hardened HD Derivation Path and Migration Wallet Convention

Pre-commitments only protect long-term holders if `(secret, new_pk)` remain deterministically recoverable from an existing seed phrase years later. Alongside Step 3, wallet and hardware-signer developers should spin off and agree on a minimal wallet standard specifying:

- A dedicated **hardened BIP-32 derivation path** for migration secrets and fresh staging/target keys (coordinating with emerging PQ wallet standards such as `m/20561'`), explicitly prohibiting non-hardened derivation that could leak an `xpriv` if a child key is quantum-cracked.
- Deterministic nonce generation (e.g., RFC 6979) so commitments are seed-reproducible without separate backup files.
- Discovery conventions so any compliant wallet or watchtower can recover a user's commitments from seed alone.

### Step 5: Roll Out Wallet Pre-Commitment Features (Zero Consensus Changes)

Because bare P2S outputs (`<= 201` bytes) are **already valid and standard to relay and mine today** under `CHIP-2024-12`—and output locking bytecode is not executed at creation time—wallets do not need to wait for any consensus upgrade to ship pre-commitment tooling once Steps 3 and 4 are frozen.

Recommended wallet flow:

- **Automatic exposure scan:** The wallet scans its transaction history for exposed `secp256k1` public keys (reused/spent-from P2PKH addresses, P2PK outputs, multisig/contract keys).
- **One-click 1:1 commitment broadcast:** If the wallet has available balance and the user approves, it deterministically derives `(secret, new_pk)` per Step 4 and broadcasts minimal dust (~573–1,000 satoshis) `OP_CRYPTOCOMMIT` outputs 1:1 for each exposed key (always funded from regular change without spending from an unexposed key being protected).

Even before consensus migration activates, a growing pool of unlinkable aged commitments creates immediate **herd-immunity deterrence** against future quantum attackers and provides PoW-timestamped pre-quantum provenance (including for pre-fork BTC/BCH keys).

### Step 6 (Parallel Track B2 — Depends on Step 3): Activate the `secp256k1 -> secp256k1` Migration CHIP

With Step 3 frozen and Step 5 commitments already aging on-chain, node developers and CHIP authors finalize and activate the consensus reveal, delay/challenge-window, and migration-spend rules (such as `OP_CRYPTOMIGRATE`, `migrations_db`, age-scaled challenge windows, and detached-witness spending in [CHIP-2026-12](https://bitcoincashresearch.org/t/chip-2026-12-post-quantum-key-migration-pqkm-for-bitcoin-cash-bch/2732)).

Step 6 runs independently of Step 7 and delivers four major benefits:

- **Decoupled from PQ scheme selection:** Migration infrastructure ships on its own timeline without waiting on PQ algorithm consensus.
- **`secp256k1` stays safe as a compact daily driver—even with address reuse:** Once an exposed or reused key has an active commitment (`old_pk -> SHA256(new_secp_pk)`) whose target key is kept secret, direct spending via `old_pk` is revoked while `new_secp_pk` stays shielded behind 256-bit SHA-256 (128-bit quantum preimage security). Static/reused addresses, multisigs, oracles, and immutable covenants remain protected at rest without paying heavy PQ signature sizes prematurely. When spending later under a future break, the user matches their response to the **actual severity of the break**:
    - **Mild or slow break (cracker too slow or costly to steal in-flight):** Make a normal, lightweight `secp256k1` spend and let block confirmation beat the cracker.
    - **Severe or fast break (sub-block CRQC or `secp256k1` deprecation):** Do not expose `new_secp_pk` in a spend; instead chain a new commit-reveal (`new_secp_pk -> pq_pk`) to a post-quantum scheme (Step 7/8) and spend quantum-safely.
- **Early-commit fast track:** Commitments aged early enough that no quantum computer could have created them can sweep immediately upon reveal without waiting through the 3–36 month challenge window—creating a strong practical incentive to commit early in Step 5.
- **Calm mainnet battle-testing:** Nodes, wallets, indexers, and watchtowers exercise the full commit-reveal-spend lifecycle ahead of any emergency.

### Step 7 (Parallel Track B1 — Independent): Overload `OP_CHECKSIG` with Native PQ Schemes

In parallel with Steps 3–6—and **potentially activating earlier than Step 6**—BCH activates native post-quantum and hybrid signature support via [CHIP-2026-06](https://bitcoincashresearch.org/t/chip-2026-06-post-quantum-and-hybrid-signatures/1864), overloading `OP_CHECKSIG`, `OP_CHECKMULTISIG`, and `OP_CHECKDATASIG` with a conservative scheme registry (starting with FIPS 205 SLH-DSA / hybrid `secp256k1 + SLH-DSA`, extensible to lighter schemes as cryptanalysis matures):

- **Zero dependency on Steps 3–6:** Native PQ signatures can activate on their own consensus schedule without waiting on migration-database design.
- **Smooth pure-Script graduation:** Step 2 hybrid vaults built with `CHIP-2026-06` wire parity can move the exact same hybrid keypairs directly onto native `OP_CHECKSIG` for smaller, faster spends.

### Step 8 (Final State): Full Quantum-Proof and Crypto-Agile Bitcoin Cash

Once **both Step 6 and Step 7 are active** and Step 6's migration layer is extended to support Step 7's native PQ signature schemes (immediately if Step 7 ships first, or as a lightweight extension when Step 7 activates after Step 6), Bitcoin Cash reaches a complete quantum-proof, crypto-agile steady state:

- **Active users and infrastructure** transact natively with PQ/hybrid `OP_CHECKSIG` schemes (and lighter schemes added to the registry over time).
- **Dormant holders, multisigs, oracles, and immutable covenants** migrate safely without touching compromised keys—with aged Step 5 staging commitments chaining seamlessly (`old_pk -> staging_pk -> pq_pk`) and pre-cutoff commitments eligible for immediate fast-track sweeps.
- **Permanent cryptographic agility:** Multi-hop migrations (`pk_0 -> pk_1 -> ... -> pk_k`) ensure BCH can survive not only a break of `secp256k1`, but any future classical, AI-assisted, or quantum break of a next-generation PQ scheme.
- **Readiness for optional deprecation:** Only once this final state is mature across the ecosystem does BCH consider deprecating standalone `secp256k1` (on a scheduled multi-month notice period, or rapidly if an emergency CRQC threat emerges).

## How Commitments and Migrations Work (In Plain English)

Creating a pre-commitment **does not move or lock up your coins**. Your funds stay right where they are, completely untouched, until you decide to move them later.

![How Pre-Commitments and Commit-Reveal-Delay-Challenge Work](assets/commit-reveal-timeline.png)

### 1. Seal a Time-Stamped Envelope Today (No Coins Moved)

For any exposed key you want to protect (such as a reused address, an old P2PK coin, or a multisig key), your wallet puts four items into a digital envelope locally on your device:

- **The old public key** you are protecting.
- **A secret random value** (derived from your seed phrase) so nobody can tell which address the envelope belongs to.
- **The hash of a brand-new replacement key** (a fresh secret key today, or a post-quantum key later). Only the hash goes in, keeping the new key hidden.
- **A signature from your old key**, proving you already owned it today (so nobody can squat on someone else's address before quantum computers exist).

Your wallet hashes that envelope into a single 32-byte fingerprint and publishes it in a tiny dust output (~600 satoshis, paid from regular change). To everyone else on the network it looks like random noise, but the blockchain now holds permanent proof of the exact block height when you created it.

### 2. Open the Envelope Later (Reveal & Challenge)

Years later—either whenever you decide to upgrade, or if a quantum attacker tries to claim your key—you spend that tiny dust output to open the envelope. Full nodes check the contents and record a simple rule: *"Old Key is now replaced by New Key."*

- **Why attackers lose even if they go first:** After a reveal, the coins must wait through a **challenge window** (3–36 months, longest for old dormant coins) before they can move. Because a quantum attacker can only crack your key *after* Q-day, their envelope is always from a newer block than yours. Opening your older envelope during the window automatically cancels theirs.
- **Fast track for early commitments:** If your envelope was anchored early enough that no quantum computer could have created it, you can skip the long challenge window and sweep right away.

### 3. Spend Your Coins With the New Key (Migration Spend)

Your actual coins never moved during Steps 1 or 2—they are still sitting at their original address, multisig, or smart contract. To move them now, you send a normal spend transaction with one twist:

- Instead of signing with your old (possibly compromised) key, you leave a blank placeholder in the old signature spot and attach a signature from your **new key** at the end of the transaction.
- Nodes look up the migration record, verify your new key's signature, and move the coins safely. Your old key is retired for good.
- **Upgrading a staging key later:** If your original envelope pointed to a fresh secret `secp256k1` staging key and quantum computers have since arrived, you never have to expose that staging key in a spend—you simply reveal one quick extra hop (`staging key -> post-quantum key`) and spend with your post-quantum key instead.

## Decision Boundary: What Needs Agreement Now vs. Later

To keep early coordination fast and prevent premature bikeshedding, stakeholders only need to freeze the left column before Step 5 wallet rollouts can begin:

| Must Be Agreed Now (Steps 2-4) | Safely Deferred to Later Upgrades (Steps 6-8) |
| --- | --- |
| Commitment in principle to commit-reveal-delay-challenge migration | Exact reveal transaction rules, state-bloat burns, and undo storage |
| Reserved disabled/unassigned opcode byte for OP_CRYPTOCOMMIT | Challenge-window heights, fast-track age cutoff, and reset constants |
| Exact 34-byte P2S template and C envelope + sig_mode formats (incl. HW wallet testing) | Spend transaction extension format (e.g., nVersion = 5 Merkle-root vs. alternatives) |
| Hardened BIP-32 derivation path and deterministic secret/nonce standard | Which PQ signature schemes enter CHIP-2026-06 and their sigcheck weights |
| Vetted QC-proof P2SH profile for full-node wallets (Step 2) | Order of Track B1/B2 activation and criteria for standalone secp256k1 deprecation |

## Stakeholder Action Summary

- **Exchanges, Mining Pools, Treasuries, and Custodians:** Enforce strict single-use addresses and split concentrated balances immediately (Step 1), begin auditing and migrating cold reserves into pure-Script PQ vaults (Step 2), and signal requirements for built-in full-node wallet PQ vault support.
- **Node Maintainers:** Evaluate baking a vetted QC-proof P2SH vault scheme into full-node wallets (Step 2), reserve the `OP_CRYPTOCOMMIT` opcode byte (Step 3), and advance Track B1 (`CHIP-2026-06`) and Track B2 (`CHIP-2026-12`) in parallel on their own timelines.
- **Wallet and Hardware-Signer Developers:** Enforce no address reuse (Step 1), integrate pure-Script PQ vault options (Step 2), co-author the Step 3–4 commitment & HD derivation spin-off standard, and ship user-approved 1:1 auto-commit scanning (Step 5).
- **Holders and Contract Developers:** Stop reusing addresses and avoid oversized single-UTXO concentrations (Step 1), transition active vaults to audited Script PQ constructions as tooling matures (Step 2), and prepare to age dust commitments for exposed legacy keys once Steps 3–4 freeze.

## References

- Khattar, T., Zalcman, A., Ekerå, M., Babbush, R., & Gidney, C. (2026-12-09). [Quantum attacks on elliptic curve cryptography within the block times of most cryptocurrencies](https://arxiv.org/pdf/2612.13694) (`arXiv:2612.13694`, Google Quantum AI / KTH).
- Coinbase (2026-12-10). [Coinbase's product readiness for post quantum and other cryptography updates](https://www.coinbase.com/blog/coinbases-product-readiness-for-post-quantum-and-other-cryptography-updates) (announcing BCH cold-storage migration to single-use keys starting Dec 14, 2026).
- NSA / CISA / White House (2026-12-02). [NSA Advises Immediate Transition to Post-Quantum Cryptography](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) and [White House Encryption Statement](https://www.whitehouse.gov/wp-content/uploads/2026/12/Encryption-Statement.pdf).
- bitcoincashautist & mainnet_pat (2026). [Universal Hybrid Post-Quantum Wrapper and SLH-DSA-SHA2-128s Verifier in Bitcoin Cash Script](https://bitcoincashresearch.org/t/universal-hybrid-post-quantum-wrapper-and-slh-dsa-sha2-128s-verifier-in-bitcoin-cash-script/2745) (rev 3.1) and [PQVault Mainnet Wallet](https://pqvault.cash).
- Dreyzehner, J. (2025). [Quantumroot: Quantum-Secure Vaults for Bitcoin Cash](https://blog.bitjson.com/quantumroot/).
- Dreyzehner, J. (2024–2025). [CHIP-2024-12: Pay to Script (P2S)](https://bitcoincashresearch.org/t/chip-2024-12-p2s-pay-to-script/1451) (Active May 2026).
- mainnet_pat & bitcoincashautist (2026). [CHIP-2026-06: Post-Quantum and Hybrid Signatures](https://bitcoincashresearch.org/t/chip-2026-06-post-quantum-and-hybrid-signatures/1864) (Draft).
- bitcoincashautist (2026). [CHIP-2026-12: Post-Quantum Key Migration (PQKM) for Bitcoin Cash](https://bitcoincashresearch.org/t/chip-2026-12-post-quantum-key-migration-pqkm-for-bitcoin-cash-bch/2732) (Draft).
- conduition, Heilman, E., Nick, J., et al. (2026). [SHRINCS: Shrunken SPHINCS Draft BIP](https://github.com/SHRINCS/shrincs-bip).

## Copyright

This document is placed in the public domain / MIT-0.
