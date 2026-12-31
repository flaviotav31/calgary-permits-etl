# ADR 0005 — Single Atomic JSON Report and `stdout` Table

- **Status:** Accepted
- **Context:** The CLI produces both human-readable summaries and machine-readable output that will later feed the Marco 2 `pkg/ui` WebAssembly dashboard.
- **Decision:** When `--out PATH` is supplied, write one self-contained JSON report (`meta`, `counts`, `by_community`, `by_permit_class`, `quarantine`) atomically via `std.sys.Fs.write_atomic`. Always print an aligned plain-text summary table to `stdout` via `std.sys.Stdio`. Omit file write when `--out` is absent.
- **Alternatives Rejected:**
  - Separate files for Gold and quarantine (`--out` + `--quarantine-out`): adds flag surface and risks inconsistent snapshot pairs across partial failures.
- **Consequences:** One atomic file acts as the single versioned contract between Marco 1 (CLI) and Marco 2 (Wasm dashboard). Disk write errors propagate cleanly as `std.sys.IoError` without corrupting a prior report.
