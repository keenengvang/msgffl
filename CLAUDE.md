# M$G Fantasy Football League — engineering guide

Live league hub for a 14-team Sleeper league (est. 2012). React + Vite + TypeScript SPA,
all data pulled live from the Sleeper public API (no auth, no backend). Deploys to Netlify
as a static site. `legacy/` holds the old single-file site — it is the **pixel and logic
reference only** and must never be imported; `design/DESIGN-SYSTEM.md` is the styling
source of truth.

Project wiki: `projects/MSGFFL/` in the `keenengvang/edi` checkout attached to this session —
ask for it if it is missing.

## Commands

```
npm run dev        # Vite dev server
npm run build      # tsc -b && vite build → dist/
npm run preview    # serve the production build
npm run typecheck  # tsc -b
npm run lint       # eslint src netlify e2e (FSD boundaries, swallowed fetch failures) + scripts/check-css.mjs
npm run check      # typecheck + lint + unit tests: run before every push; Netlify's build runs the same
npm run test       # vitest run (unit tests for pure model/lib functions)
npm run test:e2e   # playwright smoke: builds, previews, hits every route (live API, system Chrome)
```

**Proving a change works** (a fix against its repro, a feature end to end): the
`verify-msgffl` skill in `.claude/skills/verify-msgffl/` builds the app, serves it with
the real bets and suggest handlers (GitHub faked, chat off, Sleeper cached on disk), and
drives visitor journeys that assert end states (`node .claude/skills/verify-msgffl/scripts/verify.mjs
launch | doctor | drive | cleanup`). Its `features/` map lists what each journey guards
and what a local pass does not stand for. The smoke spec proves wiring; the skill proves
behaviour.

Testing philosophy: the league math (record book, H2H, luck/all-play, grades, standings)
lives in pure functions and is unit-tested — a silent wrong number is this site's worst
bug. E2E is ONE smoke spec (`e2e/smoke.spec.ts`) asserting every route renders real
content with no error panel; don't grow it into per-page assertions.

## Rules and what enforces them

A rule lands here once its mistake has happened twice. A correction that repeats is moved
up the enforcement ladder (architecture → type → lint → test → docs) in the same change; a
rule whose mistake can no longer happen is dropped.

| Rule | Enforced by | Broken before |
|---|---|---|
| A failed fetch rejects, never resolves to empty data | ESLint `no-restricted-syntax` across `src/` and `netlify/`: `.catch`/`.then(_, onRejected)` returning `[]`/`{}`/`null`/`undefined`/`new Map()` (arrow, block or function body), `.catch(namedFallback)`, `.catch(() => FALLBACK)` (a named or member value), `catch { return [] }`, an empty `catch {}`; loader tests. **Partly**: a fallback built by a call (`() => makeEmpty()`), a fallback assigned inside a catch (`x = []`), and `Promise.allSettled` still pass | #5 ×4, #22, #30/#31; live in the season bundle, brackets, draft, stats and the chain's discovery (plus a server workaround for it) until the corrections PR |
| A CSS module's animation uses `@keyframes` defined in that module | `scripts/check-css.mjs` (in `npm run lint`) | 947cb9d: the ticker, the header's live dot, the loading pulse and the radar |
| Chat turn and message limits are the same on both sides | Architecture: one module, `shared/config/chatLimits.ts` | #5 ×3 ([41st turn](https://github.com/keenengvang/msgffl/pull/5#discussion_r3994263072), [long paste](https://github.com/keenengvang/msgffl/pull/5#discussion_r3994263076), [long reply replayed](https://github.com/keenengvang/msgffl/pull/5#discussion_r3994381095)) |
| The live week never counts as final (records, H2H, analytics, chat) | **Partly**: `analyticsThrough`, `liveWeek` and analytics tests; nothing stops a new consumer | #5 ×5, #31 |

Exceptions to an enforced rule go on the offending line with the reason it is needed, e.g.
`useNflState`'s null (load-bearing: `useLeagueChain` waits for it to resolve).

