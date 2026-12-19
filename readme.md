# CHIP-2026-12_PQKM: Post-Quantum Key Migration for Bitcoin Cash

        Title: CHIP-2026-12_PQKM: Post-Quantum Key Migration for Bitcoin Cash
        First Submission Date: 2026-12-04
        Last Edit Date: 2026-12-19
        Owners: bitcoincashautist (ac-A60AB5450353F40E)
        Type: Technical
        Layers: Consensus
        Version: 0.4 (WIP)
        Status: Active Research

[Discussion thread](https://bitcoincashresearch.org/t/chip-2026-12-post-quantum-key-migration-pqkm-for-bitcoin-cash-bch/2732)
· [Post-Quantum Readiness Roadmap (`CHIP-2026-12_PQR`)](https://github.com/A60AB5450353F40E/pqr)

> **Relationship to `CHIP-2026-12_PQR`:** This document explores a candidate
> technical architecture for the **Commit–Reveal–Delay–Challenge** migration strategy
> described in [CHIP-2026-12_PQR](https://github.com/A60AB5450353F40E/pqr)
> (previously referenced as `CHIP-2026-12_PQM` in PQR v1.0). It develops the
> advance commitment mechanism and existing-key migration capabilities
> identified in Steps 3–5 and 7 of that roadmap. Strategic alignment with PQR
> does not constitute advance acceptance of the consensus mechanisms explored
> here.

> **Active Research — neither a Draft nor a Proposed CHIP; do not create real
> commitments yet:** This repository is in an **Active Research** stage, prior
> to formal Draft or Proposed CHIP status. The architecture, modular
> specifications, consensus constants, interoperability tests, and reference
> implementations are exploratory and incomplete. No commitment format or
> opcode assignment is finalized. Users MUST NOT create real advance
> commitments in reliance on this material.

## Summary

This research document explores a consensus-level mechanism for replacing the signing
authority of existing Bitcoin Cash (BCH) public-key elements while preserving
the historical priority of cryptographically authenticated migration
commitments.

Its primary objective is to enable holders to prepare for the potential
compromise of existing signature schemes—including standalone `secp256k1` under
a future Cryptographically Relevant Quantum Computer (CRQC) or classical
break—without moving their funds, coordinating with multisig co-signers, or
selecting a permanent post-quantum (PQ) signature algorithm in advance.

The mechanism combines Bitcoin's two foundational capabilities: **digital
signatures** establishing cryptographic authorization and **proof-of-work
timestamping** establishing historical ordering:

- **Commit:** A holder privately constructs a signed migration instruction
  identifying a replacement key and anchors a compact cryptographic commitment
  on-chain. The commitment establishes historical precedence without disclosing
  the protected key or restricting its ordinary use.
- **Reveal:** Once migration rules are active and the commitment matures, a
  holder reveals the commitment to register replacement signing authority in a
  consensus migration-state partition (`migrations_db`, keyed by
  `source_pk_hash` alongside the UTXO set in `chainstate`) via a
  `PFX_MIGRATIONS` state-transition output.
- **Delay:** Newly registered or superseded migration authority becomes
  eligible to authorize spending as the revealed record ages backward from its
  reveal height toward genesis (unlocking progressively older UTXOs over
  time), giving holders time to detect and contest competing claims.
- **Challenge:** An earlier valid commitment may supersede a later registered
  commitment at any time. Priority is determined strictly by immutable
  blockchain creation ordering rather than reveal order.

Once eligible, the terminal active key authorizes covered signature operations
(`OP_CHECKSIG`, `OP_CHECKMULTISIG`, `OP_CHECKDATASIG`, and their `VERIFY`
variants) referencing the original public-key element, subject to the original
script's remaining spending conditions.

Migration eligibility remains open **indefinitely**. The protocol imposes no
universal migration deadline, requires no consensus determination of when a
cryptographic breakthrough occurred, and seeks to support indefinite successive
remigration without a fixed lifetime hop limit. The current candidate
resolution mechanism bounds validation work through transaction-size-dependent
resource accounting; ensuring continued spendability independently of
accumulated migration depth remains an explicit design requirement. Completed
spends are not retrospectively reversible through subsequent migration claims.

The specification is organized into three modular layers that may be reviewed
independently or factored into companion CHIPs:

1. **Authenticated advance commitments & wallet recovery** (Phase 1 / PQR Steps
   3–4): outputs with 50-byte bare P2S locking bytecode, confidential
   intermediate recovery ("staging") keys, multi-device signing candidates, and
   seed-/backup-based recovery profiles.
2. **Consensus migration state & priority arbitration** (core PQKM): persistent
   single-hop `migrations_db` state partition (`'M' || source_pk_hash` in
   `chainstate`), `101 B` self-archiving `PFX_MIGRATIONS` outputs, block-start
   snapshot semantics, `CHIP-2025-03` tick-normalized maturity and
   age-proportional challenge windows, and fixed-size, 52-byte eligibility
   aggregates.
3. **Supplementary authorization & generalized transaction envelope**
   (companion-CHIP candidate): an `outer_version = 5` Merkle-root transaction
   envelope enclosing a legacy body using the existing v1/v2 serialization,
   supporting both canonical zero placeholders and preserved legacy signature
   bytes alongside plain detached PQ witnesses.

## Motivation

Bitcoin Cash relies on ECDSA and Schnorr signatures over `secp256k1`. Shor's
algorithm on a capable CRQC recovers private keys from exposed public keys in
polynomial time, threatening:

- **P2PK outputs**, whose public keys are exposed in locking bytecode from
  creation.
- **Reused or spent-from P2PKH outputs**, where the public key was exposed on
  BCH or on another chain sharing the pre-fork UTXO set.
- **P2S and P2SH scripts** (multisigs, stateful CashTokens covenants, and
  `OP_CHECKDATASIG` oracles) whose scripts or prior spends expose public keys.

Prior commit–delay–reveal proposals ([Stewart et al., 2018](https://eprint.iacr.org/2018/213))
protect unexposed P2PKH outputs but execute first-come-first-served on exposed
keys: if an adversary derives an exposed key and reveals first, the original
holder loses the funds. Conversely, contract-layer workarounds that track
migration state inside CashTokens require duplicating consensus history,
injecting extra inputs into `vin`, and breaking immutable covenant
introspection (`OP_TXINPUTCOUNT`, `OP_OUTPUTBYTECODE`).

Treating migration directly as a **consensus public-key authorization layer**
allows P2PK, P2PKH, uncoordinated multisigs, covenants, and `OP_CHECKDATASIG`
oracles to transition under one uniform state machine while keeping
permissionless cryptographic authorization intact.

## Design Requirements

This specification is evaluated against the following normative requirements:

| ID | Requirement |
| --- | --- |
| R1 | Migration authorization remains cryptographic and permissionless |
| R2 | Earlier valid commitments take priority over later competing commitments |
| R3 | No consensus determination of an official Q-day cutoff is required |
| R4 | No universal migration deadline; recovery remains open indefinitely |
| R5 | No administrative determination of abandonment or legal ownership |
| R6 | Advance preparation does not require moving protected funds |
| R7 | Advance preparation does not require selecting a final PQ algorithm |
| R8 | Commitments conceal their protected key and target by construction |
| R9 | Wallet commitment recovery is independently reproducible across implementations |
| R10 | A compromised signing key is not required for ordinary spends after migration |
| R11 | Existing script authorization policies and introspection invariants are preserved wherever feasible |
| R12 | Independent multisig co-signers can commit and reveal without coordination |
| R13 | Consensus validation CPU, disk, and memory costs are bounded and reproducible |
| R14 | Migration state transitions are deterministically reversible across reorganizations |
| R15 | Lifetime remigration depth is unbounded by arbitrary protocol policy |
| R16 | Completed spends cannot be retrospectively reversed by later migration reveals |
| R17 | Additional cryptographic evidence may expand recovery options without eliminating baseline recovery |
| R18 | Historical commitment authentication remains independently evaluable after ordinary source-key authorization has been migrated or restricted |

## Threat Model

We consider an adversary who can:

- Derive the private key corresponding to any exposed public key of a
  compromised signature scheme (e.g., `secp256k1` via Shor's algorithm or a
  classical break).
- Monitor the mempool, P2P network, and historical blockchain across BCH and
  related chains.
- Forge arbitrary valid signatures for any exposed public key of a compromised
  scheme.
- Front-run mempool transactions or collude with block producers over short
  reorganization horizons.

We assume the adversary cannot:

- Break SHA-384 preimage or collision resistance, or SHA-256 preimage/second-preimage
  resistance where used for message digests and transaction infrastructure.
- Rewrite deep proof-of-work blockchain history beyond the commitment maturity
  horizon (`COMMIT_MATURITY_TICKS = 60000`, matching BCH coinbase maturity).
- Predict high-entropy secrets or undisclosed staging public keys generated by
  honest holders.
- Break the active terminal authorization policy permitted by consensus (e.g.,
  `CHIP-2026-06` hybrid `secp256k1 + SLH-DSA-SHA2-128s` or future PQ schemes).

PQKM uses **SHA-384** uniformly for migration messages (`m`), historical
commitment digests (`C`), and migration identities (`source_pk_hash`,
`target_pk_hash`), paired with a 48-byte `secret`—targeting at least 128 bits
of generic quantum collision resistance and 192 bits of generic single-target
quantum preimage/search resistance under idealized assumptions. This width is
chosen for the multi-decade lifetime of advance commitments so early
commitments do not become a 256-bit bottleneck if Bitcoin Cash adopts wider
hashes or higher-category signature schemes later. `SHA-256` is retained only
inside scheme-specific legacy verification (`secp256k1` `SHA-256(m)`, `0x01`/
`0x02`) and transaction infrastructure. PQKM distinguishes generic quantum
security-margin reductions (addressed by increasing SHA-2 digest width) from
structural cryptanalytic weaknesses (which
would warrant replacing the hash family).

### Liveness and Operational Assumptions

The availability of a migration or challenge mechanism does not guarantee that
a holder will successfully exercise it. Effective recovery requires that the
holder retains the necessary recovery material, can construct and fund the
required transactions, can discover relevant competing claims, and can obtain
transaction confirmation within the applicable period.

PQKM assumes continued network operation and sufficient transaction inclusion
opportunities. It does not guarantee timely inclusion under prolonged
censorship, network partition, extreme congestion, or loss of access to
required signing infrastructure.

## Protocol Overview and Architectural Decisions

### 1. What Is Migrated: Indivisible Public-Key Elements

PQKM migrates **spending authority associated with a complete serialized
public-key element**, not individual UTXOs or addresses:

- `migrations_db` is indexed by `source_pk_hash = SHA384(source_pk)`, where
  `source_pk` is the exact complete serialized public-key element supplied to a
  covered signature operation (33B/65B `STRICTENC` `secp256k1`, 66B/98B
  `CHIP-2026-06` compound key, or future registered atomic/compound keys).
- **Atomicity of compound identities:** Every compound public-key element is an
  indivisible migration identity. Migration or deprecation of a standalone
  component has no effect on compound identities containing that component, and
  vice versa. Authorizing a commitment for a compound identity MUST satisfy its
  complete original authorization policy (e.g., both legs of an `AND` hybrid).
- **Exposure vs. identity:** Distinct serialized public-key elements remain
  distinct migration identities even when they share underlying cryptographic
  key material (for example, compressed and uncompressed encodings of the same
  `secp256k1` point). Wallets are responsible for identifying all affected
  migration identities when evaluating exposure or preparing recovery.
- **Scope of effect:** Once eligible, a migration applies to existing and
  subsequently created outputs referencing `source_pk`, wherever `source_pk` is
  evaluated by a covered signature operation. Receiving funds to an address
  associated with a migrated key changes the effective signing authority
  controlling those funds; wallets, explorers, and custodians must surface this
  state.

### 2. Advance Commitments and Wallet Recovery (Phase 1)

See [specification/commitments.md](specification/commitments.md) for the full
Phase 1 semantic contract (`SC-1`–`SC-10`) and byte-level rules. Users anchor
pre-commitments as tokenless outputs with 50-byte bare P2S locking bytecode
(standard under [CHIP-2024-12](https://bitcoincashresearch.org/t/chip-2024-12-p2s-pay-to-script/1451)):

```text
0x30 <48-byte C> OP_CRYPTOCOMMIT
```

where `OP_CRYPTOCOMMIT` is a proposed reservation of a currently
disabled/unassigned opcode (not `OP_NOP4`–`OP_NOP10`), ensuring pre-activation
outputs are unspendable while recording their immutable creation height in the
UTXO set.

To prevent pre-compromise commitment squatting, `C` binds a domain-separated
signature payload `sig_payload = sig_mode || sigma` produced by the signing
authority corresponding to `source_pk`:

```text
m = SHA384(MIGRATE_TAG || varbytes(source_pk) || secret || target_pk_hash)
C = SHA384(COMMIT_TAG  || varbytes(source_pk) || secret || target_pk_hash || varbytes(sig_payload))
```

where `(MIGRATE_TAG, COMMIT_TAG)` are `("BCH-CRYPTO-MIGRATE-v1",
"BCH-CRYPTO-COMMIT-v1")` on mainnet and `("BCH-TEST-CRYPTO-MIGRATE-v1",
"BCH-TEST-CRYPTO-COMMIT-v1")` on non-mainnet test networks (preventing test
reveals from replaying onto mainnet), `varbytes(x)` denotes canonical minimal
`CompactSize(|x|) || x`, `secret`
is a 48-byte high-entropy secret known only to the holder, and
`target_pk_hash = SHA384(target_pk) != SHA384(source_pk)`.

- **Confidential staging keys (scheme-independent preparation):** Holders may
  commit `source_pk -> SHA384(staging_secp_pk)` using a fresh, confidential
  `secp256k1` key before PQ key encodings finalize. Because `staging_secp_pk`
  stays hidden behind SHA-384 and `OP_CRYPTOCOMMIT` is exempt from scheme
  deprecation, holders can later chain `staging_secp_pk -> pq_pk` once a
  terminal PQ policy is active. Staging keys MUST be treated as confidential
  cryptographic material derived under a dedicated hardened namespace
  (coordinating with `CHIP-2026-06`'s `m/20561'` conventions) and never exposed
  in watch-only `xpub` exports or reused as ordinary receiving addresses.
- **Candidate signing modes (pending hardware validation before Phase 1
  freeze):**
    - `0x00` (*baseline candidate*): data-message signature over 48-byte `m`
      matching `CHIP-2026-06` v0.4 `OP_CHECKDATASIG` semantics (for `secp256k1`:
      Schnorr or strict DER ECDSA with high-S permitted over `SHA-256(m)`; for
      `CHIP-2026-06`: canonical data-signature encoding over `m`, with
      `secp256k1` verifying `SHA-256(m)` and FIPS 205 pure `slh_verify`
      verifying empty-context `00 || 00 || m`).
    - `0x01` (*legacy compatibility candidate*, `secp256k1` only): 65-byte
      recoverable Bitcoin Signed Message signature over
      `MIGRATE_TAG || ":" || lowercase_hex(m)`.
    - `0x02` (*experimental hardware candidate*, `secp256k1` only): BIP-143
      `SIGHASH_ALL | SIGHASH_FORKID` signature over a deterministic unmineable
      `virtual_prev_tx -> virtual_tx` pair (exact template to be frozen only
      after device firmware testing).
- **Two proposed wallet recovery profiles:** Because `C` commits to the exact
  byte encoding of `sig_payload`, semantic signature equivalence is
  insufficient for recovery. The Phase 1 wallet specification defines both:
    - **Seed-recoverable profile:** Standardized hardened derivation,
      byte-identical deterministic signing, and deterministic `C` recomputation
      (enabling direct indexed lookup of each deterministically reconstructed
      commitment without requiring a separately stored transaction outpoint),
      verified by cross-wallet restoration tests.
    - **Backup-recoverable profile:** Standardized encrypted backup of
      `(source_pk, secret, target_pk_hash, sig_payload)` for hardware signers
      or firmwares that do not guarantee byte-identical deterministic
      signatures.
    - *Phase 1 acceptance criterion:* A commitment created by one independent
      wallet implementation MUST be discoverable, reconstructible, and usable
      by another independent implementation using only the backup material
      specified by its recovery profile.
- **Minimal-dust funding rule:** Wallets MUST fund `OP_CRYPTOCOMMIT` outputs
  at the minimum relay dust threshold (~621 satoshis; wallet cap `<= 1,000`
  satoshis) from unrelated inputs (never from an unexposed key being protected)
  and supply reveal fees and any insertion burn from a separate signed input at
  index `k != i`.

### 3. Consensus Migration State (`migrations_db`) and Reveal Rules

Analogous to how CashTokens (`CHIP-2022-02`) uses byte-0 prefix `0xef` to
partition token state inside the UTXO database, PQKM uses a reserved byte-0
output prefix `PFX_MIGRATIONS` (codepoint `TBD_2`, e.g., `0xee`) to drive a
persistent, fixed-width consensus state partition `migrations_db` (140-byte
logical record: 48-byte key + 92-byte value) indexed by `source_pk_hash`
inside `chainstate` (e.g., key prefix `'M' || source_pk_hash`, updated
atomically in the same per-block DB batch; splitting `'M'` into a separate
DB or column family is an implementation detail), with deterministic rollback
across chain reorganizations:

| Field | Size | Encoding / Role |
| --- | --- | --- |
| key | 48 bytes | SHA384(source_pk) |
| target_pk_hash | 48 bytes | SHA384(target_pk) |
| commit_height | 4 bytes | uint32 LE, creation height of revealed commitment UTXO |
| commit_txid | 32 bytes | TXID creating the revealed commitment UTXO |
| commit_vout | 4 bytes | uint32 LE, output index of the commitment UTXO |
| reveal_height | 4 bytes | uint32 LE, block height of active reveal/supersession (resets aging) |

**Ordering vs. Duration (`CHIP-2025-03` Compatibility):** Raw block height
determines **which came first**; `CHIP-2025-03` 1-second ticks
(`T(h) = HeightToTick(h)`) determine **how much target time has elapsed**:

- **Strict priority ratchet (raw height):** Commitment `A` supersedes `B`
  (`A < B`) iff

  ```text
  (A.commit_height, A.commit_txid, A.commit_vout) < (B.commit_height, B.commit_txid, B.commit_vout)
  ```

  with `commit_txid` compared in standard BCH CTOR / `arith_uint256` order.
- **Commitment maturity (ticks):** Spending an `OP_CRYPTOCOMMIT` UTXO requires

  ```text
  T(H_reveal) - T(H_commit) >= COMMIT_MATURITY_TICKS
  ```

  where `COMMIT_MATURITY_TICKS = 60000` (an independent constant matching
  coinbase maturity under `CHIP-2025-03`: 100 ten-minute blocks or 1,000
  one-minute blocks). Its purpose is reorg protection between commitment
  publication and reveal disclosure—not primary dispute resolution.
- **`PFX_MIGRATIONS` state-transition output (101 bytes, self-archiving):**
  Each valid `OP_CRYPTOCOMMIT` reveal at input `i` enforces a paired,
  tokenless, unspendable output at `outputs[i]` (never inserted into the
  spendable `'C'` UTXO map; no new Script opcode required), and any
  `PFX_MIGRATIONS`-prefixed output without a matching reveal at `inputs[i]` is
  consensus-invalid (pre-activation bare P2S outputs starting with
  `PFX_MIGRATIONS` are never inserted into `migrations_db`):

  ```text
  PFX_MIGRATIONS (1B)
  || source_pk_hash (48B)
  || target_pk_hash (48B)
  || commit_height (4B LE)
  ```

  Carrying `commit_height` (`+4 B`) makes every reveal transaction uniformly
  self-archiving for future single-TX SPV restoration
  ([analysis/state-archival.md](analysis/state-archival.md))—using the exact
  same encoding on Genesis and Transition without requiring wallets to predict
  the containing block height `H`:
  - **Genesis (`source_pk_hash` absent from `H - 1` `migrations_db`):**
    `outputs[i]` MUST encode `commit_height = O.height` and
    `value >= MIN_MIGRATION_INSERT_BURN`
    (candidate `10000` satoshis, subject to economic evaluation, to bound
    permanent consensus state growth even against miners; this voluntary state
    cost never reduces or confiscates legacy holdings); consensus stores
    `reveal_height = H`.
  - **Transition / Overwrite (`source_pk_hash` present in `H - 1` and
    `Priority(new) < Priority(old)`):** Spending `OP_CRYPTOCOMMIT` overwrites
    `'M' || source_pk_hash` directly—**no input referencing prior migration
    state is required**, preventing mempool pinning or front-running against
    honest supersessions. `outputs[i]` MUST encode `commit_height = O_new.height`
    and `value >= 0`; consensus sets `reveal_height = H` (resetting the
    record's backward-aging timer) and records the prior record in block undo data.
  - **Termination:** Voluntary deletion of a migration record is **forbidden**
    (preserving monotonic historical priority `R2`). Expiring hot storage for
    long-inactive keys is permitted only via future recoverable archival
    ([analysis/state-archival.md](analysis/state-archival.md)).
- **Block-start snapshot, `OP_CRYPTOCOMMIT` exemption & uniqueness:** All
  covered transaction and data-signature operations in block `H` resolve
  migration authority against the `H - 1` `migrations_db` snapshot. Commitment
  authentication performed by `OP_CRYPTOCOMMIT` is evaluated separately against
  the complete original source-key policy, irrespective of existing migration
  records or ordinary spending restrictions (R18). All reveals in block `H`
  validate against `H - 1` and apply post-block. At most one reveal per
  `source_pk_hash` per block is valid, keeping post-block updates to a constant
  number of logical migration-record updates per reveal and order-independent.
  A confirmed reveal therefore takes effect for covered signature validation
  starting at block `H + 1`.

### 4. Unbounded Remigration & Tick-Normalized Challenge Windows

To avoid arbitrary lifetime hop caps (R15) while keeping consensus validation
bounded (R13) and reveals to a constant number of logical state updates (no
eager path-flattening DoS):

- **Density-bounded per-TX hop budget:** Instead of a fixed lifetime cap, Pass
  1 walks single-hop edges in `migrations_db` up to a transaction-level budget:

  ```text
  sum(hops(e) for e in NW_migrations) <= floor(tx_serialized_bytes / BYTES_PER_MIGRATION_HOP)
  ```

  rejecting missing edges, cycles, or budget exhaustion immediately (e.g., at
  `BYTES_PER_MIGRATION_HOP = 64`–`128`, a standard ~8 KB hybrid spend resolves
  62–125 hops with no fixed eight-hop limit, though practical resolution depth
  remains resource-dependent). Nodes may memoize resolved paths across a block
  against the immutable `H - 1` snapshot while consensus counts hops
  deterministically per entry.
- **Terminal policy verification:** For every resolved path, `terminal_pk` MUST
  satisfy `SHA384(terminal_pk) == M_last.target_pk_hash`, MUST be absent from
  `migrations_db` (full-chain resolution), and MUST conform to a **currently
  permitted active authorization policy** (distinguishing recognized registry
  tags from permitted spend policies—e.g., under `CHIP-2026-06` v0.3's launch
  policy, compound `secp256k1 + SLH-DSA-128s` is permitted while standalone
  `0x08` is not).
- **Tick-normalized age-proportional challenge windows (backward aging):**
  Conceptually, once a migration record is revealed at block height
  `M.reveal_height`, it ages *backward* from its reveal date toward the genesis
  block at speed `AGE_SPEED` (e.g., `k = 2`: 1 day waited unlocks 2 days of
  historical coin dormancy), unlocking progressively older UTXOs the longer it
  sits uncontested—and resetting to `H` whenever an even older commitment
  supersedes it. Let `T_u = T(utxo_height)` and `T_r = T(M.reveal_height)`
  evaluated in unsigned 64-bit arithmetic. Each hop requires:

  ```text
  W(T_u, T_r) = clamp(floor(max(0, T_r - T_u) / AGE_SPEED), W_min, W_max)
  T(H_spend) >= T_r + W(T_u, T_r)
  ```

| Parameter / UTXO Dormancy at Reveal | Candidate Value / Formula | Nominal Duration (k = 2) |
| --- | --- | --- |
| `AGE_SPEED` (`k`) | `1` or `2` (candidate: `2`, i.e. 1 day wait per 2 days dormancy) | — |
| Minimum floor (`W_min`) | `2,592,000–7,776,000` ticks (new / recently active UTXOs) | ~1–3 months |
| 2-year dormant UTXO | `(T_r - T_u) / 2` | ~1 year |
| 5-year dormant UTXO | `(T_r - T_u) / 2` | ~2.5 years |
| Optional ceiling (`W_max`) | `94,608,000–157,680,000` ticks (or uncapped; subject to review) | ~3–5 years |

- **Exact 52-byte eligibility aggregate:** Because `W(T_u, T_r)` is monotonically
  nondecreasing in `T_r` for any fixed `T_u`, and `HeightToTick` is strictly
  increasing in height, `T_r + W(T_u, T_r)` is strictly increasing in `T_r`.
  Evaluating all hops `M_0 .. M_{d-1}` therefore reduces **exactly** to
  checking `R_max = max_i(M_i.reveal_height)`:

  ```text
  T(H_spend) >= T(R_max) + W(T_u, T(R_max))
  ```

  Pass 1 therefore collapses each resolved entry into a fixed-size, 52-byte
  eligibility aggregate `(terminal_pk_hash, R_max)`, making Pass 2
  eligibility checks `O(1)` regardless of migration depth (this aggregate is
  sufficient for terminal identity and challenge-window evaluation, not by
  itself for hop-budget accounting or cache dependency tracking). *(If a future
  upgrade adds a non-monotonic acceleration rule, Pass 1 falls back to tracking
  per-class effective deadlines directly—e.g., an extra scalar in the
  aggregate.)*
- **Operational liquidity lifecycle:**

| Key State (H - 1 snapshot) | Ordinary Inline Auth | Migrated Replacement Auth |
| --- | --- | --- |
| Unrevealed commitment (active scheme) | Available | Unavailable |
| Confirmed reveal, waiting period pending | Unavailable | Unavailable |
| Confirmed reveal, waiting period satisfied | Unavailable | Available |
| Deprecated scheme, no migration | Unavailable | Unavailable |

Commitment incurs **zero liquidity interruption**; revealing a key pauses
spending under that key until its applicable waiting period completes.

### 5. Supplementary Authorization and Outer Transaction Envelope (Companion-CHIP Candidate)

To preserve existing script execution, exact `OP_TXVERSION` checks, legacy
BIP-143 signing preimages, and `OP_SIGHASH` + `OP_CHECKDATASIG` composability
without inflating `scriptSig` past 10,000 bytes, v0.4 evaluates an **extended
transaction envelope** (`outer_version = 5`, non-coinbase only):

```text
[outer_version = 5 (4B LE)]                              // context-free envelope marker
[Legacy TX Body: inner_version | vin | vout | nLockTime] // inner_version in {1, 2}; no nesting
[Non-Witness Leaf Count: CompactSize M]
[Non-Witness Leaves: NW_1 .. NW_M]                       // type (1B) || varbytes(payload)
[Witness Leaf Count: CompactSize K]
[Witness Leaves: W_1 .. W_K]                             // type (1B) || varbytes(payload)
```

- **Preserved inner semantics:** `OP_TXVERSION`, BIP-68 (`CSV`), and BIP-143
  `legacy_sighash` all observe `inner_version` (`1` or `2`). Immutable
  covenants checking `OP_TXVERSION == 2` or hardcoding `0x02000000` in
  reconstructed preimages remain compatible, and unmigrated co-signers' v1/v2
  signatures remain valid inside an enveloped spend. *(Note: the consensus
  `TXID` commits to the full envelope rather than `L_0`, so pre-signed
  descendants hardcoding `L_0` as `prev_txid` are outside scope.)*
- **Domain-separated Merkle-root `TXID`:** Let `L_0 = HASH256(Legacy TX Body)`.
  Distinct prefixes (`0x00` leaves, `0x01` internal nodes with `0x00 * 32` odd
  padding, `0x02` top root) bind `non_witness_root` (committing `L_0` and
  `appendix_nw_root`) and `witness_root` into a single `TXID`, giving SPV
  wallets and hardware signers a constant 2-hash (64-byte) proof of the
  standard v1/v2 `Legacy TX Body` without downloading multi-kilobyte PQ
  witnesses. All bytes count 1:1 toward block size, ABLA, and fees (no witness
  discount).
- **Tagged `sig_binding` (placeholders AND preserved legacy signatures):**
  Witness leaf `W_sigs` (`type = 0x02`) keys detached or supplementary
  signatures by `(pk_hash, target_digest, sig_binding)`, where:
    - `0x00 || CompactSize(L)`: canonical all-zero dummy (`0x00 * L`, or
      `0x00 * L || sighash_type` for `OP_CHECKSIG`/`OP_CHECKMULTISIG`), with
      `L = 1` or within the scheme's valid signature range. Supported for both
      migrated spends (`M = 1, K = 1`) and plain PQ witness detachment for
      active keys (`M = 0, K = 1`).
    - `0x01 || SHA256(sig_body)` (*triggered keys only — representation-preserving
      supplementary authorization*): preserves arbitrary non-dummy legacy
      signature bytes in `scriptSig` (after stripping and checking
      `sighash_type` for transaction checks, skipping legacy inline
      verification) while requiring supplementary authorization from
      `terminal_pk` over
      `w_digest = SHA256("BCH-WITNESS-SIG-v1" || pk_hash || target_digest || sig_binding)`.
      This enables continuity for contracts inspecting signature truthiness or
      hashes, as well as previously issued `OP_CHECKDATASIG` oracle
      attestations re-endorsed by the replacement key—without allowing
      possession of the compromised source key alone to satisfy the replacement
      authorization requirement (precise transaction-malleability guarantees
      and whether optional legacy verification is ever needed are specified
      separately).
- **`OP_SIGHASH` composability:** Because `OP_SIGHASH` outputs single-SHA256 of
  the signing preimage and `OP_CHECKDATASIG` hashes its message once, both
  `OP_CHECKSIG` and `OP_SIGHASH + OP_CHECKDATASIG` compute the identical
  `target_digest` and deduplicate to a single `W_sigs` entry in either
  `sig_binding` mode.
- **3-Pass parallel validation & resource accounting:**
    1. **Pass 1:** Canonical parse (strict sorting, minimal `CompactSize`, no
       duplicates/empty leaves), pre-DB early rejection (`W_sigs.sig_count`,
       merge-scan matching `NW_migrations` to `W_sigs`), density-bounded
       `migrations_db` resolution into 52-byte eligibility aggregates, and
       terminal-policy verification.
    2. **Pass 2:** Parallelizable input script execution against the `H - 1`
       snapshot with exact `CHIP-2021-05` `hashDigestIterations` and lookup
       `opCost` accounting (accounting for repeated hashing and lookup costs),
       plus `O(1)` tick-window checks against each input's `utxo_height`.
    3. **Pass 3:** Mandatory consumption assertion for every `NW_migrations`
       and `W_sigs` entry, transaction-level density-bounded `W_sigs`
       verification budget (`sum(scheme_verify_weight) <= floor(tx_bytes / BYTES_PER_VERIFY_UNIT)`,
       aligned with `CHIP-2026-06` weights—e.g., 1 for `secp256k1`, 33 for
       hybrid `secp256k1 + SLH-DSA-128s`), and parallel cryptographic
       verification.

## Specification and Implementation Status

| Component | Status |
| --- | --- |
| Historical priority and migration model | Active research |
| Advance commitment construction | Research candidate |
| Hardware signing profiles | Experimental |
| Wallet derivation and recovery | Specification pending |
| Tick-normalized challenge windows | Active research |
| Unbounded lifetime resolution | Research ongoing |
| Generalized transaction envelope | Candidate architecture |
| Supplementary authorization | Candidate architecture |
| Resource accounting | Benchmarking pending |
| Reference implementations | Planned |
| Cross-implementation test vectors | Planned |
| Activation dates | Not proposed |

## Modular Specification Index

To enable independent review, parallel implementation, and clean extraction of
companion CHIPs, v0.4 adopts the following modular repository layout (documents
marked *Planned* are being factored out from earlier v0.3 research notes):

```text
pqkm/
├── readme.md                         # Overview, requirements, architecture & index (this file)
├── specification/                    # Core consensus migration protocol (PQR Step 7)
│   ├── commitments.md                # [Active Research] Phase 1 commitment format & OP_CRYPTOCOMMIT (PQR Step 3)
│   ├── migration-state.md            # [Planned] migrations_db state machine, snapshots, undo & serialization
│   ├── reveal.md                     # [Planned] OP_CRYPTOCOMMIT -> PFX_MIGRATIONS reveal & mempool policy
│   ├── challenge-windows.md          # [Planned] Backward-aging tick windows & 52-byte eligibility aggregates
│   ├── authorization.md              # [Planned] Unified OP_*SIG semantics, compound keys & OP_SIGHASH parity
│   └── activation.md                 # [Planned] Phased gates & separate scheme-deprecation interface
├── wallet/                           # Interoperable wallet & recovery standards (PQR Steps 3-4)
│   ├── derivation.md                 # [Planned] Hardened m/20561' staging-key & secret derivation
│   ├── recovery.md                   # [Planned] Seed-recoverable vs. backup-recoverable profiles & discovery
│   └── hardware-signers.md           # [Planned] Device compatibility matrix & sig_mode 0x01/0x02 test results
├── extensions/                       # Companion-CHIP candidate: generalized TX envelope
│   ├── transaction-format.md         # [Planned] outer_version = 5 envelope & Merkle-root TXID
│   ├── detached-signatures.md        # [Planned] NW_migrations, W_sigs, tagged sig_binding & 3-pass validation
│   └── future-schemes.md             # [Planned] Seed-provenance ZK acceleration & cross-chain research
├── analysis/                         # Security, compatibility, performance & alternatives
│   ├── security-model.md             # [Planned] Formal properties, malleability bounds & cache invalidation
│   ├── compatibility.md              # [Planned] Script/covenant/multisig/oracle compatibility matrix
│   ├── resource-accounting.md        # [Planned] Benchmarks, opCost, hop & W_sigs density calibration
│   ├── economics.md                  # [Planned] State growth, burn analysis & external reveal fee sponsorship
│   ├── state-archival.md             # [Active Research] Research note: recoverable migration-state archival & GC
│   └── alternatives.md               # [Planned] Comparison vs. PFX/vin[0], TXv5 & CashTokens read-only inputs
├── vectors/                          # [Planned] Deterministic commitment, recovery, state & TX test vectors
└── implementation/                   # [Planned] Reference C++ / JS prototypes & differential tests
```

**Companion-CHIP extraction boundaries:**
- `specification/commitments.md` + `wallet/*` can be spun off first as the
  standalone **Phase 1 Advance Commitment & Recovery Standard** (PQR Steps 3–4).
- `extensions/transaction-format.md` + `extensions/detached-signatures.md` can
  be spun off as a standalone **Generalized Transaction Envelope & Detached
  Authorization CHIP**, serving both `CHIP-2026-06` large PQ spends and PQKM.

## Security Properties, Guarantees, and Limitations

### What PQKM Guarantees (Subject to Threat Model)

- **Monotonic historical priority:** A later commitment cannot supersede an
  already registered earlier valid commitment, and an earlier valid commitment
  can supersede a later registered record indefinitely (subject to ordinary
  reorganization bounds).
- **Pre-compromise anti-squatting:** Because `C` commits to a valid signature
  by the signing authority of `source_pk`, an adversary lacking the private key
  cannot accumulate fake historical priority prior to compromise—provided the
  signing authority is not induced to sign an attacker-selected migration
  digest via an unrestricted signing interface (`SC-2`).
- **No universal deadline and no official Q-day:** Consensus evaluates only
  objective blockchain ordering (`commit_height, commit_txid, commit_vout`) and
  tick-normalized maturity/challenge intervals.
- **Authorization integrity under preserved signatures:** Binding
  `sig_binding` inside `"BCH-WITNESS-SIG-v1"` ensures a party with a
  compromised key cannot alter preserved signature bytes or dummy lengths
  without invalidating the replacement key's signature.
- **Deterministic state rollback:** Block-start snapshot semantics and 1-to-1
  `PFX_MIGRATIONS` transitions ensure deterministic reorg handling and
  parallelizable block validation.

### What PQKM Does Not Guarantee

- **No permanent finality of migration records:** Waiting-period completion
  establishes spend eligibility, not proof that no older undisclosed commitment
  exists.
- **No reversal of completed spends:** Registering an earlier commitment
  protects remaining unspent holdings starting at the next block snapshot; it
  cannot reverse an already confirmed transaction.
- **Monitoring remains essential:** Holders relying on challenge windows must
  monitor `PFX_MIGRATIONS` transitions (via wallets, indexers, or watchtower
  services) to discover and contest competing claims before funds are spent.
- **Validation-context & cache discipline:** Because `migrations_db` introduces
  global contextual authorization state, full nodes MUST segregate
  cryptographic signature-verification caches from migration-dependent script
  and contextual transaction-validity caches, and revalidate affected mempool
  transactions whenever `migrations_db` changes across blocks or reorgs.
- **Canonical encoding vs. universal TXID non-malleability:** Canonical leaf
  ordering and `sig_binding` eliminate third-party extension/dummy malleation,
  but overall TXID stability also depends on the terminal signature scheme's
  own non-malleability properties (e.g., as noted in `CHIP-2026-06` v0.3 for
  hybrid signatures if one component weakens).

### Permissionless Recovery and Limits of Consensus

PQKM establishes the relative priority of valid, cryptographically
authenticated migration instructions using their historical ordering on the
Bitcoin Cash blockchain. The protocol does not determine a claimant's identity,
how a private key was obtained, legal title to holdings, or whether dormant
holdings have been abandoned.

No universal migration deadline is imposed; any party satisfying the
cryptographic authorization, priority, maturity, and spending rules is
evaluated identically. Broader legal and economic discussions—including
potential digital salvage frameworks for genuinely abandoned assets—are outside
the scope of this consensus specification (see [CHIP-2026-12_PQR](https://github.com/A60AB5450353F40E/pqr)
and [Babbush et al., 2026, Section VIII.C.2](https://quantumai.google/static/site-assets/downloads/cryptocurrency-whitepaper.pdf)).

## Deployment Dependencies and Phased Rollout

PQKM aligns with [CHIP-2026-12_PQR](https://github.com/A60AB5450353F40E/pqr)'s
decoupled tracks:

1. **Phase 1 — Commitment & Recovery Freeze (PQR Steps 3–4):** Reserve
   `OP_CRYPTOCOMMIT`, complete hardware-wallet firmware validation, publish
   cross-implementation recovery test vectors, and obtain directional ecosystem
   support so wallets can offer opt-in commitments (PQR Step 5) using
   confidential staging keys.
2. **Phase 2 — Migration & Envelope Activation (PQR Step 7 / Track B2):**
   Activate `OP_CRYPTOCOMMIT` reveals, `PFX_MIGRATIONS`, `migrations_db`,
   tick-normalized windows (building on May 2027's accepted `CHIP-2025-03`), and
   the `outer_version = 5` envelope. Independent of `CHIP-2026-06`; allows
   voluntary rotation to hashed `secp256k1` keys and live mainnet testing.
3. **Parallel Track — Native PQ Registry (`CHIP-2026-06`, PQR Step 6 / Track
   B1):** Activates native hybrid/PQ `OP_*SIG` dispatch (`secp256k1 +
   SLH-DSA-SHA2-128s` and extensible registry) in either order relative to
   Phase 2.
4. **Separate Consensus Decision — Scheme Deprecation:** Restricting ordinary
   inline spending under standalone `secp256k1` (or any future compromised
   policy) requires an explicit, separately evaluated consensus activation—never
   implicitly bundled with Phase 1 or Phase 2 unless an emergency warrants it.

## Open Design Questions and Future Research

1. **Truly unbounded lifetime resolution (R15):** While
   `BYTES_PER_MIGRATION_HOP` removes the fixed eight-hop limit, transaction
   size limits still impose a practical depth ceiling. Evaluate whether
   dynamic-tree in-memory indexing (e.g., Link-Cut Trees with `O(log N)`
   resolution and subtree `R_max` aggregates) is ever warranted or if
   density-bounded walks are sufficient in practice.
2. **Hardware-wallet `sig_mode = 0x02` freeze:** Validate concrete
   `virtual_prev_tx`/`virtual_tx` templates (e.g., `OP_RETURN` vs. two-output
   P2PKH fee-bearing template) across target legacy hardware devices and verify
   deterministic restoration before Phase 1 lock-in.
3. **Transaction abstraction finalization:** Complete comparative evaluation of
   the `outer_version = 5` envelope vs. native `nVersion = 5` (including SPV,
   hardware-wallet, indexer, and `CHIP-2025-01` TXv5 convergence trade-offs)
   and decide on companion-CHIP extraction.
4. **Benchmark-calibrated consensus constants:** Derive exact values for
   `BYTES_PER_MIGRATION_HOP`, `BYTES_PER_VERIFY_UNIT` (accounting for minimum
   8-byte DER ECDSA vs. Schnorr vs. 7,921-byte hybrid entries), Pass 2 lookup
   `opCost`, and deserialization caps from reproducible multi-architecture
   benchmarks (including non-accelerated ARM/RISC-V).
5. **State-growth pricing and external reveal sponsorship:** Calibrate
   `MIN_MIGRATION_INSERT_BURN` (or alternative permanent-state pricing),
   quantify physical LevelDB/chainstate/undo overhead, and standardize
   permissionless fee-sponsorship workflows for holders returning with only
   legacy backups.
6. **Multisig interoperability with `CHIP-2026-06` v0.3:** Specify and
   vector-test exact precedence and error codes across both bit-field
   Schnorr/scheme `OP_CHECKMULTISIG` and legacy null-dummy ECDSA
   `OP_CHECKMULTISIG`.
7. **Optional acceleration via zero-knowledge proofs of wallet seed
   provenance:** Evaluate whether ZK proofs of HD key derivation
   ([Osuntokun, 2026](https://groups.google.com/g/bitcoindev/c/Q06piCEJhkI);
   [Botta et al., ZKPoSP, 2026](https://eprint.iacr.org/2026/1508)) could
   safely shorten waiting periods for eligible HD wallets without weakening
   earlier-commitment priority or excluding non-HD wallets (R17).
8. **Cross-chain commitment interoperability:** Investigate compatible
   `Sign Message` commitment formats and optional re-anchoring across BTC and
   BCH (drawing on open-source work such as [Q-Proof](https://github.com/timechainimmortality/q-proof))
   while strictly preserving BCH consensus independence and explicit network
   authorization.
9. **Large PQ remigration reveal payloads:** For future schemes whose
   signatures exceed `MAX_SCRIPT_ELEMENT_SIZE` (`10,000` bytes), evaluate
   either raising script element limits or adding a witness leaf type for
   detached `OP_CRYPTOCOMMIT` reveal payloads.
10. **Migration cycles and recovery:** Specify whether cyclic migration state
    is prohibited at registration or permitted but ineligible for spending,
    including simultaneous block-level reveals, supersession, deterministic
    rollback, bounded cycle detection, and recovery from invalid or cyclic
    target relationships.
11. **Recoverable migration-state archival:** Evaluate expiring long-inactive
    `migrations_db` records into authenticated blockchain history (leveraging
    self-archiving 101-byte `PFX_MIGRATIONS` outputs or optional compact
    archive transactions) with permissionless SPV restoration, comparing compact 52-byte
    authoritative locators against zero-residual-state post-deprecation
    eviction. See [analysis/state-archival.md](analysis/state-archival.md).
12. **Commit-age acceleration (`T_c - T_u` unproven gap):** Because no
    post-`commit_height` commitment can supersede an earlier one, evaluate
    bounding backward aging to the unproven gap `max(0, T(commit_height) - T_u)`
    instead of `max(0, T_r - T_u)`. This lets early commitments unlock UTXOs
    faster without requiring any consensus Q-Day checkpoint (while keeping
    classical-theft protection over `[T_u, T_c]` and floor `W_min`), subject to
    evaluating multi-hop staging-key interactions (where Hop 2 is committed
    later than Hop 1) and chain-level `W_max` / 60-byte `(terminal_pk_hash,
    R_max, S_max)` aggregate semantics.

## References

- Nakamoto, S. (2008-10-31).
  [Bitcoin: A Peer-to-Peer Electronic Cash System](https://bitcoin.org/bitcoin.pdf).
- Stewart, I., Ilie, D., Zamyatin, A., Werner, S., Torshizi, M. F., &
  Knottenbelt, W. J. (2018).
  [Committing to Quantum Resistance: A Slow Defence for Bitcoin against a Fast Quantum Computing Attack](https://eprint.iacr.org/2018/213)
  (`IACR ePrint 2018/213`).
- Dreyzehner, J. (2021–2025).
  [CHIP-2021-05: Targeted Virtual Machine Limits](https://github.com/bitjson/bch-vm-limits)
  (Active May 2025).
- bitcoincashautist (2021-12-23).
  *Bitcoin Cash Node Technical Bulletin: Evaluate Viability of Transaction Format or ID Change*.
- bitcoincashautist (2023-11).
  [Quantum-resistant One-time-use Lock](https://bitcoincashresearch.org/t/quantum-resistant-one-time-use-lock/1197).
- Dreyzehner, J. (2024–2025).
  [CHIP-2024-12: Pay to Script (P2S)](https://bitcoincashresearch.org/t/chip-2024-12-p2s-pay-to-script/1451)
  (Active May 2026).
- Dreyzehner, J. (2025).
  [CHIP-2025-01: TXv5 (Transaction Version 5)](https://bitcoincashresearch.org/t/chip-2025-01-txv5-transaction-version-5/1490).
- Dreyzehner, J. (2025).
  [Quantumroot: Quantum-Secure Vaults for Bitcoin Cash](https://blog.bitjson.com/quantumroot/).
- bitcoincashautist (2025–2026).
  [CHIP-2025-03: Faster Blocks for Bitcoin Cash](https://gitlab.com/0353F40E/fablous)
  (Accepted — Mainnet activation May 15, 2027).
- Babbush, R., et al. (2026-03-30).
  [Securing Elliptic Curve Cryptocurrencies against Quantum Vulnerabilities: Resource Estimates and Mitigations](https://quantumai.google/static/site-assets/downloads/cryptocurrency-whitepaper.pdf)
  (Google Quantum AI).
- Osuntokun, O. (2026-04-08).
  [Post-Quantum BIP-86 Recovery via zk-STARK Proof of BIP-32 Seed Knowledge](https://groups.google.com/g/bitcoindev/c/Q06piCEJhkI).
- bitcoincashautist (2026-04-10).
  [Quantum-Resistant Bitcoin Cash: A Challenge-Based Transition Protocol](https://bitcoincashresearch.org/t/quantum-resistant-bitcoin-cash-a-challenge-based-transition-protocol/1804).
- mainnet_pat & bitcoincashautist (2026).
  [CHIP-2026-06: Post-Quantum and Hybrid Signatures](https://gitlab.com/mainnet-pat/chip-2026-06-generic-sigs)
  (v0.3 Draft; [discussion](https://bitcoincashresearch.org/t/chip-2026-06-post-quantum-and-hybrid-signatures/1864)).
- bitcoincashautist (2026).
  [`OP_SIGHASH` for Bitcoin Cash](https://gitlab.com/0353F40E/sighash) (Proposed).
- Botta, V., Pospieszalski, M., Ragnoli, E., & Ranvier, J. (2026).
  [ZKPoSP: Post-Quantum Zero-Knowledge Proofs for Hierarchical Deterministic Wallets](https://eprint.iacr.org/2026/1508)
  (`IACR ePrint 2026/1508`).
- Chaum, D. (2026).
  [Q-Proof](https://github.com/timechainimmortality/q-proof).
- bitcoincashautist (2026-12-16).
  [CHIP-2026-12_PQR: Bitcoin Cash Post-Quantum Readiness Roadmap](https://github.com/A60AB5450353F40E/pqr)
  (v1.0; [discussion](https://bitcoincashresearch.org/t/chip-2026-12-pqr-bitcoin-cash-post-quantum-readiness-roadmap/2823)).

## Changelog

- **v0.4 (WIP) – 2026-12-16**
    - Updated title and ID to *CHIP-2026-12_PQKM: Post-Quantum Key Migration for Bitcoin Cash*, explicitly linking to `CHIP-2026-12_PQR` v1.0 and adding formal Design Requirements (R1–R18), a Liveness & Operational Assumptions subsection, and a Specification & Implementation Status table.
    - **Modular architecture & companion-CHIP boundaries:** Refactored `readme.md` into an architectural overview and specification index separating Phase 1 commitments/recovery, core consensus migration state, and the generalized transaction envelope.
    - **Faster Blocks (`CHIP-2025-03`) tick integration:** Separated raw block height (immutable commitment priority) from 1-second ticks (`COMMIT_MATURITY_TICKS = 60000` and tick-normalized age-sensitive challenge windows).
    - **Uniform SHA-384 commitment & identity digests (2026-12-17 / 2026-12-19):** Upgraded `m`, `C`, `source_pk_hash`, and `target_pk_hash` to SHA-384 and widened `secret` to 48 bytes (50-byte `OP_CRYPTOCOMMIT` outputs), aligning `sig_mode = 0x00` with `CHIP-2026-06` v0.4 `OP_CHECKDATASIG` semantics (`SHA-256(m)` internal to `secp256k1`, pure `00 || 00 || m` for `SLH-DSA`); added mainnet vs. non-mainnet domain tags and tightened `SC-2`, `SC-3`, `SC-6`, `SC-9`, and `sig_mode = 0x02` criteria.
    - **`PFX_MIGRATIONS` state-partition outputs & backward-aging windows (2026-12-19):** Replaced `OP_CRYPTOMIGRATE` with a uniform `101 B` self-archiving byte-0 `PFX_MIGRATIONS` output (`PFX_MIGRATIONS || source_pk_hash || target_pk_hash || commit_height`) driving the `'M'` partition in `chainstate` without prior-state inputs on overwrite, and replaced the 3-tier step table + `first_reveal_height`/`W_reset` with continuous backward-aging proportional windows (`W(T_u, T_r) = clamp(floor(max(0, T_r - T_u) / AGE_SPEED), W_min, W_max)`), shrinking records to `140 B` and eligibility aggregates to `52 B` (`(terminal_pk_hash, R_max)`).
    - **Density-bounded remigration:** Replaced `MAX_MIGRATION_HOPS = 8` with a density-bounded per-TX hop budget (`BYTES_PER_MIGRATION_HOP`) over single-hop `migrations_db` edges while keeping truly unbounded resolution open for further research.
    - **Indivisible compound identities & `CHIP-2026-06` v0.3 alignment:** Specified atomic migration identity over complete serialized public-key elements, distinguished recognized registry tags from permitted active authorization policies, and aligned `OP_SIGHASH` composability.
    - **Outer transaction envelope & tagged `sig_binding`:** Upgraded the candidate extension to an `outer_version = 5` envelope enclosing `inner_version` (`1` or `2`) for exact `OP_TXVERSION` and BIP-143 preimage compatibility, and added `sig_binding` (`0x00` zero placeholders and `0x01` representation-preserving `SHA256(sig_body)` supplementary authorization).
    - **Normative precision:** Reconciled liquidity lifecycle claims, added seed- vs. backup-recoverable wallet profiles and Phase 1 cross-wallet acceptance criteria, removed speculative legal provenance tables in favor of consensus-limit boundaries, and documented open research items (ZK seed-provenance acceleration, Q-Proof interoperability, external reveal sponsorship, migration cycles, commit-age acceleration, and recoverable state archival in `analysis/state-archival.md`).
- **v0.3 (WIP) – 2026-12-11**
    - Architectural rewrite replacing CashTokens NFTs, TXID unpacking, Path A/B partitioning, and challenge bonds with a dedicated consensus `migrations_db`, prunable byte-0 `OP_CRYPTOMIGRATE` outputs, multi-mode commitments, and a Merkle-root transaction extension with canonical dummies.
- **v0.2 – 2026-12-04**
    - Unified migration targets onto P2SH32, adding Script PQ vault targets and multi-commitment hedging.
- **v0.1 – 2026-12-04**
    - Initial CHIP draft superseding the April 2026 concept paper.

## Copyright

This document is placed in the public domain / MIT-0.
