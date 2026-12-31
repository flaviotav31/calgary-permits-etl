# calgary-permits-etl

A data engineering pipeline and interactive WebAssembly dashboard written in **100% pure Blood (`v0.0.28`)**, ingesting live open data from the **City of Calgary – Building Permits** SODA2 API (`https://data.calgary.ca/resource/c2es-76ed.json`).

Built as a practical systems-language ETL experiment with zero JavaScript frameworks, zero Node/npm dependencies, strict domain validation, and bilingual **`EN | PT`** support (English default) across both the static case study and the Wasm dashboard.

## Live Demo

- **Case Study (`EN | PT`):** https://calgary-permits-etl.vercel.app/
- **Interactive Wasm Dashboard:** https://calgary-permits-etl.vercel.app/app/

## Verified Metrics

| Metric | Value |
| :--- | :--- |
| Toolchain | `blood v0.0.28` (`clang` + `lld`) |
| Automated tests | **67/67 passing** across 3 packages (`40` CLI · `21` Dashboard · `6` Server) |
| Static analysis | **`0 lint findings`** across all 3 packages |
| Wasm bundle | `dashboard.wasm` (`807 KB`, `--opt z`), **`IMPORTS: 0`** |
| Security audits | 2 read-only `cloudflare-security` reviews (**0 Critical, 0 High**; all findings fixed) |
| Live Calgary sample | `1,500` permits · `236` communities · `65` permit classes · `CAD 625.5M` reported cost |

## Architecture

The workspace is organized into three independent Blood packages plus a static portfolio bundle:

1. **CLI ETL (root — `package.blood`):**
   - **Bronze (`src/ingest.blood`):** Paginated SODA2 ingestion behind typed effect `service PermitApi` with three swappable layers: `PermitApi.Curl` (argument list without shell, TLS 1.2+, timeouts, filesize cap), `PermitApi.Http` (`pkg/http`), and `PermitApi.Fixture` (offline).
   - **Silver (`src/silver.blood`, `src/domain.blood`):** Deduplication by `permitnum` via `std.SecureMap` (shared OS-seeded `SipKey`), text normalization (`trim` + collapse whitespace + strip ASCII controls), strict parsing (`CadCents = i64 where self >= 0`, civil dates, Calgary bounding-box coordinates), and explicit quarantine — missing costs and lead times are **never** coerced to `0`.
   - **Gold (`src/gold.blood`, `src/export.blood`):** Columnar aggregation (`@derive(std.SoA)`) with checked `i64` arithmetic, deterministic sorting, atomic JSON report (`schema_version: 1`) via `Fs.write_atomic`, and aligned plain-text `stdout` table.
2. **Wasm Dashboard (`dashboard/`):**
   - Responsive `pkg/ui` + `ui.web` interface (`wide >= 1024px`, `medium 768–1023px`, `compact < 768px`) compiled to `dashboard/web/dashboard.wasm` with **`caps: []` and `IMPORTS: 0`**.
   - Native bilingual **`EN | PT`** switch (`set_lang` Wasm export, English default), Calgary Civic Blue (`#0369A1`) light theme, Top 10 horizontal bar chart, sortable/filterable table, detail panel, and Quarantine inspector.
   - Official `v0.0.28` `pkg/ui/web/js/*.js` + `ui.wgsl` runtime with minimal `// [local-patch]` blocks in `window.js`, `host.js`, and `render.js`, and a thin `index.html` host bridge (16 MiB cap, zero `innerHTML`, optional local JSON upload).
3. **Loopback Server (`dashboard/server/`):**
   - Optional native HTTP/1.1 server (`pkg/http`) bound strictly to `127.0.0.1` with case-insensitive `Host` allowlist (DNS rebinding protection), fixed 11-route `GET` allowlist, pre-read `Fs.stat` regular-file and `16 MiB` check (`403`/`413`), and hardening headers (`Content-Security-Policy` with `'wasm-unsafe-eval'`, `X-Frame-Options: DENY`, `Referrer-Policy: no-referrer`, `X-Content-Type-Options: nosniff`, `Cache-Control: no-store` and `Cross-Origin-Resource-Policy: same-origin` on `/api/report.json`).
