# CHIP-2026-12_PQR: Bitcoin Cash Post-Quantum Readiness Roadmap

        Title: CHIP-2026-12_PQR: Bitcoin Cash Post-Quantum Readiness Roadmap
        First Submission Date: 2026-12-XX
        Last Reviewed: 2026-12-15
        Owners: bitcoincashautist (ac-A60AB5450353F40E)
        Type: Informational
        Layers: Consensus, Applications, Wallet Standards
        Version: 0.6 (Draft — Live Progress Tracker)
        Status: Draft

## Summary

Bitcoin Cash (BCH) should prepare deliberately for a future in which the
digital signatures securing today's transactions (`secp256k1`) may no longer be
reliable.

There is no publicly demonstrated quantum computer capable of breaking Bitcoin
Cash's current cryptography today. However, upgrading wallets, custodial
infrastructure, long-term savings, and smart contracts takes time—and some
protective steps become more valuable the earlier they begin.

**The goal is preparation, not panic.** Bitcoin Cash does not need to predict
when a cryptographic breakthrough will arrive; it needs a strategy that remains
useful regardless of when it arrives.

Thanks to Bitcoin Cash's May 2025 and May 2026 virtual machine upgrades—and its
accepted May 2027 upgrade to 1-minute target block times (`CHIP-2025-03`)—BCH
can strengthen defenses immediately while preparing future consensus upgrades
calmly. This roadmap organizes ecosystem preparation around four complementary
objectives:

- **Reduce exposure today:** Encourage safer wallet practices that keep public
  keys hidden whenever practical, reinforced by May 2027's 10x narrower
  in-flight confirmation window.
- **Make post-quantum custody available today:** Audit and integrate
  Script-based post-quantum vaults into widely used wallets and custody
  infrastructure.
- **Prepare existing coins and contracts for future migration:** Standardize a
  recoverable way for holders to record advance migration commitments without
  moving their existing funds.
- **Prepare the protocol for the long term:** Develop native post-quantum
  signature support and existing-key migration rules through independently
  reviewed network upgrades.

**Bitcoin Cash can begin preparing for the post-quantum era today, without
waiting for every technical question to be answered and without committing
prematurely to a single cryptographic future.**

This Informational CHIP serves as a shared strategy and public progress
tracker. **Endorsing this roadmap does not imply endorsement of any specific
consensus proposal, cryptographic algorithm, or activation date.**

## Why Prepare Now — and Why Bitcoin Cash Is Well Positioned

Across the digital-asset industry, custodians, wallet builders, and protocol
teams are accelerating cryptographic readiness—not only for future
Cryptographically Relevant Quantum Computers (CRQCs), but also as prudent
defense against unexpected classical or AI-assisted breakthroughs in
elliptic-curve cryptography.

Bitcoin Cash enters this transition with two major structural advantages
already deployed or locked in:

1. **Pure-Script post-quantum vaults work on mainnet today:** Thanks to BCH's
   May 2025 and May 2026 virtual machine upgrades, developers can already build,
   audit, and operate post-quantum signature vaults using existing consensus
   rules. Teams can measure real-world transaction sizes, usability, and
   recovery workflows—and replace unsuccessful designs at the application layer
   without a network upgrade—before locking permanent algorithms into
   consensus. **Application-level innovation today buys time for careful
   consensus engineering tomorrow.**
