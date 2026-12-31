# ADR 0006 — Dashboard WebAssembly (`pkg/ui` + `ui.web`) e Servidor Loopback em Blood

- **Status:** Accepted
- **Context:** Marco 2 consumes Marco 1's `out/calgary_live_report.json` (`schema_version: 1`) with a pure-Blood UI targeting WebAssembly (`wasm32-unknown-unknown`). Empirical probe on `blood 0.0.28` confirmed `ui.web` compiles to a zero-import Wasm cdylib with custom `@export("load_report_json")`. During visual review of `v0.0.28`, three upstream constraints surfaced: (1) `window.js`/`host.js` hardcode `'surface.wasm'`, auto-start on load, and do not expose `load_report_json`; (2) `render.js` fixes `FACE.tabularMono` at weight `400` and ignores `Font.tabular_digits`; (3) `host.js` forwards `EV_SCROLL` only on `wheel`/`PageUp`/`PageDown`, not touch drags. WebGPU browsers also request `ui.wgsl`.
- **Decision:** Keep the Wasm UI in `dashboard/` (`caps: []`, `IMPORTS: 0`) and isolate the native loopback HTTP server in `dashboard/server/` (`pkg/http`, bound strictly to `127.0.0.1`). Vendor verbatim `abi.js`, `editor.js`, `trap.js`, and `ui.wgsl` from `v0.0.28`. Apply minimal delimited `// [local-patch]` blocks only in:
  - `window.js`: `loadReportJson(u8Bytes)` (guarded by `dead`, `<= 16 MiB`, `!ptr` check, `try/finally` `blood_free`) and `setLang(lang)` calling exported `set_lang(handle, 0 | 1)`.
  - `host.js`: `opts.wasmUrl`, `data-autostart="false"`, `teardown.loadReportJson`, `teardown.setLang`, and `touch-to-EV_SCROLL` (~22 lines, `6px` threshold, reset on `pointerup`/`pointercancel`/`teardown`).
  - `render.js`: 1-line patch setting `FACE.tabularMono` weight from `400` to `600` (`// [local-patch: tabularMono-weight]`).
  Render interactive tabs, segments, and active sort controls in pure Blood using Calgary Civic Blue (`#0369A1`) instead of `ui.kit`'s fixed red accent, reserving `#C52B30` for errors and quarantine. Serve only a fixed 11-route `GET` allowlist with explicit `Content-Type`, `X-Content-Type-Options: nosniff`, and `Cache-Control: no-store` on `/api/report.json`.
- **Alternatives Rejected:**
  - Embedding JSON at compile time: requires rebuilding Wasm on every new API ingest.
  - File-picker-only static bundle: forces manual selection on every reload during development.
  - Putting `pkg/http` inside `dashboard/package.blood`: risks coupling native server deps into the zero-import Wasm build.
  - Keeping `FACE.tabularMono` at `400` or switching numbers to proportional sans: sacrifices visual heft or strict column alignment.
  - Fixed tall `#surface` for native mobile page scroll: wastes space or clips long community tables without manual pagination.
  - JS frontend frameworks (React/Tailwind/Node): violates the pure-Blood zero-npm stack constraint.
- **Consequences:** Marco 1 CLI stays lean and `dashboard.wasm` keeps `IMPORTS: 0`. Three `package.blood` manifests exist (root CLI, `dashboard/`, `dashboard/server/`). Upgrading past `v0.0.28` requires re-applying only the delimited `// [local-patch]` blocks in `window.js`, `host.js`, and `render.js`, plus the transparent light-theme `#access input` CSS override in `index.html`.