4. **Static Portfolio Site (`site/`):**
   - Pure HTML5 + CSS3 + vanilla JS (`site/i18n.js`, zero `innerHTML`) hosting the bilingual case study at `/` and the interactive Wasm dashboard bundle at `/app/` with strict headers in `site/vercel.json`.

## Domain Note: Preserved Municipal Classes

Missing `estprojectcost` and `issueddate` fields stay `Option.None` (displayed as `n/a`, never `0`). Truly missing, empty, or `"N/A"` grouping keys are quarantined. By contrast, two high-volume real municipal classes are **preserved** rather than silently dropped:

- **`9999 Online` (`226` permits in live sample):** normalized from `"9999  Online"`; represents digital intake triage with `201` reported costs and `0` issued permits (`avg_lead_time_days: n/a`).
- **`9999 - Unspecified` (`234` permits in live sample):** real municipal records (e.g., demolitions and generic filings); only `4` carry an estimated cost, while `84` were issued (`8.33 d` average lead time).

## Pre-Alpha Blood `v0.0.28` Findings

- **TLS 1.3 vs. TLS 1.2:** `v0.0.28` TLS backends negotiate TLS 1.3 only, while `data.calgary.ca` requires TLS 1.2 — isolated behind `PermitApi.Curl` for clean future swap.
- **`curl 8.18.0` regression:** `--proto-redir -all` exited `2` in live runs; replaced with `--proto-redir =https` (without `-L`, so redirects still fail closed).
- **Wasm text metrics & web host:** `ui.OutlineText` slightly under-measures real weight-`600` browser fonts; resolved with generous column widths and a 1-line `render.js` patch raising `FACE.tabularMono` to `600`, light-theme transparent `#access input` CSS override, and a `touchScroll` patch in `host.js`.
- **What shone:** `blood check` in `40–130 ms`, incremental cached native test verdicts, first-class effect injection (`MemFs`, `SimFs`, `Clock.Fixed`, `Random.Fixed`, `Stdio.Capture`), and built-in `verify.property`.

## Prerequisites

- **Blood `0.0.28`** (`~/.blood/bin/blood` in `PATH`)
- **`clang`** and **`lld`** (native builds and test execution)
- **`curl`** (live ingestion via the default `curl` transport)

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

### 2. Run live Calgary ingestion

```bash
mkdir -p out
blood run -- --since 2026-01-01 --limit 500 --pages 3 --out out/calgary_live_report.json
```

### 3. Build `dashboard.wasm` and launch the loopback server

```bash
# Zero-import Wasm build
(cd dashboard && blood build calgary-permits-dashboard --emit cdylib --target wasm32-unknown-unknown --opt z -o web/dashboard.wasm)

# Serve locally on 127.0.0.1:8787
(cd dashboard/server && blood run -- --port 8787 --web-dir ../web --report ../../out/calgary_live_report.json)
```

Open `http://127.0.0.1:8787` (default English; use the **`EN | PT`** toggle in the toolbar to switch live between English and Portuguese).

## Documentation

- [DESIGN.md](DESIGN.md) — light-theme design system, Calgary Civic Blue (`#0369A1`), typography weights, and responsive breakpoints.
- [PLAN.md](PLAN.md) — milestone execution plan (Marco 1 & Marco 2).
- [docs/adr/INDEX.md](docs/adr/INDEX.md) — Architecture Decision Records (`0001`–`0006`).
- [docs/THREAT-MODEL.md](docs/THREAT-MODEL.md) — trust boundaries, STRIDE mitigations, and verification tests.
- [LICENSE](LICENSE) — MIT License.
