# HYROS Custom Dashboard: UI Style and Design Guide

The visual system for this dashboard. It is the look of the HYROS app (its
dashboard, Reports and CRM pages) applied to the dashboard HYROS embeds in
an iframe, one per account, so that moving between the app and the
dashboard is never a change of style. It was first built in Sep 2026 on the
hyros.com graphics and moved to the app's look in Nov 2026 with Alex
(sizes, layout and behavior did not change: only the paint did). **This
document is self-contained: never reference the Framer site, the hyros.com
pages or the app's code when working on this dashboard.** Everything
needed (tokens, fonts, assets, component patterns, rules) is cited here and
lives in this repo.

The single source of truth for every value below is
[`styles.css`](./styles.css) at the repo root: its `:root` block defines all
tokens for the white theme and `:root[data-theme="dark"]` the same tokens for
the dark one, and **no color may ever be hardcoded outside them**. `src/` contains
zero color literals, views included; `npm run check` fails on a hex color in
any `src/**/*.js` or `src/views/**/style.css`. Keep it that way.

---

## 1. Principles

1. **A white page, and one frame on it.** The dashboard runs inside HYROS,
   which already frames it in a card, so it draws no ground and no outer box
   of its own: the page is the surface (`--surface`, white in the white
   theme, the HYROS dark grey in the dark one) from edge to edge, and the
   top bar and every view start on the page gutter (`--gut`, 20px). **A
   view's headline numbers sit in ONE frame** (`.kpi-stage`, still called
   the stage): a white panel with a lavender outline, the tiles outlined
   inside it, like the widgets of the HYROS app's dashboard (the
   Performance Report is the reference). Everything else sits straight on
   the page, and the table a view ends on runs from edge to edge
   (`.table-wrap.bleed`). Never wrap a view in a box and never paint a
   ground behind it: a box inside the HYROS card reads as a frame in a
   frame, and a tinted ground as a dirty margin. Nothing on the page has a
   shadow: an outline carries every edge. The window (`.win`) with
   its three-dot bar and centered mono address (`.winbar`) is for the gate
   only, where it is the whole screen and sits on the soft lavender `--bg`.
   The theme is HYROS's choice, never the dashboard's: a view never forces
   one or paints a surface outside the tokens.
2. **The brand color marks where you are and what is HYROS's.** As text or
   line (`--brand`) it paints the open tab, the current menu row and its
   bar, a sorted header, the name of an attributed column, the label of the
   highlight tile, the link of a text cell, the attribution-model label and
   focus rings. As a fill it is the ONE main button (`--fill`) and a ticked
   box. It never means "good", and a number is never set in it: figures
   and cells are ink.
3. **One main button, in the brand fill.** The one main action per screen
   (`button.primary`) is the brand fill with white text, radius 7, like the
   HYROS app's main button, in both themes. In the working dashboard
   that is Refresh in the topbar; on the connection gate, when it is the
   only thing on screen, it is "Try again". Everything else is a white
   button with a lavender line, including the Retry on a view's error
   card. Never two filled buttons visible in the same context.
4. **Two fonts: Inter for words and figures, Geist Mono for small data.**
   Every label, column name, title and figure is Inter, in sentence case:
   nothing is set in capitals. Geist Mono is for small data only: a count
   beside a title, a date, an id, an address, the axis of a chart. Body
   and cells are Inter 12.5 to 14px. There is no serif.
5. **Status colors live in data only.** Green (`--good`) and terracotta
   (`--bad`) appear inside cells, pills and money tones, never on chrome,
   icons or buttons. **A table is ink by default**: a gain reads as ink and
   only a loss keeps its terracotta, so the exception is what the eye
   finds. A headline figure follows the same rule (`cls: 'good'` reads as
   ink, `'bad'` in terracotta). Green stays for a status inside data: a
   pill, a money amount in the drawer, a verdict.
6. **Sven sparingly.** The lavender pixel Sven appears in exactly two
   moments: the connection gate and loading states. Never decorate the
   working UI with him.
