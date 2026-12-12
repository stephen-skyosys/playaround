# Handoff spec: Entity store

Source of truth: `metadata-workflow/src/ui/entity-store.html` (served at `GET {base}/$ui`).
This spec was written from the built page and the sandbox screenshots in `screenshots/`. No Figma file exists.
If a value here disagrees with the page, the page wins until this spec is updated. Anything marked **Gap** is not built yet or is wrong today.

---

## Overview

The entity store is a read-only catalogue of one engine deployment. It shows every entity type that the loaded definition packs declare, and for each type:

- its fields;
- its state machine;
- every pre check on every move;
- policies, scopes and roles;
- endpoints and live records.

It also has a **Test** sandbox. The sandbox runs a move's checks against a stored record or mock data, as the caller or as another actor, and can include a draft JS function or Rego policy. **Nothing is ever saved.**

**Who uses it**
- Pack authors check that their definitions say what they meant.
- Support staff and tenant admins find out why a move is refused.
- Engineers try a check before they add it to a pack.

**Design constraints that drive everything below**
1. **The page knows no domain.** Every label, type, state and check comes from `GET /$definitions` and `GET /$definitions/{type}`. Do not hard-code an entity name, state name or colour per entity. A new pack (a different domain tomorrow) must render with zero UI changes.
2. **Read and preview only.** There is no create or edit for definitions here. Adding a check is done in the pack repo and its schema, not in this UI. The sandbox's draft check exists only for the length of one request.
3. **Everything is scoped to the caller.** The tenant and actor in the top-right decide which records, counts and policy code are visible.

---

## Layout

A fixed app shell, `100vh`, with a CSS grid of 2 columns and 2 rows.

```
┌──────────────────────────────────────────────────────────────┐
│ header.top  (52px)  Title · pack tags ······ [caller button] │
├───────────────┬──────────────────────────────────────────────┤
│ aside (300px) │ main (1fr, scrolls)                          │
│  filter input │  .head  h2 + tags, description, stats row    │
│  category     │         sticky section nav                   │
│  chips        │  section#lifecycle                           │
│  ───────────  │  section#checks                              │
│  grouped list │  section#test                                │
│  (scrolls)    │  section#fields … #records                   │
│               │  40vh bottom spacer                          │
└───────────────┴──────────────────────────────────────────────┘
```

| Region | Size | Scroll | Notes |
|---|---|---|---|
| `header.top` | full width, 52px tall, side padding `space-5` (20px) | no | Bottom border `line`. |
| `aside` | 300px | the list only (`.list` overflow auto) | Filters stay pinned at the top. |
| `main` | remaining width | yes, its own scroll container | Section nav sticks to the top of `main` at `top: 0`. |
| Section padding | 24px top, 28px sides, 8px bottom | | `scroll-margin-top: 8px` so anchored jumps don't hide under the nav. |
| Bottom spacer | 40vh | | Lets the last section (Records) scroll up to the nav so the scroll spy can mark it. Keep it. |
| Record drawer | `min(720px, 92vw)`, fixed right, full height, `z-index: 20` | its body | Overlays `main` and does not push it. |
| Caller dialog | 420px native `<dialog>` | | Modal. |

The section order is fixed and follows the order of the nav:

**Lifecycle → Pre checks by move → Test → Fields → Relations → Policies & settings → Scopes & roles → Endpoints → Records**

Lifecycle and checks come first because the main question is *"what can happen to this record, and what stops it?"* Test sits right after checks because every check row links into it.

---

## Design tokens

The page defines colour tokens as CSS custom properties on `:root`. Spacing, radius and type are raw values today. The tables below give each one a **proposed** token name, so engineers can name them in the port without changing the look. Implement the names as written.

### Colour (existing)

