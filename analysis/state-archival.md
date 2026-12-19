# PQKM Research Note: Recoverable Migration-State Archival

        Document: analysis/state-archival.md
        Parent CHIP: CHIP-2026-12_PQKM (v0.4 WIP)
        Status: Active Research (Non-Normative Research Note)
        Last Edit Date: 2026-12-19

> **Research status:** This document explores long-term consensus state-bloat
> mitigation for `migrations_db` and unrevealed `OP_CRYPTOCOMMIT` outputs. It
> is **not** a Phase 1 dependency and does not alter the commitment format in
> `specification/commitments.md`.

## 1. Motivation: Expire the Storage Obligation, Not the Authorization

Unlike the UTXO set—which contracts whenever outputs are spent—a naive
key-level `migrations_db` grows monotonically over the lifetime of the
blockchain. Even after every UTXO associated with a migrated `source_pk` has
been spent, consensus cannot simply delete the record and treat `source_pk` as
never migrated:

1. Future transactions may send funds back to an address referencing
   `source_pk`, and
2. Historical priority (`Priority(O)`) must continue to prevent a later
   compromised-key commitment from overriding an already established migration.

At the same time, keeping full 140-byte migration records (under SHA-384
identities) permanently resident in hot consensus state for keys untouched for
a decade or more is an avoidable long-term storage burden.

This note evaluates **recoverable garbage collection (archival)**: moving
long-inactive migration records out of active consensus state into
authenticated blockchain history while allowing permissionless restoration via
a single historical transaction SPV proof.

**Core principle:** *Expire the hot-storage obligation, never the cryptographic
authorization or its historical priority.*

## 2. State-Growth Context: `migrations_db` vs. Unrevealed Commitments

Any state-bloat analysis must account for **both** persistent structures
introduced by PQKM (logical byte sizes under SHA-384, excluding LevelDB/index
overhead):

| State Object | Unit Size | 10M Entries | 100M Entries | 1B Entries |
| --- | --- | --- | --- | --- |
| Unrevealed `OP_CRYPTOCOMMIT` UTXO (serialized output) | 59 B | 590 MB | 5.9 GB | 59 GB |
| Active `migrations_db` record (48B key + 92B value) | 140 B | 1.40 GB | 14.0 GB | 140 GB |
| Archived locator (`source_pk_hash -> height`, Model 1) | 52 B | 520 MB | 5.2 GB | 52 GB |

Two observations follow immediately:

- Prior to a cryptographic breakthrough, **unrevealed `OP_CRYPTOCOMMIT` UTXOs**
  will likely outnumber revealed `migrations_db` entries by 10x–100x.
  Unrevealed commitments sit in the ordinary UTXO set and are subject to future
  general UTXO-commitment/pruning research (e.g., Utreexo).
- Post-breakthrough (and across decades of successive PQ algorithm transitions),
  `migrations_db` becomes permanently cumulative unless inactive edges can be
  archived.

## 3. Architectural Invariants for Safe Archival

A recoverable archival mechanism MUST preserve PQKM's core security properties:

1. **Archive single-hop edges, never flattened chains:** Multiple keys may
   share an intermediate key (`A -> B -> C`, `X -> B -> C`). Archiving
   flattened chains recreates the fan-in invalidation problem if `B` is later
   superseded (`B -> D`). Archiving individual single-hop edges preserves
   constant logical updates per supersession and lets Pass 1 resolve current
   paths uniformly across active and restored edges.
2. **No silent restoration of compromised inline authority:** Archiving an
   edge MUST NOT allow an ordinary inline spend under `source_pk` while
   `source_pk`'s original scheme remains permitted.
3. **No stale-archive resurrection:** If a key is migrated (`A -> C`,
   `commit_height = 200`), archived (`Archive #1`), later superseded by an
   older commitment (`A -> B`, `commit_height = 100`), and archived again
   (`Archive #2`), consensus MUST prevent an attacker from resurrecting
   `Archive #1` and spending immediately under `C`.
4. **No repeated fees or lost priority:** Restoring an authoritative archived
   record MUST preserve its original `(commit_height, commit_txid, commit_vout,
   reveal_height)` and MUST NOT require a new
   `MIN_MIGRATION_INSERT_BURN` or a signature from `source_pk` or `target_pk`.
   Anyone with access to prunable blockchain history can submit the SPV proof.

## 4. How the Archived Record Lives On-Chain (Two Options)

