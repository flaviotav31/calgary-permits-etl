# DESIGN.md — Dashboard de Alvarás de Construção (Calgary)

Diretrizes visuais e estruturais do **Marco 2** (`dashboard/`), derivadas de `impeccable` (modo `Operate`) e `ui-ux-pro-max` (`Government/Public Service`), restritas estritamente aos primitivos reais de `pkg/ui`, `ui.tokens` e `ui.kit` na versão `blood 0.0.28`.

---

## 1. Direção Visual e Regras Anti-Slop

- **Modo:** `Operate` — precisão, escaneabilidade e contenção acima de ornamentação.
- **Tema:** Claro obrigatório, alto contraste (`>= 4.5:1` em corpo/controles, `>= 3:1` em títulos e barras).
- **Uso estrito de cor de acento:**
  - **Calgary Civic Blue (`#0369A1`)** é o **único** acento interativo (aba ativa e sublinhado, seletor `Volume`/`Valor CAD`, botão de ordenação ativo, foco e barras do Ranking Top 10). Os controles interativos usam `v.button_styled` + `v.describe(ui.SELECTABLE | ui.SELECTED, "")` em Blood puro para evitar o vermelho padrão de `ui.tokens.Theme.Light`.
  - **Vermelho (`#C52B30`)** é reservado **estritamente** para erros de carregamento (`callout`) e indicadores de quarentena.
- **Proibições explícitas:**
  - Zero gradientes roxo/azul com brilho ou halos neon.
  - Zero emojis Unicode na interface (somente texto, rótulos e formas geométricas).
  - Zero cards aninhados sem função estrutural.
  - Zero kickers/eyebrows acima de títulos.
  - Zero borda lateral colorida em caixas arredondadas.
- **Idioma:** Todo texto visível ao usuário em português (mantendo nomes próprios de comunidades, classes e status originais vindos da API de Calgary).

---

## 2. Paleta e Tokens (`ui.Color.srgb`)

| Token | Hex | RGB (`ui.Color.srgb`) | Uso |
| :--- | :--- | :--- | :--- |
| `bg` | `#F8FAFC` | `(248, 250, 252)` | Fundo principal da aplicação |
| `surface` | `#FFFFFF` | `(255, 255, 255)` | Painéis de dados e áreas de leitura |
| `surface_subtle` | `#F1F5F9` | `(241, 245, 249)` | Cabeçalhos de tabela e trilho das barras |
| `selected_bg` | `#E0F2FE` | `(224, 242, 254)` | Linha selecionada na tabela e no ranking |
| `border` | `#E2E8F0` | `(226, 232, 240)` | Divisórias e contornos sutis (`1pt`) |
| `ink_primary` | `#0F172A` | `(15, 23, 42)` | Títulos, valores KPI e texto principal |
| `ink_secondary` | `#334155` | `(51, 65, 85)` | Texto de tabela e descrições |
| `ink_muted` | `#475569` | `(71, 85, 105)` | Rótulos auxiliares e metadados |
| `accent` | `#0369A1` | `(3, 105, 161)` | Ação ativa, abas, ordenação, foco e barras |
| `status_ok` | `#206B38` | `(32, 107, 56)` | Indicador de quarentena zerada |
| `status_warn` | `#7E4F04` | `(126, 79, 4)` | Alertas moderados |
| `status_danger` | `#C52B30` | `(197, 43, 48)` | Quarentena (`> 0`) e erros de carregamento |

### Override obrigatório do host em tema claro (`dashboard/web/index.html`)
O CSS fallback injetado por `pkg/ui/web/js/host.js` define texto claro (`#efeff1`) para `#access input` assumindo tema escuro. O `index.html` deve manter o input DOM espelho **transparente e sem borda duplicada** para que apenas a moldura limpa desenhada por `pkg/ui` apareça:
- `:is(#access, #access-overlay) input { color: #0F172A; caret-color: #0369A1; background: transparent; border: 0; outline: none; font: 500 13px system-ui, sans-serif; }`
- `:is(#access, #access-overlay) input::placeholder { color: #64748B; }`

---

## 3. Tipografia e Formatação Numérica (Decisão 1B)

- **Família principal:** `system-ui, sans-serif` (renderizada por `pkg/ui/web/js/render.js`).
- **Base encorpada de pesos:**
  - `700` (`ui.FACE_BOLD`): títulos principais (`22pt` desktop/tablet, `18pt` mobile).
  - `600` (`ui.FACE_SEMIBOLD`): KPIs (`19pt` desktop/tablet, `17pt` mobile), cabeçalhos de seção, aba/segmento/ordenação ativos.
  - `600` (`ui.FACE_TABULAR_MONO`, patch local de 1 linha em `render.js`): todos os números tabulares, valores CAD, contagens, dias e IDs (`12–13pt`, nunca abaixo de `12pt`).
  - `500` (`ui.FACE_MEDIUM`): rótulos, metadados, células textuais, abas inativas e texto do campo de busca (`12–13pt`).