| Token | Value | Usage |
|---|---|---|
| `--bg` | `#f6f7f9` | Page background, row hover |
| `--panel` | `#fff` | Header, sidebar, cards, inputs |
| `--ink` | `#1b1f24` | Primary text, selected chip and segment fill, final state node |
| `--ink-2` | `#4a5360` | Secondary text, labels, edge labels |
| `--ink-3` | `#7b8491` | Tertiary text: meta, table headers, hints, group headings. **See the contrast gap.** |
| `--line` | `#e3e6ea` | Borders of cards, inputs, table header rules |
| `--line-2` | `#eef0f3` | Inner dividers, neutral tag fill, code chip fill |
| `--accent` | `#3b5bdb` | Links, selected list item bar, active nav underline, initial state, target state, primary button, focus |
| `--accent-soft` | `#edf1ff` | Selected list item fill, input focus ring, Run chip hover |
| `--standard` / `--standard-soft` | `#2f6fb3` / `#e8f1fb` | Check kind **standard** (built-in field rules) and field type text |
| `--business` / `--business-soft` | `#a15c00` / `#fdf1df` | Check kind **business** (pack JS functions), "has checks" count badge, `error` step status |
| `--policy` / `--policy-soft` | `#7048c6` / `#f1ebfd` | Check kind **policy** (tenant Rego) |
| `--ok` | `#2b8a3e` | "compiles", `passed`, post action pills, history allow pills |
| `--warn` | `#c2410c` | "required" field flag |
| `--mono` | `ui-monospace, SFMono-Regular, Menlo, Consolas, monospace` | Code, ids, paths, commands |

**Status colours used as raw hex. Promote these to tokens:**

| Proposed token | Value | Usage |
|---|---|---|
| `--danger` | `#b42318` | Refused text, DELETE method, error gutter line |
| `--danger-soft` | `#fdecec` | Fail verdict, `refused` badge |
| `--danger-ink` | `#8a1c1c` | Text on the error banner and diagnostics |
| `--ok-soft` | `#e9f7ef` | Pass verdict, `passed` badge |
| `--caution-soft` / `--caution-line` | `#fffaf0` / `#f5d7a8` | "A real request would stop…" box |
| `--code-bg` / `--code-ink` / `--code-gutter` | `#0f1419` / `#d6dde6` / `#0b0f13` | Draft editor and `pre.src` source panels (dark on purpose: they read as code, not as data) |

Entity category tags use fixed pairs: master `#e7f0ff`/`#1c4fa8`, document `#e6f6ea`/`#1f7a35`, component `#eef0f3`/`#4a5360`, system `#f5ece3`/`#7a4a1c`.
HTTP method badges use fixed pairs: GET green, POST blue, PUT amber, PATCH teal, DELETE red, OPTIONS grey.
Both sets are tied to the engine's vocabulary, not to a domain, so they may stay fixed.

### Typography (proposed names)

| Token | Value | Usage |
|---|---|---|
| `font-base` | 14px / 1.45, `system-ui` stack | Body |
| `font-title` | 16px / 650 / -0.01em | App title in the header |
| `font-entity` | 22px / -0.015em | Entity `h2` |
| `font-section` | 15px / 650 | Section `h3` |
| `font-stat` | 20px / 650, tabular numbers | Stat values |
| `font-body-sm` | 13px | Table cells, nav links, form controls |
| `font-meta` | 12–12.5px | Sub-heads, meta lines, chips |
| `font-micro` | 11–11.5px, often uppercase, +0.03–0.06em tracking | Table headers, group headings, kind and status badges |
| `font-code` | 12.5px `--mono` (12px in editors, 11.5px in JSON output) | All code |

Weights in use: 500, 560, 600, 620, 650, 700. **Collapse them to 500 / 600 / 700** when the tokens are named.

### Spacing (proposed scale)

The values in use cluster on a 2px grid.

| Token | Value | Typical use |
|---|---|---|
| `space-1` | 4px | Chip gaps, gaps inside tags |
| `space-2` | 6–8px | Gaps inside rows, input padding |
| `space-3` | 10–12px | Card rows, grid gaps, filter padding |
| `space-4` | 14–16px | Card padding (`.tb` 16×18), the 16px gap of `.grid2` |
| `space-5` | 20px | Header padding, `.tb-grid` gap |
| `space-6` | 24–28px | Section padding, stats gap |

### Radius and elevation

| Token | Value | Use |
|---|---|---|
| `radius-xs` | 4–5px | Code chips, badges, flags |
| `radius-sm` | 6–8px | Inputs, buttons, editor, verdict |
| `radius-md` | 10px | Cards |
| `radius-lg` | 12px | Dialog |
| `radius-pill` | 999px | Chips and tags |
| `shadow-drawer` | `-12px 0 32px rgba(15,20,25,.08)` | Record drawer |
| `shadow-dialog` | `0 20px 50px rgba(15,20,25,.18)` | Caller dialog |