No separate "archive hash" is needed: Bitcoin Cash blocks already authenticate
every transaction via their Merkle root and proof-of-work header chain. Two
on-chain encodings are worth comparing:

### Baseline (Built-In): Self-Archiving `PFX_MIGRATIONS` Reveals (`101 B`)

Every valid reveal pairs an `OP_CRYPTOCOMMIT` input at `inputs[i]` (providing
`commit_txid` and `commit_vout`) with a `101 B` `PFX_MIGRATIONS` output at
`outputs[i]` inside a block at `reveal_height`:

```text
PFX_MIGRATIONS (1B)
|| source_pk_hash (48B)
|| target_pk_hash (48B)
|| commit_height (4B LE)
```

| Record Field | Source in Self-Archiving Reveal |
| --- | --- |
| source_pk_hash | Paired PFX_MIGRATIONS output |
| target_pk_hash | Paired PFX_MIGRATIONS output |
| commit_height | 4-byte field in PFX_MIGRATIONS |
| commit_txid | Paired reveal input outpoint |
| commit_vout | Paired reveal input outpoint |
| reveal_height | Containing block height of reveal TX |

- **Pros:** Zero cleanup transactions, zero new opcodes, zero miner
  coordination for archival. Spending `+4 B` per `PFX_MIGRATIONS` output at
  Phase 2 launch future-proofs every migration record for single-TX SPV
  recovery in a later upgrade, even if archival is not activated initially.
- **Cons:** The SPV restoration payload must carry the full original reveal
  transaction (potentially ~8.2 KB for a `CHIP-2026-06` hybrid reveal, or
  substantially larger if many reveals are batched into one transaction unless
  reveal-TX size is bounded).

### Optional Future Compact Alternative: Dedicated Archive Output (`PFX_MIGRATION_ARCHIVE`)

When an active edge satisfies its inactivity threshold, consensus permits (or
enforces via bounded cleanup) a dedicated transaction output replicating the
exact 140-byte migration record:

```text
PFX_MIGRATION_ARCHIVE (1B)
|| source_pk_hash (48B)
|| target_pk_hash (48B)
|| commit_height (4B LE)
|| commit_txid (32B)
|| commit_vout (4B LE)
|| reveal_height (4B LE)
```

- **Pros:** Tiny (~170–220 B) SPV restoration payload regardless of how large
  the original reveal transaction was (e.g., 8.2 KB hybrid reveals or batched
  reveals). Explicit on-chain archival event.
- **Cons:** Adds a prefix byte, requires on-chain archival transactions (and an
  incentive or miner rule to publish them), and adds chain data at expiration.

## 5. Two Residual-State Models (Storage vs. Security Trade-Off)

The hardest consensus problem in recoverable archival is **membership and
freshness**: once a record leaves active `migrations_db`, how does a validator
know (a) that `source_pk` was ever migrated, and (b) which historical archive
is the latest authoritative one?

### Model 1: Compact Authoritative Locator (52 Bytes, Zero Security Regression)

When an active 140-byte record is archived, replace it in an
`archived_migrations_db` table with a 52-byte entry:

```text
source_pk_hash (48 B) -> authoritative_height (4 B)
```

where `authoritative_height` is the block height of the unique archive
transaction or the latest `PFX_MIGRATIONS` reveal transaction, relying on
PQKM's per-block uniqueness rule (at most one reveal or archive per
`source_pk_hash` per block).

- **Storage savings:** `140 B -> 52 B` (~62.9% logical reduction; `140 GB -> 52
  GB` at 1B records).
- **Immediate, zero-delay resurrection:** Because `authoritative_height` pins
  the exact latest consensus record, stale archives cannot match it. Submitting
  the 1-TX SPV proof restores the full 140-byte record immediately with **no
  new challenge window**, and can even be bundled atomically inside a spending
  transaction (`NW_migration_restorations`).
- **Pre-deprecation safe:** Works even while `source_pk`'s original scheme is
  still active, because absence from `active_migrations_db` still hits
  `archived_migrations_db` and blocks legacy inline spends.
- **Offline protection preserved:** Later competing reveals still see the
  archived locator and cannot silently register a lower-priority claim while
  the holder is offline. Because the 52-byte locator omits
  `(commit_height, commit_txid, commit_vout)`, a valid higher-priority
  supersession targeting an archived `source_pk_hash` MUST either first restore
  the archived record or atomically bundle its SPV restoration proof so
  consensus can verify `Priority(new) < Priority(archived)`.