- **Prevenção de *clipping* (`OutlineText` vs. fontes reais):** colunas numéricas `.Fixed` e valores de detalhe usam folga generosa (`+15–20%`) e textos flexíveis usam `.Fill` em vez de `.Hug` justo.
- **Formatação de dados:**
  - CAD exato (tabela desktop/tablet e painel de detalhe): `CAD 13,954,524.46`.
  - CAD compacto (KPIs, rótulos do Ranking Top 10 e coluna CAD no mobile): `CAD 625.5M`, `CAD 14.0M`, `CAD 310.1K`.
  - Valores ausentes (`null`/`.None`): literalmente `n/a` (nunca `CAD 0.00`).
  - Tempo médio de emissão: `10.87 d` ou `n/a` quando `issued_count == 0`.
  - Timestamp de `meta.generated_at`: `YYYY-MM-DD HH:MM UTC` (sem segundos/nanossegundos).
  - Tamanho do arquivo carregado (barra superior HTML): `KB` / `MB` legíveis (ex.: `173 KB`).

---

## 4. Responsividade (`v.width()`) e Scroll (Decisão 2A)

- **`#surface`:** `data-height="auto"`, ocupando a altura útil da viewport (`100dvh` menos a toolbar HTML) com `touch-action: none`.
- **Breakpoints reais via `v.width()`:**
  - **`wide` (`>= 1024px` — Desktop):**
    - Cabeçalho horizontal com campo de busca (`260pt`).
    - Faixa horizontal de KPIs (5 colunas separadas por `divider_v`).
    - Ranking Top 10 compacto (`h: 20pt`, `gap: 3pt`) com trilho ocupando toda a largura flexível entre o rótulo e o valor tabular à direita.
    - Tabela (`.Fill`) e painel de detalhe (`360pt`) lado a lado preenchendo a altura restante acima da dobra (com scroll interno independente na tabela e na lista `Distribuição por status`).
  - **`medium` (`768px–1023px` — Tablet):**
    - Cabeçalho horizontal, faixa de KPIs em 5 colunas, Ranking Top 10 em largura total.
    - Toda a página empilhada dentro de um **único `v.scroll` vertical** na ordem: `1. Cabeçalho + Busca → 2. KPIs → 3. Abas → 4. Ranking Top 10 → 5. Painel de Detalhe → 6. Tabela completa` (CAD exato).
  - **`compact` (`< 768px` — Mobile, ex.: `390x844`):**
    - Toolbar HTML com `flex-wrap` sem cortar botões.
    - Cabeçalho empilhado com busca em `100%` da largura.
    - KPIs em **grade de 2 colunas** dentro de um único painel `#FFFFFF` (sem cards aninhados).
    - Ranking Top 10 em 2 linhas por item (rótulo + valor em cima; barra `100%` abaixo).
    - Toda a página empilhada dentro de um **único `v.scroll` vertical** na ordem: `1. Cabeçalho + Busca → 2. KPIs → 3. Abas → 4. Ranking Top 10 → 5. Painel de Detalhe (CAD exato) → 6. Tabela completa (CAD compacto)`; na aba `Quarentena`, registros exibidos em linhas empilhadas sem corte lateral.
- **Scroll touch no mobile (Decisão 2A):** patch local em `host.js` traduz arraste `pointerType === 'touch'` (limiar de `6px`, reset limpo em `pointerup`/`pointercancel`/`teardown`) em `dispatchScroll(...)` (`EV_SCROLL`), preservando cliques em abas, botões, busca e linhas.

---

## 5. Hospedagem Local

- Subpacote `dashboard/` (`caps: []`, Wasm `dashboard.wasm` com `IMPORTS: 0`), runtime oficial `pkg/ui/web/js/` da `v0.0.28` + `ui.wgsl` (`abi.js`, `editor.js`, `trap.js` e `ui.wgsl` idênticos ao upstream; patches locais delimitados por `// [local-patch]` em `window.js`, `host.js` e `render.js`).
- Servidor loopback em Blood puro (`dashboard/server/`, `pkg/http`), bind estrito em `127.0.0.1`, allowlist fixa de 11 rotas `GET`, `Content-Type` explícito, `X-Content-Type-Options: nosniff` e `Cache-Control: no-store` em `/api/report.json`.