There are no other shadows. Cards are flat and separated only by a border.

---

## Components

| Component | Variants | Data or props | Notes |
|---|---|---|---|
| **Caller button** (`#callerBtn`) | — | tenant, actor type, actor id, role count | Opens the caller dialog. The text reads "tenant **acme** · user **admin** · 2 roles". |
| **Caller dialog** | — | tenant (pattern `[A-Za-z0-9_]{1,64}`, required), actor id (required), type (user, system, agent, api), roles and groups (comma separated) | Apply saves to `localStorage['entity-store.caller']` and reloads everything. Query params `?tenant=&actor=&actorType=&roles=&groups=` override the saved value. |
| **Pack tag** | — | `name@version` | One tag per loaded pack, in the header. |
| **Category chip** | off, on | category name and count | Shows `all` plus only the categories that have entities. Single select. |
| **Entity list item** | default, hover, selected | type; meta line ("5 states · 12 checks · 2 policies", or "no lifecycle", or "line of {parent}"); record count on the right | Grouped by category, with a sticky-looking group heading and count. The record count is blank when the caller may not search the type. |
| **Entity header** | — | type, category tag, `pack@version` tag, preMode tag, soft-delete tag, description (max 900px), 7 stats | Stats: fields, states (`—` if stateless), events, pre checks, policy checks, post actions, records (`—` if hidden). |
| **Section nav** | link default, hover, `on` | 9 fixed sections | Sticky. Scrolls sideways if narrow. The `on` link has a 2px accent underline and is set by a scroll spy (the section whose top is under 140px from the viewport top). |
| **Lifecycle diagram** | normal, `fit` (100% width), `focus` (a state is selected) | states, edges, check counts | SVG with nodes 148×46 and 8px radius. Initial node: 2px accent stroke plus a start dot and arrow. Final node: ink fill with white text, always on the bottom row. A back edge is dashed (5 4). The edge label is "event [n]", where n is the number of pre checks. The **Fit to width / Actual size** chip toggles. |
| **State card** | default, `on` | name, initial or final tag, incoming and outgoing moves each with a `pre-n` badge, meters (checks out, records) | Grid `auto-fill, minmax(260px, 1fr)`. |
| **Move card** (`.trans`) | event (`$name`, ink), write (`create`/`update`/`patch`/`delete`, ink-2); `dim` (hidden by state filter) | command, from states (joined by `|`; `new` for create), `→ to` or "↺ stays", "body merged" tag, check count badge, post count badge, **▶ Test this move** | Anchor id `t-{command}-{to}`, used by diagram label clicks. |
| **Check row** | kind = standard, business, policy | order, kind badge, name (mono), params, reads, settings, "built into the engine" or "each tenant's own policy" | Actions: **source** (`<details>`, pack JS); **policy code for {tenant}** (`<details>`, loaded lazily on first open from `GET /$policies/{name}`, shown only if `index.workbench.policyCode`); **▶ Run** (opens Test with only this step ticked). |
| **Post strip** | — | `then` and an action pill per post action (`action: target (template)`) | Green mono pills. The full JSON is in `title`. |
| **Fields table** | row depth 0..n | name, type (with `→ Target` links, `<items>`), flags (required, immutable, read only, parent), constraints, search params, description | Nested rows are indented 20px per level and prefixed `↳`. A type link goes to that entity. |
| **Records table** | — | id (first 8 characters + …), state, up to 4 scalar columns (required first), version, updated | State filter chips above it. Up to 25 rows, newest first. A row click opens the drawer. |
| **Record drawer** | — | JSON of the record and its history timeline | Each history entry shows: version, command, `from → to`, actor, time, and a green or red pill per check result (reason in `title`). |
| **Test sandbox** | see the next table | | |
| **Segmented control** (`.seg`) | button off, on (ink fill) | | Used for Stored record / Mock data and for the draft language. |
| **Chip `run`** | default, hover | | Accent text on white. Hover fills `accent-soft`. |
| **Button** | `.btn`, `.btn.primary` | | The only primary button on the page is **Run checks** (and **Apply** in the dialog). |
| **Kind badge** | standard, business, policy | | The same colours are used in check rows, the step list and results, so the three kinds are recognised everywhere. |
| **Status badge** (`.res-st`) | passed, refused, error, skipped | | Uppercase 11px/700. |
| **Error banner** (`.err`) | — | message | Used for load failures and sandbox input errors. |

