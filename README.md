# calgary-permits-etl

A dimensional data engineering pipeline, analytical Star Schema mart, and interactive WebAssembly dashboard written in **100% pure Blood (`v0.0.28`)**, ingesting live open data from the **City of Calgary – Building Permits** SODA2 API (`https://data.calgary.ca/resource/c2es-76ed.json`).

Built with zero JavaScript frameworks, zero Node/npm dependencies, strict domain validation, explicit PII minimization, and bilingual **`EN | PT`** support (English default) across both the static case study and the Wasm dashboard.

## Live Demo

- **Case Study (`EN | PT`):** https://calgary-permits-etl.vercel.app/
- **Interactive Wasm Dashboard:** https://calgary-permits-etl.vercel.app/app/

## Verified Metrics (v2.1)

| Metric | Value |
| :--- | :--- |
| Toolchain | `blood v0.0.28` (`clang` + `lld`) |
| Automated tests | **84/84 passing** across 3 packages (`53` CLI · `25` Dashboard · `6` Server) |
| Property-based testing | **1,650 trials** (`pkg/verify`: `600` Silver · `600` Gold · `450` Star Schema Mart) |
| Static analysis | **`0 lint findings`** across all 3 packages |
| Wasm bundle | `dashboard.wasm` (`871 KB`, `--opt z`), **`IMPORTS: 0`**, `EXPORTS: 23` |
| Execution profile (live 3p) | `5,970.62 ms` total (`5,944.38 ms` `network_io` · `24.85 ms` `compute` · `1.39 ms` `disk_io`) · `0` intra-run rebuilds · `8` data write commits |
| Security audits | 2 read-only `cloudflare-security` reviews (**0 Critical, 0 High**; all findings fixed) |
| Live Calgary v2 sample | `1,500` permits · `1,034` open leads (`CAD 601.2M`) · `347` without contractor · `0` rejected |

## Architecture & Data Products

The workspace has three independent Blood packages plus a static portfolio bundle:

1. **CLI ETL (root — `package.blood`):**
   - **Bronze (`src/ingest.blood`):** Paginated SODA2 ingestion behind typed effect `service PermitApi` (`Curl`, `Http`, `Fixture`). Intentionally excludes `applicantname` (which mixes companies with personal names) for PII minimization.
   - **Silver (`src/silver.blood`, `src/domain.blood`):** Deduplication by `permitnum` via keyed `std.SecureMap`, text normalization, exact `CadCents` (`i64 >= 0`) and `SqFtHundredths` (`i64 >= 0`) parsing, hard quarantine for invalid rows, and **7 soft quality flags** (`symbolic_cost` for `CAD 0–100`, `missing_cost`, `9999 Online`, `9999 - Unspecified`, `missing_contractor`, `missing_sqft`, `missing_description`).
   - **Gold (`src/gold.blood`, `src/export.blood`):** Columnar aggregation (`@derive(std.SoA)`) with checked `i64` arithmetic, atomic JSON report (`schema_version: 2`, including `quality` and Top `200` `leads`), and aligned plain-text `stdout` table.
   - **Telemetry & Lineage (`src/telemetry.blood`):** Monotonic per-stage timing via `std.time.Timer` / `std.sys.Clock` separating `network_io`, `compute`, and `disk_io`. Computes `gold_open_leads` once (`in_memory_shared`), slicing Top 200 for `report.json` and reusing the same vector for `leads_open_projects.jsonl`. Prints a 4-line plain-text `Execution Profile` to `stdout` and atomically writes `lineage_manifest.json` **last** into `--export-mart <DIR>` (`open_table_format: "none"`, `inter_run_strategy: "full_refresh_window"`, `total_write_commits` counting data model artifacts only, basename-only `artifact_file`, validated by 3-color DFS acyclicity checks).
   - **Star Schema Mart (`src/mart.blood`, `--export-mart <DIR>`):** Writes **7 deterministic JSONL files** (zero embedded timestamps) atomically via `Fs.write_atomic` with surrogate keys assigned after sorting natural keys:
     - `fct_permits.jsonl` (grain: 1 row = 1 deduplicated permit, 5 non-null FKs)
     - `dim_geography.jsonl` (`community_code`, `community_name`)
     - `dim_permit_class.jsonl` (`permit_class`, group, mapped, type, work class, `9999` flags)
     - `dim_contractor.jsonl` (Kimball unknown-member sentinel `contractor_sk = 0`, `"UNKNOWN / OWNER-BUILDER"`)
     - `dim_property.jsonl` (`original_address`, `community_code`, `lat_micro`, `lon_micro`)
     - `dim_status.jsonl` (`status_current`, `lifecycle_stage`, `is_terminal`)
     - `leads_open_projects.jsonl` (**100% untruncated** Open Construction Leads data product)