Also enforced, but each broken once or never, so not yet a repeat class: season query keys
carry the phase (a type, `entities/league/lib/seasonKeys.test.ts`; once, Codex P1 on #31);
the champion comes from `titleGame()` (once, #19); no raw hex in a `.module.css`
(`scripts/check-css.mjs`); imports flow downward (ESLint zones, `src/` only). Judgment rules
with nothing enforcing them live in their sections below: the persister list, the cache
buster, savage and polite copy, the type floor.

## Architecture — Feature-Sliced Design

Layers, top to bottom. **Imports flow downward only** (enforced by ESLint
`no-restricted-imports` zones in `eslint.config.js`; aliases `@/…` map to `src/…`):

```
app/       providers (QueryProvider w/ persister), main.tsx
routes/    TanStack Router file-based route glue — thin: createFileRoute +
           validateSearch + a page import. (Documented exception: routes are
           app-layer glue that imports pages.)
pages/     one slice per route: ui/ (component + .module.css) and model/
           (page-local pure math: analytics, draftGrades, heroCopy, ruleArticles…)
widgets/   root-layout chrome only: header, ticker, footer
features/  league-history — the ONLY feature. Composes several entities across
           all seasons; consumed by both /history and /teams/$ownerId.
entities/  one slice per Sleeper domain: league, team, matchup, player, draft,
           bracket, transaction, suggestion, bet (our own data — Netlify Blobs, not Sleeper). Each: api/ (query hooks), lib/ (pure functions),
           ui/ (dumb display components), model/ (types).
shared/    api (fetch wrapper, wire types, query-key factory), config, lib,
           styles (tokens/global/keyframes), ui primitives.
```

Where does new code go?
- **A Sleeper resource** → an entity (hook in `api/`, math in `lib/`).
- **Cross-entity derived data used by 2+ pages** → a feature.
- **Math used by exactly one page** → `pages/<page>/model/` as a pure function.
- **A reusable dumb visual** → `shared/ui/` (if league-agnostic) or the entity's `ui/`.

Second documented exception: two global utility classes in `shared/styles/global.css`
(`.uLabel` tracked condensed label, `.uMono` tabular mono data) plus `.pageWrap` /
`.pageEnter`— everything else is CSS Modules.

Third documented exception: `netlify/` may import **down into `src/`** (the reverse
never happens — nothing in `src/` imports a function). The chatbot has to quote the same
numbers the pages do, so `netlify/lib/` reuses `buildSeasonBundle`, `recordBook`, `h2h`,
`aggregateAllTime`, `computeStandings`, `pairMatchups` and `weekTags` rather than
reimplementing them server-side. Only React-free `lib/` and `model/` files are fair game.
Mechanically this needs the `@/` alias in **three** places — `tsconfig.app.json` (the SPA),
`tsconfig.node.json` (typechecks `netlify/`, and must `include` `src/**/*.ts` so composite
mode accepts the cross-project imports), and the root `tsconfig.json` (esbuild reads the
*nearest* tsconfig when Netlify bundles a function, and silently fails to resolve `@/`
without it). ESLint's FSD zones only cover `src/`, so the downward-only rule inside
`netlify/` is convention, not enforcement.

## Data layer

- Base: `https://api.sleeper.app/v1` via `shared/api/sleeper.ts`. `LEAGUE_ID` lives in
  `shared/config/constants.ts`.
- **Every query key comes from the factory** `shared/api/queryKeys.ts` (`qk.*`). Season-scoped
  keys take the league and carry its phase (`'live'` / `'final'`): a season seen while live is
  a different entry from the same season once complete, so completion triggers one fresh fetch
  before `staleFor` keeps it forever. Never key season data by `league_id` alone.
- **A failed fetch rejects; it never resolves to empty data.** Load through a rejecting loader
  (`loadSeasonWeeks`, `loadBrackets`, `loadDraft`, `loadSeasonLineups`, `loadSeasonMoves`) and
  show `<ErrorPanel>` on `error && !data`. A `[]` from a blip is cached as truth, forever for a
  complete season, and persisted.
- Dependent flow: `useNflState` (resolves null on failure) → `useLeagueChain`
  (walkChain + next-season auto-discovery via members' leagues) → everything else,
  each hook `enabled: !!league`.
- Caching semantics (per-query `staleTime`):

  | resource | staleTime | persisted | why |
  |---|---|---|---|
  | nfl-state | 5 min | no | cheap, always refetched |
  | chain | 1 h | yes | season list changes rarely |
  | users / rosters / brackets | complete ? ∞ : 5 min | yes | completed seasons are immutable |
  | weeks (1–17, trimmed) | complete ? ∞ : 60 s | yes | trimmed to `{m,r,p}` inside the queryFn; **any failed week fails the query** (`loadSeasonWeeks`) — never cached as an empty week |
  | draft + picks | complete ? ∞ : 5 min | yes | function-form staleTime off fetched status |
  | stats/{season} | complete ? ∞ : 6 h | yes | past seasons never change |
  | players-trimmed | 7 days | yes | see below |
  | player-index | 7 days | yes | name + fantasy position for **every** player, any status (~130KB) — analytics history needs the inactive players the trimmed DB drops (~7% of a season's points) |
  | season-bundle | complete ? ∞ : 10 min | yes | history feature |
  | lineups (weeks 1…regular season end) | complete ? ∞ : 10 min | yes | starters + nonzero `players_points` only (`loadSeasonLineups`); any failed week fails the query |
  | moves (18 tx legs) | complete ? ∞ : 10 min | yes | trimmed `Move`s (`loadSeasonMoves`); any failed leg fails the query |
  | weekly-summary (index + files) | 5 min | **no** | recap changes weekly; see below |
| bets/{season} | 30 s, refetch on focus | **no** | shared mutable state; writes patch the cache from the response |

- **Never cache raw `/players/nfl`** — it's ~5MB. `usePlayersDb` trims inside the
  queryFn (QB/RB/WR/TE/K/DEF, active-only except DEF) so only ~200KB enters the
  cache/persister. Keep it that way.
- Persistence: `PersistQueryClientProvider` + localStorage under `msgffl-query-cache`,
  `maxAge: Infinity`, cache **buster `'v4'`** — bump the buster in
  `app/providers/QueryProvider.tsx` whenever a cached shape changes.
- **Three key prefixes are never persisted** (`shouldDehydrateQuery`): `nfl-state`
  (cheap, always refetched), `weekly-summary`, and `bets` (other people edit it, and a
  persisted copy carries stale edit versions). Because `maxAge` is `Infinity`,
  a persisted entry never ages out on its own — fine for immutable past seasons,
  wrong for the recap, which is rewritten every week. Persisting it meant a
  returning visitor saw the previous week's recap until `staleTime` lapsed, with
  no way to fix it but clearing localStorage. Content that changes on a schedule
  stays out of the persister.
- Scoring key auto-detected from `league.scoring_settings.rec`
  (`entities/league/lib/ptsKey.ts`): 1 → pts_ppr, 0.5 → pts_half_ppr, else pts_std.
- Derived aggregates (record book, all-time, H2H, analytics, grades) are **computed
  in useMemo / page models, never cached**.

## Routing

File-based via `@tanstack/router-plugin`; `src/routeTree.gen.ts` is generated (committed,
never hand-edited). Client state lives in the URL:

- `?season=` — root search param, retained across navigation by `retainSearchParams`
  middleware in `__root.tsx`. Absent → active league (newest complete/in-season).
  **Gotcha:** the router JSON-parses search values, so `season=2024` arrives as a
  *number* — validateSearch coerces; don't typeof-check for string.
- `/matchups?week=` (1–17; default = title week for complete seasons, else live week),
  `/players?q=&pos=`, `/teams/$ownerId`.
- No Zustand. Remaining client state: form fields (`useState`), the suggestion docket
  (localStorage hook), and the vibes context below.

## Design-system hard rules (from design/DESIGN-SYSTEM.md)

- **Tokens only**: every color/radius/font in `shared/styles/tokens.css`; **no raw hex
  in any `.module.css`** (grep-checkable; hairline rgba() whites are the one latitude).
- **Type floor 11px.** Letter-spacing only on uppercase condensed labels — never body/mono.
- **All numerals in mono** with `font-variant-numeric: tabular-nums`.
- **Entrance animations are transform-only** (`msgUp`). Never animate opacity from 0 on
  page containers — it blanks thumbnails, PDF export, and background-tab first paint.
- **Keyframes used in a `.module.css` must be defined in that same module** — CSS Modules
  scopes animation names, so referencing a keyframe from the global `keyframes.css`
  silently resolves to nothing. Global keyframes are only for global classes (`.pageEnter`).
- All motion is gated twice: the `useVibes().motion` toggle (`data-motion` attribute on
  the app root) and `prefers-reduced-motion`.
- Hovers: borders → red, cards lift `translateY(-2px)`, CTAs `brightness(1.08)`.

## Copy tone

Sarcastic league banter is a feature. Every new user-facing string ships **both**
variants — savage and polite — switched by `useSavage()` / `useVibes().snark`
(see `GRADE_BLURBS` for the pattern).

## League gotchas

- 14 teams; Sleeper seasons 2022→. Pre-draft seasons show offseason copy, never 0.00 stats.
- Champion comes from the **winners bracket** (`titleGame`, p=1 game), not the standings.
- Sacko badge only when `status === 'complete'`.
- H2H rivalry counts **regular season only** (weeks < `playoff_week_start`); record
  scans skip 0–0 unplayed pairs.
- Record book: win/loss streaks count **regular season only**; fewest-PF and
  best-record records only consider **complete** seasons (a partial year would steal them).
- Matchup tag precedence: WEEK'S NUKE > MASSACRE > PHOTO FINISH.
- Analytics (`/analytics`, replaced the power index — `/power` 301s there) is three tabs
  (`?tab=race|skill|roster`, race is the default and stays out of the URL), and every
  chart leads with a generated one-sentence takeaway — a chart nobody can read is a bug:
  - **The Race** — playoff odds (`model/odds.ts`: seeded Monte Carlo of the real remaining
    schedule; each team's mean shrunk toward the league's by 4 games, league-wide weekly
    spread; ranked wins then PF; byes = bracket padded to a power of two), the weekly
    scoring heatmap, strength of schedule (opponents' *season averages*, not points
    against) and close games (< 10 pts).
  - **Luck & Skill** — luck in wins (actual − all-play expected), lineup efficiency
    (`model/lineups.ts`: optimal lineup fills dedicated slots, then flexes narrowest
    first; "blown" = losses the optimal lineup wins vs the opponent's actual score),
    consistency.
  - **Roster Lab** — draft ROI and waiver ROI (`model/acquisitions.ts`), both counting
    only points **in the acquiring team's starting lineup** — a pick cut in week 1 who
    stars elsewhere is the drafter's bust and the other team's waiver win, never both
    teams' credit; position strength (started points per week by real position).
  All of it counts **regular-season, final weeks only** (never the week in progress —
  `analyticsThrough`) and skips 0–0 unplayed pairs. Visuals are HTML bar lists and heat
  tables (no chart library), so every number is real text; the highlight picker marks a
  manager's row, keyed by owner_id so it survives a season switch. Lineups and
  transactions load only on the tabs that need them. Positions come from `usePlayerIndex`, never
  the active-only `usePlayersDb` — and from `fantasy_positions` when the NFL position isn't a
  fantasy one (two-way players listed DB).
- Constitution articles VI (dues) and VII (punishments) are intentional commish
  placeholders — don't invent numbers.
- Avatar/headshot 404s are handled per-image (`TeamAvatar`, `Headshot`) — no global
  error listeners.

## localStorage

Owned keys: `msgffl-query-cache` (persister), `msg_vibes_v1` (motion/snark). The legacy
site's `msg1_*` keys and the old `msg_suggestions_v1` docket are abandoned — **never
clear keys this app didn't write.**

## Deploy

Netlify: `netlify.toml` builds `npm run build`, publishes `dist/`, SPA redirect
`/* → /index.html 200`.

**Suggestion box backend**: `netlify/functions/suggest.ts` — POST `{who, text}` creates
a `suggestion`-labeled GitHub issue on this repo (Notion mirrors them via its GitHub
connector; that synced database is read-only in Notion). Requires `GITHUB_TOKEN` in the
Netlify UI env vars: a fine-grained PAT scoped to ONLY this repo with Issues read/write
(these expire — max 1 year — renew when it lapses). Optional `GITHUB_REPO` overrides the
default `keenengvang/msgffl`. Validation: text ≤ 1000 chars, best-effort 5/hour/IP rate
limit. The client (`entities/suggestion/api/submitSuggestion.ts`) submits via mutation;
on failure the text stays in the form (nothing is lost), on success the page links to
the created issue. The old localStorage docket is retired — GitHub *is* the docket
(`SUGGESTIONS_URL` in shared/config/constants). The function is a plain
`Request → Response` handler, unit-tested in vitest with a mocked fetch — no Netlify
CLI needed for tests.

**Betting board backend**: `netlify/functions/bets.ts` (logic in `netlify/lib/betsHandler.ts`)
— GET `?season=` lists (no season = full export, the way off Netlify), POST creates,
PATCH `?season=&id=` edits with the etag the client last saw (stale → 409 with the fresh
copy). Storage is Netlify Blobs behind the `BetStore` interface (`netlify/lib/betStore.ts`),
**one key per bet** (`<season>/<id>`) — never a shared array, concurrent saves would eat
each other. **No PIN and no identity**: every bet is booked by the league bookie
(`BOOKIE` in `shared/config/constants`, Evz132), anyone with the link can write, and
writes are rate-limited 60/hour/IP. No env vars needed.

A bet is Team A vs Team B, a week, and **one free-text field** (`terms`) holding the whole
wager, stakes included. Nothing settles automatically: a bet is PENDING until someone
rules (`winner`), then PAY UP until someone marks the payout (`paidAt`, via `patch.paid`;
needs a winner), then PAID ✓ — `isComplete` means ruled **and** paid, `isOwed` ruled but
unpaid. A bet neither side won (both missed the
playoffs) is ruled `winner: 'none'`: it closes there as NO WINNER, with no W, L or debt, shows
under ALL only, and can be overturned. `null` still means nobody has ruled. Overturning, changing the ruling or rewriting the wager clears `paidAt`; bets stored
before payouts existed have no `paidAt` and the API normalizes it to null. The week's scores show on the card for context only.
**There is no kickoff lock**: bets get made out loud and typed in later, and the same two
teams can carry several bets in one week (each its own id), so any bet can be booked or
edited at any time. The server still checks against live Sleeper (`netlify/lib/betFacts.ts`)
that newly set sides are league members and records their rosters — Sleeper unreachable
→ 503, never guess. Rewriting the wager clears a ruling, and a patch can't rewrite and rule
(or pay) at once. Delete is a **tombstone**
(`patch.deleted`): the page hides it, but the record stays in Blobs (and in the no-season
full export) so a griefed or fat-fingered delete is recoverable by hand; a deleted bet
takes no edits until restored. Each side stores its owner_id **and the
roster_id it managed when the side was set**, so the scores still resolve if a team
changes owners. The board is one flat list (newest week first, the week on each card) with ALL / PENDING /
UNPAID / PAID chips; the side panel is a sortable bet-record table (`betRecord` → `sortRecord`:
W, L, WIN%, OPEN, OWES — 0–0 win% always sinks), and clicking a manager filters the board to them.

**Chatbot backend**: `netlify/functions/chat.ts` — POST `{messages, snark}` → `{text}`.
Requires `ANTHROPIC_API_KEY` in the Netlify UI env vars (never a `VITE_` var — those ship
to the browser). The Messages API is stateless, so the browser owns the transcript and
replays it every turn, windowed to 40 turns × 2000 chars by `widgets/chatbot` (both sides import those limits
from `shared/config/chatLimits.ts`).

The analyst knows the league two ways, both built in `netlify/lib/`:

- **The brief** (`brief.ts`) — standings, all-time table, champions/sackos, record book
  and the live week, rendered to ~1000 tokens of plain text into the system prompt on
  every turn. Most questions never touch a tool, which is the point: a synchronous
  Netlify function has ~10s, and each extra hop is another round trip.
- **Six tools** (`tools.ts`) — `get_team`, `get_matchups`, `get_head_to_head`,
  `get_season`, `search_players`, `get_transactions` (waiver claims with FAAB bids,
  free-agent pickups and trades, one season or all, plus a per-manager FAAB summary that
  counts **winning bids only** — Sleeper keeps the bid on failed claims too). Shaped like the questions people ask, **not** like the
  Sleeper endpoints: `/matchups/{week}` is 28 rows of `{matchup_id, roster_id, points}`
  with no names, so endpoint-shaped tools would cost three round trips and a join for
  "who played who". Team arguments are free text resolved by `names.ts`, which returns
  **candidates instead of guessing** when ambiguous — a confidently wrong owner poisons
  every number after it.

`league.ts` is the server's answer to TanStack Query: the same fetches behind a warm
module-scope cache on the function instance, with the client's freshness rules (chain 1 h —
only 5 min when walked without NFL state, since it then misses the newest season —
completed season ∞, live season 5 min, a rejected fetch evicted immediately so one Sleeper
blip isn't cached for an hour). A cold snapshot is ~80 Sleeper requests and lands in well
under a second. `players.ts` loads `/players/nfl` **lazily** — only tools that need a
player name pay for it, and it's trimmed on arrival like `usePlayersDb`. Transactions
are lazy the same way: `movesFor` (18 legs per season, trimmed by
`entities/transaction/lib/moves.ts`) runs only when `get_transactions` does. A season
with a failed leg is never cached, and the tool **refuses** to total it — a missing week
looks exactly like a quiet one, so partial FAAB totals would be wrong and look authoritative.

Loop control: `MAX_TOOL_ROUNDS` hops, and past `DEADLINE_MS` the tools are dropped from
the request so the model must answer in words instead of starting a round there's no time
to finish. If Sleeper is down the chat still answers and says the data is missing.
Model is `claude-sonnet-5` — tool use here is a multi-hop join and Haiku fumbles the
chain; it's a one-line swap in `chat.ts` if the bill argues.