7. **Dense is a feature.** This is a reporting tool; keep table density.
   Calm comes from hierarchy and restraint, not padding.
8. **Say a thing once.** Shared context (the KPI date range) prints one
   time above a group, never repeated per card.
9. **Functionality is sacred.** Styling changes must never alter behavior;
   `src/` edits made for styling are limited to cosmetic markup strings
   (class names, asset paths).

---

## 2. Color tokens (`styles.css` `:root`)

Two themes, the two themes HYROS has. **White** is `:root`, the default.
**Dark** is `:root[data-theme="dark"]`: grounds and text follow the HYROS
app's dark theme, the lines and tints keep their lavender, and the accent
is the brand hue lifted so it reads as text on dark, while the main button
keeps the brand fill. Inside HYROS the page takes the theme its user
has (`docs/PROTOCOL.md`); at its own url it starts white and the user can
switch it with `.theme-toggle`. Only colors change between themes: sizes,
radii and fonts are the same.

| Token | White | Dark | Use |
|---|---|---|---|
| `--bg` | `#F6F6FE` | `#181818` | the ground of the gate (the sign-in screen) only; the dashboard itself is `--surface` |
| `--surface` | `#FFFFFF` | `#1E1E1E` | the page, the chrome, cards, tiles, a table's head |
| `--surface-2` | `#FAFAFF` | `#222229` | the faintest lavender: a row under the pointer, notes, quiet cards, drawer head |
| `--surface-3` | `#F6F6FE` | `#262631` | soft lavender: hovers, bar tracks, the totals band of a table |
| `--surface-4` | `#E2E1FA` | `#34344A` | one step deeper: the rail's track, window-bar dots |
| `--track` / `--key` | `#F6F6FE` / `#FFFFFF` | `#17171C` / `#2B2B38` | the track of a segmented control, and the chosen chip on it |
| `--lavbg` | `#EEEEFB` | `#2A2A40` | the lavender key: the open tab, the current menu row, the highlight tile, purple pills |
| `--lav` | `#A5A4FA` | `#A5A4FA` | lavender data: share bars, chart bars, Sven |
| `--bar-rest` | `rgba(165,164,250,.5)` | `rgba(165,164,250,.3)` | the pale part of a tile's meter |
| `--border` | `rgba(81,80,246,.16)` | `rgba(169,168,255,.14)` | every hairline: a lavender line, like the app's |
| `--border-2` | `#D8D7F2` | `#34344A` | button, input and select borders; the line under a table's head and over its totals band |
| `--rule` | `rgba(31,30,29,.09)` | `rgba(255,255,255,.07)` | row dividers, neutral: table rows, the cells of the stats strip |
| `--chip-hover` | `rgba(255,255,255,.6)` | `rgba(255,255,255,.05)` | a segmented-control chip under the pointer |
| `--count-fill` | `rgba(81,80,246,.09)` | `rgba(169,168,255,.12)` | the count inside a chip |
| `--scrim` | `rgba(27,26,40,.34)` | `rgba(0,0,0,.56)` | behind the drawer |
| `--ink` | `#1F1E1D` | `#EDEFF8` | text, figures, cells |
| `--ink-2` | `#55534E` | `#B7B7B7` | secondary text, labels |
| `--ink-3` | `#8B8984` | `#8D8D8D` | hints, column names, quiet text |
| `--on-tint` | `#33326E` | `#CED0DD` | text on a lavender track: the chips of a chipset of places |
| `--on-tint-quiet` | `#6564B8` | `#9897B5` | quiet text on lavender: the line under the highlight figure, a neutral pill |
| `--brand` | `#5150F6` | `#A9A8FF` | THE accent as text or line: what is open, selected or HYROS's |
| `--brand-2` | `#4544E0` | `#C4C3FF` | the same, under the pointer |
| `--fill` / `--fill-hover` | `#5150F6` / `#4544E0` | `#5150F6` / `#6665F8` | the ONE main button, and the same under the pointer |
| `--on-fill` | `#FFFFFF` | `#FFFFFF` | text on the main button |
| `--brand-line` | `rgba(81,80,246,.3)` | `rgba(169,168,255,.3)` | the stronger lavender line: the frame of the headline numbers, a lavender pill, badge or tile, the chosen chip |
| `--brand-line-2` | `rgba(81,80,246,.35)` | `rgba(169,168,255,.4)` | the border of a sale in the journey timeline |
| `--brand-ring` | `rgba(81,80,246,.14)` | `rgba(169,168,255,.22)` | the focus ring of an input |
| `--good` | `#1F8A5B` | `#5BC98C` | positive status, data only |
| `--good-fill` / `--good-line` | `rgba(31,138,91,.07)` / `.3` | `rgba(91,201,140,.12)` / `.35` | the tint and border of a green pill |
| `--bad` | `#B5533A` | `#EE786C` | negative money, status and errors, data only |
| `--bad-fill` / `--bad-line` | `rgba(217,119,87,.16)` / `rgba(181,83,58,.3)` | `rgba(238,120,108,.14)` / `.35` | the tint and border behind bad pills and error notes |
| `--warn` | `#B0781E` | `#F0AF5B` | warnings: partial data, no-show or refunded, "needs attention"; never an error |
| `--warn-fill` / `--warn-line` | `rgba(176,120,30,.14)` / `.3` | `rgba(240,175,91,.14)` / `.35` | the amber tint and border of a warning pill |