2. **Wasm Dashboard (`dashboard/`):**
   - Responsive `pkg/ui` + `ui.web` app (`wide >= 1024px`, `medium 768–1023px`, `compact < 768px`) compiled to `dashboard/web/dashboard.wasm` with **`caps: []` and `IMPORTS: 0`**.
   - Accepts **`schema_version` `1` and `2`** (empty defaults for `quality`/`leads` on legacy v1 uploads) with `MAX_OPEN_LEADS = 1,000` cardinality cap.
   - Four bilingual (`EN | PT`) tabs: **Communities**, **Permit Classes**, **Open Leads** (with `All / No Contractor` filter, value/date sorting, and detail panel above the table on mobile), and **Quarantine** (separating **Soft Quality Indicators** from **Hard Quarantine**).
3. **Loopback Server (`dashboard/server/`):**
   - Optional native HTTP/1.1 server (`pkg/http`) bound strictly to `127.0.0.1`, with case-insensitive `Host` allowlist, fixed 11-route `GET` allowlist, pre-read `Fs.stat <= 16 MiB` check (`403`/`413`), and CSP/hardening headers.
4. **Static Portfolio Site (`site/`):**
   - Pure HTML5 + CSS3 + vanilla JS (`site/i18n.js`, zero `innerHTML`) serving the bilingual case study at `/` (including inline Star Schema SVG, Data Products table, and separate Data Insights vs. Runtime Notes) and the interactive Wasm dashboard at `/app/`.

## The 3 Data Products

| Product | Consumer / Decision | Live v2 Snapshot |
| :--- | :--- | :--- |
| **Open Construction Leads** | B2B suppliers, lenders, and subcontractors targeting active unissued projects (`> CAD 100`, non-terminal) | `1,034` projects · `CAD 601.2M` · `347` without contractor (top: `CAD 110.0M`, `63.2M`, `33.5M`) |
| **Permitting SLA & Bottleneck Monitor** | Developers and municipal ops tracking approval speed without coercing missing dates to `0` | `232` issued permits · `10.63 d` avg lead time · `9999 Online` isolated as `n/a` |
| **Source Data Quality Feed** | Data engineers separating hard rejections from non-fatal municipal filing quirks | `0` hard rejected · `7` soft signals (`3` symbolic costs, `317` missing cost, `645` missing contractor) |

## Execution Profile & Lineage (Live v2.1 Run)

| Layer | Model / Stage | I/O Class | Rows | Rebuilds / Commits | Duration |
| :--- | :--- | :--- | ---: | :---: | ---: |
| `bronze` | `bronze_http_fetch` (3 pages) | `network_io` | 1,500 | 0 / 0 | 5,944.38 ms |
| `bronze` | `bronze_json_parse` | `compute` | 1,500 | 0 / 0 | 11.85 ms |
| `silver` | `silver_validate_dedup` | `compute` | 1,500 | 0 / 0 | 6.22 ms |
| `gold_report` | `gold_community_agg` + `permit_class` + `soft_quality` + `open_leads` | `compute` | 235 / 68 / 1,500 / 1,034 | 0 / 0 | 1.76 ms |
| `gold_report` | `export_report_json` (`json`) | `disk_io` | 1,500 | 0 / 1 | 0.41 ms |
| `gold_mart` | `dim_geography`, `dim_permit_class`, `dim_contractor`, `dim_property`, `dim_status` | `compute` | 235 / 93 / 319 / 1,432 / 12 | 0 / 0 | 3.02 ms |
| `gold_mart` | `fct_permits` | `compute` | 1,500 | 0 / 0 | 2.00 ms |
| `gold_mart` | 7 JSONL writers (`write_dim_*`, `write_fct_permits`, `write_leads_open_projects`) | `disk_io` | 7 files | 0 / 7 | 0.98 ms |