### Test sandbox anatomy

```
[Move ▾ $approve (Draft → Approved, 3 checks)] [Stored record | Mock data] [Record ▾]
┌ left column ──────────────────────────┐ ┌ right column ─────────────────────────┐
│ Current record (mock) [reset]         │ │ Checks to run   ☑ 1 standard …        │
│ <json textarea 190px>                 │ │                 ☑ 2 business …        │
│ Request body — hint                   │ │ ☑ stop at the first refusal           │
│ <json textarea 70px>                  │ │ ☐ Add a draft check not in the pack   │
│ ▸ Referenced records (mock)           │ │   [JS function | Rego policy] Name/Policy │
│ ▸ Run as someone else, or with other  │ │   Reads · Params                      │
│   settings                            │ │   ┌gutter┬ dark editor 280px ─────┐   │
│                                       │ │   [Start from template] [Compile] ✓   │
└───────────────────────────────────────┘ └───────────────────────────────────────┘
[Run checks]  Calls POST {base}/$preview/{type}
── verdict bar ── problems box ── steps table ── ▸ The data the checks saw
```

| Control | Behaviour |
|---|---|
| Move select | One option per distinct command. The label is `{cmd}  ({from → to}; n checks)`. Changing it resets the body, the mock record (with `state` set to the move's first from state) and the step list. |
| Source segment | Hidden for `create` (the source is "new"). **Stored** shows the Record select; **Mock** shows the mock textarea. |
| Record select | Loads up to 50 records once per entity and keeps only those in a valid from state. The label is `id8… · State · first required string`. Empty states: "you may not search this type", or "no stored record is X; use mock data". |
| Request body hint | event: "the event's input", or "merged into the record" if it patches; create: "the new record's data"; update: "the whole record (replaces it)"; patch: "a JSON merge patch"; delete: "not used". |
| Reset from the fields | Rebuilds the mock record from required fields only, with sample values by type. |
| Referenced records | A JSON map keyed `"Type/id"`. **add one for each reference in the data** fills in skeletons for every reference value it finds. These are used instead of stored records. |
| Run as / settings | Actor id, type and roles, plus a settings override JSON. The hint says it needs the `$workbench run` grant. If the previewed actor lacks the command permission, the result shows a `forbidden` problem (not an HTTP 403). |
| Checks to run | One checkbox per check. Run sends `steps: 'all'`, a list of indexes, or `'none'`. |
| Stop at first refusal | Defaults to the type's preMode (checked for fail-fast). |
| Draft toggle | Shows the draft panel. On first open it fills in the template. |
| Draft language | From `index.workbench.draftLanguages`; JS is always there, Rego only if a workbench is configured. JS shows **Name**. Rego shows **Policy** (default `{pack}.{type lowercased}.draft`) and **Reads**. |
| Editor | A textarea with a line-number gutter that scrolls with it. Tab inserts 2 spaces. Typing clears the error marks. |
| Compile | `POST /$compile`. The result is "compiles · reads … · settings …" in `--ok`, or "n errors" in red with a list of diagnostics. Error lines are filled red in the gutter. |
| Run checks | `POST /$preview/{type}`. See the states table below. |

---

## States and interactions

| Element | State | Behaviour |
|---|---|---|
| Page | Loading | The `main` area shows "Loading definitions…", centred, `ink-3`, 80px padding. |
| Page | Load error | Red `.err` banner: "Could not load definitions: {message}". The list stays empty. |
| Entity list item | Hover | `--bg` fill. |
| Entity list item | Selected | `accent-soft` fill and a 3px accent left bar. The URL hash becomes `#{Type}`. |
| Filter input | Typing | Filters on each keystroke by type, description, category and pack, case-insensitive. There is no debounce, which is fine for up to a few hundred types. |
| Filter input | No match | "No entity matches." |
| Filter input | Focus | Border `accent`, 2px `accent-soft` outline. |
| Category chip | On | Ink fill, white text. |
| Deep link | `#Type/section` on load | Opens the type and scrolls to the section. A bad type shows the error banner. |
| Section nav link | Click | Smooth scroll to the section. It does **not** change the hash. |
| Diagram node | Click | Sets the state filter. The diagram enters `focus` mode: other edges go to 12% opacity and other nodes to 35%. Linked edges turn accent at 2px. The matching state card gets an accent outline. Move cards that neither leave nor enter the state are hidden. The filter bar shows "Showing moves from or into **X** [show all]". Clicking the same node again clears it. |
| Diagram blank area | Click | Clears the state filter. |
| Diagram edge label | Click | Clears the filter, scrolls to the move card and flashes a 2px accent outline for 1400ms. |
| State card | Click | Same as clicking the node; toggles. |
| ▶ Test this move | Click | Selects that move in Test with every step ticked, then smooth-scrolls to Test. |
| ▶ Run (check row) | Click | Selects the move with **only** that step ticked, then smooth-scrolls to Test. |
| Policy code `<details>` | First open | Shows "loading…", then the tenant's modules (several modules each get a `# id` header). If none: an explanatory comment that the tenant has no such policy. It is fetched once and not again. |
| Records state chip | Click | Reloads the table with `_state`. |
| Records | Caller may not search | "The caller (user x) may not search {Type}. Change the caller at the top right to see records." |
| Records | Empty | "No records yet." |
| Records row | Hover / click | `--bg` fill / opens the drawer. Opening another record replaces the drawer. |
| Drawer history | Loading / empty / error | "Loading…" / "No history." / the error text. |
| Sandbox | Invalid JSON in any box | Red banner under the actions: "{Box name} is not valid JSON: {parser message}". Nothing is sent. |
| Sandbox | Stored source, no record | Banner: "Pick a stored record, or switch to mock data." |
| Sandbox | Running | "Running…" in `tOut`. **Gap:** the Run button is not disabled while running, so a double click sends twice. |
| Sandbox | Would pass | Green verdict: "**Would pass** · {cmd} on a {stored/mock/new} record, {from → to} · nothing was saved". |
| Sandbox | Would be refused | Red verdict with the same text and "Would be refused". |
| Sandbox | Request would stop first | An amber box listing the problems (for example `forbidden`, invalid body), plus "The checks below ran anyway, so you can see what they say." |
| Sandbox | Draft does not compile | Amber box: "The draft does not compile, so it did not run", followed by the diagnostics. The gutter marks the lines. |
| Steps table row | passed / refused / error / skipped | Status badge. The Reasons column has one line per refusal, with `(field)` when known. A skipped row is greyed and reads "an earlier check refused; checks stop there". The row has a **what it saw** `<details>` with the input JSON and a time in ms (blank if skipped). A draft row shows `draft` in place of its number, plus a `draft` tag. |
| Compile | Clean / errors / request fails | `compiles …` in green / `n errors` in red plus the list / the error banner. |
| Any button | Hover | Cursor pointer only. **Gap:** `.btn` has no hover or active style. Add a `--bg` fill on hover. |
| Any control | Disabled | Not used anywhere today. |

---

## Responsive behaviour

The page is a desktop tool: authors work next to a code editor. The breakpoints that exist are:

| Breakpoint | Changes |
|---|---|
| > 1250px | The sandbox has two columns (inputs on the left, checks and draft on the right). The Policies & settings and Scopes & roles grids have two columns. |
| 1200–1250px | The sandbox stacks into one column. Other grids stay at two. |
| ≤ 1200px | The `.grid2` panels stack. |
| Any width | Section nav scrolls sideways. State cards reflow (min 260px). The diagram scrolls inside its card, or shrinks with **Fit to width**. The drawer is `min(720px, 92vw)`. |

**Gaps to build (tablet and phone are a lower priority, but must not break):**
- **< 900px:** collapse the 300px sidebar into a top "Entities ▾" picker or an off-canvas panel. Today the grid keeps 300px and squeezes `main`.
- **< 700px:** the `#tCmd` (380px) and `#tId` (300px) minimum widths overflow. Change them to `min-width: min(380px, 100%)`.
- Tables (fields, records, endpoints) need `overflow-x: auto` wrappers on narrow screens.

---

## Edge cases

| Case | Expected |
|---|---|
| No packs or no entities | The list is empty and `main` stays at "Loading definitions…". **Gap:** show "No definitions are loaded. Check DEFINITIONS_DIR." |
| Stateless type (component or master with no lifecycle) | Lifecycle reads "No lifecycle: a {category} record has no states or events". The states stat shows `—`. Records have no state column. The mock has no `state`. |
| Line or component type | The list meta reads "line of {Parent}". |
| Move with no checks | "No pre checks: only the field schema is enforced." In Test: "This move has no pre checks of its own; add a draft to try one." |
| Move from any state | The from state renders as `any`. |
| Many states (more than 12) | The diagram's natural size can be wider than `main`. It scrolls by default; **Fit to width** shrinks it. Final states always sit on the bottom row. |
| Long names (entity, check, state, policy) | The list wraps. Tags and states are `nowrap`, so a long state can widen a move card's header row, which wraps by flex. Mono check names wrap at the container. **Gap:** add `overflow-wrap: anywhere` to `.fn`, `.path` and `code` in tables. |
| Long description | Capped at 900px wide and wraps. No clamp. |
| International text | All copy is in `esc()`-escaped template strings, with no i18n layer. Domain strings come from packs as written. Labels expanding by 30% are fine everywhere except the stats row and the section nav, which already wrap or scroll. Dates use `toLocaleString()` in the browser's locale. Numbers use `toLocaleString()`. |
| Large counts | Counts are tabular numbers and localised. Records show 25 per page and the Test select shows 50. **Gap:** there is no paging; the sub-head says "up to 25". |
| Money values | Shown as `{value} {currency}`. Other objects are shown as compact JSON. |
| Caller lacks read on a type | The record count is blank, records show the explanation, and Test's record select says "you may not search this type". Mock still works. |
| Tenant has no policy for a policy check | The code panel explains it, and the engine's missing-policy setting decides the run. |
| No workbench configured | The Rego language button is hidden and the policy code panels are hidden. JS drafts still work. |
| Slow connection | Every fetch shows text placeholders ("Loading…", "loading…", "compiling…", "Running…"). There are no skeletons or spinners, on purpose, to keep the page dependency-free. **Gap:** no timeouts or retry on the client. Show the error banner after 15s. |
| Server error | The message is taken from the response's `issue[].diagnostics`, or falls back to `{status} {statusText}`. |
| Stale data | The definitions do not change while the server runs. Records are fetched fresh each time a type opens. The caller change reloads everything. |

---

## Animation and motion

| Element | Trigger | Animation | Duration | Easing |
|---|---|---|---|---|
| `main` scroll to section | Nav click, Run, Test this move, edge label | `scrollIntoView({behavior:'smooth'})` | browser default (~300–500ms) | browser default |
| Move card highlight | Edge label click | 2px accent outline, then removed | 1400ms hold, no fade | none |
| Diagram focus | Node or state card click | Opacity change on edges and nodes | instant | — |
| Drawer | Open / close | Appears and disappears | instant | — |

Motion is kept to a minimum on purpose: it is a dense reference tool. If you add transitions, keep them at 150ms or less, use `ease-out`, and wrap them in `@media (prefers-reduced-motion: no-preference)`. Smooth scrolling should also respect that preference. **Gap:** it does not today.

---

## Accessibility notes

### Contrast

Measured against WCAG 2.1 AA.

| Pair | Ratio | Status |
|---|---|---|
| `ink-2` on panel | 7.79 | pass |
| `accent` on panel / on `accent-soft` | 5.67 / 5.03 | pass |
| standard, business and policy kind badges | 4.55 / 4.65 / 5.26 | pass, only just |
| Editor text on `code-bg` | 13.5 | pass |
| **`ink-3` on panel / on `bg` / on `line-2`** | **3.78 / 3.53 / 3.31** | **fail** for 11–12.5px text. Darken `--ink-3` to about `#69717d` (≥ 4.5 on `bg`). |
| **`ok` on `ok-soft`** (`passed`, "compiles") | **3.96** | **fail**. Use `#237a35`. |
| **Gutter numbers** `#5c6773` on `#0b0f13` | **3.34** | **fail**. Use about `#7d8896`. |
| Node stroke `#c9ced6` and card border `line` | 1.58 / 1.25 | fail 1.4.11 for the diagram nodes, which are interactive. Darken the node stroke to `#8a939f`. |

### Focus order

Header caller button → filter input → category chips → entity list → section nav → lifecycle (Fit chip, then nodes) → state cards → move cards (Test this move, then per check: source, policy code, Run) → Test controls in DOM order (move, source, record, left column, right column, draft, Compile, **Run checks**) → results → fields (type links) → records chips and rows.

The drawer, when open, should take focus to its Close button. Closing it should return focus to the row that opened it.

### Gaps (must fix)

| Element | Today | Needed |
|---|---|---|
| Entity list items | `div` with a click handler; not focusable | `<button>` or `role="option"` inside a `role="listbox"` with `aria-selected`. Arrow keys move, Enter opens. |
| State cards, diagram nodes, edge labels, record rows | Click only | `tabindex="0"`, Enter and Space activate. Nodes get `role="button"` and `aria-pressed`. Records rows get a button in the id cell. |
| Category chips, `.seg` buttons, record state chips | Selection shown only by colour and fill | `aria-pressed="true|false"` (or radiogroup semantics for `.seg`). |
| Section nav | Plain links, `on` class | `aria-current="true"` on the active link. Wrap it in `<nav aria-label="Sections">`. |
| Diagram SVG | No text alternative | `role="img"` with an `aria-label` that summarises it ("5 states, 7 events; initial Draft; final Closed, Cancelled"). The state cards below already carry the same information as text and are the accessible path. |
| Draft editor | Tab is trapped (it inserts spaces) | Esc then Tab leaves, and a hint says so. Error lines must not rely on colour alone: add `aria-invalid` and point `aria-describedby` at the diagnostics list. |
| Sandbox results | Replaced silently | `#tOut` and `#tCompiled` get `aria-live="polite"`. The verdict announces "Would pass" or "Would be refused". |
| Record drawer | `div`, no Esc, no focus trap | `role="dialog"` `aria-modal="true"` `aria-labelledby`. Esc closes it. Trap focus inside and return it to the opener. |
| Status and kind badges | Colour plus text | Fine: the text carries the meaning. Keep it. |
| Required flag | Colour plus the word "required" | Fine. |
| Form fields | Wrapped in `<label>` | Fine. The Run-as inputs need visible labels, not just placeholders, for Roles and Settings. |
| Buttons and links | No custom focus style; the browser default can be hidden on chips | `:focus-visible { outline: 2px solid var(--accent); outline-offset: 2px; }` on everything interactive. |

### Keyboard (target)

| Key | Where | Action |
|---|---|---|
| `/` | Anywhere outside an input | Focus the entity filter |
| ↑ / ↓, Enter | Entity list | Move, open |
| Esc | Drawer, dialog, editor | Close / close / release focus |
| Ctrl/⌘ + Enter | Inside the Test sandbox | Run checks |
| Ctrl/⌘ + Shift + Enter | Draft editor | Compile |

---

## API contract the UI relies on

| Call | Used for |
|---|---|
| `GET /$definitions` | Packs, entity index (counts, category, records if visible), `workbench.{policyCode, draftLanguages}` |
| `GET /$definitions/{type}` | Everything in the detail view |
| `GET /{type}?_count=25[&_state=]` / `?_count=50` | Records table / Test record select |
| `GET /{type}/{id}/_history` | Drawer history |
| `GET /$policies/{name}` | Policy code for the caller's tenant |
| `POST /$compile` | Draft compile → `{diagnostics, reads?, settings?}` |
| `POST /$preview/{type}` | Sandbox run → `{outcome, command, record, steps[], problems[], diagnostics[], references[], proposed, settings}` |

Every call sends the `X-Tenant-Id`, `X-Actor-Id` and `X-Actor-Type` headers, plus optional `X-Actor-Roles` and `X-Actor-Groups`.