Every tint is a token with a value in both blocks, never an rgba written in
a rule: a color written by hand does not follow the theme. A new color goes
into `:root` and `:root[data-theme="dark"]` together. Pink and rainbow
hairlines are not part of this system.

## 3. Shape and elevation

- `--r-btn: 7px` buttons, inputs, selects. `--r-tile: 10px` KPI tiles and
  notes. `--r-win: 12px` windows, cards, panels. `--r-stage: 14px` the
  stage. `6px` for chips, badges and pills; a tab has `8px` top corners;
  `999px` only for journey-step and multiplier pills.
- `--gut: 20px` (14px under 640px) is the page gutter: the top bar, every
  view and the first and last cell of an edge to edge table line up on it.
- **Nothing on the page has a shadow.** Tiles, cards, the stats strip and
  a bare table wrap are outlined with `--border`; the frame of the
  headline numbers with the stronger `--brand-line`. Shadows are for what
  floats over the page only: `--shadow-win` for the window (`.win`), the
  cast under the gate card; `--shadow-pop` for floating panels and the
  info bubble; the drawer carries its own left-cast shadow
  (`--shadow-drawer`).
- Borders are always 1px hairlines (`--border`; `--border-2` on buttons
  and inputs); row dividers use `--rule`.

## 4. Typography

Fonts are **self-hosted in this repo** under `assets/fonts/`:

| File | Family | Weight | License note |
|---|---|---|---|
| `inter-regular.woff2`, `inter-medium.woff2`, `inter-semibold.woff2`, `inter-bold.woff2` | Inter | 400 / 500 / 600 / 700 | OFL (open) |
| `geist-mono.woff2` | Geist Mono | 400 to 500 (variable) | OFL (from Google Fonts) |

Two families, the HYROS app's two. There is no serif.

- `--sans` (Inter): **every word and every figure.** Body 14px
  (`letter-spacing: -0.005em`), table cells 13px (`table.dense` 12.5px),
  tabs 13px, chips 12.5px, buttons 13.5px. Labels (KPI labels, panel
  labels, `.k`) 12.5px at 500 in `--ink-2`; column names 12.5px at 500 in
  `--ink-3`; small tags (pills, badges) 10.5px at 500. Figures at 600:
  `.kpi-value` 22px, the strip figure `.stat b` 17px, a view's own stat
  figures 16 to 17px; titles at 600: `h2.section` 13.5px, `.fpanel h3`
  17px, the gate headline 26px. Weight 400 for running text, 500 for
  names and labels, 600 for figures, titles, totals and what is open or
  chosen (the open tab, the chosen chip, the current menu row, a sorted
  header). Never 700 in the working UI.
