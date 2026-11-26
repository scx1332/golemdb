# Pruning implementation plan

Pruning discards what only commits older than a node's retention window reach. It has three parts:

1. **Trie GC:** delete trie rows no root in the window reaches. **Done** (#84, #85, #118).
2. **History pruning:** delete `*ChangeSet` rows before the window and trim `*History` sets.
3. **Immutable-data pruning:** delete shard files whose whole commit span is before the window,
   with their metadata.

**GolemDB pruning is not the host's expiry.** A host expiring entities (as Arkiv does) issues
ordinary `delete`s: deterministic, under consensus. GolemDB pruning frees what those leave behind,
and is node-local: never part of the commitment, so nodes with different windows agree on every
root.

The previous plan, with the trie GC design and measurements, is
[pruning-implementation-plan.md](pruning-implementation-plan.md).

## Status

| # | Iteration | Status | Depends on |
| --- | --- | --- | --- |
| 1–2 | Pruning crate, trie GC | merged (#84, #85, #118) | — |
| 3–4 | Retention config and reporting | `with_pruning` merged; reporting superseded by the history floor (#172); `#minRetention` open (#154) | — |
| 5 | History floor as the earliest commit | not started | #172 |
| 6 | Gap detection | not started | — |
| 7 | Immutable-data pruning | not started (#146) | its prerequisites |
| 8 | History pruning | not started (#128, #170) | 5, history stack (#133–#172) |
| 9 | Offline `compact` tool | open, unreviewed (#116, #144) | 5–8 |
| 10 | GC performance (optional) | not started | 5, benches (#155) |

`#minRetention` can be decided at any time; no code waits on it. Related: #131 (pruning safety
validation), #155 (pruning benches).

## Principles

- **One crate.** `golemdb-pruning` owns the configuration, the floors and every sweep; `branch`
  calls it. The offline tool is a separate crate (`compact`), as it needs `branch`.
- **Inside the commit.** Sweeps run in the commit's transaction, after the sealed rows are replayed,
  under one per-commit cap. Only immutable-data file deletion runs after the commit.
- **One floor.** `Superblock.history_floor` is the earliest commit the node serves. Each commit
  raises it to `head − W`, never lowers it; reads below it are refused first, and deletion follows
  at its own pace, so no reader sees a half-deleted commit.
- **The window is node-local and runtime** (`OpenConfig::with_pruning`). Growing it cannot restore
  what is gone; the floor keeps that honest.
- **No committed state.** `Stale`, the floors and the gap marker are uncommitted, like `Roots`.
- **Only the trie needs listing.** Change sets are keyed by commit and shards by commit span, so
  history and immutable data catch up online after pruning was off; trie rows superseded meanwhile
  are found only by the offline tool.

## 5. History floor as the earliest commit

On #172 nothing raises the floor, and `validate_target` uses `max(floor, head − W)` from the current
config: after the window grows, or with pruning off, a node claims commits GC already deleted.

- `stage` raises the floor to `max(floor, cutoff)` before any sweep.
- `validate_target` refuses below the floor and drops its config argument.
- Trie rows are due once superseded at or below the floor; `Roots` below it go, paced (uncapped
  today: turning pruning on after a long archival run deletes one row per past commit at once).
- One call from `stage` raises the floor and runs every sweep under a shared cap, so iterations 7
  and 8 plug in without changing `branch`. Trace the `Stale` backlog there.
- Future query-at-commit and proof paths check the floor through `validate_target`.

## 6. Gap detection

A commit without pruning lists nothing in `Stale`, so its superseded trie rows leak.
`Superblock.listed_since` is 0 at genesis; a commit without pruning deletes it, a commit with
pruning and no marker writes its own commit. Opening with pruning and a marker above 0 (or none)
warns and points to the tool, which resets it to 0.

## 7. Immutable-data pruning

A shard `[s, s + #shardSpan)` expires once `s + #shardSpan ≤ floor`.

**Prerequisites:**

- **Newest key wins.** `bind_key` returns `AlreadyExists` for a bound key; design §11 says the newest
  row wins, "so no commit outcome depends on how much history a node retains". With pruned
  bindings, a reused key would succeed on a pruned node and fail on an archival one.
- **Ordinals from metadata.** With no file left, `append` restarts a segment at ordinal 0, so a
  quiet segment whose only file expires breaks. Take the next ordinal from `end_ordinal_at`, or
  never delete a segment's newest file.
- **Recovery from a floor.** `recovery_ranges` requires ranges from ordinal 0, and `recover` a file
  per range.

**Design:**

- A per-segment floor row (first retained shard and ordinal), raised before anything is deleted.
  Ordinal allocation, `shard_start_for_ordinal` and recovery start from it (F03).
- The sweep deletes range rows and key bindings below it, paced: from the front of
  `1 ‖ segment ‖ ordinal`, the forward binding only if it still points at that ordinal.
- After the commit, under the cleanup lock, delete expired files (`.jar` / `.off` before `.conf`);
  errors retry next commit, and `recover` already removes files outside its ranges.
- Reads below the floor: `rows_of` returns `CommitOutsideHistory`, `get` a new `Pruned`, a key
  `NotFound`. Never an empty result or `Corrupt`, including for a reader on an older snapshot.

Independent of iterations 5 and 8: until 5 lands, segment floors follow `cutoff(head)`.

## 8. History pruning

A read at `T` uses the item's first change strictly after `T`, so change sets of commits at or
below the floor are unreachable. No read path iterates a set, so deletion may lag the floor.

- Delete change-set rows at or below the floor, oldest first: keyed by commit, the table is its own
  progress.
- Trim those commits from the deleted rows' items' sets, sorted and deduplicated; delete emptied
  sets.
- **Trim, don't keep sets.** Every commit creates a new `#roots ‖ (c − 1)` cell, so untrimmed history
  grows by a row per commit forever. Trimming makes historical-read costs depend on retention,
  which #159's metering spec already accepts, and D05 5.7 has no consensus-path historical read.

## 9. Offline `compact` tool (last)

Shrinking the MDBX file needs a stopped node, and only the tool finds trie rows leaked while pruning
was off. #116 marks rows reachable from the retained roots, deletes the rest, and copies the store
compacted. To land it:

- Rebase on `main`; drop the `#minRetention` check and the bitmap code the flat index removed.
- Open through the API's genesis validation, not its own `hash_fn` parsing.
- Raise the floor before deleting `Roots`; reset the gap marker.
- Run the history and immutable-data sweeps uncapped before compacting.

## 10. GC performance (optional)

The fastest trie GC design measured was dropped in review (#84) for a simpler one: one `Stale` row
per superseded row, and a batch of the oldest due rows once `MIN_BATCH_ROWS` are due. The reasons:
simplicity first, tuning parameters that are hard to choose, issues found in review, and a target
scale (1,000–2,000 records per commit) where a few percent matter little. The cost of the simpler
design: higher mean overhead, and spiky commits, since GC runs on few commits and makes those
several times slower (#118 halved the spikes with smaller batches).

Revisit only if benches (#155) at the target load show GC overhead or spikes matter. Candidates,
from the [previous plan's appendices](pruning-implementation-plan.md#appendix-potential-optimizations):

- **The original design:** sorted `Stale` chunks per commit, epochs of 50 commits drained by a k-way
  merge, deleting twice the rows registered per commit. +3% / +5% mean overhead against +24–36% for
  the batches as first merged, and no commit much above twice the others; about 220 lines against 70.
- **Cached batches:** sort a larger batch once and delete a slice per commit (+12% mean), at the
  cost of an in-memory cache and a check that the previous commit landed.
- **MDBX:** a larger `rp_augment_limit` keeps the free list flat (330 MiB to 105 MiB over 2,200
  commits); cached table handles cut every `put` and `delete`. Both help every write, not only GC.

## `#minRetention`

The design puts it in `#params` (D05) and metering calibrates weights against it (D4). Two
guarantees are mixed: every node keeps at least `#minRetention`, and every node refuses at
`head − #minRetention` on the consensus path. No option below gives the second; D05 5.7 says
validators make no consensus-path historical read.

| | A: in genesis, default 0 | B: none; the host enforces it | C: host minimum in `OpenConfig` |
| --- | --- | --- | --- |
| For | shared by every node | no network policy in GolemDB; current code | checked in GolemDB, outside genesis |
| Against | enters genesis identity and the commitment (#106 objection) | every host re-checks | each host must pass the same value |

B and C move the parameter out of design §1/§4, metering D4 and `CHANGES.md`.

## Open questions

- Per-segment windows for immutable data (design §11 expects headers kept longer than bodies)?
- A minimum window above 0, for readers that reopen an old commit across transactions?
- A separate, shorter proof window (D05 option B)? It would need a second floor.
