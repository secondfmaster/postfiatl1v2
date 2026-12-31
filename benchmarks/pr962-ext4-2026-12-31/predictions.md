# Pre-Run Predictions: PR #962 Matched-Pair Degraded-Store Load Benchmark (Real ext4)

- **Recorded Timestamp (UTC):** `2026-12-31T08:38:00Z` (before compiling or running any benchmark)
- **Machine:** `pfrp2` (16-core AMD EPYC-Rome, 30 GiB RAM, Linux 7.0.0-44-generic x86_64)
- **Disk / Filesystem:** Real `/dev/sda1` (`ext4`), `TMPDIR=/home/heartcenter/.cache/pft-bench-ext4` (not `tmpfs`)
- **Harness:** Identical `crates/node/tests/cobalt_v2_load_benchmark.rs` (`--release --offline --locked`), 6 separate validator processes + 6 separate Cobalt worker processes, `125 s` duration, `20 tx/s` open-loop payments + 1 Cobalt amendment/min (`2` scheduled amendments).
- **Matched Pair Commits:**
  - **Before (exact PR #962 merge-base):** `7ab5b1a8b00f258e249d877b927b1880b7f7113f` (`origin/main` immediately before PR #962)
  - **After (PR #962 HEAD):** `699f10777ca59c398dbe47d8d65a52b6e2f90426` (`fix/cobalt-prune-o1`)
- **Scenarios (degraded cases only):**
  1. `full_pruned_50_amend_20tps` (50 pre-populated finished pruned slots + 20 tx/s + 1 amend/min)
  2. `full_pruned_100_amend_20tps` (100 pre-populated finished pruned slots + 20 tx/s + 1 amend/min)
  3. `fault_max_flood_confirmed_20tps` (confirmed 3.67 MiB `CHECK` flood + 20 tx/s + 1 amend/min)

## Falsifiable Predictions

1. **Before (`7ab5b1a8`) on real ext4:**
   - `full_pruned_50_amend_20tps`: Cobalt CPU `~140–170 s/validator` (`~320–400 ms/block`), Cobalt lags behind L1 blocks, **`0/2` new amendments listed** (stuck at 50 ratified), high `cobalt_io_wchar` (`> 1 GB/validator` from rewriting the full `~4.3 MiB` snapshot every block).
   - `full_pruned_100_amend_20tps`: Cobalt CPU scales ~linearly to `~220–260 s/validator` (`~650–800 ms/block`), Cobalt lags further behind L1, **`0/2` new amendments listed** (stuck at 100 ratified), `cobalt_io_wchar` scales ~linearly (`> 2 GB/validator`).
   - `fault_max_flood_confirmed_20tps`: Cobalt CPU `~100–240 s/validator`, honest RSS spikes to `~600–750 MB`, **`0/2` amendments listed/ratified** (stalled), heavy `cobalt_io_wchar` rewriting `14.4 MiB` snapshots on ext4.

2. **After (`699f1077`) on real ext4:**
   - **Flatness (`50` slots vs `100` slots):**
     - Cobalt CPU per validator drops by **> 8×** (down to **`~15–25 s/validator`**) and stays **flat between 50 and 100 slots (within `±15%`)**, matching fresh-store steady-state cost.
     - Cobalt disk writes (`cobalt_io_wchar` / `cobalt_io_write_bytes`) drop by **> 50×** via v5 delta tail commits and stay **flat between 50 and 100 slots (within `±20%`)** rather than doubling.
     - **`2/2` new amendments** ratify and list cleanly in both 50-slot (`52` ratified) and 100-slot (`102` ratified) runs; `cobalt_blocks_committed` keeps up 1:1 with L1 `blocks_produced`.
     - Payments: **`2,500 / 2,500` finalized (`0` refused)** in both runs, with payment finality p50/p95 flat between 50 and 100 slots.
   - **Confirmed `CHECK` flood (`fault_max_flood_confirmed_20tps`):**
     - Cobalt CPU drops by **> 5×** (to **`~18–35 s/validator`**), **`2/2` amendments** list and ratify cleanly (unstalled), **`2,500 / 2,500` payments** finalize (`0` refused), and honest RSS stays well below the pre-PR `711 MB` spike once expired `CHECK`s are dropped in place.

3. **Explicit Watch Item (What Would Falsify Flatness):**
   - If `cobalt_io_wchar` or `cobalt_io_write_bytes` grows materially from `50` to `100` slots on `699f1077` (meaning an unintended full base-snapshot rewrite or compaction is still occurring on steady-state blocks on ext4), or if per-block Cobalt CPU climbs linearly from 50 to 100 slots, or if any amendment fails to ratify under `fault_max_flood_confirmed_20tps`, we treat that as a real pre-merge defect and fix it before merging PR #962.