- `--mono` (Geist Mono): **small data only**: the count beside a title
  (`.rowcount`), the count of columns on the rail, chip counts, dates and
  amounts in the drawer, click paths, the axis text of a chart, the window
  address, a path or a piece of code inside a sentence (`code`). 10 to 12px, never in capitals, never for a word that is a
  label or a title.
- **Sentence case everywhere.** No rule sets `text-transform: uppercase`.
  A value the API sends in capitals prints as it comes.
- **Line heights in px where a font was swapped.** Labels (14px), column
  names (14px), `.kpi-value` (24.15px) and `.stat b` (18.7px) carry a px
  line height so every box keeps the size it had; keep them when you
  touch those rules.
- All numeric surfaces set `font-variant-numeric: tabular-nums`.

## 5. Brand assets (`assets/brand/`)

| File | What | Usage rules |
|---|---|---|
| `hyros-logo-blue.svg` | The full Hyros logo (pixel mark + serif wordmark, brand blue) | The top of the menu (`.side-logo`, 22px tall), drawn as a mask over `--brand` so it follows the theme. Never retype "Hyros" in a live font. |
| `hyros-mark-blue.svg` | The pixel mark alone | Favicon, and the logo of the minimized menu (`.side-mark`, the same mask). |
| `sven-lavender.svg` | Sven, the 13x15 pixel grid in lavender, `shape-rendering: crispEdges` | Gate (`.gate-sven`, 78px) and loading states (`.sven-load`, 52px, gentle 1.8s bob, off under reduced motion). Nowhere else. |
| `sven-blue.png` | Legacy 28x32 blue Sven | Not referenced; kept only so the brand set is complete. |

Pixel art rule: Sven is a fixed grid. Render the SVG, never smooth-scale a
raster, never add badges, shadows or recolouring outside the brand
colourways (lavender here).

## 6. Component patterns (the dashboard kit, applied)

- **The layout of a view**: no outer box. From the top: its controls
  (`.controls`), its notes, ONE stage with the headline numbers, then the
  content straight on the page under an `h2.section` label, ending on its
  table from edge to edge. `src/views/_template/` shows the simple recipe;
  the Performance Report is the full reference
  (`src/views/report/style.css`, `.report-app`).
