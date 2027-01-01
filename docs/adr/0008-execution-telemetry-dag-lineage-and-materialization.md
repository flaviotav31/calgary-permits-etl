# ADR 0008 — Execution Telemetry, DAG Lineage, and Materialization Strategy

- **Status:** Accepted
- **Date:** 2027-01-01
- **Context:** Feedback from data engineering reviewers asked for objective observability per pipeline layer and model (separating network I/O, CPU compute, and disk I/O), proof that intermediate models are never rebuilt within a single run, honest documentation of inter-run refresh semantics, and explicit positioning on table formats and entity resolution.

## Decision

1. **Monotonic timing via stdlib `std.sys.Clock` / `std.time.Timer`:**
   - Every stage records elapsed microseconds (`elapsed_ns / 1_000`) classified strictly as `network_io`, `compute`, or `disk_io`.
   - Silver, Gold, and Mart builders remain pure functions (no `Clock` dependency); timing happens in `src/main.blood` (and inside `fetch_all_permits` for per-page fetch vs. parse separation).
   - Tests remain 100% deterministic offline via `std.sys.Clock.Fixed` (zero elapsed) and `std.sys.Clock.Test` (`set_step`).

2. **Eliminate intra-run rebuild of Open Leads:**
   - In v2, `build_open_leads` executed twice when `--export-mart` was enabled (`cap = 200` for `report.json` and `cap = 0` for `leads_open_projects.jsonl`).
   - In v2.1, `gold_open_leads` executes **once** (`cap = 0`, `in_memory_shared`), `slice_open_leads` derives the Top 200 view for `report.json`, and `write_leads_open_projects` consumes the exact same in-memory vector.

3. **Separate metadata manifest (`lineage_manifest.json`, `schema_version: 1`):**
   - Written atomically into `--export-mart <DIR>` **after** all 7 data `.jsonl` files succeed, so disk faults (`SimFs`) abort cleanly without leaving a partial manifest or overwriting prior artifacts.
   - All 7 `.jsonl` mart files remain **100% deterministic with zero embedded timestamps**.
   - Nodes separate `compute` (`in_memory_shared`, `write_commits: 0`) from `disk_io` (`artifact_json` / `artifact_jsonl`, `storage_format: "json" | "jsonl"`, basename-only `artifact_file`, `write_commits: 1`), yielding 21 nodes when both `--out` and `--export-mart` are enabled.
   - `summary.total_write_commits` counts **data model artifacts only** (`report.json` + 7 `.jsonl` = `8`), explicitly excluding the metadata file `lineage_manifest.json`.
   - `open_table_format` is explicitly `"none"`: each `Fs.write_atomic` call provides single-file POSIX atomic replacement (`write_commits == 1`), analogous to a single data-file commit in Apache Iceberg / Delta Lake, but without multi-table ACID transactions, snapshot history, schema evolution logs, or time travel.
   - `validate_lineage_dag` checks unique non-empty names, valid `upstream` references, 3-color DFS acyclicity, rebuild flag consistency, basename-only `artifact_file`, and summary totals.
   - A 4-line plain-text `Execution Profile` (no ANSI, no emojis) is appended to `stdout` on every CLI run.

4. **Inter-run materialization (`full_refresh_window`):**
   - Because surrogate keys in `dim_geography`, `dim_permit_class`, `dim_contractor`, `dim_property`, and `dim_status` are assigned sequentially (`1..=N`) after sorting the current window's natural keys, runs are intentionally `full_refresh_window` between executions.
   - Moving to incremental inter-run refresh would require: (a) deterministic content-hash surrogate keys (e.g., BLAKE3/SHA-256 truncated with collision checks), (b) a persisted `applieddate` / update watermark, and (c) merge/upsert semantics on `fct_permits` and SCD tracking on dimensions.

5. **Entity Resolution boundary (deterministic core vs. probabilistic downstream):**
   - The Blood pipeline applies **pure deterministic normalization** (trim, whitespace collapse, ASCII control stripping) to `dim_contractor` and `dim_property` so CAD totals never suffer silent false merges across distinct legal entities or parcels.
   - Probabilistic entity resolution (for example, **Splink / Fellegi-Sunter over DuckDB** reading the deterministic `.jsonl` exports) is intentionally left as a *downstream*, auditable stage carrying explicit match-confidence scores and human review thresholds.

## Alternatives Rejected

- **Embedding timing/lineage inside `report.json` or `.jsonl` rows:** Would break determinism of data artifacts and inflate `dashboard.wasm` with non-dashboard operational metadata.
- **Combined `compute+disk_io` node per mart table:** Mixes CPU and filesystem timings inside one DAG node and obscures the direct reuse of `gold_open_leads` by `write_leads_open_projects`.
- **Counting `lineage_manifest.json` inside `total_write_commits`:** Conflates operational metadata writes with data model commits.
- **Ad-hoc fuzzy matching inside Silver:** Risks silent false merges in monetary aggregates without probabilistic match scoring or reversible linkage tables.

## Consequences

- `report.json` (`schema_version: 2`) and `dashboard.wasm` (`871 KB`, `IMPORTS: 0`) remain untouched.
- Live v2.1 runs (`1,500` permits, `3` pages) prove `99.56%` `network_io` (`5,944.38 ms`), `0.42%` `compute` (`24.85 ms`), and `0.02%` `disk_io` (`1.39 ms`), with `intra_run_rebuilds = 0` and `data_write_commits = 8`.
- Consumers requiring multi-table transactional snapshots or fuzzy contractor/property linkage build directly on top of the deterministic `.jsonl` files (e.g., Iceberg/DuckDB/Splink).
