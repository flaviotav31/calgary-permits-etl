# ADR 0003 — Exact CAD Monetary Precision (`CadCents`)

- **Status:** Accepted
- **Context:** Socrata returns `estprojectcost` as decimal strings with 0–2 fractional digits (`"7500"`, `"48555.48"`, `"34511.6"`), ranging from `-135513000` to `868255213`, with ~7.8% omitted. Binary floats introduce rounding drift in financial sums.
- **Decision:** Represent valid project costs as `pub type CadCents = i64 where self >= 0` (cents). Use a strict decimal parser accepting 0–2 fractional digits with checked integer arithmetic; negative costs, >2 decimal digits, malformed strings, or overflows go to quarantine. Missing costs remain `Option.None` and are never coerced to `0`.
- **Alternatives Rejected:**
  - `pkg/decimal`: marked `(early)` and cannot attach `where self >= 0` directly to the opaque struct.
  - `f64`: introduces binary floating-point error in sums and averages.
- **Consequences:** Exact `i64` sums (no overflow up to ~92 quadrillion CAD), clean integration with refinement types and `@derive(std.SoA)`, and explicit handling of unexpected extra decimal precision.