- **Stage** `.kpi-stage` (not `.stage`, which is the lead-stage pill): the
  frame of a view's headline numbers. A white panel (`--surface`, radius
  14) with a lavender outline (`--brand-line`, drawn inside the box so the
  frame takes no room of its own): no fill, no print, no shadow. The
  tiles and the stats strip inside it are white with a hairline
  (`--border`), the date range line reads `--ink-2`, and a picture that
  belongs with the numbers (the report's bars) rides in a `.stage-card`
  (the same outlined card, radius 10). **One stage per view**, for the
  numbers only: no controls, no tables and no long text in it, and a view
  without headline numbers has none.
- **Window** `.win`: white, hairline, radius 12, `--shadow-win`. For the
  gate card only, and the only place with the bar (`.winbar`): three 9px
  lavender dots left, the address centered in mono 11px (`app.hyros.com ·
  custom dashboard`). Never put a window or the dots bar on a view: inside
  the real app it is a frame in a frame.
- **Menu** `.side`: the column on the left. White and flush, ONE hairline
  on its right: no fill, no shadow. It is white on purpose: inside HYROS
  it stands right beside the app's own lavender menu and must never read
  as a second copy of it. 228px wide, 64px minimized (`data-side="min"` on the
  root, remembered in `localStorage`, read in `index.html` before the first
  paint). From the top: the logo in a 52px row (`.side-head`) whose hairline
  meets the top bar's in one corner; the sections (`.side-nav`), one today:
  Dashboard with the home icon, which opens the first tab; and at the very
  bottom (`.side-foot`) Return with the long arrow (a link back to
  `https://app.hyros.com/custom`), a hairline (`.side-rule`), then Add
  Feature with its plus in a hairline square on the right (`.side-plus`).
  A row is a `.side-item`: 38px, radius 8, Inter 500 13.5px in `--ink-2`,
  an 18px line icon in `--ink-3`; the current one is flat on the lavender
  key (`--lavbg`) with its name and icon in the brand color at 600 and a
  3px bar on the column's edge (`.side-item.active::before`), the app's
  pattern for a list beside its menu: no lifted row, no shadow. Minimized, the logo is the pixel mark alone and every row is its
  icon alone with its name as the tooltip. The round handle on the edge
  (`.side-handle`, 22px, on the corner where the two hairlines meet)
  toggles it. Under 640px the menu lies down as one row of icons above the
  top bar and has no handle. Inside HYROS the Return row is hidden
  (`data-embedded` on the root): the frame's sandbox cannot navigate the
  tab and the user is already in HYROS. Add Feature opens the HYROS store
  (`https://store.hyros.com/plugins`) in a new tab, inside HYROS too.
  Selectors keep `.side .side-item` specificity so the generic button and
  link rules can never repaint a row; keep it if you touch them.
- **Topbar** `.topbar`: ONE 52px white bar over the view, hairline bottom:
  the tabs (`.tabs`), a `.spacer`, the account email (`.acct`, `--ink-2`,
  12.5px) and the filled Refresh. The logo lives in the menu, not here. The
  stylesheet also carries the topbar meta
  line for a shell that shows more context: account meta in 12.5px with
  quiet dot separators (`.meta`) and the attribution model as a small
  label in the brand color with a 6px dot (`.meta-pill`, "Model · ..."); the topbar does
  not render them today.
- **Tabs (views)** `.tabs .tab`: the views of the dashboard, first in the topbar (a row of
  its own under 640px). Tabs are places, not buttons: they stand on the
  top bar's line (38px tall, 8px top corners, Inter 500 13px in
  `--ink-2`), and the open one is the lavender key (`--lavbg`) with its
  name at 600 and a 2px line in the brand color. Under the pointer a tab
  is `--surface-3` over a `--border-2` line. Selectors keep
  `.tabs button.tab` specificity so the generic button hover can never
  repaint a tab; keep it if you touch them. The shell builds the tabs from
  `src/views/registry.js` (`VIEWS.md`).
- **Section title** `h2.section`: a small title (Inter 600 13.5px, ink) above a block of the view,
  with an optional `.rowcount` beside it (a quiet mono count).
- **Theme switch** `.theme-toggle`: a 34px hairline icon button, the HYROS
  moon in the white theme and sun in the dark one, `--ink-2` turning `--ink`
  on hover. Left of Refresh in the topbar and in the top right corner of the
  gate (`.gate-theme`). Shown only at the dashboard's own url; inside HYROS
  it stays hidden because the theme is HYROS's. Never the filled button.
- **Segmented control** `.chipset` / `.chip`: a soft lavender track
  (`--track`, a hairline inside, radius 8, padding 3) with 12.5px chips;
  the chosen chip (`.chip.active`) is a white key (`--key`) with ink text
  at 600 and a 1px lavender ring (`--brand-line`). A chipset of PLACES
  carries `role="tablist"` (the levels of the report, the tabs inside the
  CRM): its chips read in `--on-tint` and the chosen one in the brand
  color. A chipset of choices (a date range, a set of accounts) stays
  neutral. Chip counts (`.chip-count`) are mono and turn lavender/purple
  on the active chip.
- **Buttons**: white, a `--border-2` line, radius 7, 13.5px 400 (500 in a
  row of controls); hover `--surface-3`. `button.primary` is the brand
  fill (`--fill`) with white text at 600 (principle 3). `button.linkish`
  is a text-only button.
