# ADR 0004 — Silver Text Normalization and Quarantine Policy

- **Status:** Accepted
- **Context:** Live API data contains 916 records with `(0, 0)` coordinates and `communityname = "N/A"`, 50 records omitting `permitclass`, double spaces (e.g., `"9999  Online"`), 1 record with `issueddate < applieddate`, 31 with `completeddate < issueddate`, and 8 negative costs.
- **Decision:** Normalize textual fields in Silver (`trim`, collapse repeated ASCII whitespace into one space, strip ASCII control characters) before validation and Gold grouping. Quarantine (never silently drop or rewrite to `"UNSPECIFIED"`) records with missing/empty/`"N/A"` `communityname` or `permitclass`, missing `permitnum`/`statuscurrent`/`applieddate`, invalid or inverted dates (`issued < applied`, `completed < issued`, `completed < applied`), invalid/negative/>2-decimal costs, or invalid/out-of-Calgary coordinates (`lat ∈ [50.80, 51.25]`, `lon ∈ [-114.35, -113.85]`).
- **Alternatives Rejected:**
  - Mapping missing/`"N/A"` grouping keys to `"UNSPECIFIED"`: pollutes Gold rankings with synthetic buckets.
  - Quarantining only `issued < applied`: lets inconsistent `completed` timelines skew analytics.
- **Consequences:** Gold aggregates contain only validated domain records; every rejection carries an explicit `QuarantineReason` and `detail` string.
