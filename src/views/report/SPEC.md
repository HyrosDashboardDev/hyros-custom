# Performance Report: view spec

**id** `report` · **version** 0.3.1 · **tools** `/user-info`, `/leads`, `/ad-accounts`, `/attribution`, `/sources`

## Purpose
The HYROS Performance Report inside the dashboard: cost, attributed revenue,
profit, ROAS, sales, leads and calls per traffic source, ad account, campaign
(HYROS source category), ad set and ad, for a date range, an attribution model
and an attribution window. A media buyer reads it to see what each piece of
spend earned, opens a number to see the leads behind it, and walks the
hierarchy (Traffic or Account, then Campaign, Ad set, Ad) by clicking names.

## Data
All calls run in sequence (one rate limit per HYROS account). One render:

1. `ctx.data.account()` (cached getter): `timezone` for the range.
2. `ctx.data.adAccounts()` (cached getter): `{ rows: [{ id, name, type }], truncated }`.
   Each type maps to a level with `LEVELS_BY_TYPE` (`src/data/report-levels.js`).
   Types with no level (`REDDIT`, `APPLOVIN`, `WHOP_ADS`, ...) are listed in a note
   (the first 12 names, "and N more", and that their numbers are not in the
   report) and never called. On the Ad tab, a type with `ad: null` (an ad-set
   level and no ad level) would be listed in a note too; every type in the map
   has both today.
3. For each supported and selected ad account, one paged call per level the tab
   needs: the ad-set level for Traffic, Account, Campaign and Ad set (one load
   serves the four tabs, switching between them costs nothing), the ad level only
   for the Ad tab.

   ```js
   ctx.data.pagedInfo('/attribution', {
     attributionModel,                       // last_click | first_click | scientific
     startDate: dayStart(start, tz), endDate: dayEnd(end, tz, now),
     level,                                  // LEVELS_BY_TYPE[type].adset or .ad, e.g. facebook_adset
     ids: [adAccountId], isAdAccountId: true, timeGroupingOption: 'source_link',
     newestFirst: true, sourceConfiguration: 'all_sources', reportSourceVisibility: true,
     fields: REPORT_FIELDS,                  // name, parent_name, then every catalog `f` not switched off
     // windowAttributionDaysRange: window   only when window > 0 and the model is LAST_CLICK
   }, { maxPages: 8, pageSize: 250, deadline, timeoutMs: clampTimeout(TIMEOUTS.default, deadline) })
   ```

   GET `/api/v1.0/attribution` with the params flat in the query (arrays as one
   comma-separated value). `level`, `attributionModel`, `fields` and
   `sourceConfiguration` are the API's lowercase names, matched exactly; any
   other spelling of `sourceConfiguration` silently falls back to
   `ignore_organic`. The view keeps the model as `LAST_CLICK`, `FIRST_CLICK`,
   `SCIENTIFIC` in its state and cache keys and sends `MODELS[].api`.

   Rows come back snake_case (`total_revenue`, `parent_id`, `reported_result`,
   `new_m_r_r`, `ltv_30_days`; `contributionProfit` as declared) with `revenue`
   as a string (`"997.00"`). `normalizeRow` reads each catalog metric from
   `wireKey(k)`, coerces it to a number (null stays "not computed" and is
   dropped) and returns the camelCase catalog keys, so the rest of the view
   never sees the wire spelling. Every row then gets `_account = adAccountId`
   from the call (not from the source join).
4. Source join, by id, only for the ids the render needs: the ad-set row ids
   (ad-set load) or the `parentId` of the ad rows (Ad tab), minus the ids already
   in the module memo. Batches of 50 (the `adSourceIds` cap), in sequence:

   ```js
   ctx.data.pagedInfo('/sources', {
     adSourceIds: [...up to 50], includeOrganic: true, includeDisregarded: true,
   }, { maxPages: 2, pageSize: 250, deadline, timeoutMs: clampTimeout(TIMEOUTS.default, deadline) })
   ```

   Both flags default to true on the API; they are sent anyway so the join
   never depends on that default.

   The memo is a module-level `Map` keyed by `String(source.adSource.adSourceId)`
   with `{ name, tag, category: category.name, trafficSource: trafficSource.name,
   adAccountId }`; an id asked for and not returned is memoised as `null` so it is
   not asked again. It lives for the life of the page (Refresh does not clear it;
   source metadata is not part of the report numbers). A failed batch is not
   memoised.