### Model 2: Zero-Residual-State Eviction (0 Bytes, Post-Deprecation Only)

Completely remove expired records from consensus state (`0 B` residual),
permitted **only after `source_pk`'s original authorization scheme has been
deprecated** (so an empty lookup cannot re-enable legacy inline spends) and
after all challenge windows on the record have elapsed.

- **Storage savings:** `140 B -> 0 B` (100% reduction in active consensus state
  for inactive post-deprecation records).
- **Trade-offs introduced by forgetting membership:**
    - *Stale-archive risk:* Because consensus no longer tracks whether
      `Archive #2` (`commit_height = 100`) superseded `Archive #1`
      (`commit_height = 200`), resurrecting a record into an empty slot cannot
      safely grant zero-delay spendability; it requires either a short
      resurrection dispute window (e.g., `W_min`) so anyone holding a
      higher-priority archive can overwrite it, or a global authenticated
      dictionary root.
    - *Monitoring obligation:* While evicted, an adversary with a CRQC can
      reveal a brand-new lower-priority commitment (`A -> X`) into the empty
      slot. Anyone watching can immediately overwrite `A -> X` using the older
      archive SPV proof (`Priority(Archive) < Priority(X)`), but the holder
      (or watchtowers) must monitor for such claims during `X`'s challenge
      window—weakening offline protection compared to Model 1.

| Property | Model 1 (52B Locator) | Model 2 (0B Eviction) |
| --- | --- | --- |
| Residual logical state per archived key | 52 B | 0 B |
| Safe before source scheme deprecation | Yes | No |
| Blocks stale archive resurrection automatically | Yes | No (needs dispute window or accumulator) |
| Zero additional challenge window on restore | Yes | No (for empty-slot restore) |
| Protects offline holders from later QC reveals | Yes | No (relies on challenge monitoring) |
| Works with atomic restore-and-spend | Yes | Only if already active |

## 6. Activity Tracking Without Mutating `OP_*SIG`

Refreshing an inactivity timeout on every `OP_CHECKSIG` / `OP_CHECKDATASIG`
must NOT turn read-only parallel script execution into synchronous database
writes. Instead:

- **Epoch-quantized post-block refresh:** Quantize activity into coarse epochs
  (e.g., `ACTIVITY_EPOCH_TICKS = 31,536,000`, ~1 year) with an inactivity
  threshold of multiple epochs (e.g., 10 epochs / ~10 years).
- **Deduplicated post-block updates:** Each validated block collects the set of
  migration edges actually traversed by successful covered signature operations
  in confirmed transactions. Post-block, only edges whose stored
  `last_activity_epoch` is strictly less than `current_epoch` are updated—at
  most one write per key per year, with bounded undo data and zero impact on
  parallel Pass 2 validation. Restoring an archived record initializes its
  `last_activity_epoch = current_epoch` so it is not immediately re-eligible
  for archival in the same block.
- **No synchronized cleanup cliffs:** Separate *archival eligibility*
  (inactivity threshold reached) from *archival execution* (bounded per-block
  cursor or voluntary archive transactions) so millions of keys never trigger a
  single-block validation spike.

## 7. Open Research Questions

1. **Bounding SPV restoration payload sizes:** Because Phase 2 `PFX_MIGRATIONS`
   outputs already include the `+4 B` `commit_height` self-archiving field, evaluate whether
   reveal transactions need a size/batching cap (or whether an optional compact
   `PFX_MIGRATION_ARCHIVE` output is ever warranted) to keep future SPV
   restoration proofs small.
2. **Accumulator / membership-filter hybrids:** Investigate whether an
   authenticated dictionary (e.g., Sparse Merkle Tree or Utreexo-style
   accumulator) paired with a compact non-membership structure can combine
   Model 1's security guarantees with sub-52-byte residual storage without
   burdening ordinary unmigrated transactions.
3. **Unrevealed commitment archival:** Evaluate whether long-dormant
   `OP_CRYPTOCOMMIT` UTXOs can share general BCH UTXO-commitment/stateless
   proof infrastructure.
4. **Historical data availability:** Define wallet backup conventions so
   holders (or public archive indexers) retain the ~180 B archive TX or
   original reveal TX and Merkle branch needed for permissionless restoration.