- **Inputs and selects**: white, `--border-2`, radius 7; focus = a brand
  border + the `--brand-ring` ring. The search inside `.controls` flexes
  `1 1 150px` between 130 and 250px so the row never wraps at desktop
  width.
- **KPI tiles** `.kpi`: white, hairline, radius 10, no shadow: a label
  (`.kpi-label`, Inter 500 12.5px), a 22px Inter 600 figure (`.kpi-value`;
  `kpis()` adds `.lg`, 19px, from 11 characters and `.xl`, 17px, from 13,
  and every figure steps down once more when the tile's content box is
  under 134px, so a six-figure money value never leaves its tile; each
  step keeps its own line box in px) and a quiet context line
  (`.kpi-sub`, 12px). Tiles belong in the stage.
  Tiles share their row evenly up to 300px each, so three tiles
  and eight both look placed.
  **A figure never stands alone**: give every tile a `sub`, context the
  view already holds (a share, a rate, a unit cost: "21% of revenue",
  "ROI 367%"), never a second call. `meter` (0 to 1) draws a 5px bar beside
  the sub line: the whole bar is the figure, the pale part (`--bar-rest`)
  the share the line names; the report uses it for what the platforms
  reported inside what HYROS attributed.
  `.kpi.hy` is the highlight tile: the lavender key (`--lavbg`, a
  `--brand-line` border) with its label in the brand color at 600. Its
  figure stays ink and its context line reads `--on-tint-quiet`. It
  is the HYROS-attributed Revenue KPI, **one per screen**; a view asks for it with
  `cls: 'hy'` on that item of `ctx.kpis`. A money tone goes on the figure
  with `cls: 'good'` or `'bad'`: a gain reads as ink, a loss in
  terracotta.
  The date range prints ONCE above the tiles as `.kpi-range`, in plain
  words behind a 6px purple dot.
- **Info bubble** `.info-btn` / `.info-pop` (`src/ui/info.js`): where an
  explainer goes. A sentence the reader needs once is not printed on the
  screen; it sits behind a small round "i" (14px drawn, 22px to press,
  `--ink-2`, `--brand` under the pointer and while open) right after the
  label it explains, kept on that label's line with `.info-hold`. The
  bubble is a white hairline card (`--surface`, `--border`, `--r-tile`,
  `--shadow-pop`, 12.5px text in `--ink-2`, 330px at most) with a pointer
  on the button. It opens under the button on hover and on keyboard focus;
  a click or a tap keeps it open; Escape, a press anywhere else or a
  second click closes it. It never leaves the window: it slides in at an
  edge and goes above the button when there is no room under it. A view
  writes `infoButton(text, label)` and nothing else; the shell owns the
  one bubble (`watchInfo`). Never style it from a view, and never use it
  for a warning or for something the reader must see to read the figures
  right: that is a `.note`.
- **Stats strip** `.stats` / `.stat`: the counts that support the headline
  figures (sales, leads, calls, clicks) in ONE hairline strip under the
  tiles: a label, a 17px Inter 600 figure, the sub line at the right end of
  its cell. Four cells in a row, two under 1180px. A view asks for it with
  `minor: true` on those items of `ctx.kpis`. At most four headline tiles
  per view; the rest are minor.
- **Rail** `.hrail` (`src/ui/rail.js`): how a table wider than its place
  scrolls sideways. The dashboard draws its own bar and switches the
  browser's sideways bar off, so it looks the same on every computer. It
  sits in a lane of its own under the table, never glued to the totals
  band: 16px of air, then an 8px rounded bar (the brand color at half
  strength on a `--surface-4` track, stronger under the pointer and while
  dragged) from gutter to gutter, and on the right a mono count of the columns that are whole on
  screen ("13 of 17 columns"). The whole 28px track is the target: drag
  the bar, press anywhere on the track to bring the bar there, or focus
  it and use the arrow keys, Page Up, Page Down, Home and End. While its
  table is in sight the lane follows the bottom of the window
  (`.is-near`), with a hairline above it while it floats over the rows
  (`.is-stuck`), so the bar is always in reach. A table that fits has no
  lane. The shell gives every `.table-wrap` its rail (`watchRails`): a
  view writes its table and nothing else, and never styles a scrollbar.
  The rows' own bar, when a table is taller than its place, is a quiet
  10px `--border-2` bar.
