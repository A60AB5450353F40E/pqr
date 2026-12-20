# CHIP-2026-12_PQR: Bitcoin Cash Post-Quantum Readiness Roadmap

        Title: CHIP-2026-12_PQR: Bitcoin Cash Post-Quantum Readiness Roadmap
        First Submission Date: 2026-12-16
        Last Reviewed: 2026-12-19
        Owners: bitcoincashautist (ac-A60AB5450353F40E)
        Type: Informational
        Layers: Consensus, Applications, Wallet Standards
        Version: 1.1.1
        Status: Draft

## Summary

Bitcoin Cash (BCH) should prepare deliberately for a future in which the
digital signatures based on the `secp256k1` elliptic curve may no longer be
reliable.

There is no publicly demonstrated quantum computer capable of breaking Bitcoin
Cash's current cryptography today. However, upgrading wallets, custodial
infrastructure, long-term savings, and smart contracts takes time—and some
protective steps become more valuable the earlier they begin.

**The goal is preparation, not panic.** Bitcoin Cash does not need to predict
when a cryptographic breakthrough will arrive; it needs a strategy that remains
useful regardless of when it arrives.

> **Preserve the coins. Replace the cryptography. Give original holders every
> possible advantage.**

Thanks to Bitcoin Cash's May 2025 and May 2026 virtual machine upgrades—and its
accepted May 2027 upgrade to a 1-minute target block interval
(`CHIP-2025-03`)—BCH can strengthen defenses immediately while developing
future network upgrades calmly. This roadmap organizes ecosystem preparation
around four complementary objectives:

- **Reduce exposure today:** Encourage safer wallet practices that keep public
  keys hidden at rest, reinforced by May 2027's shorter target block interval.
- **Make post-quantum custody available today:** Audit, verify cross-wallet
  recovery, and integrate Script-based post-quantum vaults into established
  wallets and custody infrastructure.
- **Prepare existing coins and contracts for future migration:** Align around a
  commit–reveal–delay–challenge migration strategy and standardize recoverable
  advance commitments so holders can establish timestamped priority without
  moving their funds.
- **Prepare the protocol for long-term adaptability:** Develop native
  post-quantum signature support and existing-key migration rules through
  independently reviewed network upgrades, followed by broad ecosystem
  adoption.

**Independent progress is a design principle of this roadmap.** Disagreement
over a future consensus implementation, signature algorithm, or activation
schedule should not prevent useful work from proceeding in other areas.

**Endorsing this roadmap expresses support for its strategic direction,
including advance commitments and a commit–reveal–delay–challenge migration
strategy in which earlier valid commitments take priority.** It does not
constitute advance approval of any specific technical implementation,
transaction format, cryptographic algorithm, consensus parameter, or activation
schedule.

