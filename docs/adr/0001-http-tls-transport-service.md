# ADR 0001 — HTTP/TLS Transport Service (`PermitApi`)

- **Status:** Accepted
- **Context:** `data.calgary.ca` negotiates TLS 1.2 only (rejects TLS 1.3 with handshake failure 552). Blood `v0.0.28` TLS backends (`pkg/tls` and `pkg/tls/awslc`) support TLS 1.3 only.
- **Decision:** Define `service PermitApi` with three swappable layers:
  1. `PermitApi.Curl` (`std.sys.Process`) invoking `curl` with an argument list (no shell), `--tlsv1.2`, `--connect-timeout`, `--max-time`, and `--since` strictly validated as `YYYY-MM-DD` before building SoQL `$where`.
  2. `PermitApi.Http` over `pkg/http` for TLS 1.3 endpoints, local proxies, and `http.Client.Stub` tests.
  3. `PermitApi.Fixture` for deterministic offline tests.
- **Alternatives Rejected:**
  - `pkg/http` only: breaks live ingestion against `data.calgary.ca` without an external proxy.
  - Switching to another open API: drops the requested Building Permits dataset.
- **Consequences:** Live ingestion works today and stays cleanly replaceable once Blood supports TLS 1.2 or Calgary enables TLS 1.3. Direct live mode requires host `curl`.