- **Tables**: the table a view ends on is `.table-wrap.bleed`: it steps
  out of the page gutter and runs from edge to edge with a hairline above
  and below, no side borders, no radius and no shadow, and its first and
  last cells keep the gutter so the text lines up with the page. A small
  table in the middle of a view stays a plain `.table-wrap` card. White;
  a sticky white header row of plain column names (Inter 500 12.5px in
  `--ink-3`) over a `--border-2` line;
  `--rule` dividers; 13px cells, `10px 14px` padding; sticky first column.
  Text columns are `th.txt`/`td.txt`
  (left aligned; numbers stay right aligned). Sorted headers wear `.sorted`
  with an `.arrow` (brand color, 600). Row hover `--surface-2`.
  **Ink by default**: a cell is ink unless its color says something. A
  gain (`td.good`) reads as ink, a loss (`td.bad`) keeps the terracotta. A
  zero or missing value wears `td.zero` and steps back to `--ink-3`. The
  cents of a money value sit in `<span class="cents">` and print at half
  strength where they are noise (a round amount, or one from 1,000 up); a
  unit cost keeps them. A number that opens detail (`button.drill` in a
  numeric cell) is ink with a dotted `--border-2` rule and turns purple
  under the pointer; a name or an email that opens detail (a `td.txt`)
  stays purple.
  **The totals band**: `tfoot` is a sticky soft lavender band
  (`--surface-3`, ink text at 600, a `--border-2` line over it) that
  closes the table, as in the HYROS app's reports. A loss on it is
  `--bad`, a zero `--ink-3`.
  **What HYROS attributed**: the attributed columns of the Report view
  (`totalRevenue`, `revenue`, `roas`; `docs/RECIPES.md` "Report") carry
  `th.hy` and `td.hy`. Only the column's NAME shows it, in the brand
  color; its cells are ink like every other cell. No colored band runs
  down the table, and no zebra striping.
  The CRM view runs one step denser: `table.dense` (12.5px cells, `8px 9px`
  padding, 9.5px pills).
- **Pills** `.pill`: Inter 500 10.5px in `--on-tint-quiet`, hairline, radius 6, `--surface-2`. Status
  tints: `.pill.stage`/`.pill.ok` green, `.pill.warn` amber, `.pill.bad`
  terracotta, `.pill.fb` and `.pill.hy` lavender/purple. The CRM table and
  the drawer use the SAME tints.
- **Badges** `.badge`: a small Inter label with a status dot in the text color;
  `.badge.live` is lavender/purple with a solid dot.
- **Notes** `.note`: the quiet card (`--surface-2`, hairline, radius 10,
  13px). `.note.err` is the terracotta tint. A failing call inside a view
  becomes a `.note.err`, never a blank view.
- **Empty and loading**: `.empty` is the centered quiet line for "nothing
  here"; the shell's loading state is `.empty` with `.sven-load` above
  "Loading…".
- **Share bars** `.fshare` (`.fshare-head`, `.fshare-bar`): lavender
  (`--lav`) fills on `--surface-3` tracks; figures inside bars in mono ink;
  share percentages mono purple (`.fshare-head b`). Journey steps, when a
  view draws them, are white hairline stadiums with the last one
  lavender/purple; rank and multiplier pills are lavender/purple mono pills.
  Those live in the view's own `style.css`, prefixed with its id.