> **Call for stakeholder feedback:** This roadmap seeks public statements of
> strategic alignment from node implementations, miners, exchanges, custodians,
> wallet developers, researchers, businesses, and other Bitcoin Cash
> participants.
>
> **Quick links:** [Guidance for BCH holders](#what-does-this-mean-for-ordinary-bch-holders)
> · [Dormant-supply economics](#economic-realities-of-dormant-holdings)
> · [Roadmap overview](#roadmap-overview) · [Live progress tracker](#live-progress-tracker)
> · [Measuring adoption](#measuring-adoption-without-dedicated-pq-address-types)
> · [What endorsement means](#scope-of-strategic-agreement-and-decision-horizons)
> · [How to contribute](#how-stakeholders-can-contribute) · [Stakeholder statements](#stakeholder-statements)

## Preserving the Principles of Bitcoin Cash

> "What is needed is an electronic payment system based on cryptographic proof
> instead of trust, allowing any two willing parties to transact directly with
> each other without the need for a trusted third party."
>
> — Satoshi Nakamoto, [*Bitcoin: A Peer-to-Peer Electronic Cash System*](https://bitcoin.org/bitcoin.pdf),
> Section 1, Introduction (2008)

Bitcoin Cash continues the project described in the original Bitcoin
whitepaper. Preparing for a cryptographic transition is therefore not only a
technical challenge, but also a question of preserving the fundamental
properties of that peer-to-peer electronic cash system.

**Cryptographic algorithms are replaceable. The principle of cryptographic
proof instead of trust is not.** The cryptography serves the cash system; the
cash system does not exist to preserve any particular cryptographic algorithm.

A future cryptographic breakthrough may allow someone to independently derive a
private key previously known only to its original holder. Once that becomes
possible, possession of the key alone may no longer distinguish the original
holder from someone who obtained it afterward.

Bitcoin Cash consensus cannot determine a person's identity, intentions, legal
ownership, or whether apparently dormant coins have been abandoned—nor should
the network assume the authority to make such determinations. This roadmap
therefore adopts five guiding principles:

- **Preserve cryptographic authorization:** Spending authority must continue to
  be established through cryptographic proofs, not identity verification,
  administrative discretion, or permission from third parties.
- **Maximize the original holder's advantage:** Holders should have every
  practical opportunity to establish evidence of prior key control, prepare
  replacement keys, and supersede competing migration claims.
- **Preserve recovery opportunities:** Long-term savings, inheritance
  arrangements, and dormant holdings should not become permanently inaccessible
  merely because their holders missed a migration deadline.
- **Reject protocol-directed confiscation:** The network has no legitimate
  mandate to permanently freeze, burn, seize, or redistribute existing holdings
  on the assumption that they are lost or abandoned.
- **Keep the system permissionless:** Migration must not depend on trusted
  custodians, identity registries, administrative approval, or subjective
  adjudication.

Retiring an unreliable signature algorithm is distinct from permanently
retiring the coins it protects. If a future network upgrade must restrict a
compromised signature scheme, those restrictions should be paired with
practical, permissionless migration and recovery mechanisms rather than
permanently extinguishing the ability to spend affected holdings.

**Additional cryptographic evidence should expand the recovery options available
to holders, not eliminate existing recovery options for those unable to provide
it.**

These principles cannot guarantee that every original holder will retain
control of their funds following a cryptographic breakthrough. They establish
the objective of giving original holders the greatest practical advantage while
preserving Bitcoin Cash as a permissionless, peer-to-peer electronic cash
system.

## Why Commit–Reveal–Delay–Challenge?

Bitcoin's original architecture combines two foundational capabilities:
**digital signatures** establish cryptographic authorization, and a
**proof-of-work distributed timestamp server** establishes the chronological
order of events. Bitcoin originally used this combination to resolve competing
transaction histories without a trusted third party. A similar principle can be
applied to competing migration claims.

A cryptographic breakthrough may weaken the exclusivity of digital
signatures, but it does not eliminate the network's ability to establish an
objectively verifiable history. A migration strategy consistent with Bitcoin
Cash's principles must preserve permissionless cryptographic authorization,
distinguish prior control wherever possible, avoid trusted registries, and
preserve recovery opportunities for dormant holders.

This roadmap therefore adopts **Commit–Reveal–Delay–Challenge** as the
preferred strategy for existing-key migration:

1. **Commit:** A holder privately prepares a signed migration instruction
   naming a replacement key and records its digital fingerprint on the
   blockchain.
2. **Reveal:** When migration is needed, the holder publishes the instruction
   and proves it matches the earlier on-chain commitment.
3. **Delay:** A waiting period provides time for holders to detect and respond
   to competing migration claims.
4. **Challenge:** An earlier valid commitment takes priority over a later
   competing commitment.

This approach draws directly on Bitcoin's timestamping foundation and creates a
durable **cryptographic and economic asymmetry** in favor of original holders:

| Advantage | Original Key Holder | Third Party After a Breakthrough |
| --- | --- | --- |
| Existing private key | Already possesses it | Must independently derive it |
| Pre-breakthrough commitment | Can create one cheaply once the standard is available | Cannot create a valid one before obtaining the key |
| Historical priority | May hold priority established years earlier | Cannot backdate a newly created commitment |
| Post-breakthrough reaction | Can commit immediately upon reacting | Must first expend compute to recover the key |
| Concealed public keys | Already holds wallet material | May not know the underlying public key |
| Wallet seed provenance (where applicable) | May possess additional cryptographic secrets proving key derivation | Recovering an individual private key does not reveal the original wallet seed |

Crucially, **Q-day is not necessarily a universal deadline, and consensus never
needs to declare when Q-day occurred.** Even after a breakthrough, original
holders who have not yet prepared retain a computational cost advantage: they
already possess their private keys. Provided they act before a competing party
establishes an earlier commitment, they may still secure migration priority.
Consensus never has to judge subjectively whether a commitment was made "before
quantum computers existed"; it only asks an objective, deterministic question:
*which valid commitment came first?*

### No Migration Deadline — Indefinite Permissionless Recovery

The opportunity to migrate should remain open indefinitely. Holders should not
be required to migrate by an arbitrary calendar date, nor should the passage of
time alone extinguish the ability to exercise cryptographic spending authority.

A holder returning years or decades after a cryptographic breakthrough should
retain the opportunity to initiate migration of any remaining eligible
holdings, establish commitment priority, or exercise an earlier valid
commitment.

Individual migration claims may be subject to finite waiting and challenge
periods. These periods protect opportunities to present competing cryptographic
evidence; they are not universal deadlines for participation in the monetary
system. Earlier commitments may continue to protect remaining unspent holdings,
but cannot reverse completed spends.

The network cannot determine how a private key was obtained. If no earlier
valid commitment is presented and all applicable migration requirements are
satisfied, consensus evaluates the available cryptographic evidence without
attempting to establish the claimant's identity or circumstances. Even when
competing commitments exist, consensus evaluates only chronological priority—it
cannot distinguish an original holder from a third party, multiple commitments
by the same holder, classical compromise, or competing post-breakthrough
claimants.

In the case of genuinely abandoned holdings, independent recovery may
eventually be regarded as a form of *digital salvage*, analogous to historical
concepts of abandoned-property recovery and discussed in [Babbush et al. (2026), Section VIII.C.2](https://quantumai.google/static/site-assets/downloads/cryptocurrency-whitepaper.pdf).
Whether a particular recovery constitutes legitimate salvage is a matter
outside the scope of Bitcoin Cash consensus. Neither prolonged inactivity nor
an uncontested migration establishes legal abandonment.

Bitcoin Cash should neither create special privileges for salvagers nor assume
the authority to prevent otherwise valid cryptographic claims on the basis of
presumed ownership.

**No keys, no claim. No administrative exceptions. No expiration of the
opportunity to prove control.**

### Economic Realities of Dormant Holdings

Rejecting protocol-directed confiscation does not imply that millions of
dormant coins—including Satoshi-era holdings—would hit the market
instantaneously following a cryptographic breakthrough. While challenge windows
exist strictly to protect original holders' right to detect and supersede
competing claims—not to manage market price—several physical, economic, and
protocol realities naturally bound supply shock:

- **Non-zero recovery cost and serial compute bottlenecks ("quantum remining"):**
  A cryptographically relevant quantum computer does not derive millions of
  keys simultaneously at zero cost. Each exposed key requires dedicated compute
  time and capital expenditure (without contributing to proof-of-work security),
  naturally staggering any recovery over time.
- **Economic self-interest:** An actor expending substantial compute to recover
  keys carries an effective acquisition cost basis and faces ordinary market
  incentives to liquidate or spend gradually into demand rather than collapsing
  liquidity in a single event.
- **Incidental staggering from dispute windows:** Age-sensitive or
  age-proportional challenge windows (for example, scaling dispute time with
  UTXO dormancy up to a cap, subject to technical review in Step 7) give
  long-dormant cold-storage holders realistic detection time—and incidentally
  spread out the eligibility of ancient holdings without turning market
  intervention into a consensus mandate.
- **Historical supply-absorption precedent:** Bitcoin Cash has already absorbed
  larger zero-cost-basis supply redistributions than Satoshi-era holdings—from
  the 2017 fork onward, including a late-2018 redistribution wave of roughly
  2.3 million BCH—while continuing to operate uninterrupted.

Establishing this framework calmly ahead of time gives holders and markets a
clear, predictable status quo instead of leaving dormant-supply anxiety
unresolved until a crisis occurs.

### Prior Work and Independent Convergence

This strategy builds on earlier research and practical experimentation:

- **2018 — Commit–Delay–Reveal:** [Stewart et al.](https://eprint.iacr.org/2018/213)
  proposed using advance commitments and delayed disclosure to transition
  Bitcoin holdings to quantum-resistant cryptography.
- **2023 — Bitcoin Cash Script demonstration:** [*Quantum-resistant One-time-use Lock*](https://bitcoincashresearch.org/t/quantum-resistant-one-time-use-lock/1197)
  demonstrated a pure-Script commit–delay–reveal construction using existing
  Bitcoin Cash smart-contract capabilities.
- **April 2026 — Challenge-based migration:** [*Quantum-Resistant Bitcoin Cash: A Challenge-Based Transition Protocol*](https://bitcoincashresearch.org/t/quantum-resistant-bitcoin-cash-a-challenge-based-transition-protocol/1804)
  extended the concept with a challenge period during which earlier commitments
  can supersede later competing claims.
- **December 2026 — Candidate consensus research:** [CHIP-2026-12_PQKM](https://gitlab.com/0353F40E/pqkm)
  ([discussion](https://bitcoincashresearch.org/t/chip-2026-12-pqkm-post-quantum-key-migration-for-bitcoin-cash/2732),
  Active Research) develops this strategy into a candidate consensus-level key
  migration mechanism with signature-authenticated advance commitments.

Independently, David Chaum's [Q-Proof](https://github.com/timechainimmortality/q-proof)
explores a related approach for Bitcoin (BTC), timestamping commitments to
post-quantum shadow keys without modifying network consensus. Participating
wallets check additional cryptographic evidence and flag spends lacking the
corresponding shadow signature under a voluntary standing convention (where
multiple valid commitments settled before a receiver's chosen Q-Day are treated
equally). Both approaches recognize the value of establishing timestamped
cryptographic evidence in advance; this roadmap proposes bringing deterministic
priority for earlier valid commitments into consensus so migration enforcement
does not depend on optional wallet flagging or agreeing on an official Q-Day
cutoff.

At the protocol-engineering level, this migration model also converges familiar
Bitcoin Cash design patterns: multi-hop key-attestation chains (akin to
`authchains`), identity-keyed state indexing (informed by CashTokens design
experience), detached supplementary witnesses (preserving immutable `secp256k1`
contracts without breaking introspection), and generalized transaction-format
evolution (adjacent to `PMv3` and `TXv5` research), while leaving exact
consensus data structures to independent Step 7 review.

## Why Prepare Now — and Why Bitcoin Cash Is Well Positioned

Across the digital-asset industry, custodians, wallet developers, and protocol
teams are accelerating cryptographic readiness—both for future
Cryptographically Relevant Quantum Computers (CRQCs) and as prudent defense
against unexpected classical cryptanalytic advances.

This preparation is increasingly reflected in institutional funding and
operational decisions. In July 2026, nine financial institutions and Bitcoin
companies—including BlackRock, Fidelity Digital Assets, Coinbase, Block,
Blockstream, and Strategy—launched the
[Bitcoin Security Consortium](https://www.strategy.com/press/leading-financial-institutions-bitcoin-companies-launch-the-bitcoin-security-consortium_07-23-2026),
backed by aggregate pledges of **USD 15 million over three years** toward
Bitcoin's long-term security, including post-quantum research, with members
independently directing funding without directing protocol development.

Bitcoin Cash enters this transition with major structural advantages already
deployed or accepted for activation:

| Network Upgrade | Original Purpose | Post-Quantum Readiness Benefit |
| --- | --- | --- |
| May 2025 (VM Limits & BigInt) | More capable, efficient programmable contracts | Enables complex cryptographic verification in Script |
| May 2026 (Loops, Functions, Bitwise, P2S) | Expressive contract development and compact outputs | Enables practical pure-Script PQ vaults, native 128-bit PQ STARK verifiers, and compact bare P2S advance commitments (e.g., 50B SHA-384) |
| May 2027 (`CHIP-2025-03`, Accepted) | Faster confirmations and smoother UX (1-min target interval) | Substantially narrows the in-flight public-key exposure window |

These capabilities illustrate the value of Bitcoin Cash's incremental,
general-purpose upgrade strategy. Improvements originally built for
programmable contracts, scalability, and faster payments now provide much of
the foundation needed for post-quantum readiness:

- **Application-layer PQ custody works today:** Teams can build, audit, test
  cross-wallet recovery for, and operate real post-quantum vaults on mainnet
  without waiting for a network upgrade—and replace unsuccessful designs at the
  application layer before locking permanent algorithms into consensus.
  **Application-level innovation today buys time for careful consensus
  engineering tomorrow.**
- **1-minute target blocks activate in May 2027:** Already live on `chipnet`
  and scheduled for May 15, 2027 mainnet activation, [CHIP-2025-03](https://gitlab.com/0353F40E/fablous)
  cuts BCH's target block interval from 10 minutes to 1 minute, giving single-use
  hashed addresses meaningful extra transition margin.

At the same time, one part of legacy defense cannot wait forever: **on-chain
timestamp age cannot be backdated.** Aligning early on a recoverable commitment
standard lets dormant and cold-storage holders start aging evidence of prior
key control well ahead of any crisis.

## What Does This Mean for Ordinary BCH Holders?

This roadmap does **not** require ordinary holders to move their coins or
replace their wallets today.

Sensible precautions right now:

- Use a fresh receiving address whenever practical (avoid address reuse).
- Maintain secure, tested backups of your wallet recovery phrase.
- Keep wallet software updated through trusted distribution channels.
- Follow announcements from your wallet provider regarding future post-quantum
  features.
- **Never** enter an existing recovery phrase into unfamiliar websites or tools
  claiming to offer urgent "quantum protection."

Script-based post-quantum vaults are an emerging capability; holders should
evaluate the maturity, independent security review, and recovery tooling of any
vault before relying on it for substantial savings. The advance commitment and
existing-key migration standards described below are still under development.

## Three Complementary Defenses (and One Long-Term Goal)

Different holdings face different risks. Rather than relying on one mechanism,
this roadmap coordinates three complementary defenses toward one overarching
goal:

| Defense | Purpose | Who Benefits | Current Status |
| --- | --- | --- | --- |
| Reduce exposure | Keep keys hidden at rest; narrow in-flight spend window | Ordinary wallet users and custodians | Available today; strengthened by May 2027 1-min blocks |
| Protect active holdings | Use post-quantum or hybrid signature vaults | Active users, exchanges, businesses, treasuries | Demonstrated on mainnet; audits, interop, and wallet integration needed |
| Protect existing holdings | Prepare a permissionless recovery path for older keys and contracts | Cold storage, dormant holders, multisigs, covenants | Proposed standards and future network upgrades |

**Overarching goal — Ecosystem adoption and long-term cryptographic agility:**
Ensure Bitcoin Cash can adopt stronger signatures, replace aging cryptography,
and migrate existing holdings again in the future without needing a new crisis
strategy every time.

## Roadmap Overview

The roadmap separates immediate work requiring **no new consensus upgrade**
(Track A: Steps 1–5) from **two independent parallel consensus tracks** (Track
B: Steps 6 and 7, which can be reviewed and activated in either order),
converging on ecosystem adoption and long-term cryptographic agility (Step 8).

![Bitcoin Cash Post-Quantum Readiness Roadmap](assets/pq-roadmap.png)

## Live Progress Tracker

*Last reviewed: 2026-12-19.*

Rather than collapsing progress into a single label, this tracker separates
**implementation**, **independent review**, and **deployment / next
deliverable**:

| Step | Milestone | Specification / Implementation | Independent Review | Deployment / Next Verifiable Deliverable |
| --- | --- | --- | --- | --- |
| 1 | Improved Wallet Practices (Single-Use Keys & Balance Splitting) | Available (boosted by accepted May '27 `CHIP-2025-03`) | Established practice | Adoption underway (e.g., Coinbase BCH rollout Dec 2026–Feb 2027); publish concise wallet & custodian guidance |
| 2a | Script PQ Vaults & PQ STARKs (`pqcash` `rev7.0`/`rev7.1.1`, `PQVault`, `Quantumroot`, `Verifier.cash`) | Mainnet demonstrations (`rev7.0` frozen + `rev7.1.1` SHRINCS verified; `PQVault` `rev3.0` live; `Quantumroot` experimental in OPTN Wallet; 128-bit STARKs on BCHN v29.1.0) | Lean 4 / Z3 formal verification (`PQVault`, `Verifier.cash`); external audits & `R1`–`R6` review pending | Independent audit of pinned vault & STARK specs + cross-wallet recovery demo across two independent implementations |
| 2b | Established Wallet & Full-Node Vault Support | Proposed | Pending | Maintainer-reviewed integration design for BCHN and peer custody software |
| 3 | Minimal Advance Commitment Standard | Proposed | Pending | Spin off standalone commitment spec & test vectors from candidate `CHIP-2026-12_PQKM` + stakeholder sign-off in principle |
| 4 | Reliable Long-Term Recovery Standard | Proposed | Pending | Hardened HD derivation & encrypted backup spec + cross-wallet restoration tests |
| 5 | Optional Wallet-Assisted Advance Commitments | Pending Steps 3–4 (`P2S` live today) | Pending | Opt-in wallet prototype validated against Step 3–4 vectors and restoration tests |
| 6a | Signature Hash Introspection (`CHIP-2026-06_OSH`, `OP_SIGHASH`) | Proposed CHIP + prototype BCHN MR `!2119` (targeting May 2028) | Ongoing discussion | Finalize cost accounting & align for May 2028 (shrinks Script vaults and completes `OP_CHECKSIG == OP_SIGHASH + OP_CHECKDATASIG`) |
| 6b | Native Post-Quantum & Generic Signatures (`CHIP-2026-06_GS`) | Draft CHIP | Ongoing discussion | Reviewed reference implementation, benchmarks, and verification weights |
| 7 | Existing-Key Migration (candidate: `CHIP-2026-12_PQKM`) | Active Research (v0.4 WIP; not yet a Draft CHIP) | Ongoing discussion | Finalize Phase 1 commitment contract (`SC-1`–`SC-10`), formalize state machine & `outer_version = 5` envelope, reference implementation, and benchmarks |
| 8 | Ecosystem Adoption & Long-Term Cryptographic Agility | Target state | Pending | Broad wallet, exchange, hardware, and contract adoption across Steps 6 + 7 |

## The Eight Milestones

### Track A: No New Network Upgrade Required (Start Today)

#### Step 1: Improve Existing Wallet Practices

Avoiding address reuse is the fastest, lowest-cost baseline mitigation.
Standard Bitcoin Cash addresses (`P2PKH`, `P2SH20`, `P2SH32`) keep public keys
hidden behind cryptographic hashes until an output is spent.

- **Single-use addresses and faster blocks complement each other:** There are
  two distinct periods of public-key exposure—while coins sit at rest in a
  wallet, and while a spending transaction waits in the mempool for
  confirmation. Using fresh keys keeps public keys hidden at rest (assuming no
  off-chain disclosure), and spreading large balances across distinct keys
  reduces the attractiveness of individual targets (subject to normal
  operational, privacy, and consolidation-fee trade-offs).
- **Emerging industry baseline:** Major custodians are already deploying single-use
  key architectures—for example, [Coinbase announced](https://www.coinbase.com/blog/coinbases-product-readiness-for-post-quantum-and-other-cryptography-updates)
  on December 10, 2026 that it is migrating UTXO cold storage, including **BCH
  starting December 14, 2026**, toward single-use keys by February 28, 2027
  (explicitly distinguishing hash-at-rest *resistance* from full post-quantum
  cryptography).
- **Shorter confirmation exposure coming in May 2027 (`CHIP-2025-03`):**
  Bitcoin Cash's accepted [May 2027 Faster Blocks upgrade](https://gitlab.com/0353F40E/fablous)
  reduces the target block interval from 10 minutes to 1 minute—a tenfold
  reduction in expected time to the next block (under modeled steady-state
  mining conditions, half of next-block intervals fall under 42 seconds and 95%
  under 3 minutes). Recent hypothetical resource estimates put single-machine
  `secp256k1` key recovery on a first-generation fast-clock quantum computer at
  roughly 9–12 minutes ([Babbush et al., 2026](https://quantumai.google/static/site-assets/downloads/cryptocurrency-whitepaper.pdf)),
  comparable to the traditional 10-minute target interval, whereas more
  resource-intensive parallel quantum architectures could eventually compress
  recovery to ~21 seconds ([Khattar et al., Dec 2026](https://arxiv.org/abs/2612.13694)).
- **Recognize the limits:** Faster blocks buy meaningful transition margin, but
  they do not replace post-quantum cryptography. Hash-at-rest protection never
  covers already-exposed keys (reused addresses, P2PK, exposed multisigs or
  covenants), and a 1-minute target is an average rather than a guaranteed
  ceiling. Steps 2–8 address these remaining risks.

#### Step 2: Script Post-Quantum Vaults and Established Wallet Support

Because Bitcoin Cash's existing VM supports post-quantum signature verification
in pure Script, active holders and treasuries do not need to wait for a network
upgrade to begin testing and adopting post-quantum custody.

| Project | Contribution | Current Maturity |
| --- | --- | --- |
| [Universal PQ Vault Architecture](https://bitcoincashresearch.org/t/universal-post-quantum-vault-architecture-and-slh-dsa-sha2-128s-verifier-in-bitcoin-cash-script/2745) ([`pqcash`](https://gitlab.com/0353F40E/pqcash)) | Modular Script PQ vault profiles (`SLH-DSA-SHA2-128s`, hybrid, escape, MMR multisig) with aligned `CHIP-2026-06_GS` key tags | `rev7.0` specification freeze (all 7 paths live on mainnet) + experimental `rev7.1.1` SHRINCS (`0xf1`/`0xf2`) plug-ins verified across 9 mainnet paths; pending external audit |
| [PQVault](https://pqvault.cash) | Non-custodial web wallet deploying the `rev3.0` hybrid + escape wrapper | Live mainnet application (with Lean 4 / Z3 / BCHN differential testing) |
| [Quantumroot](https://blog.bitjson.com/quantumroot/) | Alternative CashToken-delegated LM-OTS vault with cross-address aggregation | Available as an [experimental feature](https://github.com/OPTNLabs/OPTNWallet/commit/02a63131125e5e422e093792954e54d41e85b05e) in [OPTN Wallet](https://www.optnlabs.com/wallet); external audit pending |
| [Verifier.cash](https://www.verifier.cash/) ([BCR thread](https://bitcoincashresearch.org/t/on-chain-stark-zkvm-verifiers-for-bch-verifier-cash/2841)) | Pure-Script 128-bit post-quantum STARK & zkVM verifiers (`35.6 KB` Universal zkVM, `35.9 KB` WHIR private spend, `75.3 KB` Plonky3, `89.2 KB` BLAKE3+SHA-256) | Verified on unmodified BCHN v29.1.0 default mainnet relay rules; 100% Lean 4 bytecode certification for sub-36 KB leaders (`R1`–`R6` open human review underway) |
| Established wallet & node integration | Turnkey custody inside widely trusted software (starting with BCHN) | Proposed (top Track A priority) |

Modular Script wrappers also allow evaluating additional signature schemes
(such as LMS, FN-DSA, or [SHRINCS](https://github.com/SHRINCS/shrincs-bip)—already
demonstrated live on mainnet in `rev7.1.1`), subject to appropriate security
review, without changing consensus rules.

**Two key credibility milestones for Step 2:**

1. **Established custody software:** Standalone web apps demonstrate technical
   feasibility, but exchanges, mining pools, and institutions rely on
   established custody infrastructure. Independently auditing and delivering a
   vetted PQ P2SH vault profile inside established wallet and full-node
   software—with **BCHN integration as an initial priority**—is the top Track A
   deliverable.
2. **Cross-wallet interoperability and recovery:** Demonstrating that funds
   received in one independently developed wallet implementation can be
   recovered and spent using a second independent implementation of the same
   pinned vault profile gives long-term savers confidence that their custody
   does not depend on any single app surviving for decades.

#### Step 3: Standardize a Minimal Advance Commitment Format

Active holders can move funds into Step 2 vaults, but dormant cold storage,
air-gapped backups, tax-sensitive holdings, multisigs, and immutable contracts
with exposed keys need a way to prepare without moving coins today.

Bitcoin Cash's existing bare Pay-to-Script (P2S) rules ([CHIP-2024-12](https://bitcoincashresearch.org/t/chip-2024-12-p2s-pay-to-script/1451))
already allow placing a compact commitment in a bare P2S locking script
(e.g., a 48-byte SHA-384 digest in a 50-byte output, ~621 sats dust in
`CHIP-2026-12_PQKM`) on-chain. Initial standardization requires agreement on
two items (to be spun off from candidate solution
[CHIP-2026-12_PQKM](https://gitlab.com/0353F40E/pqkm) into a short dedicated
specification):

1. **Social commitment before cryptographic commitment:** Before encouraging
   widespread publication of advance commitments, this roadmap seeks explicit
   stakeholder support for the principle that a finalized, independently
   reviewed commitment standard should be honored by future migration rules.
   Such statements cannot bind future consensus, but broad public alignment
   gives wallets, hardware signers, custodians, and holders a credible basis
   for early preparation.
2. **Minimal commitment format:** Coordinate one reserved disabled opcode byte
   (`OP_CRYPTOCOMMIT`) and a compact commitment template linking an exposed key
   to the cryptographic hash (e.g., SHA-384 in `CHIP-2026-12_PQKM` so early
   commitments avoid becoming a 256-bit bottleneck) of a fresh intermediate
   recovery key, plus hardware-wallet signing modes validated against real
   devices.

**Cross-chain interoperability opportunity:** Related projects such as David
Chaum's [Q-Proof](https://github.com/timechainimmortality/q-proof) provide
useful open-source work on `Sign Message` and hardware-wallet compatibility.
Compatible commitment formats and optional re-anchoring of commitments across
BTC and BCH—particularly for holders of pre-fork keys—should be investigated to
broaden participation, subject to explicit user authorization, independent
security review, and preservation of Bitcoin Cash's consensus independence.

Using a fresh, confidential `secp256k1` intermediate recovery key ("staging
key") means **no agreement on post-quantum algorithms is required today**.
Because the replacement key stays hidden behind a cryptographic hash, it can
later chain to whichever post-quantum scheme activates in Step 6.

#### Step 4: Make Long-Term Recovery Simple and Reliable

An advance commitment is only useful if its owner can recover it years or
decades later—after replacing a device, migrating wallet software, or executing
an inheritance plan.

In parallel with Step 3, wallet and hardware-signer developers should
standardize:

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

#### Step 5: Offer Optional Advance Commitments in Wallets

Once Steps 3 and 4 are finalized, independently reviewed, verified through
cross-wallet restoration tests, and backed by broad directional support,
wallets can offer opt-in advance commitments:

- Scan wallet history for holdings secured by exposed public keys (reused
  addresses, P2PK, exposed multisigs or contract keys).
- With explicit user approval and clear disclosure of fees, backup
  requirements, and dependence on future consensus activation, publish a small
  on-chain commitment (~621 satoshis, funded from unrelated change) without
  moving the protected balance.

Over time, a growing pool of commitments designed to conceal which keys they
protect establishes verifiable commitment history and potential ecosystem-wide
deterrence against attacking exposed keys.

### Track B: Parallel Network Upgrades (Either Order)

#### Step 6 (Track B1 — Independent; Can Ship First): Native Post-Quantum Signatures

In parallel with Steps 3–5 and 7—and potentially activating first—[CHIP-2026-06_GS](https://bitcoincashresearch.org/t/chip-2026-06-gs-post-quantum-and-generic-signatures/1864)
proposes adding native post-quantum and hybrid verification directly to BCH's
signature opcodes (`OP_CHECKSIG`, `OP_CHECKMULTISIG`, `OP_CHECKDATASIG`),
starting with conservative hash-based signatures (FIPS 205 SLH-DSA) inside an
extensible scheme registry.

Alongside it, [CHIP-2026-06_OSH (`OP_SIGHASH`)](https://bitcoincashresearch.org/t/chip-2026-06-osh-signature-hash-introspection-op-sighash/1869)
(targeting May 2028) factors `OP_CHECKSIG` into `OP_SIGHASH + OP_CHECKDATASIG`,
providing an `O(1)`, 2-byte, node-audited sighash optimization for both Step 2
Script vaults (`pqcash`, `Quantumroot`) and future generic/PQ signature
contracts.

**Why add native support if Script vaults already work?**

| Script-Based Vaults (Step 2) | Native Protocol Support (Step 6) |
| --- | --- |
| Available today with no network upgrade | Requires a consensus upgrade |
| Ideal for rapid experimentation and custom custody policies | Standardized verification for ordinary wallets and contracts |
| Higher Script execution overhead | Potentially lower verification overhead and simpler interoperability |
| Custom contract templates per wallet | Intended to support common wallet and contract signature operations |

Because Step 2's `rev7.0` vault architecture aligns its public-key tagging with
`CHIP-2026-06_GS` (and preserves an offline spend-time upgrade path to
`CHIP-2026-06_OSH` for dormant UTXOs), newly created vaults will be able to
adopt native verification cleanly once activated while reusing familiar
key-management workflows.

#### Step 7 (Track B2 — Depends on Step 3): Existing-Key Migration

Would activate consensus rules to recognize advance commitments, enforce
waiting (challenge) periods, and allow spending existing coins and contracts
under replacement keys—with [CHIP-2026-12_PQKM](https://gitlab.com/0353F40E/pqkm)
as the current candidate consensus solution.

- **Decoupled from PQ algorithm selection:** Can be reviewed and shipped
  independently of native PQ signature debates, initially supporting rotation
  to fresh hidden keys (`secp256k1 -> hashed secp256k1`) and extending cleanly
  to native PQ schemes once Step 6 activates.
- **Compatible with 1-minute blocks (`CHIP-2025-03`):** Maturity floors and
  challenge waiting periods can be expressed using `CHIP-2025-03`'s 1-second
  *tick* abstraction so intended waiting durations remain consistent across
  block-time changes while raw block height continues to determine commitment
  ordering.
- **Clarifying what protects what:** Publishing an *unrevealed* commitment
  establishes historical priority for future migration without preventing
  ordinary spending today. Once migration rules activate, a confirmed reveal
  can replace the original key's spending authority, subject to the applicable
  waiting periods. Separately restricting a compromised signature scheme may
  prevent ordinary legacy spends, but does not itself establish a replacement
  key.
- **Technical details subject to independent CHIP review:** Exact migration
  database accounting, state-growth pricing, tick-normalized waiting-period
  durations (including age-proportional scaling), whether early commitments
  receive any reduced delay, and whether the transaction extension format
  should be factored into a standalone companion CHIP.

**Additional opportunity — Accelerated migration via zero-knowledge proofs of
wallet seed provenance:** Many modern wallets derive their keys from a common
HD wallet seed. Even if a quantum computer derives an individual `secp256k1`
private key from its public key, it does not thereby recover the underlying
wallet seed. Recent research—including
[Osuntokun's zk-STARK demonstration (2026)](https://groups.google.com/g/bitcoindev/c/Q06piCEJhkI)
and [Botta et al., ZKPoSP (2026)](https://eprint.iacr.org/2026/1508)—shows how
holders can prove knowledge of the secrets underlying their wallet's key
derivation *without revealing those secrets*. Moreover, BCH's
[Verifier.cash](https://bitcoincashresearch.org/t/on-chain-stark-zkvm-verifiers-for-bch-verifier-cash/2841)
effort already demonstrates native 128-bit post-quantum STARK verification on
Layer 1 in pure Script (`35.6–89.2 KB` under default BCHN relay policy),
providing a concrete BCH-native foundation for evaluating such proofs.

Bitcoin Cash should evaluate whether such proofs could qualify eligible
migration claims for accelerated processing or reduced waiting periods,
including for holders who did not prepare advance commitments before a
breakthrough. Seed-provenance proofs would complement, not replace,
commit–reveal–delay–challenge: holders of independently generated keys, legacy
wallets, paper wallets, and other non-HD setups must retain a permissionless
migration path. Any acceleration mechanism must preserve earlier-commitment
priority and undergo separate technical review of its cryptographic
assumptions, privacy, verification costs, and interaction with competing claims;
it is not a prerequisite for Steps 3–7.

### Long-Term Objective

#### Step 8: Ecosystem Adoption and Long-Term Cryptographic Agility

**Protocol activation is not the same as ecosystem adoption.** Reaching
practical post-quantum readiness requires four stages:

| Stage | What It Means |
| --- | --- |
| Protocol readiness | Consensus rules support native PQ signatures (Step 6) and existing-key migration (Step 7) |
| Infrastructure readiness | Full nodes, wallets, hardware signers, exchanges, and alert services support them |
| User readiness | Holders have clear guidance, tested backups, and accessible migration workflows |
| Ecosystem adoption | A substantial share of active economic activity and custody relies on quantum-resistant protections |

Once Steps 6 and 7 are active and widely adopted, Bitcoin Cash achieves a
repeatable framework for cryptographic longevity: active payments and custody
use native PQ or hybrid signatures; dormant holdings, multisigs, and contracts
retain a permissionless recovery path (including chaining intermediate recovery
keys into active PQ keys); and bounded multi-hop migration plus an extensible
signature registry support replacing future signature schemes if cryptanalysis
ever weakens them.

## Measuring Adoption Without Dedicated PQ Address Types

Some proposals introduce a dedicated output and address type—either restricted
exclusively to post-quantum schemes (as in earlier `P2QRH` concepts) or
excluding standalone `secp256k1` (as in Bitcoin's
[Waystone](https://delvingbitcoin.org/t/waystone-bitcoin-cryptography-upgrade-proposal/3789)
proposal over [BIP 360 `P2MR`](https://github.com/bitcoin/bips/blob/master/bip-0360.mediawiki)'s
`bc1z` format)—partly so observers can tally on-chain what share of the UTXO set
has migrated off legacy cryptography (and on BTC, to eliminate Taproot's
exposed output key). Even hashed script-tree outputs like `P2MR` still conceal
their exact script logic until spend time, so gaining an on-chain signal
requires restricting which signature schemes an output type may use. Because
Bitcoin Cash already hashes keys and scripts at rest in `P2PKH` and `P2SH`,
this roadmap intentionally preserves existing address formats instead:

- **Drop-in ecosystem compatibility:** Reusing `P2PKH` and `P2SH` preserves
  compatibility with exchanges, legacy wallets, CashFusion, and Double-Spend
  Proofs without fragmenting payment infrastructure.
- **No proactive tagging or freeze groundwork:** Avoiding mandatory
  migrated-coin address flags prevents routine surveillance of migrating
  holders and avoids creating an on-chain threshold convenient for future
  confiscation or freezing proposals.

Readiness can still be tracked through two privacy-preserving signals:

1. **Backward-looking active-flow metrics:** As active wallets adopt Script PQ
   vaults (Step 2) or native hybrid signatures (Step 6), their share of rolling
   spent volume (e.g., 30-day or 1-year active coins) becomes directly
   observable on spend—much as CashFusion penetration is tracked across active
   circulation—and can be surfaced alongside ancient-UTXO monitoring on public
   dashboards (supplemented by optional user-initiated signaling where
   desired).
2. **Forward-looking blinded commitment counts:** Once Steps 3–5 roll out,
   `OP_CRYPTOCOMMIT` outputs are publicly countable and age-trackable on-chain
   *without disclosing which keys or UTXOs they protect*. A growing pool of
   aged, blinded commitments both demonstrates ecosystem preparation and
   creates asymmetric deterrence: an attacker must spend compute to derive a
   key, publish a newer commitment, and expose their claim for the full
   challenge period—gambling that no older commitment in the pool already
   protects that key, whether placed by the original holder or by an earlier
   competing claimant (so even falling cracking costs do not make targeting
   high-value keys risk-free).

## How Advance Commitments Could Work (In Plain English)

Imagine that a future breakthrough makes it possible for someone else to forge
the digital signature currently protecting your savings. How could the network
tell the difference between someone who controlled the key *before* the
breakthrough and someone who cracked it *afterward*?

One proposed approach is to establish timestamped evidence in advance—like
placing a sealed, dated envelope on the blockchain. **Creating this commitment
does not move or lock up your coins.**

![How Advance Commitments Could Protect Existing Keys](assets/commit-reveal-timeline.png)

1. **Seal an envelope in advance:** Your wallet prepares a private instruction
   naming a fresh replacement key you control, signs it with your existing key
   to demonstrate prior control of the key, and hashes it into a compact
   cryptographic fingerprint (e.g., 48-byte SHA-384 in `CHIP-2026-12_PQKM`). It
   publishes that fingerprint in a tiny on-chain output (~621 satoshis). Your
   main balance never moves, and the fingerprint itself does not disclose which
   key it protects.
2. **Keep using your wallet normally:** While the commitment ages on-chain,
   your existing coins remain untouched. A future attacker who cracks your key
   can create a new envelope, but they cannot go back in time and publish it at
   an earlier block height than yours.
3. **Open the envelope when needed:** Under the proposed migration rules (once
   ordinary spending with the compromised key is restricted or a reveal is
   initiated), opening an envelope registers the replacement instruction and
   starts an age-sensitive waiting period. Even if an attacker opens a competing
   claim first, wallets or alert services can notify you during the waiting
   period; opening your earlier envelope automatically supersedes theirs. An
   earlier commitment can protect holdings that remain unspent, but it cannot
   reverse a migration spend that has already been completed.
4. **Spend using the replacement key:** Once the waiting period completes, your
   original coins can be spent using the replacement key rather than relying on
   the compromised key. If your early envelope targeted a confidential
   intermediate key, you can chain it to whichever post-quantum scheme Bitcoin
   Cash has activated in the meantime.

> **Status:** This recovery process is a proposed consensus mechanism
> (candidate Active Research specification: `CHIP-2026-12_PQKM`), not currently
> enforced by the Bitcoin Cash network. Exact rules, monitoring tools, recovery
> requirements, and activation remain subject to technical review and ecosystem
> consensus.

## Scope of Strategic Agreement and Decision Horizons

To make it crystal clear what endorsing this roadmap does—and does not—commit
stakeholders to:

| Principle or Decision | Covered by Roadmap Endorsement? |
| --- | --- |
| Proactively prepare BCH for future cryptographic transition | Yes |
| Improve existing wallet security practices (single-use keys) | Yes |
| Audit and integrate Script PQ vaults into established custody software | Yes |
| Preserve permissionless cryptographic authorization ("not your keys, not your coins") | Yes |
| Reject protocol-directed confiscation, permanent freezing, or destruction of existing holdings on the assumption of abandonment | Yes |
| Preserve indefinite permissionless migration eligibility for remaining holdings, without a universal migration deadline | Yes |
| Apply the same objective cryptographic requirements regardless of a claimant's identity or presumed circumstances | Yes |
| Adopt commit–reveal–delay–challenge with earlier-commitment priority for existing keys | Yes |
| Establish interoperable commitment and recovery standards ahead of migration | Yes |
| Recognize an agreed, finalized commitment format in future migration rules | Yes, in principle |
| Develop native post-quantum signature support | Yes |
| Specific `CHIP-2026-12_PQKM` database, burn, or transaction extension design | Separate technical review |
| Specific PQ algorithms and verification weights in `CHIP-2026-06_GS` | Separate technical review |
| Specific sighash introspection rules and costing in `CHIP-2026-06_OSH` | Separate technical review |
| Exact waiting-period durations, age-proportional scaling, reset windows, or early-commit delay rules | Separate technical review |
| Optional accelerated migration using zero-knowledge proofs of wallet seed provenance | Separate technical review |
| Conditions for restricting compromised signature schemes and activation dates | Separate consensus decision |

### Three Decision Horizons

1. **Work That Can Proceed Immediately (No Blockers):** Enforce single-use
   address practices (Step 1); independently audit pinned Script PQ vault
   contracts, demonstrate cross-wallet recovery, and design BCHN / established
   wallet integrations (Step 2); continue independent research, implementation,
   and benchmarking for `CHIP-2026-06_OSH`, `CHIP-2026-06_GS`, and
   `CHIP-2026-12_PQKM` (Steps 6–7).
2. **Decisions Needed Before Wallet Commitment Rollout (Steps 3–5):** Broad
   stakeholder support in principle for honoring the finalized commitment
   format; standardized commitment serialization, reserved disabled opcode
   byte, and validated hardware-wallet signing modes; standardized hardened
   derivation and encrypted backup formats verified by cross-wallet restoration
   tests and published vectors; clear user-facing disclosures.
3. **Decisions That Can Be Deferred to Consensus Upgrades (Steps 6–8):** Exact
   migration database design, undo semantics, and state-growth pricing;
   tick-normalized waiting periods (including age-proportional scaling) and
   contention reset windows; optional acceleration through additional
   cryptographic proofs; transaction extension architecture (including
   potential companion-CHIP extraction); exact native PQ schemes, weights, and
   Track B1/B2 activation order; and conditions for restricting standalone
   `secp256k1` spending.

## Security Reviews, Trust Boundaries, and Funding Priorities

To keep trust boundaries transparent and make community funding or audit grants
easy to scope, Track A separates security review into two distinct layers:

- **Layer 1 — On-Chain Vault Contracts (Public Good):** Locking and unlocking
  Script templates are shared ecosystem infrastructure. Once a target contract
  specification is pinned, an **independent public-good security audit** of the
  contract bytecode and security model is the highest-leverage community
  funding target.
- **Layer 2 — Wallet and Signing Software:** Every wallet adds its own key
  derivation, storage, signing, and UI surface. Standalone open-source apps
  manage review of their own software stack, while **auditing and shipping a
  vetted vault integration inside established full-node and custodial wallets
  (starting with BCHN)—plus demonstrating cross-wallet recovery—is the primary
  ecosystem milestone.**

Recommended execution sequence for Step 2:
**Pin contract & wallet profile -> publish audit scope -> independent contract
audit -> integrate into BCHN & peer wallets -> demonstrate cross-wallet
recovery -> audit wallet integration.**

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
- **Activating migration ahead of time (the ABLA precedent):** Rather than
  leaving existing-key migration as an unbuilt promise for an emergency fork,
  the target state is to review, test, and activate Step 7 calmly on the normal
  upgrade cycle—while keeping any restriction of legacy `secp256k1` spending as
  a strictly separate consensus decision. Just as Bitcoin Cash's Adaptive
  Blocksize Limit Algorithm (`ABLA`) settled blocksize uncertainty in advance,
  an already-active, deterministic migration framework removes crisis guesswork
  and stays unobtrusively dormant unless ever needed.

### Protecting Existing Spending Authority

Advance commitments establish historical evidence for a future recovery
process; they do **not** independently prevent ordinary transactions authorized
by an existing private key. If existing cryptography becomes unreliable before
holders have migrated, protecting unmigrated holdings may therefore require
separate consensus measures restricting ordinary spending under the affected
signature scheme while routing recovery through the permissionless migration
process. The design, activation criteria, scope, and consequences of any such
restriction require dedicated technical and stakeholder evaluation and are an
essential component of emergency readiness.

| Readiness Milestone | What It Demonstrates |
| --- | --- |
| Published specifications | Independent teams can build compatible software |
| Reviewed implementations | Consensus code exists before any crisis |
| Shared test vectors | Cross-implementation determinism is verified |
| Chipnet / testnet trials | Operational and performance impacts are measured |
| Wallet & recovery tooling | Holders have a working end-to-end upgrade path |
| Watchtower / alert design | Holders can detect and respond to migration claims |
| Legacy-restriction playbook | Stakeholders understand how compromised schemes would be restricted safely |
| Infrastructure coordination | Exchanges, pools, and wallets know deployment steps |

## A Strategy That Works Across Different Futures

A sound roadmap should remain worthwhile even if timelines turn out very
different from current estimates:

| Possible Future | How This Roadmap Helps |
| --- | --- |
| Quantum computers remain impractical for decades | Single-use key hygiene, 1-minute blocks, audited vaults, and modular cryptography remain valuable without forcing premature disruption |
| Early quantum computers are slow (~10 min) and target exposed keys | Single-use addresses plus May 2027's 1-minute target interval reduce exposure during routine spends, while Script PQ vaults secure treasuries and consensus migration matures calmly |
| Fast or parallelized quantum architectures advance sooner than expected | Audited PQ vaults, pre-aged commitments, and reviewed reference implementations provide additional response options, subject to activation |
| An unexpected classical cryptanalytic breakthrough weakens elliptic curves first | Much of the same vault, native signature, and migration infrastructure remains applicable |
| An adopted PQ algorithm is later weakened | Modular vaults, an extensible signature registry, and multi-hop migration support replacing it cleanly |

## How Stakeholders Can Contribute

- **Exchanges, Mining Pools, and Custodians:** Enforce single-use addresses and
  split concentrated balances across distinct keys (Step 1); evaluate Script PQ
  vaults and publish operational requirements for established wallet support
  (Step 2).
- **Node Maintainers (BCHN, Knuth, peers):** Collaborate on vetted PQ vault
  integration in node wallets (Step 2), coordinate `OP_CRYPTOCOMMIT` opcode
  reservation (Step 3), review Track B1/B2 proposals, and publish strategic
  alignment statements.
- **Wallet and Hardware-Signer Developers:** Enforce single-use keys (Step 1),
  co-author and test the Step 3–4 commitment and recovery standards across real
  devices, demonstrate cross-wallet vault recovery, and prepare opt-in Step 5
  tooling.
- **Security Researchers and Community Funders:** Peer-review vault specs and
  CHIPs, help scope independent contract audits, and coordinate bounties or
  crowdfunding mapped directly to the Live Progress Tracker.

## Scope and Non-Goals

This roadmap is **informational**. It does **not**:

- Modify Bitcoin Cash consensus rules.
- Select a permanent post-quantum signature algorithm.
- Approve a specific key-migration database or transaction extension format.
- Set a date for restricting or retiring `secp256k1`.
- Authorize the permanent freezing, confiscation, destruction, or
  administrative redistribution of existing holdings (note that voluntary
  anti-bloat fees or burns for creating new consensus state are distinct from
  involuntary destruction of existing holdings).
- Commit any stakeholder to an emergency hard fork.

Every consensus proposal referenced in this document remains subject to Bitcoin
Cash's standard research, peer review, implementation, testing, and stakeholder
evaluation process.

## Stakeholder Statements

Organizations, node teams, wallet maintainers, exchanges, miners, and
independent researchers are invited to publish statements regarding this
roadmap. Because this document is also a live progress tracker, statements are
recorded against the specific roadmap version reviewed.

*Short-form strategic alignment statement:*

> "We support the strategic direction of `CHIP-2026-12_PQR` (v1.1.1), including
> proactive post-quantum preparation and permissionless
> commit–reveal–delay–challenge migration with priority for earlier valid
> commitments, subject to independent review of individual technical
> specifications."

*Comprehensive strategic alignment statement:*

> "We support proactive preparation of the Bitcoin Cash ecosystem for future
> cryptographic threats, while preserving its fundamental properties as a
> permissionless, peer-to-peer electronic cash system based on cryptographic
> proof instead of trust.
>
> We support improved wallet practices, independently reviewed post-quantum
> custody solutions, and continued development of native post-quantum signature
> capabilities.
>
> For existing holdings, we support pursuing a commit–reveal–delay–challenge
> migration strategy based on advance, cryptographically authenticated
> commitments, with earlier valid commitments taking priority over later
> competing claims. We support establishing interoperable commitment and
> recovery standards ahead of migration activation, with the intention that
> commitments conforming to an agreed and finalized standard should be
> recognized by future migration rules.
>
> We support maximizing legitimate holders' opportunities to preserve and
> recover control of their funds, without protocol-directed confiscation,
> permanent destruction, or administrative reassignment of existing holdings.
>
> We support keeping permissionless migration and recovery opportunities open
> indefinitely, without universal migration deadlines or administrative
> determinations of abandonment. We recognize that the network must evaluate
> cryptographic evidence according to objective rules, rather than attempting
> to determine how a claimant obtained their keys or whether they are legally
> entitled to the underlying property.
>
> This statement expresses strategic alignment. It does not constitute advance
> approval of any specific consensus implementation, cryptographic algorithm,
> migration parameter, or activation schedule."

### Published Statements

| Stakeholder | Category | Version Reviewed | Date | Statement |
| --- | --- | --- | --- | --- |
| [Selene Wallet](https://selene.cash/) ([BitcoinCashPodcast](https://bitcoincashresearch.org/u/bitcoincashpodcast)) | Wallet | v1.0 | 2026-12-16 | [BCR post #2](https://bitcoincashresearch.org/t/chip-2026-12-pqr-bitcoin-cash-post-quantum-readiness-roadmap/2823/2) |

### Seeking Feedback Across Ecosystem Groups

| Stakeholder Group | Status | Target Focus / Contribution |
| --- | --- | --- |
| Node implementations | Seeking feedback | Vault integration, opcode coordination, Track B review |
| Wallet & hardware teams | Seeking feedback (1 signed) | Single-use keys, vault interop, Steps 3–4 recovery testing |
| Exchanges & custodians | Seeking feedback | Single-use migration, custody requirements |
| Mining pools | Seeking feedback | Operational & emergency-readiness feedback |
| Security researchers | Seeking feedback | Contract review, audit scoping, CHIP critique |

## References

- Nakamoto, S. (2008-10-31).
  [Bitcoin: A Peer-to-Peer Electronic Cash System](https://bitcoin.org/bitcoin.pdf).
- Stewart, I., Ilie, D., Zamyatin, A., Werner, S., Torshizi, M. F., &
  Knottenbelt, W. J. (2018).
  [Committing to Quantum Resistance: A Slow Defence for Bitcoin against a Fast Quantum Computing Attack](https://eprint.iacr.org/2018/213)
  (`IACR ePrint 2018/213`).
- bitcoincashautist (2023-11).
  [Quantum-resistant One-time-use Lock](https://bitcoincashresearch.org/t/quantum-resistant-one-time-use-lock/1197) (pure-Script commit–delay–reveal demonstration on BCH).
- Babbush, R., et al. (2026-03-30).
  [Securing Elliptic Curve Cryptocurrencies against Quantum Vulnerabilities: Resource Estimates and Mitigations](https://quantumai.google/static/site-assets/downloads/cryptocurrency-whitepaper.pdf)
  (Google Quantum AI).
- Osuntokun, O. (2026-04-08).
  [Post-Quantum BIP-86 Recovery via zk-STARK Proof of BIP-32 Seed Knowledge](https://groups.google.com/g/bitcoindev/c/Q06piCEJhkI)
  (Bitcoin Development Mailing List; proof-of-concept implementation).
- Botta, V., Pospieszalski, M., Ragnoli, E., & Ranvier, J. (2026).
  [ZKPoSP: Post-Quantum Zero-Knowledge Proofs for Hierarchical Deterministic Wallets](https://eprint.iacr.org/2026/1508)
  (`IACR ePrint 2026/1508`).
- Strategy (2026-07-23).
  [Leading Financial Institutions & Bitcoin Companies Launch the Bitcoin Security Consortium](https://www.strategy.com/press/leading-financial-institutions-bitcoin-companies-launch-the-bitcoin-security-consortium_07-23-2026)
  (Institutional funding initiative for Bitcoin's long-term security,
  including post-quantum cryptography).
- Khattar, T., Zalcman, A., Ekerå, M., Babbush, R., & Gidney, C. (2026-12-08).
  [Quantum attacks on elliptic curve cryptography within the block times of most cryptocurrencies](https://arxiv.org/abs/2612.13694)
  (`arXiv:2612.13694`, Google Quantum AI / KTH).
- Coinbase (2026-12-10).
  [Coinbase's product readiness for post quantum and other cryptography updates](https://www.coinbase.com/blog/coinbases-product-readiness-for-post-quantum-and-other-cryptography-updates).
- bitcoincashautist (2026-04-10).
  [Quantum-Resistant Bitcoin Cash: A Challenge-Based Transition Protocol](https://bitcoincashresearch.org/t/quantum-resistant-bitcoin-cash-a-challenge-based-transition-protocol/1804) (prior concept paper).
- Chaum, D. (2026).
  [Q-Proof](https://github.com/timechainimmortality/q-proof)
  ([Announcement](https://github.com/timechainimmortality/q-proof/blob/main/ANNOUNCEMENT.md);
  [Taproot funding-evidence notes](https://github.com/timechainimmortality/q-proof/blob/main/docs/TAPROOT-FUNDING-EVIDENCE.md))
  — non-consensus wallet-overlay shadow-key commitment project.
- bitcoincashautist (2025–2026).
  [CHIP-2025-03: Faster Blocks for Bitcoin Cash](https://gitlab.com/0353F40E/fablous)
  (Accepted — Mainnet activation May 15, 2027).
- bitcoincashautist & mainnet_pat (2026).
  [Universal Post-Quantum Vault Architecture and SLH-DSA-SHA2-128s Verifier in Bitcoin Cash Script](https://bitcoincashresearch.org/t/universal-post-quantum-vault-architecture-and-slh-dsa-sha2-128s-verifier-in-bitcoin-cash-script/2745)
  ([`pqcash`](https://gitlab.com/0353F40E/pqcash); `rev7.0` specification freeze + experimental `rev7.1.1` SHRINCS plug-ins verified live on mainnet, pending external audit) and
  [PQVault](https://pqvault.cash) (`rev3.0` live on mainnet).
- Dreyzehner, J. (2025).
  [Quantumroot: Quantum-Secure Vaults for Bitcoin Cash](https://blog.bitjson.com/quantumroot/)
  (developer preview; experimental integration in [OPTN Wallet](https://www.optnlabs.com/wallet) via [commit `02a6313`](https://github.com/OPTNLabs/OPTNWallet/commit/02a63131125e5e422e093792954e54d41e85b05e)).
- MathieuG et al. (2026).
  [On-chain STARK & zkVM verifiers for BCH (Verifier.cash)](https://bitcoincashresearch.org/t/on-chain-stark-zkvm-verifiers-for-bch-verifier-cash/2841)
  ([verifier.cash](https://www.verifier.cash/); 128-bit post-quantum STARK verifiers verified on BCHN v29.1.0 with Lean 4 bytecode certification).
- Dreyzehner, J. (2024–2025).
  [CHIP-2024-12: Pay to Script (P2S)](https://bitcoincashresearch.org/t/chip-2024-12-p2s-pay-to-script/1451)
  (Active May 2026).
- bitcoincashautist (2026).
  [CHIP-2026-06_OSH: Signature Hash Introspection (OP_SIGHASH)](https://bitcoincashresearch.org/t/chip-2026-06-osh-signature-hash-introspection-op-sighash/1869)
  ([GitLab](https://gitlab.com/0353F40E/sighash); Proposed, targeting May 2028).
- mainnet_pat & bitcoincashautist (2026).
  [CHIP-2026-06_GS: Post-Quantum and Generic Signatures](https://bitcoincashresearch.org/t/chip-2026-06-gs-post-quantum-and-generic-signatures/1864)
  ([GitLab](https://gitlab.com/mainnet-pat/chip-2026-06-generic-sigs); Draft).
- bitcoincashautist (2026).
  [CHIP-2026-12_PQKM: Post-Quantum Key Migration for Bitcoin Cash](https://gitlab.com/0353F40E/pqkm)
  ([GitHub mirror](https://github.com/A60AB5450353F40E/pqkm); Active Research candidate solution; [discussion thread](https://bitcoincashresearch.org/t/chip-2026-12-pqkm-post-quantum-key-migration-for-bitcoin-cash/2732)).
- Beast, H., Heilman, E., & Duke, I. F. (2024–2026).
  [BIP 360: Pay-to-Merkle-Root (P2MR)](https://github.com/bitcoin/bips/blob/master/bip-0360.mediawiki)
  (Draft v0.13.0 — SegWit v2 `bc1z` script-tree output type for Bitcoin).
- Wuille, P., et al. (2026-12-17).
  [Waystone: Bitcoin cryptography upgrade proposal](https://delvingbitcoin.org/t/waystone-bitcoin-cryptography-upgrade-proposal/3789)
  (Delving Bitcoin — `P2MR`-based upgrade combining `secp521r1` and `SHRINCS`,
  excluding standalone `secp256k1` to make migration visible on-chain).
- conduition, Heilman, E., Nick, J., et al. (2026).
  [SHRINCS: Shrunken SPHINCS Draft BIP](https://github.com/SHRINCS/shrincs-bip)
  ([BIP 363 PR `bitcoin/bips#2407`](https://github.com/bitcoin/bips/pull/2407)).

## Changelog

- **v1.1.1 — 2026-12-19**
    - Clarified consensus neutrality on contested claims (priority only, never identity or ownership), noted non-PoW "quantum remining" compute cost, and expanded blinded commitment deterrence to cover earlier competing claimants (`v1.0` stakeholder statements remain valid).
    - Fixed diagram layout and styling in `assets/pq-roadmap.{html,png}` (Track B subtitle clearance, `3 <-> 4` arrowheads, `DRAFT / PROPOSED` badge) and `assets/commit-reveal-timeline.{html,png}` (callout header CSS specificity, `~621 sats`, Card 1 key-link wording, age-sensitive wait label).
- **v1.1 — 2026-12-19**
    - Added strategic rationale sections without altering the core strategic direction (`v1.0` stakeholder statements remain valid): **Economic Realities of Dormant Holdings** (compute bottlenecks, economic self-interest, incidental staggering via age-sensitive/age-proportional dispute windows, and historical supply-absorption precedent), **Measuring Adoption Without Dedicated PQ Address Types** (preserving `P2PKH`/`P2SH` alongside backward-looking active-flow metrics and forward-looking countable blinded `OP_CRYPTOCOMMIT` deterrence), pre-crisis Step 7 activation (the `ABLA` precedent), and a brief BCH architectural lineage note (`authchains`, CashTokens state indexing, detached witnesses, `PMv3`/`TXv5`).
    - Updated `CHIP-2026-06_OSH` status to `Proposed`, linked `pqcash` and `CHIP-2026-06_GS`'s GitLab repository, and harmonized advance-commitment dust phrasing to `~621 satoshis`.
- **v1.0.1 — 2026-12-18**
    - Non-normative tracker and reference sync (`v1.0` stakeholder statements remain valid): updated renamed CHIP identifiers and links (`CHIP-2026-12_PQKM` [Active Research], `CHIP-2026-06_GS`, `CHIP-2026-06_OSH`), aligned commitment size phrasing with `PQKM` v0.4 SHA-384 bare P2S outputs, and recorded latest December 2026 milestones (OPTN Wallet experimental Quantumroot toggle, `rev7.1.1` SHRINCS mainnet verification, and `Verifier.cash` 128-bit PQ STARK verifiers).
- **v1.0 — 2026-12-16**
    - Initial public release.

## Copyright

This document is placed in the public domain / MIT-0.
