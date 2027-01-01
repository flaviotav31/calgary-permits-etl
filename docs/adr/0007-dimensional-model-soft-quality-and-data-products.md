# ADR 0007 — Dimensional Model, Soft Quality Flags, and Data Products

- **Status:** Accepted
- **Context:** Live inspection of `data.calgary.ca/resource/c2es-76ed.json` (30 official columns, 500 recent permits, and 2026 symbolic-cost probe) revealed: (1) no `owner`, `email`, `phone`, or contact columns exist publicly; (2) `applicantname` exists (46% filled) and mixes companies with individual names (e.g., `MN AHMED`); (3) `totalsqft` contains decimals (e.g., `1969.67`); (4) symbolic filings cluster at `CAD 1.00` and `CAD 100.00` (`50+` in 2026); and (5) `341/500` recent permits are active unissued projects with `cost > CAD 100.00` (up to `CAD 22.7M`, several without a contractor).
- **Decision:**
  1. Evolve `PipelineReport` to **`schema_version: 2`** adding `quality: SoftQualitySummary` and `leads: OpenLeadsSummary` (Top `200` by value for the Wasm dashboard; Marco 4 dashboard accepts both v1 and v2 with empty defaults on v1).
  2. Separate **soft quality flags** from hard quarantine: negative costs stay hard-quarantined; `0 <= cost <= CAD 100.00` receives `symbolic_cost` (remains valid in Gold, excluded from Open Leads).
  3. Define **Open Construction Lead** as `issueddate` absent, `completeddate` absent, non-terminal `statuscurrent` (not `Completed`/`Cancelled`/`Expired`/`Refused`/`Withdrawn`), and `estprojectcost > CAD 100.00`.
  4. Deliberately exclude `applicantname` at Bronze (`RawPermit`) for PII minimization, and parse `totalsqft` as exact `SqFtHundredths = i64 where self >= 0`.
  5. Add optional `--export-mart <DIR>` writing **7 deterministic Star Schema JSONL files** atomically via `std.sys.Fs.write_atomic`: `fct_permits.jsonl`, `dim_geography.jsonl`, `dim_permit_class.jsonl`, `dim_contractor.jsonl` (using Kimball unknown-member sentinel `contractor_sk = 0`, `"UNKNOWN / OWNER-BUILDER"`, `is_known: false` to avoid nullable FKs), `dim_property.jsonl`, `dim_status.jsonl`, and full untruncated `leads_open_projects.jsonl`. Assign surrogate keys after sorting natural keys (zero `SipKey`/hash-order dependence).
- **Alternatives Rejected:**
  - Ingesting `applicantname`: exposes personal names without business necessity on a public dataset.
  - Hard-quarantining `CAD 0–100` filings: drops real municipal permits and hides legitimate filing behavior.
  - Nullable `contractor_sk` in `fct_permits`: complicates BI joins; Kimball sentinel `0` keeps 100% FK referential integrity.
  - Truncating `totalsqft` to integer: loses real decimal precision (`1969.67`).
- **Consequences:** Zero new dependencies (`blood 0.0.28` pure, `IMPORTS: 0` in Wasm). `report.json` stays light for browsers while `out/mart/*.jsonl` provides full analytical fidelity for DuckDB/dbt/CRM tools.
