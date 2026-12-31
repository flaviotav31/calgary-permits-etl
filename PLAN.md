# PLAN.md — `calgary-permits-etl`

## Objetivo
Pipeline CLI de engenharia de dados em **Blood puro (`v0.0.28`)** ingerindo dados ao vivo da API aberta **City of Calgary – Building Permits** (`https://data.calgary.ca/resource/c2es-76ed.json`), com separação limpa em camadas, tipos refinados, efeitos tipados, testes determinísticos offline e property-based testing.

---

## Marco 1 — CLI `calgary-permits-etl` (Etapas 1 a 5)

### Arquitetura de Camadas
`cli` → `ingest` → `silver` → `gold` → `export` (apoiadas por `domain` e orquestradas por `main`)

| Módulo | Responsabilidade | Principais Contratos / Efeitos |
| :--- | :--- | :--- |
| `src/domain.blood` | Tipos de domínio, refinement types, DTO Bronze, parsers estritos e normalização textual | `PageLimit`, `PageCount`, `CadCents`, `CalgaryLatMicro`, `CalgaryLonMicro`, `RawPermit` (`@derive(std.Json)`), `CleanPermit`, `QuarantinedRecord`, `QuarantineReason`, `DomainError` |
| `src/cli.blood` | Flags da CLI e validação de configuração | `@derive(cli.Command)` (`CliArgs`), `@derive(cli.Value)` (`Transport`), `RunConfig`, `ConfigError`, `validate_cli`, `parse_run_config` |
| `src/ingest.blood` | Paginação SoQL e transporte HTTP/TLS isolado | `service PermitApi` com `PermitApi.Curl` (argv list, sem shell, `--tlsv1.2`, `--connect-timeout`, `--max-time`), `PermitApi.Http` (`pkg/http` + `http.Client.Stub`) e `PermitApi.Fixture` |
| `src/silver.blood` | Deduplicação, normalização, validação de domínio e quarentena | Deduplicação por `permitnum`, `normalize_text` nas chaves textuais antes de validar/agrupar, custo opcional `Option<CadCents>` (ausente nunca vira `0`), datas civis via `std.time.days_from_civil` |
| `src/gold.blood` | Agregação numérica e agrupamentos determinísticos | `PermitMetricRow` com `@derive(std.SoA)`, `std.SecureMap` para chaves externas, agregação por `communityname` e `permitclass` (total, contagem por `statuscurrent`, soma/média/min/max de custo apenas sobre preenchidos + `cost_populated_count`, média de dias até emissão + `issued_count`) |
| `src/export.blood` | Serialização JSON e saída tabular limpa | `PipelineReport` (`@derive(std.Json)`) gravado atomicamente via `std.sys.Fs.write_atomic` (`needs { std.sys.Fs }`) + tabela alinhada no `stdout` (`needs { std.sys.Stdio }`) |
| `src/main.blood` | Composição de efeitos e exit codes | `provide { ... }`, `std.sys.Clock.wall()` nos metadados do relatório, `cli.report` para erros de uso |

### Contratos de Dados (Resumo)
- **Bronze (`RawPermit`):** todos os campos opcionais (`Option<str> = .None`) para isolar falhas por registro sem derrubar a página.
- **Silver (`CleanPermit` + `QuarantinedRecord`):** chaves textuais normalizadas (`trim` + colapso de espaços internos + remoção de caracteres de controle ASCII); regras de quarentena conforme [ADR 0003](docs/adr/0003-cad-monetary-precision.md) e [ADR 0004](docs/adr/0004-silver-normalization-and-quarantine.md).
- **Gold & Exportação (`PipelineReport`):** JSON único atômico (`meta`, `counts`, `by_community`, `by_permit_class`, `quarantine`) — contrato compartilhado com o dashboard do Marco 2 — além da tabela limpa no `stdout` ([ADR 0005](docs/adr/0005-atomic-json-report-and-stdout-table.md)).

### Seams de Teste e Estratégia TDD
1. **Domínio (`src/domain_tests.blood`):** parsers de data ISO/Socrata, `CadCents`, coordenadas de Calgary, `normalize_text` e decodificação JSON real com campos omitidos/extras.
2. **CLI (`src/cli_tests.blood`):** defaults, flags completas, limites refinados (`PageLimit`/`PageCount`), validação de `--since` contra injeção SoQL, allowlist de `--base-url`, `--out` vazio e `run_with_args` com `std.sys.Stdio.Capture`.
3. **Silver (`src/silver_tests.blood`):** deduplicação, todas as razões de quarentena e propriedades `pkg/verify` (`valid + quarantined == deduplicated`, idempotência da deduplicação).
4. **Gold (`src/gold_tests.blood`):** `@derive(std.SoA)`, média sem converter custo ausente em `0`, propriedades `pkg/verify` (`min <= avg <= max`, conservação de totais entre Silver e Gold).
5. **Integração offline (`src/*_tests.blood`):** fixture real da API com `PermitApi.Fixture`, `std.sys.MemFs`, `std.sys.Clock.Fixed`, `std.sys.Stdio.Capture`, `http.Client.Stub` e falha de escrita em disco simulada com `std.sim.SimFs` / `SimDisk`.

### Cronograma Incremental (Marco 1)
- **Etapa 1:** Documentação (`PLAN.md`, `docs/adr/`, `docs/THREAT-MODEL.md`), scaffold `package.blood`, `domain`, `cli`, `main` + TDD (`blood check` + `blood test --engine vm` + `blood lint`).
- **Etapa 2:** `silver` (deduplicação, validação, quarentena) + testes unitários e `pkg/verify` (`blood check` + `blood test --engine vm` + tempos).
- **Etapa 3:** `gold` (`@derive(std.SoA)`, agregações) + testes de propriedade `pkg/verify` (`blood check` + `blood test --engine vm` + tempos).
- **Etapa 4:** `ingest` (`PermitApi`), `export` (JSON atômico + tabela `stdout`), `main`, fixture real e testes offline incluindo `SimFs` falha de disco (`blood check` + `blood test --engine vm` + `blood lint`).
- **Etapa 5:** Execução ao vivo na API de Calgary (com `clang` + `lld` instalados no host) e revisão de segurança sob demanda com `cloudflare-security` ao fechar o Marco 1.

---

## Marco 2 — Front-end 100% Blood Puro (`pkg/ui` WebAssembly)

Só inicia após o Marco 1 estar concluído e validado.

### GATE 2 (Obrigatório antes de codar a interface)
1. Validar um build Wasm mínimo com `pkg/ui` na versão instalada (`blood 0.0.28`).
2. Gerar `DESIGN.md` usando `impeccable` e `ui-ux-pro-max` adaptados para `pkg/ui` (tema claro, alto contraste, zero gradientes roxo/azul com brilho, zero emojis Unicode na UI, hierarquia tipográfica e escolha de gráficos) consumindo o JSON gerado por `--out` no Marco 1.
3. Apresentar o plano e o `DESIGN.md` para aprovação explícita antes de escrever código de UI.

---

## Decisões e Segurança
- Decisões arquiteturais registradas em [docs/adr/INDEX.md](docs/adr/INDEX.md).
- Fronteiras de confiança e mitigações pré-voo em [docs/THREAT-MODEL.md](docs/THREAT-MODEL.md).
- `cloudflare-security` permanece desligada durante o desenvolvimento e será acionada sob demanda no fechamento do Marco 1.
