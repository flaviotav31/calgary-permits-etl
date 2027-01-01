# ADR Index

| ID | Status | Decision | Date |
| :--- | :--- | :--- | :--- |
| [0001](0001-http-tls-transport-service.md) | Accepted | Abstract API transport behind `service PermitApi` with `Curl` (argv-list, TLS 1.2), `Http` (`pkg/http`), and `Fixture` layers | 2026-12-31 |
| [0002](0002-native-toolchain-and-path.md) | Accepted | Add `~/.blood/bin` to `~/.bashrc`, use `--engine vm` offline, and install host `clang`+`lld` for native builds | 2026-12-31 |
| [0003](0003-cad-monetary-precision.md) | Accepted | Store project cost as refined integer cents `CadCents = i64 where self >= 0` with strict 0–2 decimal parsing | 2026-12-31 |
| [0004](0004-silver-normalization-and-quarantine.md) | Accepted | Normalize whitespace in text keys before validation/grouping and quarantine missing/N/A keys, bad dates, coords, and costs | 2026-12-31 |
| [0005](0005-atomic-json-report-and-stdout-table.md) | Accepted | Emit one atomic JSON report (`--out`) as Marco 2 contract plus aligned plain-text table on `stdout` | 2026-12-31 |
| [0006](0006-wasm-dashboard-and-loopback-server.md) | Accepted | Isolate Marco 2 `pkg/ui` + `ui.web` Wasm dashboard in `dashboard/` served by a `127.0.0.1` allowlisted Blood HTTP server | 2026-12-31 |
| [0007](0007-dimensional-model-soft-quality-and-data-products.md) | Accepted | Evolve report to `schema_version: 2` (`quality` + Top 200 `leads`), exclude `applicantname`, parse `SqFtHundredths`, and export deterministic 7-file Star Schema JSONL mart with Kimball sentinel `contractor_sk = 0` | 2027-01-01 |