- **Charts**: one picture per view, drawn from data the view already
  loaded. The report's bars (`.report-chart`): one lavender bar per row in
  the table's order for what HYROS attributed, an ink mark across it at
  what the platform reported, a small title and a two-item legend, no axis
  text; a bar turns purple under the pointer and never grows wider than
  72px. Lavender is the data, ink is the comparison. The Scale view's
  chart (`docs/RECIPES.md` "Scale") is an ink
  average line, a dashed purple marginal line, a terracotta dotted ceiling
  and a green saturation line, with mono axis text. Paint SVG strokes from
  the view's `style.css` with tokens; never write a color into SVG markup.
- **Drawer** (`.drawer-scrim`, `.drawer`, `.drawer-head`, `.drawer-body`,
  `.drawer-section`): a right sheet `min(460px, 94vw)`, `--surface-2` head
  with a quiet subtitle (`.drawer-subtitle`), 32px square icon buttons
  (`.drawer-head button`), scrim `--scrim`; timeline icons
  (`.tl-icon`) in `--surface-2` circles (sales, `.tl-sale`: lavender/purple);
  click paths (`.click-page`) in mono.
- **Gate** `.gate` / `.gate-card`: the one screen on the soft lavender `--bg`, a centered 420px window
  (`app.hyros.com · custom dashboard`): Sven (`.gate-sven`), a small
  kicker in the brand color (`.gate-kick`), a 26px Inter 600 headline (a
  `<b>` inside it turns purple), the explanation text, and the filled
  "Try again" when the connection failed. Outside HYROS, when the sign-in
  failed or the session ended, the same gate says "Sign in with HYROS",
  with a button of that name.

## 7. The feel layer (micro-interactions)

- Focus: global `:focus-visible` 2px purple outline; inputs get the ring
  instead. Checkboxes: `accent-color: var(--brand)`.
- Press: `button:active` nudges `translateY(0.5px)` (text-link buttons
  `.drill`/`.name-drill`/`.cohort-row` excluded).
- Transitions: 130ms color/background on buttons, chips and tabs.
- Entrances via `@starting-style` (Chromium; graceful no-op elsewhere):
  drawer slides 26px and fades (240ms `cubic-bezier(.2,.7,.3,1)`), scrim
  fades (200ms), column panel (`.col-panel`) pops -6px (160ms).
- The data entrance: when a view paints a fresh load it puts `.is-fresh`
  on the painted container for that paint only. Tiles and the strip then
  rise 6px and fade in (420ms, 40ms apart) and the report's bars grow from
  the baseline (600ms, 30ms apart). A re-sort or a filter repaints without
  the class, so nothing replays while the user works.
- Sven's loading bob: 1.8s ease-in-out, 4px.
- **Every animation dies under `prefers-reduced-motion: reduce`.** Any new
  motion must join that media block.
- `[hidden] { display: none !important }` guards the show/hide system:
  never give an element a bare `display: flex/grid` that could resurrect it
  while `hidden`.

## 8. Do / never

**Do**: add new colors as `:root` tokens in `styles.css`; build tints with
rgba on the tokens; keep one filled button per screen; keep every word in
Inter and in sentence case; keep tables dense; prefix a view's own classes with the view id and keep
them in the view's `style.css`; test at 1440x900 (primary): the dashboard is
a desktop tool that also has to survive a narrow iframe (the 640px rules).

**Never**: a color in only one of the two theme blocks; a view that forces
a theme; pink or a rainbow hairline;
purple to mean "good" or as the color of a number; green or terracotta on
chrome; a serif; capitals set by a rule; the mono for a word; a shadow on
a tile, a card or a table; a colored band down a table's columns; Inter
above 600 weight;
new hex literals in `src/` or inline styles; zebra striping; Sven beyond
the gate and loading; smooth-scaled pixel art; motion without a
reduced-motion opt-out.

## 9. Verifying a visual change

A visual change is checked on the deployed dashboard, once it is in
production (see "GitHub access and deploys" in `AGENTS.md`). Ask the user
to look at it in **both themes** (inside HYROS it follows the HYROS theme;
at its own url it has a dark/white switch): every tab, the loading state,
and a view's error card.
