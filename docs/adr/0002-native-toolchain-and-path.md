# ADR 0002 — Native Toolchain and `PATH` Configuration

- **Status:** Accepted
- **Context:** `blood 0.0.28` is installed at `~/.blood/bin` (not yet in `~/.bashrc`). The WSL Ubuntu 26.04 host lacks native `clang`/`lld` (only `wasi-sdk` for Wasm exists), so `blood build`/`blood run` cannot link native binaries until `clang`+`lld` are installed.
- **Decision:** Export `$HOME/.blood/bin` in `~/.bashrc`, run fast TDD loops via `blood check`, `blood test --engine vm`, and `blood lint`, and install native `clang` + `lld` on the host before live CLI execution (`blood build`/`run`).
- **Alternatives Rejected:**
  - Skipping native execution permanently: prevents live end-to-end validation in Etapa 5.
  - Using `wasi-sdk` clang for Linux native linking: incompatible target sysroot (`wasm32-unknown-wasip1`).
- **Consequences:** Offline checks and VM tests run immediately; native compilation and live API execution wait for host `sudo apt update && sudo apt install -y clang lld`.