5. `buildLevels({ adsetRows, adRows: [], sourceById, adAccountName })` builds
   Traffic, Account, Campaign and Ad set. Ad rows are enriched from their parent's
   memo entry (`tag`, category, traffic source) without loading the ad-set level:
   the Ad tab costs the ad-level calls plus the join of the parent ids, never the
   ad-set calls.

Worst case (66 ad accounts, 30 days, ad-set tabs): about 65 report calls plus
36 join batches, about 101 calls in sequence. A render has a deadline of
`start + VIEW_LOAD_MS - 15 s` (105 s): no call starts after it, and whatever was
not loaded is listed as skipped. The next render (any control change) loads only
what is missing.

### Caching (and the contract with the Scale tab)
- Per ad account: `ctx.data.cached('report:<model>:<window>:<start>:<end>:<adset|ad>:acct:<adAccountId>', loader)`.
  A load cut by the time budget throws inside the loader, so it is never cached
  and the next render retries it. A failed load is dropped the same way.
- Whole load: when every supported ad account has a complete per-account entry
  (no failure, no time-budget cut), the view stores
  `ctx.data.cached('report:<model>:<window>:<start>:<end>:adset', async () => ({ adsetRows, accounts, capped }))`
  (`:ad` and `{ adRows, accounts, capped }` for the Ad tab). `<window>` is `0` when
  `windowAttributionDaysRange` is not sent (window 0, or a model other than
  LAST_CLICK); `<start>` and `<end>` are `YYYY-MM-DD`. `adsetRows` are the
  normalised rows, each with `id`, `cost` and `_account`. `capped` lists the ad
  accounts whose list hit `maxPages` (newest 2,000 rows).
- The ad-account filter never changes a key: the whole-load key always means
  "every supported ad account". A partial selection loads (or reuses) only the
  per-account entries it needs; when those plus the earlier ones cover every
  supported ad account, the whole-load key is stored too. At the start of a
  render `ctx.data.peek(<whole-load key>)` is read first and, when present, no
  call is made at all.
- Refresh (`ctx.data.invalidate()`) clears every key; the source memo stays.

## Rows shape
```json
{
  "adsetRows": [{ "id": "238...", "name": "", "parentName": "", "parentId": null,
                  "cost": 0, "totalRevenue": 0, "revenue": 0, "sales": 0, "leads": 0,
                  "calls": 0, "clicks": 0, "impressions": 0, "reported": 0,
                  "profit": 0, "roas": null, "...": "every catalog metric HYROS populated",
                  "_account": "act id from the call" }],
  "levels": {
    "traffic":  [{ "id": "facebook", "name": "facebook", "children": 3, "tags": ["@t1"], "cost": 0 }],
    "account":  [{ "id": "<adAccountId>", "name": "<ad account name>", "children": 3, "tags": [] }],
    "campaign": [{ "id": "<category name>", "name": "<category name>", "children": 3, "tags": [] }],
    "adset":    [{ "id": "", "name": "", "tag": "@t1", "_category": "", "_traffic": "", "_account": "" }],
    "ad":       [{ "id": "", "name": "", "parentId": "<ad set id>", "tag": "<parent ad set tag>", "_parentSet": "<parent name>" }]
  }
}
```
Money as plain numbers in the account currency; derived metrics re-derived by
`derive` after every sum (`aggregate`, `rollup`); nothing pre-formatted.

## View states
- Data: the view has no outer box (`.report-app`, straight on the white
  page). From the top: the scope bar (level, range, model, window); the
  stage (`.kpi-stage.report-top`) with the range, the model and its window printed once on one line
  (`.kpi-range`) and, at the end of that line, an info button whose bubble holds the coverage note
  (`infoButton`, `COVERAGE_NOTE`: ad accounts with a report level only;
  what HYROS credits to sources without an ad account or to an ad platform
  without a report level is not in the numbers), then four tiles over the
  visible rows (Cost, Total Revenue as the `hy` tile, Profit toned, ROAS) with
  a strip of four minor counts under them (Sales, Leads, Calls, Clicks) and,
  beside them, the rows as bars in a `.stage-card` (`chartHtml`); crumbs when the hierarchy is
  drilled; the row with the level title and the table tools (search, hide zero
  spend, ad accounts, columns); the table from edge to edge (`.table-wrap.bleed`) with a `tfoot`
  of totals (`aggregate` over the visible rows). The HYROS band (`th.hy`,
  `td.hy`) on Total Revenue, Revenue and ROAS.