`total_write_commits = 8` counts **data model artifacts only** (`report.json` + 7 `.jsonl`), excluding `lineage_manifest.json`. See [ADR 0008](docs/adr/0008-execution-telemetry-dag-lineage-and-materialization.md) for the `full_refresh_window` vs. incremental trade-off, Iceberg/Delta commit comparison, and downstream probabilistic Entity Resolution (Splink/DuckDB).

## Source Boundaries & PII Governance

Checked directly against the 30 official Socrata columns of `c2es-76ed`:

- **No `owner`, email, phone, or contact columns exist** in the public dataset.
- **`applicantname` is intentionally excluded at Bronze** because it mixes companies with individual names (`MN AHMED`).
- **Preserved municipal classes:** `9999 Online` (`219` permits, digital intake with `0` issued → `n/a`) and `9999 - Unspecified` (`262` permits, genuine filings such as demolitions) remain in Gold and are surfaced as soft quality indicators rather than silently dropped.

## Pre-Alpha Blood `v0.0.28` Runtime Notes

- **TLS 1.3 vs. TLS 1.2:** `v0.0.28` TLS backends negotiate TLS 1.3 only while `data.calgary.ca` requires TLS 1.2 — isolated behind `PermitApi.Curl`.
- **`curl 8.18.0` regression:** `--proto-redir -all` exited `2` in live runs; replaced with `--proto-redir =https` (no `-L`, redirects fail closed).
- **Wasm text metrics & web host:** `ui.OutlineText` slightly under-measures real weight-`600` browser fonts; resolved with generous column widths, a 1-line `render.js` patch raising `FACE.tabularMono` to `600`, light-theme transparent `#access input` CSS, and a `touchScroll` patch in `host.js`.
- **What shone:** fast `blood check`, cached native test verdicts, typed effect injection (`MemFs`, `SimFs`, `Clock.Fixed`, `Random.Fixed`, `Stdio.Capture`), and built-in `verify.property`.

## Prerequisites

- **Blood `0.0.28`** (`~/.blood/bin/blood` in `PATH`)
- **`clang`** and **`lld`** (native builds and tests)
- **`curl`** (live ingestion via default `curl` transport)

## Commands

### 1. Check, test, and lint all 3 packages

```bash
# CLI (root)
blood check && blood test && blood lint

# Wasm Dashboard (core + headless desktop/mobile views)
(cd dashboard && blood check && blood test && blood lint)

# Loopback HTTP Server
(cd dashboard/server && blood check && blood test && blood lint)
```

### 2. Run live Calgary v2 ingestion + Star Schema mart export

```bash
mkdir -p out
blood run -- --since 2026-01-01 --limit 500 --pages 3 --out out/calgary_live_report.json --export-mart out/mart
```

### 3. Build `dashboard.wasm` and launch the loopback server

```bash
(cd dashboard && blood build calgary-permits-dashboard --emit cdylib --target wasm32-unknown-unknown --opt z -o web/dashboard.wasm)
(cd dashboard/server && blood run -- --port 8787 --web-dir ../web --report ../../out/calgary_live_report.json)
```

Open `http://127.0.0.1:8787` (English default; use **`EN | PT`** in the toolbar to switch live).

## Documentation

- [DESIGN.md](DESIGN.md) — light-theme design system, Calgary Civic Blue (`#0369A1`), typography weights, and responsive breakpoints.
- [PLAN.md](PLAN.md) — initial milestone execution plan.
- [docs/adr/INDEX.md](docs/adr/INDEX.md) — Architecture Decision Records (`0001`–`0008`).
- [docs/THREAT-MODEL.md](docs/THREAT-MODEL.md) — trust boundaries, STRIDE mitigations, PII governance, and verification tests.
- [LICENSE](LICENSE) — MIT License.