2. **1-minute blocks activate in May 2027 (`CHIP-2025-03`):** Already accepted
   and scheduled for May 15, 2027 mainnet activation (live on `chipnet` since
   November 2026), [CHIP-2025-03](https://gitlab.com/0353F40E/fablous) cuts
   BCH's target block time from 10 minutes to **1 minute**. That shrinks the
   mempool exposure window for single-use hashed addresses tenfold, buying
   substantial extra transition margin against first-generation quantum
   hardware.

At the same time, one aspect of legacy defense is strictly time-sensitive:
**on-chain timestamp age cannot be backdated.** Standardizing advance
commitments early allows dormant and cold-storage holders to establish
timestamped evidence of prior key control well ahead of any future emergency,
while giving the ecosystem calm review time to finalize consensus details.

## Three Complementary Defenses (and One Long-Term Goal)

Different holders face different risks. Rather than betting on a single silver
bullet, this roadmap coordinates three complementary defenses leading toward
one overarching capability:

| Defense | Purpose | Who Benefits | Current Status |
| --- | --- | --- | --- |
| Reduce exposure | Keep existing public keys hidden at rest; narrow in-flight spend window | Ordinary wallet users and custodians | Available today; strengthened by May 2027 1-min blocks |
| Protect active holdings | Use post-quantum or hybrid signature vaults | Active users, exchanges, businesses, treasuries | Demonstrated on mainnet; audits and wallet integration needed |
| Protect existing holdings | Prepare a recovery path for older keys and contracts | Cold storage, dormant holders, multisigs, covenants | Proposed standards and future network upgrades |

**Overarching goal — Long-term cryptographic agility:** Ensure Bitcoin Cash can
adopt stronger signatures, replace aging cryptography, and migrate existing
holdings again in the future without needing a new crisis strategy every time.

## Roadmap Overview

The strategy separates immediate work requiring **no new consensus upgrade**
(Track A: Steps 1–5) from **two independent parallel consensus tracks** (Track
B: Steps 6 and 7, which can be reviewed and activated in either order),
converging on long-term cryptographic agility (Step 8).

![Bitcoin Cash Post-Quantum Readiness Roadmap](assets/pq-roadmap.png)

## Live Progress Tracker

*Last reviewed: 2026-12-15.*

Status vocabulary used across this tracker: **Proposed** -> **Specified** ->
**Implemented** -> **Demonstrated** -> **Independently Reviewed** ->
**Available** -> **Adopted**.

| Step | Track | Milestone | Network Upgrade? | Status | Next Verifiable Deliverable |
| --- | --- | --- | --- | --- | --- |
| 1 | Track A | Improved Wallet Practices (Single-Use Keys & Balance Splitting) | None (boosted by May '27 `CHIP-2025-03`) | Available / Adoption Underway | Publish concise wallet & custodian guidance (e.g., Coinbase BCH rollout Dec 2026–Feb 2027) |
| 2 | Track A | Script Post-Quantum Vaults & Established Wallet Support | None | Demonstrated (Mainnet); Review Needed | External security review of pinned vault spec (`rev7.0`) + BCHN / node-wallet integration design |
| 3 | Track A | Standardize Minimal Advance Commitment Format | Opcode reservation only | Proposed | Spin off standalone commitment specification & test vectors from `CHIP-2026-12_PQKM` |
| 4 | Track A | Standardize Reliable Long-Term Recovery | None | Proposed | Hardened HD derivation & backup spec + cross-wallet restoration tests |
| 5 | Track A | Optional Wallet-Assisted Advance Commitments | None (P2S live) | Pending Steps 3–4 | Opt-in wallet prototype validated against Step 3–4 test vectors |
| 6 | Track B1 | Native Post-Quantum Signatures (`CHIP-2026-06`) | Yes (consensus) | Draft CHIP | Reviewed reference implementation, benchmarks, and scheme weights |
| 7 | Track B2 | Existing-Key Migration (`CHIP-2026-12_PQKM`) | Yes (consensus) | Draft CHIP | Formalized state machine, tick-compatible windows, reference implementation, and benchmarks |
| 8 | Goal | Long-Term Cryptographic Agility (Steps 6 + 7) | Step 7 extended to Step 6 | Target State | Unified native PQ signing and bounded multi-hop migration |

## The Eight Milestones

### Track A: No New Network Upgrade Required (Start Today)

#### Step 1: Improve Existing Wallet Practices

Avoiding address reuse is the fastest, lowest-cost baseline mitigation.
Standard Bitcoin Cash addresses (`P2PKH`, `P2SH20`, `P2SH32`) keep public keys
hidden behind cryptographic hashes until an output is spent.

- **Industry-wide baseline:** Major custodians are already rolling out
  single-use key architectures—for example, [Coinbase announced](https://www.coinbase.com/blog/coinbases-product-readiness-for-post-quantum-and-other-cryptography-updates)
  on December 10, 2026 that it is migrating UTXO cold storage, including **BCH
  starting December 14, 2026**, toward single-use keys by February 28, 2027.
  (Notably, Coinbase explicitly distinguishes hash-at-rest *resistance* from
  full post-quantum cryptography.)
- **Reduces the attractiveness of individual targets:** Using fresh keys for
  each address and spreading large balances across distinct, independently
  secured addresses increases the cost of attacking substantial holdings
  (subject to normal operational, privacy, and consolidation-fee trade-offs).
- **10x narrower spend window coming in May 2027 (`CHIP-2025-03`):** First-generation
  fast-clock quantum estimates ([Babbush et al., 2026](https://quantumai.google/static/site-assets/downloads/cryptocurrency-whitepaper.pdf))
  put single-machine `secp256k1` key recovery at roughly 9–12 minutes—right
  inside a traditional 10-minute block interval. When [CHIP-2025-03](https://gitlab.com/0353F40E/fablous)
  activates 1-minute target blocks on May 15, 2027, 50% of transactions will
  confirm in under 42 seconds, 95% in under 3 minutes, and fewer than 0.1% will
  exceed 7 minutes—meaning single-use hashed BCH addresses gain a substantially
  wider safety margin against early quantum hardware.
- **Recognize the limits:** Hash-at-rest protection never covers keys already
  exposed on-chain or off-chain (reused addresses, P2PK, exposed multisigs or
  covenants). Furthermore, newer resource estimates ([Khattar et al., Dec 2026](https://arxiv.org/abs/2612.13694))
  show that later-generation *parallelized fleets* of quantum computers could
  eventually compress key recovery down to ~21 seconds—fast enough to threaten
  in-flight spends even with 1-minute blocks (which are still an average, not a
  guaranteed ceiling). Steps 2–8 close both gaps.

#### Step 2: Script Post-Quantum Vaults and Established Wallet Support

Because Bitcoin Cash's existing VM supports post-quantum signature verification
in pure Script, active holders and treasuries do not need to wait for a network
upgrade to begin testing and adopting post-quantum custody.

| Project | Contribution | Current Maturity |
| --- | --- | --- |
| [Universal PQ Vault Architecture](https://bitcoincashresearch.org/t/universal-hybrid-post-quantum-wrapper-and-slh-dsa-sha2-128s-verifier-in-bitcoin-cash-script/2745) | Modular Script PQ vault profiles (`SLH-DSA-SHA2-128s`, hybrid, escape, MMR multisig) with aligned `CHIP-2026-06` key tags | `rev7.0` specification freeze & mainnet test spends; pending external audit |
| [PQVault](https://pqvault.cash) | Non-custodial web wallet deploying the `rev3.0` hybrid + escape wrapper | Live mainnet application (with Lean 4 / Z3 / BCHN differential testing) |
| [Quantumroot](https://blog.bitjson.com/quantumroot/) | Alternative CashToken-delegated LM-OTS vault with cross-address aggregation | Unreviewed developer preview (Jul 2025) |
| Established wallet & node integration | Turnkey custody inside widely trusted software (starting with BCHN) | Proposed (top Track A priority) |

Modular Script wrappers also allow evaluating future audited schemes (such as
LMS, FN-DSA, or [SHRINCS](https://github.com/SHRINCS/shrincs-bip)) without
changing consensus rules.

**Top Track A priority:** Standalone web apps prove technical feasibility, but
exchanges, mining pools, and institutions rely on established custody
infrastructure. Designing, independently auditing, and delivering a vetted PQ
P2SH vault profile inside established wallet and full-node software—with **BCHN
integration as an initial priority**—is the most concrete near-term milestone
for ecosystem credibility.

#### Step 3: Standardize a Minimal Advance Commitment Format

Active holders can move funds into Step 2 vaults, but dormant cold storage,
air-gapped backups, tax-sensitive holdings, multisigs, and immutable contracts
with exposed keys need a way to prepare without moving coins today.

Bitcoin Cash's existing bare Pay-to-Script (P2S) rules ([CHIP-2024-12](https://bitcoincashresearch.org/t/chip-2024-12-p2s-pay-to-script/1451))
already allow placing a compact 34-byte sealed commitment on-chain. To make
those commitments meaningful across wallets, stakeholders only need to
standardize two minimal items (to be spun off from [CHIP-2026-12_PQKM](https://bitcoincashresearch.org/t/chip-2026-12-post-quantum-key-migration-pqkm-for-bitcoin-cash-bch/2732)
into a short dedicated specification):

1. **Directional support** for recognizing earlier timestamped commitments over
   newer competing claims in a future migration upgrade.
2. **Minimal commitment format:** Coordinate one reserved disabled opcode byte
   (`OP_CRYPTOCOMMIT`) and a compact commitment template linking an exposed key
   to the SHA-256 hash of a fresh intermediate recovery key (plus hardware
   wallet signing modes validated against real devices).

Using a fresh, confidential `secp256k1` intermediate recovery key ("staging
key") means **no agreement on post-quantum algorithms is required today**.
Because the replacement key stays hidden behind SHA-256, it can later chain to
whichever post-quantum scheme activates in Step 6.

*(Important distinction: publishing a commitment output is possible under
today's relay rules, but enforceable migration rights only take effect once a
future consensus upgrade activates recognition rules in Step 7.)*

#### Step 4: Make Long-Term Recovery Simple and Reliable

An advance commitment is only useful if its owner can recover it years or
decades later—after replacing a device, migrating wallet software, or executing
an inheritance plan.

Alongside Step 3, wallet and hardware-signer developers should standardize:

- A dedicated **hardened BIP-32 derivation namespace** (coordinating with
  `m/20561'` conventions) for commitment secrets and confidential intermediate
  recovery keys—kept strictly separate from ordinary receiving keys and
  watch-only `xpub` exports.
- **Two explicit recovery profiles:** (a) *seed-recoverable*, where exact
  derivation, deterministic signing, and serialization are verified across
  implementations, and (b) *backup-recoverable*, via a standardized encrypted
  backup of the commitment preimage for hardware signers whose firmware does
  not guarantee byte-identical deterministic signatures.

Independent implementations should demonstrate successful restoration before
encouraging broad mainnet use.

#### Step 5: Offer Optional Advance Protection in Wallets

Once Steps 3 and 4 are finalized, independently reviewed, and verified through
cross-wallet restoration tests, wallets can offer opt-in protection:

- Scan wallet history for holdings secured by exposed public keys (reused
  addresses, P2PK, exposed multisigs or contract keys).
- With explicit user approval and clear disclosure of fees, backup
  requirements, and dependence on future consensus activation, publish a small
  on-chain commitment (~600 satoshis, funded from unrelated change) without
  moving the protected balance.

Over time, a growing pool of unlinkable commitments builds verifiable
pre-quantum history and potential ecosystem-wide deterrence against attacking
exposed keys.

### Track B: Parallel Network Upgrades (Either Order)

#### Step 6 (Track B1 — Independent; Can Ship First): Native Post-Quantum Signatures

In parallel with Steps 3–5 and 7—and potentially activating first—[CHIP-2026-06](https://bitcoincashresearch.org/t/chip-2026-06-post-quantum-and-hybrid-signatures/1864)
proposes adding native post-quantum and hybrid verification directly to BCH's
signature opcodes (`OP_CHECKSIG`, `OP_CHECKMULTISIG`, `OP_CHECKDATASIG`),
starting with conservative hash-based signatures (FIPS 205 SLH-DSA) inside an
extensible scheme registry.

**Why add native support if Script vaults already work?**

| Script-Based Vaults (Step 2) | Native Protocol Support (Step 6) |
| --- | --- |
| Available today with no network upgrade | Requires a consensus upgrade |
| Ideal for rapid experimentation and custom custody policies | Standardized verification for ordinary wallets and contracts |
| Higher Script execution overhead | Lower verification overhead and simpler interoperability |
| Custom contract templates per wallet | Works seamlessly with standard P2PKH, multisig, and oracles |

Because Step 2's `rev7.0` vault architecture already aligns its public-key
tagging with `CHIP-2026-06`, newly created vaults will be able to adopt native
verification cleanly once activated while reusing familiar key-management
workflows.

#### Step 7 (Track B2 — Depends on Step 3): Existing-Key Migration

Activates consensus rules to recognize advance commitments, enforce waiting
(challenge) periods, and allow spending existing coins and contracts under
replacement keys, as drafted in [CHIP-2026-12_PQKM](https://bitcoincashresearch.org/t/chip-2026-12-post-quantum-key-migration-pqkm-for-bitcoin-cash-bch/2732).

- **Decoupled from PQ algorithm selection:** Can be reviewed and shipped
  independently of native PQ signature debates, initially supporting rotation
  to fresh hidden keys (`secp256k1 -> hashed secp256k1`) and extending cleanly
  to native PQ schemes once Step 6 activates.
- **Compatible with 1-minute blocks (`CHIP-2025-03`):** Maturity floors and
  challenge waiting periods can be expressed using `CHIP-2025-03`'s 1-second
  *tick* abstraction so real-world waiting durations stay consistent across
  block-time changes.
- **Clarifying what protects what:** Publishing an *unrevealed* commitment
  establishes historical priority for future migration without restricting
  normal spending today. Actual replacement of legacy spending authority takes
  effect only after Step 7 activates and a migration reveal is confirmed (or
  when a broken scheme is explicitly deprecated).
- **Open design questions deferred to the technical CHIP:** Exact migration
  database accounting, anti-bloat burn parameters, tick-normalized
  waiting-period durations, whether sufficiently early pre-quantum commitments
  should qualify for shortened delays, and whether the transaction extension
  format should be factored into a standalone companion CHIP.

### Long-Term Objective

#### Step 8: Establish Long-Term Cryptographic Agility

Once both native post-quantum signatures (Step 6) and existing-key migration
(Step 7, extended to support Step 6 schemes) are active, Bitcoin Cash gains a
repeatable framework for cryptographic longevity:

- Active wallets, exchanges, and applications transact using native PQ or
  hybrid signatures.
- Dormant holdings, multisigs, and existing contracts can transition safely
  without relying on compromised keys—including chaining aged intermediate
  recovery keys into active PQ keys (`old_pk -> staging_pk -> pq_pk`).
- Bounded multi-hop migration and an extensible signature registry allow
  Bitcoin Cash to retire or replace *any* future signature scheme if
  cryptanalysis ever weakens it—without requiring confiscation or a fresh
  crisis blueprint.

## How Advance Commitments Could Work (In Plain English)

Imagine that a future breakthrough makes it possible for someone else to forge
the digital signature currently protecting your savings. How could the network
tell the difference between someone who controlled the key *before* the
breakthrough and someone who cracked it *afterward*?

One proposed approach is to establish timestamped evidence in advance—like
placing a sealed, dated envelope on the blockchain. **Creating this commitment
does not move or lock up your coins.**

![How Advance Commitments Could Protect Existing Keys](assets/commit-reveal-timeline.png)

1. **Seal an envelope today:** Your wallet prepares a private instruction
   naming a fresh replacement key you control, signs it with your existing key
   to prove you own it today, and hashes it into a 32-byte digital fingerprint.
   It publishes that fingerprint in a tiny on-chain output (~600 satoshis).
   Your main balance never moves, and nobody can tell which key the fingerprint
   protects.
2. **Keep using your wallet normally:** While the commitment ages on-chain,
   your existing coins remain untouched. A future attacker who cracks your key
   can create a new envelope, but they cannot go back in time and publish it at
   an earlier block height than yours.
3. **Open the envelope when needed:** Under the proposed migration rules,
   opening an envelope registers the replacement instruction and starts a
   multi-month waiting period. Even if an attacker opens a competing claim
   first, alert services or wallets can notify you during the waiting period;
   opening your earlier envelope automatically supersedes theirs.
4. **Spend safely with the replacement key:** Once the waiting period
   completes, your original coins can be spent using the replacement key rather
   than relying on the compromised key. If your early envelope targeted a
   confidential intermediate key, you can chain it to whichever post-quantum
   scheme Bitcoin Cash has activated in the meantime.

> **Status:** This recovery process is a proposed consensus mechanism
> (`CHIP-2026-12_PQKM`), not currently enforced by the Bitcoin Cash network.
> Exact rules, monitoring tools, recovery requirements, and activation remain
> subject to technical review and ecosystem consensus.

## Decisions Needed Now vs. Later

Not every decision is on the same timeline. Separating decisions into three
horizons prevents debates over later consensus details from blocking immediate
progress:

### 1. Work That Can Proceed Immediately (No Blockers)

- Enforce single-use address practices across wallets and custodians (Step 1).
- Peer-review and independently audit pinned Script PQ vault contracts (Step 2).
- Design and prototype PQ vault integration for BCHN and other established
  wallets (Step 2).
- Continue independent research, implementation, and benchmarking for
  `CHIP-2026-06` and `CHIP-2026-12_PQKM` (Steps 6–7).

### 2. Decisions Needed Before Wallet Commitment Rollout (Steps 3–5)

- Directional ecosystem support for recognizing advance commitments in a future
  upgrade.
- Standardized commitment serialization, reserved disabled opcode byte, and
  validated hardware-wallet signing modes.
- Standardized hardened derivation and backup recovery formats, verified by
  cross-implementation restoration tests and published test vectors.
- Clear user-facing disclosure of fees, backup responsibilities, and dependence
  on future consensus rules.

### 3. Decisions Safely Deferred to Consensus Upgrades (Steps 6–8)

- Exact migration database architecture, undo semantics, and state-growth
  pricing.
- Tick-normalized waiting-period durations, contention reset windows, and
  whether early commitments receive reduced delays.
- Detached-witness / transaction extension format (and whether to factor it
  into a companion CHIP).
- Exact native PQ signature algorithms, verification cost weights, and
  activation order of Track B1 vs. Track B2.
- Whether and when to deprecate standalone `secp256k1` spending in the future.

## Security Reviews, Trust Boundaries, and Funding Priorities

To keep security expectations transparent and make community funding or audit
grants easy to scope, Track A separates review into two distinct layers:

- **Layer 1 — On-Chain Vault Contracts (Public Good):** The locking and
  unlocking Script templates are shared ecosystem infrastructure. Once a target
  contract specification is frozen, an **independent public-good security
  audit** of the contract bytecode and security model is the highest-leverage
  community funding target.
- **Layer 2 — Wallet and Signing Software:** Every wallet adds its own key
  derivation, storage, signing, and UI surface. Standalone open-source apps
  manage review of their own software stack, while **auditing and shipping a
  vetted vault integration inside established full-node and custodial wallets
  (starting with BCHN)** is the primary ecosystem milestone.

Recommended execution sequence for Step 2:
**Pin contract & wallet profile -> publish audit scope -> independent contract
audit -> integrate into BCHN & peer wallets -> audit wallet integration.**

## Normal Upgrades and Emergency Readiness

- **Default path (annual May upgrade cycle):** Under normal circumstances,
  proposed consensus upgrades (Steps 6 and 7) should follow Bitcoin Cash's
  predictable annual May upgrade schedule, ensuring thorough review, testing,
  and infrastructure lead time.
- **Emergency readiness (prepared for accelerated deployment):** Completing
  specifications, reference implementations, test vectors, and network testing
  well ahead of schedule gives stakeholders credible options if unexpected
  cryptographic developments ever justify accelerating the normal schedule.
  Preparedness does not select an emergency activation date today, nor does it
  bypass coordination across independent node operators, miners, wallets, and
  exchanges.

| Readiness Milestone | What It Demonstrates |
| --- | --- |
| Published specifications | Independent teams can build compatible software |
| Reviewed implementations | Consensus code exists before any crisis |
| Shared test vectors | Cross-implementation determinism is verified |
| Chipnet / testnet trials | Operational and performance impacts are measured |
| Wallet & recovery tooling | Holders have a working end-to-end upgrade path |
| Watchtower / alert design | Holders can detect and respond to migration claims |
| Stakeholder coordination | Exchanges, pools, and wallets know deployment steps |

## A Strategy That Works Across Different Futures

A sound roadmap should remain worthwhile even if timelines turn out very
different from current estimates:

| Possible Future | How This Roadmap Helps |
| --- | --- |
| Quantum computers remain impractical for decades | Single-use key hygiene, 1-minute blocks, audited vaults, and modular cryptography remain valuable without forcing premature disruption |
| Early quantum computers are slow (~10 min) and target exposed keys | Single-use addresses plus May 2027's 1-minute blocks protect routine spends, while Script PQ vaults secure treasuries and consensus migration matures calmly |
| Parallelized or fast quantum fleets advance sooner than expected | Audited PQ vaults, pre-aged commitments, and reviewed reference implementations provide immediate response options |
| A classical or AI breakthrough weakens elliptic curves first | The exact same vault, native signature, and migration infrastructure applies directly |
| An adopted PQ algorithm is later weakened | Modular vaults, an extensible signature registry, and multi-hop migration allow replacing it cleanly |

## How Stakeholders Can Contribute

- **Exchanges, Mining Pools, and Custodians:** Enforce single-use addresses and
  split concentrated balances across distinct keys (Step 1); evaluate Script PQ
  vaults and publish operational requirements for full-node wallet support
  (Step 2).
- **Node Maintainers (BCHN, Knuth, peers):** Collaborate on vetted PQ vault
  integration in node wallets (Step 2), coordinate `OP_CRYPTOCOMMIT` opcode
  reservation (Step 3), review Track B1/B2 proposals, and share readiness
  feedback.
- **Wallet and Hardware-Signer Developers:** Enforce single-use keys (Step 1),
  co-author and test the Step 3–4 commitment and recovery standards across real
  devices, and prepare opt-in Step 5 tooling.
- **Security Researchers and Community Funders:** Peer-review vault specs and
  CHIPs, help scope independent contract audits, and coordinate bounties or
  crowdfunding mapped directly to the Live Progress Tracker.

## Scope and Non-Goals

This roadmap is **informational**. It does **not**:

- Modify Bitcoin Cash consensus rules.
- Select a permanent post-quantum signature algorithm.
- Approve a specific key-migration database or transaction extension format.
- Set a date for disabling or deprecating `secp256k1`.
- Authorize freezing, reassigning, or confiscating user funds.
- Commit any stakeholder to an emergency hard fork.

Every consensus proposal referenced in this document remains subject to Bitcoin
Cash's standard research, peer review, implementation, testing, and stakeholder
evaluation process.

## Stakeholder Statements

Organizations, node teams, wallet maintainers, exchanges, miners, and
independent researchers are invited to publish statements regarding this
roadmap. Support for the strategic direction is explicitly independent of
endorsement of any individual technical CHIP.

*Suggested alignment statement template:*

> "We support proactive preparation of the Bitcoin Cash ecosystem for future
> cryptographic threats, including improved wallet practices, independent
> security review of post-quantum custody solutions, native post-quantum
> signature research, and migration strategies for existing holdings. This
> statement does not constitute advance approval of any specific consensus
> proposal or activation schedule."

| Stakeholder Group | Status | Planned Focus / Contribution | Published Statement |
| --- | --- | --- | --- |
| Node implementations | Seeking feedback | Vault integration, opcode coordination, Track B review | *Pending* |
| Wallet & hardware teams | Seeking feedback | Single-use keys, Steps 3–4 recovery testing | *Pending* |
| Exchanges & custodians | Seeking feedback | Single-use migration, custody requirements | *Pending* |
| Mining pools | Seeking feedback | Operational & emergency-readiness feedback | *Pending* |
| Security researchers | Seeking feedback | Contract review, audit scoping, CHIP critique | *Pending* |

## References

- Babbush, R., et al. (2026).
  [Securing Elliptic Curve Cryptocurrencies against Quantum Vulnerabilities: Resource Estimates and Mitigations](https://quantumai.google/static/site-assets/downloads/cryptocurrency-whitepaper.pdf)
  (Google Quantum AI).
- Khattar, T., Zalcman, A., Ekerå, M., Babbush, R., & Gidney, C. (2026-12-08).
  [Quantum attacks on elliptic curve cryptography within the block times of most cryptocurrencies](https://arxiv.org/abs/2612.13694)
  (`arXiv:2612.13694`, Google Quantum AI / KTH).
- Coinbase (2026-12-10).
  [Coinbase's product readiness for post quantum and other cryptography updates](https://www.coinbase.com/blog/coinbases-product-readiness-for-post-quantum-and-other-cryptography-updates).
- bitcoincashautist (2025–2026).
  [CHIP-2025-03: Faster Blocks for Bitcoin Cash](https://gitlab.com/0353F40E/fablous)
  (Accepted — Mainnet activation May 15, 2027).
- bitcoincashautist & mainnet_pat (2026).
  [Universal Post-Quantum Vault Architecture and SLH-DSA-SHA2-128s Verifier in Bitcoin Cash Script](https://bitcoincashresearch.org/t/universal-hybrid-post-quantum-wrapper-and-slh-dsa-sha2-128s-verifier-in-bitcoin-cash-script/2745)
  (`rev7.0` specification freeze, pending external verification) and
  [PQVault](https://pqvault.cash) (`rev3.0` live on mainnet).
- Dreyzehner, J. (2025).
  [Quantumroot: Quantum-Secure Vaults for Bitcoin Cash](https://blog.bitjson.com/quantumroot/)
  (developer preview).
- Dreyzehner, J. (2024–2025).
  [CHIP-2024-12: Pay to Script (P2S)](https://bitcoincashresearch.org/t/chip-2024-12-p2s-pay-to-script/1451)
  (Active May 2026).
- mainnet_pat & bitcoincashautist (2026).
  [CHIP-2026-06: Post-Quantum and Hybrid Signatures](https://bitcoincashresearch.org/t/chip-2026-06-post-quantum-and-hybrid-signatures/1864)
  (Draft).
- bitcoincashautist (2026).
  [CHIP-2026-12_PQKM: Post-Quantum Key Migration (PQKM) for Bitcoin Cash](https://bitcoincashresearch.org/t/chip-2026-12-post-quantum-key-migration-pqkm-for-bitcoin-cash-bch/2732)
  (Draft).
- conduition, Heilman, E., Nick, J., et al. (2026).
  [SHRINCS: Shrunken SPHINCS Draft BIP](https://github.com/SHRINCS/shrincs-bip).

## Changelog

- **v0.6 (Draft) — 2026-12-15**
    - Rewritten as `CHIP-2026-12_PQR` for broader ecosystem accessibility and
      strategic neutrality as an independent meta-CHIP.
    - Added *Why Prepare Now — and Why Bitcoin Cash Is Well Positioned*, the
      three-defense overview, a scenario resilience matrix, *Scope and
      Non-Goals*, a measurable emergency-readiness checklist, a three-horizon
      decision boundary, and a *Stakeholder Statements* register with a
      suggested endorsement template.
    - Integrated May 2027's accepted 1-minute target block time upgrade
      (`CHIP-2025-03`) into BCH's structural advantages, Step 1 in-flight
      exposure analysis, Step 7 tick-compatible waiting windows, and the
      scenario matrix.
    - Swapped Steps 6 and 7 so Track B1 (`CHIP-2026-06`) is Step 6 (left) and
      Track B2 (`CHIP-2026-12_PQKM`) is Step 7 (right) for clean left-to-right
      flow.
    - Updated Step 2 references to `rev7.0` (spec freeze, pending external
      verification) alongside `PQVault` (`rev3.0`) and `Quantumroot` (developer
      preview); refined recovery profiles (Step 4) and aligned Step 7 with
      `CHIP-2026-12_PQKM` v0.3 (moving early-commit fast-track options into
      open design questions).
    - Simplified both visual diagrams for non-technical and mobile readability.
- **v0.5 (Draft) — 2026-12-11**
    - Initial 8-step two-track roadmap, live progress tracker, and diagrams.

## Copyright

This document is placed in the public domain / MIT-0.