- Tiles: a money figure prints in whole units from 1,000 up, ROAS with `×`.
  Each tile has a context line computed from the same totals, so it costs no
  call (`tileSub`): Cost as a share of revenue, Total Revenue against what the
  platforms reported ("+42% vs reported", with the reported share as the
  tile's meter), Profit as a margin, ROAS with ROI, Sales with AOV, Leads with
  CPL, Calls with cost per call, Clicks with CTR. A line with nothing to say
  (a zero denominator) is left out.
- Chart: one bar per visible row, in the table's order, at most 24 (the title
  says "first 24" past that): the bar is `totalRevenue`, the mark across it
  `reported`. No chart when no visible row has revenue or a reported value.
- Cells: a zero or missing value wears `zero`; the cents of a money value sit
  in `<span class="cents">` when the amount is round or from 1,000 up
  (`cellText`). Both print quieter; the figures themselves do not change.
- Layout: the body is repainted on every re-sort and filter, the tools row
  never is (it keeps the search box's focus). The window is a grid and the
  body lays its children straight into it (`display: contents`), so `order`
  in `style.css` places the tools row between the top band and the table.
  The first paint of a load sets `.is-fresh` on the body and plays the
  entrance; a repaint clears it.
- Loading after a control change: the body shows "Loading..." while the controls
  stay usable; a newer control change stops the older load before its next call.
- One ad account failing: `.note.err` with the account name and the message; the
  other accounts still render.
- Deadline reached: `.note` "N ad accounts skipped: time budget" with their names;
  an account cut between pages says "first N rows of <account>: time budget". The
  next render retries them.
- List cut by `maxPages`: `.note` "showing newest 2,000 ad sets of <account>".
- Source join failed or skipped by time: `.note.err` / `.note`; those rows group
  under "Uncategorised" (Campaign) and "unknown" (Traffic), and their drills are
  off (no tag to query).
- Ad accounts list truncated: `.note` saying so.
- No ad account at all: `.empty` "No ad account is connected, so there is
  nothing to report". Ad accounts but none with a report level: `.empty` "No ad
  account with a report level is connected", saying that what HYROS credits to
  other ad platforms and to sources without an ad account is not in the report.
  No row in the range: `.empty` "No spend or sales on the ad accounts with a
  report level in this range", or "on the selected ad accounts" when the
  ad-account filter is on. Filters hide every row: `.empty` "No rows match this
  filter."
- Custom range invalid (end after today in the account zone, start after end, a
  missing date): `.note.err` with the reason and no call.
- `adAccounts()` failing: `.note.err`, no table. `account()` failing: the render
  throws and the shell shows its error card with Retry.

## Controls
- Level: Traffic, Account, Campaign, Ad set, Ad (`.chipset`).
- Range: Today, Yesterday, Last 7 days, Last 30 days (`buildRanges`), Custom
  (two `<input type=date>` and Apply; end <= today in the account zone, start <=
  end). Default Last 30 days.
- Model: Last click, First click, Scientific. Default Last click.
- Window (days): `0..365`, only for Last click; `0` means no window (None in
  HYROS) and is not sent.
- Ad accounts: a panel with one checkbox per supported ad account, All / None,
  Apply. Default all. Kept for the life of the page, not stored.
- Search (name, parent name, id), "Hide zero spend" (`cost > 0`). Hide zero
  spend starts ticked (`HIDE_ZERO_DEFAULT`): rows with no spend stay out of
  the table, the tiles and the totals until it is unticked. Kept for the life
  of the page, not stored.
- Stats: the button at the end of the scope bar (`.report-fold`, "Hide stats"
  / "Show stats", `foldButtonHtml`) folds the stage away, so the scope bar
  sits right over the table, and brings it back. The stage is still painted
  and only hidden (`.report-app[data-folded]`). The choice is kept in
  `localStorage` (`hyros-custom:report:fold`, `readFold` / `writeFold`, always
  inside `try`), so a folded report opens folded on every later load. Default
  shown.
- Columns: the catalog grouped, searchable, `DEFAULT_KEYS` by default, the
  switched-off LTV metrics disabled, "Reset"; saved in `localStorage`
  (`hyros-custom:report:cols`) inside `try`.
- Sort by header (`src/ui/table.js`); Name sorts ascending first, metrics
  descending.
- Hierarchy: clicking a name descends (Traffic or Account to Campaign, Campaign
  to Ad set, Ad set to Ad); crumbs go back. The Ad tab under a crumb shows the
  ads whose parent ad set passes the crumb filters.
- Drill: a Leads or New Leads cell over 0 opens `openCohortDrill` with
  `metric: 'leads'`; Sales or Unique Sales with `'sales'`; Calls with
  `'calls'`; Qualified Calls with `'qualifiedCalls'`, the calls drill with
  `qualified: true` on every `/calls` query ("N qualified calls credited in
  the range"). Tags come from `drillTags(row, <column key>)`: the
  row's `tag`, or for a rolled-up row the tags of its ad sets with that
  column above 0, the biggest first (every tag when none has any). The drill
  sends the first 50 (the cap of GET /leads) and, when it leaves some out, says
  "first N of M sources" and never shows a bare 0. An Ad row drills with its
  parent ad set's tag and the note `ad set cohort: <ad set name>`. The drill
  also gets the report's range and model. Under Last click and First click,
  Sales and Calls list what the model credits to the row: the records made in
  the range whose stored last (or first) source is one of its tags (the
  `lastSourceTags` / `firstSourceTags` filters, every tag, 50 per call), with
  refunded sales listed but not counted ("N sales credited in the range");
  Leads, under every model, list the leads that joined in the range and
  touched the row's sources ("touched ≠ credited"). Under Scientific, which
  credits a sale to its first source when it came within 30 days of the
  first click and to its last source otherwise, Sales and Calls apply that
  rule over both filters ("credited · scientific"). Every drill stops
  starting calls after 60 seconds and the Leads drill reads at most the
  2,000 newest leads; when one stops early it says what it left out, never a
  bare 0.

## Rules honoured
- Metrics re-derived after summing (never averaged); money and numbers via
  `ctx.fmt`.
- Every string from HYROS escaped with `ctx.esc` (names, account names, error
  messages, tags never reach the markup: drills look rows up by index).
- Data only through `ctx.data`; read paths only; calls in sequence, also across
  renders (a new render waits for the older render's call in flight, so the same
  report is never in flight twice).
- A module-level render counter: every loop checks it before each call and
  stops when a newer render started.
- View-specific classes prefixed `report-`, tokens only; `localStorage` only
  inside `try`.

## Porting notes
Another dashboard reuses `view.js`, `columns.js`, `load.js` and `style.css`
unchanged if its `ctx.data` has `account()`, `adAccounts()`, `pagedInfo`,
`cached`, `peek` and `now()` with the shapes above, and it ships
`src/data/metrics.js`, `src/data/report-levels.js`, `src/ui/table.js`,
`src/ui/drill.js`, `src/core/dates.js` and `src/core/budget.js`. HYROS-specific:
the level per ad-account type, the `source_link` grouping that ad-account ids
require, the snake_case row keys read by `normalizeRow`, and the source join by
`adSource.adSourceId`.

## Open limitations
- The report covers ad accounts with a report level only. GET /attribution has
  no level for sources without an ad account (organic, general, automatic) or
  for ad platforms without one (Whop Ads, Reddit, AppLovin), so what HYROS
  credits to them is in no row and no total; the info bubble on the range line, the note on
  those ad accounts and the empty states say so. The HYROS Performance Report
  screen does list such sources (automatic, general, reddit and pinterest rows
  seen on a QA account).
- Campaign and Traffic are HYROS source categories and traffic sources, rolled
  up in the browser; GET /attribution has no such level over ad-account ids.
- At most 2,000 rows (8 pages of 250, newest first) per ad account and level.
- Non-aggregatable metrics (CAC, percentages HYROS computes per row, forecasts)
  print "-" on rolled-up rows and in totals.
- The credited drill reads the source stored on each sale or call: it
  matches the cell under Last click, First click and Scientific with every
  source included, but does not apply the report's attribution window. The
  Leads drill is a touched cohort (its 2,000 newest leads at most), not the
  credited count: a lead's stored last source moves with its later clicks.
  An Ad row drills with its ad set's
  tag.
- No CSV export (the HYROS frame blocks downloads), no column drag to reorder,
  no lead-stage filter.
