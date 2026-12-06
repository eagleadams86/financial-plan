# Money Map (financial-plan)

Charlie's personal financial planner, ported from a Numbers spreadsheet kept
2011–2026. Deployed via GitHub Pages: https://eagleadams86.github.io/financial-plan/
On-screen name is **Money Map** (no subtitle since 2026-10-24); it was "Financial Plan" until then, and the repo, the folder, the manifest `id` and the service-worker scope all stay `financial-plan`.

## The one rule that outranks everything

**This repo is PUBLIC. Real financial data must never be committed — not in
code, not in fixtures, not in screenshots pasted into issues.** The app keeps
all data in localStorage. `financial-plan-data.json` and `expected-2026.json`
(the import script's outputs) are gitignored from the first commit; check
`git status` before every push anyway. Test fixtures use invented round
numbers only. If a change needs a realistic payload, invent one.
**Since the household arrived the state also holds people's NAMES and BIRTH
MONTHS, children's among them** — a category this repo never carried before and
more sensitive than a dollar figure. Fixtures use invented names (Sam, Robin,
Ellis); a screenshot pasted into an issue or the README now needs checking for
family names as well as balances.

## Architecture

- **One file — `index.html`** (no build step), plus `theme.css` and a vendored
  `chart.min.js` (third-party, never hand-edit). No npm, no bundler, no CDN.
- `theme.css` is a **byte-identical copy from `~/claude-theme-pack`** (private
  repo, the palette source of truth for ALL apps). Never hand-edit; palette
  changes go through the pack's `tokens.json` + contrast gate, then re-copy.
  Charlie is red-green colourblind: no new colours, ever — reuse tokens, and
  never let hue alone carry a meaning (estimate kind is typography — italics /
  underlines; charts pair colour with dashes, point shapes or stripes).
- The chrome (sticky header, button tabs, four-theme picker — plus Auto, which is
  the DEFAULT since 2026-08-22 and follows the reader's system; Midnight is the
  base palette — anti-flash boot script, Back up dialog, privacy footer) is the
  family pattern from Sprint Velocity — if a chrome rule changes in the family,
  mirror it here. (The Recent changes box was part of this list until it was
  removed family-wide on 2026-08-18 — see Working rules.)
- **Page width is the ONE deliberate divergence from the family** (`--page-w`,
  2400px, against SV / Flow Metrics' 1500px) — don't "restore" it. This app's
  main object is a spreadsheet: twelve months, a year total and forty-odd rows,
  and at 1500px December was under the right-hand edge on a screen with room to
  spare. Charts and short tables don't grow with the window, so the family width
  is right for the apps that only have those. The cap is high rather than absent
  so the page still has a shape on an ultrawide. **Prose runs the full width
  too, and that is a decision, not an oversight**: `.sub` and `.note p` were
  briefly held to a 110ch reading measure and it was reverted the same day. A
  card's explanation sits between its heading and its table, so a long line
  costs VERTICAL space — wrapping the paragraph to a comfortable measure pushed
  the grid down the screen, and the grid is the thing you came for. Don't
  re-add a `max-width` there on typographic principle.
  **`.empty` is the deliberate exception** (80ch, centred): an empty state has
  no table under it to push down, so the vertical cost is nil, and its lines are
  CENTRED — both ends move, leaving the eye nothing to return to on the way
  back. The rule is where the line sits, not house style.
- **The tab bar is draggable**, and its order lives in `state.ui.tabOrder` —
  synced and backed up, because a deliberate arrangement should follow you (the
  set of folded boxes in `ui.collapsed` travels for the same reason). Dragging uses
  POINTER events, not HTML5 drag-and-drop, which does nothing on a touchscreen;
  a tab is only picked up after 6px of travel measured with `Math.hypot` (the
  bar WRAPS, so a drag between rows is mostly vertical). `touch-action: pan-y`
  keeps the page scrolling under a finger. Alt+arrow moves the focused tab, so
  reordering isn't pointer-only. Three traps, all of which broke it in Chrome:
  (1) **capture the pointer on the BAR, never on a tab** — reordering means
  `insertBefore`, which detaches and reinserts the dragged tab, and a captured
  element leaving the document loses its capture, so the drag died after one
  hop; (2) **choose the tab on `pointerup`, not on `click`** — while the bar
  holds the capture Chrome retargets the compatibility click to the bar too, so
  a handler on the tab never hears it and tapping does nothing (`click` is kept
  for keyboard activation only, identified by `detail === 0`); (3) **only
  re-append the tabs when the order actually differs** — appending blurs the
  element, and doing it every render threw focus away the moment a tab was
  activated by keyboard, killing arrow navigation.
- **The History tab is GONE and 'goals' wears the name "Progress"** (2026-08-16).
  The three long-run charts render inside `renderGoals` now, under the goal
  cards; `buildHistoryCharts` still draws them and kept its name. The view ID
  stays `goals` — stored tab orders, folded-box keys and share-link section
  lists all speak it, so renaming the id would orphan all three. `tabOrder()`
  drops `history` from any stored order on its own; no migration. **Savings
  Goals leads the tab since 2026-08-23** — the card you come to this tab to
  read; Net Worth and the pulse are derived summaries and follow it, and the
  charts stay last. The NET WORTH strip sits second:
  `netWorthParts(st)` (pure, tested) sums the investment
  panes, the retirement accounts and the property equity, the renderer adds
  this month's computed liquid total, and the giving fund is measured but NEVER
  added — that money is already given. Each part carries `has*` because absent
  and zero are different answers: a missing branch draws no tile, never $0.00.
  SECTION_NEEDS.goals therefore carries those side branches, and a Progress
  link names them in the share dialog.
  **`pf.accounts` is how a pane says its holdings ARE a budget account's
  money** — the goal-accounts shape (a ticked LIST, since one real brokerage
  account is several budget slices), a statement never a guess, coerced to ids
  that exist and ABSENT when empty. Net worth's tiles still match their tabs;
  only the TOTAL subtracts the linked accounts' computed balances, so the pot
  counts once at the holdings' priced value. `netWorthParts` lists
  `linkedAccounts` from panes WITH rows only — an empty pane claims nothing,
  or its accounts' real money would vanish from the total. The link is said
  out loud in three places: the pane's sub, the Net Worth sub, and the Total
  tile's foot.
- **`side.liabilities`, `side.rates` and `side.snapshots.debts` arrived
  2026-08-22** — see "The Nine Gaps" below for all of it. The one thing worth
  knowing up here: `netWorthParts(st, month)` takes a MONTH now, because what a
  debt is worth depends on when you ask.
- **`side.property` is the household's stuff, not an account** — `{name, kind,
  value, owed?, note?, soldOn?, soldFor?}` (the last two: "A property that has
  been sold", below), kinds from `PROPERTY_KINDS` (above `load()`, the
  temporal-dead-zone rule). Nothing flows through a house: the engine never
  sees these rows, the Household tab lists them (equity = value − owed) and the
  net worth counts them. Addressed by INDEX like a retirement account — nothing
  points at a property row, so there is nothing an index shift could strand.
  `owed` is deleted when it isn't a number ("paid off" and "never said" render
  the same, and a stored 0 would be a claim the reader didn't make); `value`
  and `owed` go through `num()` — several sinks, one class fix.
- **The Retirement tab draws in two labelled groups** — "Now — Where You Stand"
  (accounts, holdings, contributions, the two eligibility checks) and "Later —
  the Projection" (the at-retirement split, the IRA outlook, the pot chart,
  costs, other income, year by year). `.yearhead` headings inside the
  `.cards2.pairs` grid, `grid-column: 1/-1` so auto-placement can't slot a card
  beside one. Grouping and ORDER only — no card changed its markup, so every
  folded-box key survives.
- **On a phone (≤700px) the chrome shrinks three ways.** The tab bar stops
  wrapping and scrolls sideways (render() nudges the active tab into view by
  RECTANGLE, never offsetLeft, never smoothly — the year strip's rules);
  `pan-x` there means touch DRAG-reordering is desktop-only, which is the
  right trade (Alt+arrow still reorders anywhere). The header zoom picker
  hides (`#zoomSel` — pinch does its job; the exact figure stays in
  Preferences). And the budget grid's admin buttons fold behind one
  "⋯ Actions" toggle (`.gridactions-wrap`, removed WHOLE in
  `stripEditAffordances` — a toggle opening an emptied box is worse than none).
- **`scrollGridToNow()` runs AFTER `wireBoxes`, and that is not a preference**:
  folding machinery reparents a card's contents into `.card-body`, and
  reinserting the gridwrap resets its scroll to 0 — a scroll set in
  `wireBudget` was silently thrown away (found in testing, the pane showed
  January). It opens the grid with the current month in view when it is off
  the visible run — the one cell most phone visits are for — measured with
  getBoundingClientRect against the wrap (offsetLeft is page-relative here),
  instant, never smooth. A history year has no `th.now` and a grid that fits
  whole never scrolls; both fall out of the guards.
- **The year strip is NOT a second tab bar** (`yearPickerHtml` /
  `wireYearStrip`, replacing the old `<select>`). It picks a year INSIDE the
  Budget, so it must not wear the tabs' clothes: pill instead of rectangle,
  `--accent` on `--accent-bg` (the fold-away headings' pairing) instead of
  `--unit-active-bg`, hairlines instead of gaps. Fill AND weight carry the
  choice, and the two unusual years are typography, not hue — italics for a
  summary, a dotted underline for one built before it started, with the words
  in `title` and `aria-label`. **It runs OLDEST FIRST** (plain `yearKeys()`,
  no reverse) since 2026-09-11: it ran newest first, carried over from the
  spreadsheet's tabs, which forced ‹ to be labelled "the year after" — the chip
  to its left WAS the later year — so ‹ stepped forward a year in this lens and
  back a month in the month strip, two strips built to stay on the same place,
  while every year chart on the page drew oldest-left. The flip is one line and
  two swapped labels; `wireYearStrip` is order-agnostic (it steps the DOM chip
  list) and needed nothing. Don't reintroduce the reverse for the scrolling it
  used to buy — `settle()` centres the chosen year and the app opens on the live
  one. Four things it must keep doing:
  (1) a **radiogroup**, not a nested tablist — these buttons redraw the panel
  the view tab already labels rather than revealing one of their own;
  (2) **scroll the chosen year into view only when it's off an end**, measured
  with `getBoundingClientRect` against the rail — `offsetLeft` is relative to
  the PAGE here, so comparing it with `scrollLeft` shuffles the strip on a year
  that was in plain sight;
  (3) **wait for the rail to have a width** before doing either job — the first
  layout after a reload can measure zero, and a zero-wide rail says every year
  is off the end, parking the strip against one edge;
  (4) **no smooth scrolling** — an animated scroll is a silent no-op in some
  engines (it was in the pane this was built in), and the arrows must land.
  (4b) **divide by `zoomScale` before writing `scrollLeft`** (`settleRail`,
  2026-10-01) — the rects are screen pixels, `scrollLeft` is layout pixels.
  Missed until Charles opened his plan at 95%: 84 months on the rail, the
  centring under-shot by 5% of ~7,000px and the current month opened 65px past
  the right-hand end. A short rail hides it (the centring clamps at the end),
  which is why the test builds a 60-chip rail of its own.
  (5) **the CURRENT year wears `chip-now`** — an accent underscore under the
  chip — since 2026-08-24, the mark the month strip already had. It is the
  CALENDAR year (`todayISO().slice(0,4)`), the same kind of fact `thisMonth()`
  is, and deliberately not `latestGridYear()`: that is a claim about the plan
  rather than about today, and it would leave the mark on 2026 halfway through
  2027 because December had not been entered. A plan that is all history marks
  nothing, exactly as a month strip that does not reach this month marks none.
  The mark is a SHAPE and sits on the box's bottom edge, so it never competes
  with the fill that says "this is the one you are reading" — the point is the
  visit where the two differ.
  (6) **"This year" is the month strip's button in the other lens** — since
  2026-08-25 — and it is rendered on the same condition (`showNow`: this year is
  IN the strip and is not the one you're reading) and in the same place, FIRST
  in the nav, so its arrival grows leftwards into the rail instead of shoving
  the arrows out from under the pointer. It clicks through to exactly what the
  chip does, since it is a shortcut to a chip that may be scrolled off the rail
  rather than a second way of choosing a year.
  **The arrows have their own box, `#yearArrows`.** The two halves come and go
  for unrelated reasons — the arrows on whether the rail overflows the WINDOW,
  the button on which year you are READING — and `syncYearNav` hides the arrows
  only, dropping the outer `.yearnav` (which owns the divider rule) just when
  both are gone. One box passes a screenshot and fails the ordinary case: a plan
  of a few years fits without arrows, which is precisely when the button is the
  only thing in there.
  A keyboard move sets `yearKeyMove` so the redraw can hand focus back: picking
  a year rebuilds the view, which blurs the chip, and without it the second
  arrow key goes nowhere — the same trap the tab bar hit.
- **`VIEWS` and `tabOrder()` sit near the top of the file, above `let state =
  load()`** — and `tabOrder` is a function DECLARATION. `coerceShape` calls it,
  `coerceShape` runs inside `load()`, and `load()` catches everything and
  returns a blank state: a const declared further down is in its temporal dead
  zone at that moment, so the ReferenceError is swallowed and THE WHOLE
  WORKBOOK COMES UP EMPTY. Nothing is lost from localStorage, but the screen
  says otherwise. Anything else coerceShape reaches for has to obey the same
  rule. It's a `console.warn`, not an error, so a console check filtered to
  errors will not show it.
- **Form controls are 16px under `(pointer: coarse)` — and that rule now lives in
  the THEME PACK (`theme.css`, pack rule 10), not here.** Don't re-add it locally.
  The one pixel is load-bearing: iOS Safari ZOOMS THE PAGE IN when a focused field is under
  16px, and the body font is 15 — so every tap into a box zoomed the app, which
  then sat wider than the screen: dialogs cut off at the right, the wrap's
  padding gone, and pinching out lasted only until the next field was tapped.
  Reported from the INSTALLED web app on an iPhone, where there is no browser
  chrome to make the zoom legible as zoom. Never "tidy" these back to `inherit`.
  - **The fix has to be the FONT, not the viewport.** `maximum-scale=1` /
    `user-scalable=no` stops it by taking pinch-zoom from everyone — a real
    accessibility loss, and modern iOS ignores it anyway. The viewport meta
    stays `width=device-width, initial-scale=1.0`.
  - **It came here first as a local block, then went to the pack** the same day
    (2026-08-19) once the sweep found all five web apps had the bug. The pack's
    version uses `html` prefixes, which a local block could not: `theme.css` is
    linked BEFORE this `<style>`, so a bare `select`/`textarea` loses the tie to
    `font: inherit` further down. That source-order trap is why the local block
    had to sit last in the sheet, and why it is better off in the pack.
  - **If this app ever overrides a typing control with a class or an id, it owns
    re-asserting 16px on touch** — that is the pack rule's own contract, and
    Sprint Velocity's Jira paste box and PAPTrack's `.field select` are the two
    places in the family that need it. Nothing here does today.
  - **Left alone on purpose: the header theme/zoom/team pickers and the
    read-only share link.** The pickers are `<select>`s pinned to
    `--chrome-h` (30px), so 16px would break the header, and a select opens a
    picker rather than a keyboard; `#shareLink` is `readonly`, which suppresses
    the keyboard on iOS. If a phone ever IS seen zooming on those, the finding
    beats the reasoning — but don't "fix" them speculatively.
  - **Known uncovered edge, deliberately:** the app's own zoom is CSS `zoom` on
    the root, so Preferences below 100% renders these under 16px again and iOS
    may resume. Holding the boxes at a fixed size while everything around them
    shrank would look broken, and the phone hides the header zoom picker anyway.
- **Nothing below the header is painted until the first `render()` has run — `data-booting` (2026-09-12).** `#views` is EMPTY in the markup: every card on this page is built by `render()`, in the main script. The browser paints the parsed body before that script executes, and what it painted was the header, the tab row, and then the **footer riding up directly under the tabs** — "Sign in with Google if you want the same data on your other devices" flashing halfway up the page on every refresh, before the plan appeared and shoved it back down. On a first-ever visit the tab row flashed too, since `render()` is what hides it when there is nothing to tab between. **Five of the eight pages had the fault** (swept 2026-09-12, after this one was fixed): this app, Sprint Velocity, League Night, PAPTrack and the `claude-starter` template. Only Golf Handicap, Flow Metrics and the NY calculator were clean, and they are clean for one reason — their cards are REAL MARKUP inside `<main>`, so first paint is already in the right place. (An early read of this said League Night and PAPTrack were in that group. They are not: it was inferred from how many lines of markup sit inside `<main>`, and their panels are all `hidden` until the first render, so `<main>` measures 0 and the footer lands under the header. Count nothing here — measure the rendered box.) Reported by Charles 2026-09-12. The fix is the arrangement the head script already uses for the theme, the zoom and the pin — a thing settled a frame late is a page that visibly jumps as it opens:
  - **Set in the HEAD script, and OUTSIDE its `try`.** Inside it, a browser that refuses `localStorage` throws on the theme read and the gate never goes on at all — and that is the browser most likely to be slow enough to show the flash.
  - **Released in the SAME TASK as the first render** (right after `booted = true`, before `applyPin`). A frame later and the reveal is itself the flash.
  - **`visibility: hidden`, never `display: none`.** `render()` runs while the gate is on and the charts size themselves off their container; a zero-width container is a zero-width chart that never corrects itself, because nothing re-measures once Chart.js has built. The elements keep their boxes; only the painting is held.
  - **A `DOMContentLoaded` backstop removes it too**, so a script that dies on the way to the release can never leave the page blank. This is not theoretical: `haltForNewerData()` **throws**, and it throws before the release. Its own card is `position: fixed` on `document.body`, outside the gate, so the halt still shows.
  - The header is deliberately NOT covered: it is static markup, already correct at first paint, and holding it back would only make the page slower to show anything at all.
- **`#syncBtn`'s width floor is in em, and that is not a style choice (2026-09-12).** The sync button is the one control in the header whose LABEL changes — "☁️ Sign In to Sync" becomes a first name the moment Firebase answers — so without a floor under its widest state the whole header slides on every refresh. The floor has now gone stale TWICE as a pixel number, for two different reasons. 125px was taken at an older type size and stopped covering the label when the pack moved to a 16px rem ramp on 2026-08-22 (raised to 134 on 2026-08-26). Then 134px turned out to cover only the MOUSE size: `.btn.small` takes `--fs-base` on a coarse pointer, two rules above it, so the same label is 126.98px with a mouse and 148.17px on a phone — and the header still slid ~14px on every phone refresh, under a floor written to stop exactly that. **No single pixel number can cover two type sizes.** `min-width: 10.25em` is measured in the button's own type, so it follows the coarse step and any future ramp without being touched. The figure is this app's own: the widest label needs 9.77em at the mouse size, which is the BINDING case because the 9px of padding is a bigger share of a 13px em than of a 16px one, and 9.26em on touch. League Night answered this first (`c3a8376`); Golf Handicap carried the same 134 and the same fault and carries the same block now, and PAPTrack still carries a pixel pin. **tests.html measures both type sizes against the floor and pins the unit** — the coarse size is reached by putting `--fs-base` on the button, because pointer media cannot be emulated from script and the old test was green in a 1280px frame for the whole life of the bug.
- **Every modal opens through `openModal(dlg)`, never `showModal()` directly.**
  `showModal()` runs the spec's dialog focusing steps — the `autofocus` element,
  or failing that the FIRST FOCUSABLE one — and there is no `autofocus` anywhere
  in the file, so which dialogs raise a phone's keyboard was decided entirely by
  which happened to open with a text box (cell editor, row/account editor,
  Preferences) rather than a button (Back up, Share, Help). The keyboard then
  covers half the dialog before it has been read. On a COARSE pointer openModal
  moves focus off the field and onto the dialog itself.
  - **Focus still goes INTO the dialog** — that part is not optional, or a
    keyboard/screen-reader user is stranded outside a thing covering the page.
    The CONTAINER is what the ARIA practices offer for this case: every dialog
    here carries `aria-labelledby`, so it announces itself, and Tab reaches the
    first field. `tabIndex` is set at open rather than in the markup — a dialog
    is a focus target only for that moment.
  - **`(pointer: coarse)`, NOT the 700px breakpoint the chrome uses.** The
    keyboard is a fact about touch, not width: a desktop window dragged narrow
    keeps click-a-cell-and-type, a wide tablet is still spared. It is the file's
    only `matchMedia` in JS — everything else branches on width, and this one
    deliberately does not.
  - **`raisesKeyboard(el)` is pure and pinned** over `{tagName, type}`, so the
    type list is a test rather than a rediscovery. The guard is a no-op when the
    browser landed on a button or a checkbox, which is what keeps the
    button-first dialogs untouched and stays right if one later gains a field.
  - **Find is the deliberate exception**, and it needs no special case: it calls
    `openModal` like everything else and then focuses `#searchBox` itself, which
    simply wins. Typing is the entire reason that window opens. Any future
    dialog wanting the keyboard on a phone does the same — focus it afterwards.
  - **Mirrored into Sprint Predictability, Flow Metrics, Golf Handicap and PAPTrack
    on 2026-08-20**, where the same markup accident raised the keyboard on Adjust
    capacity, Teams & boards, four Golf editors and the supply form. A change here
    is a change there.
- **A horizontal scroll box must carry `position: relative`** — `.tablewrap`,
  `.gridwrap`, `.triprow`, `.yearrail` and the narrow-screen `.tabs` all do.
  `overflow-x: auto` is the whole design: a grid too wide for a phone scrolls
  inside its card and the page stays the width of the screen. On iOS that only
  half worked — WebKit clipped it on screen but still counted its full width in
  the DOCUMENT's scrollable area, so the page itself became horizontally
  scrollable into a band of nothing. Found in Sprint Predictability and fixed
  across the family 2026-08-20; measured on iOS 27 at a 402px viewport,
  `documentElement.scrollWidth` 906 against a 402px body. `position: relative` is
  what fixes it and nothing weaker does — a stacking context alone
  (`isolation: isolate`) leaves it at 906, and so does spelling out `overflow-y`;
  `contain: paint` works but takes the containing block for fixed descendants with
  it. The two absolutely positioned things inside these boxes
  (`.grid td.noted::after`, `.yearchip + .yearchip::before`) already hang off a
  `position: relative` of their own, so nothing moved. Chrome and Firefox were
  always right here, so it is only ever visible on a phone.
- **Date and month fields are `appearance: none`, and that lives in `theme.css`.**
  WebKit ignores an author `box-sizing` on a natively drawn control, so
  `width: 100%` on a date input meant the column PLUS its padding and border. See
  rule 11 in the theme pack's CLAUDE.md; don't re-fix it here.
- **Undo is an in-memory ring of saved states** (`undoRing`/`undoSnapshot`,
  cap 20, `pushSnapshot` pure and pinned). save() banks the state it REPLACES
  unless the save is itself an undo (the `undoing` latch — without it repeated
  presses oscillate between the last two states instead of walking back), and
  unless nothing outside `ui` moved (`undoCore`, the state stringified with
  ui nulled) — tab switches and box folds save too, and without that guard
  every ⌘Z walked back through navigation before reaching the edit the
  reader actually regrets. Both halves of that decision are pure and pinned
  now: `coreOf(st)` is the one ui-nulled serialization, `undoBankable(core,
  prev, undoing)` the verdict — save() must keep reading them rather than
  inlining either. The restored snapshot keeps its full `ui`, which
  helpfully lands you on the tab where the reverted change lives.
  No redo, deliberately. finAdopt CLEARS the ring: undoing past another
  device's adopted changes would clobber them under a newer timestamp. The
  ring is NEVER persisted — twenty copies of a plan beside the plan is a
  quota problem and a stale-copy problem. Undone state still passes
  coerceShape/migrate on the way back in. ⌘Z is gated off inputs and open
  dialogs (the browser's own undo owns a text box).
- **Net Worth's part tiles open their tabs** (2026-09-17, Charles): Liquid →
  budget, Invested → investments, Retirement → retirement, Property and Owed →
  household; Total opens nothing. `data-goview` on the `.goal`, routed by
  `goToView()` from the #views and #chartMaxi click listeners (plus a keydown
  on #views). Drawn only for a view in `allowedViews()`, so a share link never
  offers a dead press. It is a div with `role="link"`, NOT a `<button>`, on
  purpose: Pick mode's capture listener skips buttons, and a tile must still
  pick with Pick on. Lands like a tab press (top, only when moved, focus on the
  tab button) and closes a maximised card first. The aria-label reads the tab
  name off the tab button, not `viewLabel()` — that const is declared ~16k
  lines below and a boot-time render would hit its TDZ.
- **The Net Worth card is read AT A MONTH, and the reader picks which**
  (2026-09-01). `worthAsOf(st, liveKey, cur)` is the one answer — pure, pinned —
  and the card, the tiles' estimate mark and the Record button all read it, so a
  snapshot still states EXACTLY the figures that were on screen. Four decisions
  that will look arbitrary later:
  - **The settled month is the year's ENTERED marker, never last calendar
    month.** Marking a month entered is how this app says a month is settled;
    the calendar says nothing about whether the figures in it are facts, and
    offering an unentered August would write the plan's own estimates into
    permanent history — which is the complaint this answers. `monthAhead` is
    asked whether there is a choice at all, rather than `enteredThrough` being
    compared a second time here.
  - **It must be a month the year HOLDS**, and that guard is load-bearing rather
    than defensive: `coerceShape` guarantees a live year an `enteredThrough`,
    backfilling the month BEFORE it starts where nothing has been entered — so
    "nothing is settled" arrives as a real-looking `2025-12` on a 2026 grid, and
    unguarded the switch offered it and the card came back with Liquid $0.00 and
    a total missing every dollar of it. Found on screen against the sample; a
    round-numbered fixture would never have shown it.
    **EXCEPT across the year end (2026-09-19)**: that backfilled December is last
    year's real, entered December when the year before holds it and has it
    entered, and it is offered — Charles asked why 31 December could not be
    recorded after New Year, and there was no reason. `worthAsOf` returns `year`,
    the year HOLDING `asOf`; the card (`wc`) and the Record button read `C[year]`,
    because the liquid total and the linked-account overlap are that year's
    balances. The month-end closes price it at its own close, so there is no
    market-open deadline; the window is until January is entered.
  - **`ui.worthAsOf` is a MODE (`'settled'`), never a month.** A stored
    `'2026-08'` is a stale answer by October; "the last month you marked
    entered" stays true for ever. Absent when off, the `flowNoTransfers` rule.
  - **The snapshot's date is the month's last day CAPPED AT TODAY** — one
    expression that reads as today for the month in progress and as the 31st for
    a closed August, which is where a figure stated for August belongs on the
    line. **No seventh snapshot key**: the date already says which month it is.
  Only `liquid` and the debts vary by month at all — holdings, retirement and
  property are stated values with no month to them — so an end-of-month net
  worth is that month's balances beside TODAY's prices. The card says so out
  loud rather than implying a time machine, and that sentence is the reason
  there is no picker over every month in the plan.
  (That sentence is about NET WORTH and still holds. The Savings Goals card got
  a month picker on 2026-11-19 — next bullet — because a goal reads budget
  balances only, and every month of those is a figure the engine states.)
- **The Savings Goals card is read AT A MONTH too, with its own picker**
  (2026-11-19, asked for: "an 'as of' option that shows the goal progress in the
  past and in the future"). Decisions that will look arbitrary later:
  - **`goalsAsOf` is a SESSION `let`, never a `state.ui` key** — Charles chose
    "snap back to today". Not saved, synced, undone or shared; no `coerceShape`
    line. Do not "fix" it into `ui`: a stored month is a stale answer, the same
    reasoning as `ui.worthAsOf` being a mode. `goalAsOfKey` drops a month the
    plan no longer offers.
  - **`computeGoals(st, computed, todayIso, asOf)`** — the 4th arg replaces the
    clock in three places at once: the year (`yearOfMonth`, NOT `asOf.slice(0,4)`
    — a live grid runs past December; a test makes the two disagree), the month
    balances are read at, and where `monthsLeft` counts from. Absent, the result
    is byte-identical (pinned). The goal gains `asOf` / `asOfYear` / `asOfEst`
    ONLY when a month was asked for; `goalCard` words itself off them, so
    Household's child goals are untouched.
  - **`goalWithoutBonus(id, asOf)`** recomputes the no-bonus twin at the same
    month (memoised on `noBonusMemo.at`, dies with `C`). Two dates counted from
    two starting months is a gap that is partly the distance between them.
  - **In `renderGoals`, `goalsAt` / `goalsTotal` are the card's; `cur` /
    `totalNow` are everyone else's.** Net Worth and the runway tile read the
    second pair and must not move — a render test reads their VALUES across a
    month change. Scope was Charles's choice: the goals card only.
  - **The goals are always TODAY'S**, and every chosen-month sentence says so —
    there is no history of a target, an account list or the queue.
  - **`goalAsOfMonths` offers a month only where its year computed a
    `total|m`** — a pinned year states balances only where typed, and the rest
    would draw every goal at $0.00.
  - **The row WRAPS as two pieces** (`.goalasof-step` keeps ‹ list › together).
    The plan said one line; at 375px that squeezed the list to "Dec 202".
    Its own classes — `wireWorthSwitch` takes the first `.asofswitch`.
  - The sample has no year built ahead, so the forward-YEAR case is covered by
    the pure tests only; the render test follows whichever end of the sample
    year is not today (December has nothing ahead of it).
  The tiles finally carry the estimate mark the rest of the app has always had
  (`.goal.est`, italic), on Total and Liquid ALONE — no month makes an estimate
  of a figure the reader typed, and marking those would say they had guessed.
  The switch is its own `.asofrow`/`.asofswitch` under the card's opening
  sentence, NOT in the heading band (which already carries the fold chevron, the
  info dot and the ⤢ button) and NOT `.viewswitch` reused — `wireBudgetSwitch`
  querySelectors the first `.viewswitch` on the page.
- **`side.snapshots` is stated net worth history** — {date, total, parts…},
  written ONLY by a deliberate act (the Record button, or a hand-typed row
  from an old statement): the pinned-balance principle, not a breach of
  "never persist a computed value". `netWorthTotals` is the ONE arithmetic
  the card and the button share, so a snapshot states exactly what the screen
  showed. A record needs a DATE and at least one figure or coerceShape drops
  it; a stated `total` wins, absent it the parts sum (`snapshotPoints`, pure).
  **The editor's `save` REBUILDS the row, so it must loop over `SNAPSHOT_PARTS`
  itself** — it carried a retyped list of five keys with `debts` missing, so
  opening a recorded snapshot to fix a typo silently threw away what it said was
  owed. That constant's own comment warns four things have to agree about the
  list; the dialog was the fifth copy, and driving both of its loops off the
  constant is what stops a sixth part being forgotten here (2026-09-01).
  A second Record the same day RESTATES (`upsertSnapshot`, pure and pinned —
  the button writes permanent history through it). The chart line is SOLID —
  recorded facts, and the dash grammar must stay honest. Snapshots are dated,
  so the share window trims them like trips.
- **`tests.html` carries a render SMOKE WALK, and it is not a substitute for the tests
  around it.** Everything else in that file calls a pure function or reads `index.html` as
  text, which left the render layer entirely unexecuted — measured on 2026-08-27, and the
  measurement is the point: `renderMonthView` (35KB), `gridCard` (27KB), `openCellEditor` (16KB) and 208 others sat at
  zero, and none of the nine tabs had ever been drawn. A throw in any of them
  would have shipped green. The walk boots a SECOND, FULL-SIZE frame (the suite's own is
  1x1px, where a render draws into a box with no room and proves nothing), populates it,
  visits every view and opens every window, and fails if the frame throws OR if a panel
  comes back empty — the second half matters, because a render that threw half way leaves an
  element that is present and with nothing in it, which no "did it throw" check would notice.
  **It writes nothing**, and that is enforced rather than intended: `save()` and `confirm()` are top-level declarations in a classic script, so they are
  properties of the frame's window and are replaced before anything is pressed — choosing a
  tab calls save(), and an unstubbed walk would have written an invented household over the
  reader's real plan on the shared origin. `fin-state` is read back at the end and compared.
  The frame carries `data-fin-tests` or index.html busts out of it. The Budget is walked
  through BOTH lenses and a grid cell is clicked, since the month page and the cell editor
  are reachable no other way.
  Verified by breaking a render on purpose and watching the suite go red where nothing else
  did — do that again if you ever doubt it is still connected. The starter carries the same
  walk, so a new app inherits one.
- **CSV export is `csvCell`/`gridToCsv`/`donationsToCsv`** (pure, pinned).
  csvCell defuses the full OWASP formula-trigger set (`= + - @`, tab, CR) on
  TEXT fields only — a negative NUMBER legitimately opens with '-', which is
  why the guard asks isText. Values export RAW; currency dress is the
  spreadsheet's job. downloadCsv prepends a BOM (Excel reads bare UTF-8 as
  Latin-1). The buttons are contextual — the year's grid actions, the Giving
  note — not the Back up dialog.
- **Search is `searchPlan(st, q, allowed)`** (pure, pinned): two characters
  minimum, `SEARCH_CAP` with the overflow COUNTED (`more`), and a budget cell
  hit carries `{type,id,m}` so `goToSearchHit` opens the cell editor after
  navigating; navigation-only in viewOnly. `allowed` is the shared-link
  fence, applied INSIDE searchPlan (absent = unrestricted): a Tax link
  borrows retirement accounts and people via SECTION_NEEDS, and filtering
  only at navigation listed their names as hits whose clicks silently did
  nothing. Filtered hits stay out of `more` too. `goToSearchHit` still checks
  `allowedViews()` — belt and braces. `findBtn` stays visible in shared
  views — searching carried data is reading. ⌘K opens (Ctrl+K off a Mac; the
  title hints say both); a `role="status"` count span announces results to a
  screen reader — the list itself stays out of the live region. The dialog
  renders through esc() everywhere. **Enter in the box opens the first hit**
  (a keydown listener beside the `input` one; nothing when there is no hit),
  and **`goToSearchHit` lands the focus on `#tab-<activeTab>` when it would
  otherwise be on <body> or something with no client rects** — a visible focus
  is left alone, and a cell hit's editor, opened after, keeps its own. Both
  2026-09-04, the family shape from Flow Metrics' 6183b71; see the audit fixes
  at the end, round two.
- **`savingsPulse` / `yearIncome`** are the Progress tab's Savings Rate &
  Runway card — yearIncome mirrors yearSpending exactly (computed cells,
  netted, summary fallback), and a missing denominator is NULL, never 0: no
  income has no rate, and no spending is not "0 months of runway" — nor is a
  missing liquid figure NaN months (both runway inputs are guarded).
  **yearIncome adds what the ACCOUNTS earned** through `accountEarnings` — see
  below. It is the one place the mirror with yearSpending is deliberately not
  exact: an expense is always a row, income is not.
- **`accountEarnings(c, yr, months)` is the ONE answer to "what did the
  accounts themselves earn?"** — every account's interest and dividends over a
  run of months. The Budget grid's Interest & Dividends row, that row's year
  column, the Income total that adds it up, the CSV and the savings rate all
  read it, so none of them can disagree about what a year earned. Pure over the
  computed year, and it reads the interest/dividend MAPS rather than walking
  `accountsOf`, which is what lets `yearIncome` — holding only `(yr, computed)` —
  ask it without a signature change.
  - **`yearFlows` keeps its own loop on purpose.** It asks a different question:
    which DIRECTION each figure moved, so a negative month there counts as money
    out. `accountEarnings` nets across the run the way a category row does.
    Merging them would silently change money in vs money out.
  - **A PINNED year earns exactly what it STATES** (2026-08-19). It computes
    nothing — no chain, no rates — so `computeYear`'s pinned branch fills the
    two maps from `balAdjust` and nothing else, and a past year with no figures
    typed into it earns nothing, exactly as before. The point is that a past
    year could not record its earnings AT ALL: the boxes were hidden, the
    Interest & Dividends row never drew, and money in / the savings rate read a
    history worth thousands a year less than it was. A SUMMARY year has no
    accounts, so it still earns nothing here — its earnings are a
    `categoryTotals` row like any other flow.
    - **A stated earning does NOT move the balance beside it**, and that is the
      whole reason it is safe: a pinned balance was read off a statement and
      already holds what the account made. It is recorded so the money lands
      where the app counts INCOME.
    - **Nothing is routed in a pinned year.** `creditTo`/`divTo` say where the
      money goes TODAY, and reading them over 2021 would announce that year's
      dividends were swept into an account chosen in 2026 — so `receivedInto`
      takes the year and returns `[]` off the live branch, and `balanceTip`
      drops the "into X" suffix by the same test. `earningsOver` takes the year
      only to pass it down.
    - **Freezing a live year stamps its earnings** alongside its balances
      (`gridToPinned`), and `pinnedToLive` takes them off again with the
      `pinnedFrom.balAdjust` it kept. Without the stamp, marking a year as
      history silently cost it every dollar of interest it had made. Only
      non-zero months are stamped, and a figure the reader typed is left alone.
      Converting a pinned year to a summary folds the lot into one
      "Interest & Dividends" flow row (`gridToSummary`).
  - **The kind is the MONTH's, `balanceKinds['total|m']` (i.e. `kindAt`), NOT
    the assorted kinds of the accounts under it.** An account whose balance you
    stated reads `pinned`, so reading the accounts marked an entered January
    "part actual, part estimate" merely because one balance in it had been typed
    in — an estimate mark on a settled month, printed directly above a Total row
    saying `actual`. It only shows in real data; there is a test pinning it. The
    exception is a `balAdjust` figure typed over the computed one, which is a
    statement of fact whatever month it sits in.
  - **The row is drawn only when something earned** (the `activeBal` rule), so a
    plan whose accounts carry no rates is exactly what it was — and the Income
    section draws even with no income ROWS if the accounts earned, since that
    money is income.
  - **The Income subtotal adds it**, which is why `subtotalRow` takes an
    `extra`: a line printed above a total that excludes it is a subtotal you
    cannot add up. That also makes the earnings line count towards the
    "one row is its own subtotal" test.
  - It is NOT part of `takeHomePay`, deliberately: that measures the giving
    percentages against PAY, and interest is not pay.
- localStorage keys: `fin-state`, `fin-theme`, `fin-updated`, `fin-zoom` —
  plus the price machinery's `fin-pricekey` and `fin-quote-run` and sync's
  `fin-sync-uid`, which live OUTSIDE state on purpose (documented in their own
  sections). "Delete everything" clears the price machinery's keys as well as
  state (`fin-pricekey`, `fin-quote-run`, and the legacy `fin-quotes`): the
  ticker list and a working credential must not outlive "every holding in this
  browser is gone" on a shared origin. `fin-theme` and `fin-zoom` are KEPT (the
  dialog says so — they describe a screen, not a plan), and so are the sync
  markers: staying signed in is what lets the emptied plan push to the cloud
  (see the delete-all section under Sync). **`fin-quotes` is GONE — the price cache is
  `state.quotes` now (2026-08-17), and the whole point is that it syncs**; the
  removal of the old key is still attempted on delete-all, for a browser that
  has not been opened since it moved. `save()` is the
  single write chokepoint (and where a future sync layer would hook in, SV
  style). `blankState()`/`coerceShape()`/`migrate()` guard every entry point;
  Restore shape-checks the RAW parse before coercing, so a wrong file is
  refused rather than imported as nothing. coerceShape also forces the GRID's
  own values — cells (v, kind whitelist, parts), seeds, overrides, `balAdjust`,
  paychecks — since they reach the engine and the page verbatim; overrides are
  read strictly (rateOrNone, not num): an override PINS a balance, and a corrupt
  field must be dropped rather than become a deliberate-looking $0. A
  `balAdjust` entry is held to THREE fields (`interest`, `dividend`, `note`),
  the figures read strictly for the same reason, and one left holding none of
  them is dropped — an empty entry still keeps its account's row on screen.
  This is also where a pre-schema-9 plan's balance note is moved off the pin
  and onto `balAdjust` (see A Note On A Balance Month); it lives here and not
  in `migrate` because Restore coerces BEFORE it migrates. A live
  year is also guaranteed an `enteredThrough` (the month before startMonth
  when absent) because gridCard calls monthAdd on it unguarded. **Paycheck
  counts are also held to the year's own span** (`yearMonths`) — a count for a
  month the grid does not render is dropped, because nothing can show it and
  nothing can correct it; see the paycheck bullet under the engine for the
  failure that rule closes.
- **`settings`' free scalars are held to a type too, and that was the branch
  nothing checked** (fixed 2026-08-21). Everything else in `settings` is a
  whitelisted vocabulary (`rowSort`, `filingStatus`) or a boolean, and those were
  guarded from the start — but `ptoAllowance`, `currency` and the two
  assumed rates went straight through. That is backwards from how it looks: **a
  share link carries all of `settings` by design**, so these are the most
  attacker-controlled fields in the whole state, not the least. Each failed
  differently and all three are pinned in `Untrusted input`:
  - `ptoAllowance` **reaches the page unescaped** — the PTO card interpolates it
    raw whenever the year has no allowance of its own — so a string of markup
    there executed on the origin every app in the family shares. It goes through
    the same `num()` class fix as `shares` and `nights`, not an `esc()` at the
    one sink.
  - `tagline` (the subtitle, removed 2026-10-24) was read as `.trim()` at the top
    of `render()`, so a NUMBER blanked the whole app. It is now deleted on every
    load, whatever its type.
  - the two rates feed the balance chain, where a non-numeric value is NaN
    through every month after it.
  **They are DELETED when unreadable, never set to `undefined`.** `load()` and
  `finAdopt` merge over `blankState().settings` with `Object.assign`, which
  copies an explicit `undefined` straight over a default — so setting the key is
  not the same as removing it, and only removing it lets the default win. That is
  the same reason `retirementReturnLow`/`High` are deleted rather than blanked;
  there is a test that merges a coerced state over `blankState()` to prove it.
  **Anything added to `settings` from now on needs a line in that block** — it is
  the `SECTION_NEEDS` discipline one level down.
- **`sampleState()` is the DEMO, and every tab must show something from it.** The
  family rule the sibling apps keep, applied to the app that needed it most: a new
  feature is not finished until the sample exercises it, and the roster comment
  above the function says what each part is there to hold up. Load it from the
  welcome card only — a household cannot sensibly be merged into one already
  there, which is why there is no second button in Preferences. Three things that
  will bite a tidy-up. **The sweep row must stay `rule: 'overflow'`** — tidied to
  `carry` it silently stops sweeping and the grid still looks fine. **The tax
  bands must stay round and stay labelled invented** in their own `source` field:
  the app promises it ships no tax figure, and a plausible-looking demo bracket
  is the one way to break that promise while passing every test. **No birth year
  may belong to anyone real** — a fixture is published, and a birth year is a
  fact about a person. `side.otherMoney` is deliberately left empty; a row there
  mints an account of its own, which in a demo reads as a broken empty grid row.
  All of the above is pinned in the `Sample data` test group, which measures
  `sampleState()` itself rather than a copy that could drift. **A NOTE ON EACH
  KIND OF ROW THAT CAN HOLD ONE** was the rule's last gap, closed 2026-09-12: the
  sample annotated a budget cell, a property, a debt and a donation, so the row
  hover text was live on Household and Giving and there was nothing to find on
  Vacations or in a summary year — the trip line being the very row the tooltip
  was asked for. A trip line and the `Holiday club` summary row carry one now.
- **`normalizeIds()` runs first inside `coerceShape`, and every id comes out
  matching `/^[A-Za-z0-9_-]{1,64}$/`** — the family rule Sprint Predictability,
  Flow Metrics, Golf Handicap and PAPTrack all keep, which this app was the last
  to apply (2026-08-21). It covers people, accounts, goals, budget rows,
  portfolios and TRIPS, plus every field that points at one. (Trips were missed
  on the first pass and added the same day — nothing keys a map on a trip id, so
  that was the family rule being kept rather than a hole being closed, but the
  rule is *every* id-bearing list and a sixth one is exactly what a later reader
  would assume was already covered.) **This is not only tidiness:
  an id is a key PREFIX.** Cells, overrides and balance adjustments are stored as
  `<id>|<month>` and read back with `key.split('|')`, so an id carrying a bar
  splits in the wrong place and the month becomes nonsense — a hand-edited backup
  or a crafted share link could corrupt the grid with nothing erroring. Two
  things to know before touching it. The cleaner is **`slugJs`, deterministic**,
  not a fresh random id: a reference re-slugs to the same string its target does,
  so the link survives without a remap table (Sprint Predictability needs one
  because ITS ids are opaque; these are slugs, and slugs can be re-slugged). And
  it **rewrites the keyed maps too** — `cells`, `overrides`, `balAdjust`, `seeds`
  — driven from the list of ids that MOVED rather than by splitting each key,
  because the ids being repaired are exactly the ones a split reads wrongly.
  `slugJs` is idempotent, so a healthy plan is untouched and pays only a regex
  test per id; the test asserting that is the one that matters if this changes.

## The engine

- **`computeAll()` is the only place numbers are calculated.** State stores
  inputs (actuals, manual estimates, notes, seeds, overrides); every auto
  estimate, balance, total and goal figure derives at render time. Never
  persist a computed value.
- Cell kinds mirror the spreadsheet's colour Key: `actual` (happened),
  `manual` (Charlie's estimate — beats auto), `auto` (rule-computed),
  `missing` (blank, counts as 0), `pinned` (balance stated outright), `mixed`
  (a split month whose parts disagree, and now also a subtotal spanning both).
  Each kind reads as a different LINE STYLE in the grid, never a colour, and
  every figure in the grid carries one — cells, balances, subtotals, totals.
- **Every rule is now gated by the row's own schedule** — `paysIn(cat, m)`
  around the RULES dispatch in `computeYear`, so an estimate lands only where a
  row with a ticked `dueMonths` says its money moves. A row without one is
  ungated and unchanged. See "Due dates" below; it is the only way a due date
  reaches a computed figure.
- Estimate rules are table-driven in `RULES`: `carry` (was Internet only — the
  sheet types Phone/Parking/Water into each month they apply, so a carry rule
  there invented charges; **ticking the months a bill falls in fixes that and
  makes carry safe on a quarterly bill**, 2026-08-25), `quarterly` (repeat on a
  cycle, `cat.every` months, default 3 — **superseded by a ticked `dueMonths`,
  which is stated rather than inferred and cannot be re-phased by one bill paid
  late**), `avg` (Credit Card, Venmo — mean of stored months
  before the estimate), `avglastyear` (mean of the prior calendar year's
  STORED months — never autos, so an estimate can't feed itself),
  `samemonth` (Electric, ROUND, reaches into the prior year's grid — **the
  rounding is per-row since 2026-09-02, see below**),
  `dividends` (per-row `cat.rate`, falling back to
  `settings.midTermRateAnnual` — rate/12 × prior cash+mid), `paycheck`
  (perCheck × count, incl. fractional counts; hidden entirely unless
  `settings.paycheckRule`), `none`.
- **Paycheck counts resolve, they aren't just read.** `resolvePaychecks()` gives
  every month of a year a count — its own if stored, else the SAME MONTH of the
  year before (the prior year's resolved counts, so a second year ahead keeps
  the pattern), else 2 — and `computeYear` returns the map as `paychecks`. A
  year built ahead has none of its own, and assuming two a month is 24 against
  a fortnightly 26, so the old default quietly dropped a fortnight's pay from
  every projected year. Repeating last year's pattern gets the ANNUAL total
  right, which is the point of a projection; a three-check month that has moved
  is typed over. The Paychecks row renders the RESOLVED count (italic `c-auto`
  when inherited, never a colour) — showing `·` beside three checks' worth of
  pay was the real bug — and the cell editor offers it as a placeholder, never
  a value, same rule as the balance branch.
- **The pay schedule is a FOURTH answer (2026-09-17).** `settings.payCadence`
  (`'weekly' | 'biweekly'`) + `settings.payAnchor` (any real payday,
  `YYYY-MM-DD`) → `payScheduleOf(st)` → `{ step, anchor }`, or null when either
  is missing/malformed OR `paycheckRule` is off (a hidden knob moves no
  figures). `resolvePaychecks(yr, months, prior, schedule)` order is now
  **entered → schedule → last year → 2**, source `'schedule'`.
  `paydaysInMonth(m, schedule)` is pure UTC day arithmetic, anchor either side.
  Setting or CHANGING a schedule in Preferences runs `clearScheduleMatches`:
  typed counts equal to the calendar are deleted (they would pin the months
  and hide a moved date), ones that differ stay as overrides, and the save
  returns a sentence with both numbers. `rolloverYear` skips copying a count
  the schedule already gives. Both fields are guarded in `coerceShape`
  (settings ride in share links) — deleted, never set undefined.
  **`payStepOf` is a FUNCTION on purpose**: the first version was a
  `PAY_CADENCE_DAYS` const read by `coerceShape`, which runs at boot from a line
  ABOVE the const — a TDZ throw that `load()` swallowed, so every saved plan
  opened as the welcome screen. Only the Investments iframe test caught it.
- **A count belongs to the year that SHOWS it, and until 2026-09-11 nothing
  said so.** `rolloverYear` seeds a new year by reading the OLD year's
  `paychecks` map at the NEW year's months. That is right for a grid that
  genuinely runs long — an 18-month year holds next January in its own span,
  on screen and editable, which is the shape the rollover's test builds. It
  was wrong for Charlie's plan, where the import left twelve 2027 counts
  inside a twelve-month 2026: no grid rendered them, no cell editor reached
  them, and every rebuild of 2027 copied them back in. He deleted and
  recreated the year many times to shift a 3.5 in February and was fixing the
  copy each time. `coerceShape` now drops counts outside `yearMonths(yr)`, so
  the block goes on the next load and a rebuilt year falls through to the same
  month last year — which for that plan gives February 2 and the year 26, a
  fortnightly total, instead of 27.5. `migrate_local_data.py` used to KEEP
  those counts deliberately while shortening the grid to twelve; it now takes
  them out with the rest of next year, which is what made them unreachable.
- **The backward-looking rules reach over the year boundary**, through the one
  shared helper `priorYearRun()` (the prior year's recorded months for a row,
  oldest first). A year built ahead has no cells of its own, so without it
  `carry`, `quarterly` and `avg` all go blank for twelve months and the
  projection's totals lie. `carry` takes the last month, `quarterly` takes the
  last month AS ITS ANCHOR (a month, not just an amount — an annual bill must
  land in its own month, and the last month with a figure is by definition on
  the beat), `avg` takes the mean, and each defers the moment the new year has
  a real month of its own. It reads RESOLVED cells, autos included — unlike
  `avglastyear`, which must exclude them because it reads the same run it
  writes. Here an auto hands back the figure already on screen, so nothing
  drifts, and a SECOND year built ahead still fills in off the projection
  behind it (the mean of a year of one mean is that mean — there's a test).
  `ruleDesc()` renders a rule with its
  row's own numbers — use it, not RULE_LABEL, wherever a rule is named next
  to a specific row.
- **A retirement account can list its CONTRIBUTION TYPES** (`a.buckets`, each
`{label, kind, amount}`). One real 401(k) holds a rollover, a Roth deferral, an
employer match and a pre-tax deferral at once, each taxed differently — so **the
account has one contribution limit and several tax treatments**, which is why
`type` stays on the account and `kind` moves to the bucket. Splitting one 401(k)
into five "accounts" to express that was a workaround that made the Roth split
right by accident.
- **No migration and no schema bump** — `buckets` is additive, and folding
  accounts is a user-invoked action (`foldAccounts`), never automatic. Guessing
  that "401k RAA" and "401k rollover" are one real account would be inventing;
  the same-name merge's rule applies — *"a rename does the same job from then
  on, at the point where you actually said they were the same thing."*
- **`retirementPots` emits one pot per BUCKET** when an account has them, one
  per account when it doesn't — which is what keeps a plan that has never used
  them byte-for-byte unchanged, and why the one-pot-per-account test still
  passes. Account-level `contribs` ride on a pot of the ACCOUNT's kind: the
  401(k) card's Roth share already splits the ongoing deferral, and typed
  contribution rows in practice live on IRAs, which have one treatment. **Per-
  bucket contributions are deliberately out of scope** — say so rather than
  half-build it.
- **`401k-mixed` is a real type**, because one 401(k) really does hold a pre-tax
  deferral beside a Roth one. Without it, saying so meant claiming the whole
  account was one or the other — which is what drove faking several accounts in
  the first place, so the restructure was only half a fix until it existed. Its
  third column in `RET_TYPES` is a FALLBACK only, read where no contribution
  types are listed; `traditional` because that is where the bulk of a mixed
  401(k) sits, and the accounts table **prompts** rather than counting quietly
  when an account is marked mixed with nothing under it. `foldAccounts` sets the
  type itself when what it just folded spans both treatments — derived from the
  reader's own accounts, not guessed — and only for the 401(k) family, since a
  Traditional and a Roth IRA are separate accounts in law.
  **The `retAcct` dialog's `sub` is a function** for the same reason: it used to
  say the TYPE decides the split, which stopped being true the moment buckets
  existed, and it was saying it in the one dialog where somebody is choosing one.
- **Holdings outrank buckets for the BALANCE (flipped 2026-09-19).** Buckets
  used to lead, so a 401(k) listing both was valued at its hand-typed statement
  figures and Net Worth sat on a stale number while the priced holdings beside
  it moved. Now `retAcctBalance` is rows → buckets → typed amount, and
  `bucketValues(a, priceOf)` gives each bucket its SHARE of the typed total
  applied to the holdings' value (residue on the largest part, so they add up
  exactly; null when the typed total is ≤ 0, and the account then counts on its
  own kind). `kindTotals` and `retirementPots` both read `bucketValues`, so the
  card, the projection and a month-end close all agree. The accounts table
  shows the scaled figures and says so under them with the typed total
  (`bucketGap` — the figure-changed-must-be-shown rule). Two consequences:
  closes now reach a bucketed account through its holdings (`retTyped` counts
  only accounts with NO rows), and **the fold refuses when some of its accounts
  list holdings and another has a typed balance with none** — the result would
  be valued by holdings that leave the typed money out.
- **`kindTotals(accts)` is the one reader** for the Traditional/Roth question on
  screen; the tab asks it twice (the bar and the per-person table) and the two
  drifting apart would show a household whose halves don't add up.
- **The fold refuses whole and changes nothing** — different owners, or a
  `contribs` year claimed by both — the same-name merge's discipline. It also
  **drops the `ra-*` keys from `ui.collapsed`**, because splicing the array
  repoints every index-keyed folded pane; a box springing open is the harmless
  direction. `retAcct.del` drops them for the same reason; `retAcct.move` is
  a two-index swap, so it REMAPS just those two keys and every other fold
  survives the reorder.
**A retirement account can list its HOLDINGS**, the same `{ticker, shares,
price}` rows an investment pane holds, keyed `ra:<index>` through the existing
`holdingList()`. One table, one editor, one price lookup, wherever the rows
live — `priceLists()` includes them, so the refresh, the staleness count and the
six-hour cache cover them for free.
**`retAcctBalance(a)` is the one balance reader**: the holdings if there are
any, otherwise the `amount` typed on it. Derived, never stored — a copy in
`amount` would be the stale figure every total on the tab was quietly adding
up. `amount` is kept untouched underneath as the fallback, so listing holdings
and later clearing them restores the typed figure. The editor's Balance box
becomes a `readout` once holdings exist (a figure you can edit and that is then
ignored is worse than none), and because `readFields` skips a readout, `save`
falls back to the stored `amount` rather than reading `undefined` and zeroing
it. **`retAcct.save` rebuilds the row from scratch, so `rows` is carried across
by hand exactly like `contribs`** — that is the trap every new per-account field
falls into.
**A holding may carry `cost` — the lot's TOTAL basis, optional.** Deleted
rather than zeroed when absent or unreadable-empty ("never said" ≠ a $0 basis
claiming the whole value is gain), num()'d when present. `holding.save`
REBUILDS the row, so the field is carried by hand — the retAcct trap. Gain
formats through `gainText(value, cost)` (pure, null without a real basis);
the Cost/Gain columns appear only when some row in that table has a basis,
and the footer's gain is measured over the costed rows alone, saying how many
were left out. `allHoldings(st)` (pure) is the Everything You Hold rollup —
panes + retirement accounts by upper-cased ticker, DAF excluded by
construction; the card draws only when two pots contribute, and
SECTION_NEEDS.investments carries `side.retirementAccounts` for it.
**`side.targets` is UPPER-CASED ticker → share (0–1)** — the rollup's own
grouping key, so a target typed for "voo" finds the VOO row. Values are read
STRICTLY (rateOrNone) and clamped: num() would turn a corrupt field into a
deliberate-looking 0% target, which is a real statement ("hold none") the
reader never made; an emptied box DELETES for the same reason. Drift renders
in POINTS with the dollar move that would close it, and the Target/Drift
columns appear only once a target exists. A target for a ticker no longer
held stays in the map (you may be about to buy it) with no row to show on.
**`side.classes` is the sibling map** — same key, a SHORT TYPED LABEL (40
chars, escaped at the sink) in the reader's own words, because the app must
not KNOW what a fund is: a shipped taxonomy is the tax-table mistake wearing
an Investments costume. `classRollup(rows, total)` (pure) folds the rollup by
label, case-insensitively, unclassed rows LAST under "Not classed yet" —
"never said", not "miscellaneous". The By Class table draws only once a class
exists, and one dialog (`target`) edits both maps — empty deletes in each.
**`side.classTargets` is the third map** — LOWER-cased class label → share,
the By Class grouping key, edited by clicking a class row (`classTarget`,
data-cls key + data-label for the title). The unclassed bucket can carry no
target — "not classed yet" is not a thing to steer toward — and classRollup
attaches targets only to labelled groups. Ticker targets and class targets
are independent layers on purpose; the class one is where rebalancing rules
usually live, and each dialog's sub says so.
**The tab's TWO CHARTS arrived 2026-09-03** — until then Investments was five
tables and a price bar, the only substantial tab in the app with no chart on it.
Both sit LAST, after the tables they read from, and **each has a card to
itself**, which is not taste: `chartIn(card)` finds a card's chart with
`charts.find`, so a second canvas under one heading would leave the ⤢ resizing
the first and the other stale behind it, and the step arrows would walk the pair
as one stop.
**`allHoldings` rows carry `byPot` for the first of them** — the same money split
by the account it is in, accumulated off the UNROUNDED figure exactly as `value`
is, so a band and the bar it sits in are arrived at the same way. `pots` only
ever named the accounts; the split is the thing the table cannot say, and the
reason the chart is not a picture of a column that already exists.
**`potSeries(roll, cap = 5)` folds the account list to the ramp.** Five is the
pack's wall for `--series-1..5` (gated at ΔE 18 between all ten pairs under both
dichromacies) and its stated answer past five is CHANGE THE CHART, never a sixth
colour — so the tail gathers into one band. A series carries its LABEL and the
accounts it stands for, never a label matched back against an account name: an
account really called "Everything else" would otherwise be handed the folded
band's sum and the figure would look perfectly plausible. Colour is not the only
channel either — the bands run in one fixed order along every bar, the legend
runs in that order, and the tooltip names the account.
**`driftRows(rows, total)` ranks by the TRADE, not the percentage.** One series
and one colour: over and under are told apart by which side of the zero line a
bar is on, which is a position, so this is one of the few charts here where the
red-green rule costs nothing. The zero line alone is drawn at `--border-strong`
against the grid's `--chart-grid`. Rows with no target are not on it at all —
"never said" is not a drift of zero.
**`driftIsByClass(st, roll, clsGroups)` decides the layer in ONE place**, because
the card's opening line names it, its switch shows it and the bars are it. The
switch (`ui.driftByClass`, the `flowNoTransfers` shape — absent when untouched)
only rules when BOTH layers carry a target; with one, that layer is drawn
whatever was stored. It RE-RENDERS rather than redrawing the bars, for the flow
chart's reason: the prose changes with it.
**Both switches sit UNDER their chart** (2026-09-04, this one moved to join the
flow card's): a control between a card's opening sentence and its bars pushes
the bars down the screen, and each of these asks a question you only have after
looking. 16px above, `.sub`'s own bottom margin — the interval the add bars
already use after prose. The gate is the reason this one is easy to forget: a
plan with class targets and no ticker target never draws it at all.
**And the card names the Drift column only when the column is on the page.**
Targets live in `side.targets` whatever shape the plan is, but the rollup card
that carries that column needs two pots — so a reader with one brokerage account
and a target on every fund gets the bars and no column, which is exactly the case
where the bars are the ONLY place the figures appear. Found by walking the gates
after the charts were built, not by reading them.
**THE BAR TINT, 2026-09-03 — and first, the correction.** It was claimed in
conversation that "none of Money Map's fourteen charts" followed theme pack rule
3 (a bar is a tint fill plus a full-strength edge). That was wrong, and wrong in
the direction that would have caused damage if acted on wholesale: EIGHT of the
bar charts had followed it all along — monthNet, flow, Spending, Trip Spending,
Giving and the Roth ladder fill with `--ok-bg` / `--err-bg` / `--accent-bg` and
outline at full strength with `borderWidth: 2, borderSkipped: false`, which is
the rule exactly. The pack ships a ready-made tint token for each of those
colours. Check a claim like that against `newChart` call sites before acting on
it; the survey is four lines of regex.
**The real gap was the CATEGORICAL bars, and only those** — Where the Money Goes
and the two Investments charts. `--series-1..5` exist at full strength and there
is no `--series-N-bg`, so those three had nothing to fill with and stayed flat
and edgeless while every other bar in the app grew an outline. `tintOf(hex,
amount)` + `BAR_TINT` / `BAR_TINT_SOLID` are ported from Sprint Velocity property
by property (the chartTooltipTheme precedent), and `seriesBar(token)` is the one
place a ramp-coloured bar gets its properties, so no chart can take the pale fill
without the outline that carries its contrast. Every bar here is SOLID and
untextured, so every one uses `.45` — the `.68` constant is carried for the rule's
sake and is currently unused.
**On the stacked chart the edge replaced a hairline, and is strictly better.**
Where It's Held used to separate its bands with a 1px line in `--bg-card`; a
full-strength edge in the band's OWN colour separates them and says which account
each one is, and `borderSkipped: false` is what draws it.
**The LEGEND SWATCHES stay at full strength, and that is the pack's own carve-out
rather than a divergence** — rule 3 says not to tint small swatches because those
have to be told apart from EACH OTHER, and rule 4 gates the ramp at full strength
for that reason. Sprint Velocity lets its swatches take the tint because every one
of its series carries a TEXTURE that survives it; Where It's Held's accounts have
none, so at 12px the fill is all a swatch has. `fullStrengthSwatches` does it
through Chart.js's `generateLabels`. **Money Map is the first app in the family to
need that carve-out**, which is why it is written down in the pack too.
A sweep in the suite fails any bar dataset left at `borderWidth: 0` — pinning the
three that were fixed would miss the fourth chart somebody adds next year, and
that is exactly what the mistake looks like.
The linked panes' RECONCILE line compares holdingsValue against the linked
accounts' computed balances this month — agreement is said out loud, the
reconcileNote rule: that is the check passing, not nothing to say.
**A RETIREMENT account has no id — it is addressed by its INDEX**, unlike a
budget account, whose `id` is permanent and load-bearing. `retAcct.save` builds
`{name, type, kind, amount, contribs, owner?}` and nothing anywhere adds an id;
every editor, delete and move keys off `data-idx`. So **never match a retirement
account by `a.id`**: every one of them has `undefined` there, `find` therefore
returns the FIRST account in the list, and the failure is silent and plausible.
It shipped once — the IRA projection printed a Roth IRA's balance under a
401(k)'s name, because a record carried `id: a.id` and the renderer looked it up
by that. `iraOutlook` carries `idx` and the name and owner it needs, so nothing
downstream looks anything up. **Test fixtures must not invent ids for these
accounts either**: the ones for the IRA projection did, which is exactly why the
suite passed while the card was wrong.
**Accounts are a list, not four fixed ids.** `settings.accounts` is ordered
  `{id, name, rate, creditTo, hub?, since?}`. The ids `cash/mid/long/bank`
  stay reserved (seeds, `overrides`, goal sources and the dividends rule key
  off them). `hub` is the one account ordinary money flows through — do not
  generalize that. **It is nominated through `nominateHub(st, id)`**, never by
  setting the flag directly: it CLEARS `hub` from every account before setting
  it, because two hubs would send every ordinary row's money to whichever the
  engine's `find` reached first, and none would send it to whatever happens to
  be first in the list. The account editor offers it as "Main account" on an
  account that already EXISTS — nominating one while creating an account would
  move every budget row's money as a side effect of adding a savings account.
  Unticking is refused rather than obeyed (there is no moment where a plan has
  no hub; you nominate the one you want instead), while the rest of that edit is
  kept — throwing away a rate correction to punish one bad tick is its own
  surprise. Moving it is a big, retroactive change: `normal` rows land on the
  hub and nowhere else, so every live year recomputes. The save reports what
  moved for that reason. `coerceShape` still promotes `accounts[0]` when a
  restored file has none, which is a backstop and not a nomination. An account earns twice over: `rate` compounds into
  `creditTo` (usually itself), and `divRate` is earned the same way but paid
  into `divTo` on a calendar beat (`divEvery`: 1/3/6/12 months, quarterly by
  default) — the brokerage sweep. A payment carries the whole period, so the
  yearly rate means the same whichever frequency it's on. Both are earnings, so both raise Total
  wherever they land; a per-month `balAdjust.interest`/`.dividend` replaces
  either with what really arrived (and `.note` — the same map carries the
  month's words, which is why every reader meaning "a figure was typed here"
  goes through `balAdjStatesFigure`) — and in a PINNED year that map is not a
  correction but the whole record, since nothing there is computed. `since` starts an account partway through, seeded from
  `yr.seeds`, blank and out of Total before it. It is set once — at migration,
  or to the current month when an account is added — and deliberately has NO
  editor field: when tracking began is a fact about the data, and editing it
  would either blank months that hold figures or invent months that never did.
- **Typing a balance says how far it is from the computed one**
  (`reconcileNote`, shown live under the Amount box in the balance branch of
  `#cellDialog`). The dialog always displayed the computed figure and then took
  whatever was typed over it in silence, so a correction and a mistyped digit
  looked identical. Agreement is reported too — that is the check passing, and
  the reason to open the dialog at all when the phone says one thing and the
  plan says another. **It states the gap and stops**: it deliberately does not
  offer to invent a correcting row, because the app cannot know what the missing
  money was and a row labelled "adjustment" is a worse record than an honest
  re-anchoring (a pinned balance is already the correction — later months chain
  from it). Only on a LIVE year: a pinned history year computes nothing to
  disagree with, so `editing.computed` is left unset and the note never appears;
  it never appears on a category cell either. **Nor on a month that already
  carries an override**, and that exclusion is the subtle one: a stated month's
  "computed" balance IS the override, so the note compared the figure with
  itself and reported perfect agreement. It shipped saying "Matches the plan
  exactly" over one of Charlie's Venmo months whose stated balance was a few
  dollars adrift from every row feeding it — agreement with yourself is not a check. Colourless by rule — the size of
  the gap is the signal.
- **`passthrough` is how a float is modelled, and the role picker now says so.**
  The generic role already covered it; what was missing was any hint that
  "money that lives in an app on my phone" is what it's for. Charlie's Venmo
  balance and his banks' Zelle rails are the same shape — money that never
  touches the hub account — and the pattern needs NO new code: `passthrough` +
  split amounts with per-part labels + an occasional pinned balance to
  re-anchor. Resist a named "Venmo feature": the moment there is one, PayPal and
  Cash App want theirs, and the generic role already outlives all of them.
- **An account with no balance this month says WHY** (`noBalanceReason`) —
  "closed Dec 2022", "starts Mar 2027", or "not tracked yet". They are three
  different facts and were one sentence: a closed account reading "not tracked
  yet" says the opposite of what happened, since it was tracked for years and
  then stopped. Closed ones then read as history rather than as something you
  forgot to fill in — which matters more now that merging leaves the closed
  accounts standing alone in the list. `until <= month` counts as closed: the
  only way to reach the check in the closing month itself is to have no figure
  in it. Months compare as strings, which `YYYY-MM` is built for.
- **Zoom scales the whole app** — `applyZoom(pct)`, whole percents, CSS `zoom`
  on the root. `zoom` and NOT `transform: scale()` (which scales what is painted
  but not the layout, leaving fixed elements misplaced and a `<dialog>` centred
  on the old box) and not a root font-size (this app is laid out in pixels, so
  scaling type alone stretches text out of its boxes). Stored in its own
  localStorage key `fin-zoom` beside the theme, never in state: it describes a
  screen, not a plan, so it must not sync or ride along in a backup. Applied in
  the head boot script as well, for the same reason the theme is — otherwise the
  page paints at 100% and jumps a frame later. 5% steps (since 2026-09-21) in the header
  picker, an exact percentage in Preferences; a custom figure is injected into
  the picker as its own option so the two can never disagree.
  **FIVE things break under zoom, and all five are the same root cause — CSS
  pixels and screen pixels stop being the same unit:**
  - `getBoundingClientRect()` reports SCREEN pixels (zoom included) while a
    `transform: translateY()` is in the element's own pre-zoom pixels, which the
    zoom then multiplies. `pinGridHeader` measured one and wrote the other, so
    the sticky month header landed short of the app header by exactly the
    difference — 172px out at 150%. It divides by `zoomScale` now. Measured, not
    assumed: at 150%, `translateY(100px)` moves an element 150 screen pixels.
  - **Viewport units ignore zoom entirely.** `100vh` still resolves to the whole
    screen, in pixels the zoom then multiplies, so the dialog's
    `max-height: calc(100vh - 32px)` came out half as tall again as the screen
    and its title scrolled off the top with no way back. `--zoom` is set on the
    root and the calc divides by it. Any new viewport-unit size needs the same.
  - **Chart.js sizes its bitmap from `devicePixelRatio`**, which knows nothing
    about zoom, so a retina chart dropped to one device pixel per CSS pixel at
    200% and went soft while the text around it stayed sharp. `newChart` passes
    `devicePixelRatio × zoomScale`, and `applyZoom` re-renders (guarded by
    `booted`, since it also runs before the first render) so charts rebuild.
  - **Chart.js HIT-TESTING was off by the whole zoom factor** — the worst of the
    four, because it is silent and it lies rather than merely looking wrong.
    `fixChartZoomHitTesting()` is the fix and the long comment above it is the
    explanation. Chrome reports `event.offsetX` WITH the zoom applied and
    `canvas.clientWidth` WITHOUT it (measured at 125%: offsetX 623 against a
    clientWidth of 569 on a canvas whose rect is 711 wide), and Chart.js resolves
    a pointer as one against the other — so the pointer lands `zoom` times too
    far from the left edge and the error GROWS across the chart. Above 100% you
    hover a bar and are told about one to its right, or run off the end and get
    nothing; below 100% you are told about one to its LEFT, which is the case
    that reads as an off-by-one bug in the data rather than as a broken pointer.
    It was reported that way, twice, and the first fix (the solid hover fill)
    addressed a real but SEPARATE legibility problem and left this untouched —
    a good reminder to reproduce a pointer complaint at the reporter's own zoom
    before believing you have understood it. Note the DPR trick above does not
    help here: `canvas.width / currentDevicePixelRatio` cancels back to
    `chart.width` whatever is passed. Measured before and after over every bar of
    both bar charts and every point of the line chart at 75/80/90/100/125/140/150%
    — with the correction disabled, hovering 2024 at 75% reports 2020 and
    hovering 2021 at 125% reports 2024; with it, all correct at every zoom.
    It is patched at the DOM PLATFORM, which normalises each event exactly once
    into `{native, x, y}` that every later step reads, so one correction covers
    tooltips, hover, clicks and all eight charts. Chart.js is vendored and must
    never be hand-edited, which is why the patch lives in `index.html`.
  - **Chart.js LAYS EVERY CHART OUT `zoom` times too wide** — the fifth, found
    2026-08-24 while building the month view and fixed the same day
    (`fixChartZoomSizing`, beside the pointer patch). `getMaximumSize` measures
    the container with `getBoundingClientRect()` — screen pixels — and Chart.js
    writes the answer back as an inline `style.width`, which is read in the
    element's own PRE-zoom pixels. So the canvas came out `zoom` times too wide
    and the page grew a horizontal scrollbar into a band of nothing. Measured on
    the Progress tab at a 1,429px client width and 150%: `getMaximumSize`
    returned 1,324 for a container whose real CSS width was 883, and
    `documentElement.scrollWidth` read 2,038. It does NOT self-heal — Chart.js's
    own ResizeObserver sees a container that has not changed in ITS units — and
    it is invisible at 100%, which is how it survived the four fixes above.
    Patched at the DOM PLATFORM for the same reason the pointer fix is; the
    arithmetic is `zoomedSize(size, scale)`, pure and pinned, and a scale of 1
    hands back the SAME OBJECT because this sits on every chart's resize path.
    **The bitmap was already right** and stays right: `newChart`'s
    `devicePixelRatio × zoomScale` still lands 2.00 device pixels per screen
    pixel at every zoom now that the CSS size is honest. **The pointer fix is
    untouched by it**: it divides by `rect.width / clientWidth`, and that ratio
    is exactly the zoom before and after — measured as 0.0000 away from the zoom
    over all six canvases at 75/100/125/150/175/200%.
    **It is this app's bug alone.** The other three chart apps — Sprint
    Predictability, Flow Metrics and lottery-portfolio — have no app zoom at all
    (checked 2026-08-24: 17 zoom-feature signals here, 0 in each of them), and
    browser zoom does not cause this, since it scales CSS pixels uniformly and
    leaves `getBoundingClientRect` in the same units as `style.width`. Nothing
    to mirror across the family; if an app ever gains the zoom control, it needs
    this patch and the four above with it.
  `zoomScale` is declared beside `pinnedShift`, with the other scroll-handler
  state, rather than beside the zoom controls further down — this file has been
  bitten before by a `let` sitting below its first reader, and it is read on
  every scroll event, which is no place to open localStorage.
- **Nothing in the app is one person's.** It shipped with a name in the markup —
  `<title>` and the `<h1>` both said whose plan it was, so every copy and every
  shared link carried it. A `settings.tagline` subtitle Preference replaced it
  and was itself removed on 2026-10-24 with every strapline in the family; the
  header and `<title>` are just "Money Map" now. When adding anything that names
  the app, ask whose name it is.
- **A dividends row names the accounts it earns on** (`cat.accounts`, read only
  through `dividendAccounts()`). The rule used to read the ids `cash` and `mid`
  literally — invisible to the author, and for anybody else who renamed or
  deleted them the row returned null and went blank with nothing saying why.
  **Absent and empty are different answers**: coerceShape backfills the absent
  case once (from `['cash','mid']`, filtered to accounts that exist) and never
  touches a list the reader has emptied, because an empty list means "earn on
  nothing" and re-filling it would argue with them on every load. Earning on
  nothing is a BLANK month, not a zero — zero claims the balances were nil.
- **`until` is editable** ("Stopped using it"), which it wasn't: it could only
  be written by the spreadsheet importer, so anybody else's closed account
  carried its last balance forward for ever — the exact bug `until` exists to
  fix. Two refusals, both of which say why and neither of which undoes the rest
  of the edit: the **hub can't be closed** (everything ordinary lands there),
  and an account that **still states a balance after that month** can't be,
  because closing takes it out of Total and the figure would vanish from the
  screen while staying in the file. `statedAfter()` is the pure test and
  **`closeBlockedNote()` is the pure sentence** (2026-09-07) — the refusal was
  a string built inline, and it was wrong twice about a savings account emptied
  years ago that would not close at Dec 2022. It named only the LAST month in
  the way, so clearing that one brought the reader straight back for the one
  before; it names every month now, newest first, the last four with a count
  for the rest. And it said "it still states a balance" about a month stating
  **$0.00** — the wording that hides the distinction this whole file is built
  on. A stated $0.00 is a month somebody CHECKED, which is exactly why it
  blocks: the claim would leave the screen and stay in the file. Where every
  blocking month reads nothing the sentence says so; where a real figure is in
  the way it is left off, because a figure explains itself. It is pure so the
  sentence is pinned rather than read off a toast, and it sits beside
  `statedAfter` — one decides WHICH months, the other what to say about them.
  It returns the name unescaped, like everything else this `save` returns: a
  toast goes through `textContent`, and escaping here would put
  "M&amp;T Savings" on screen.
  `since` deliberately stays uneditable — see above.
- **A budget row can declare itself pay** (`cat.isPay`, income rows only).
  `isPayRow(name, rule, isPay)` believes a stored boolean in BOTH directions and
  falls back to the `PAY_SLUGS` guess, which is kept only for plans that predate
  the tick — it is an English word list, so "Income" or "Stipend" got a dash on
  the Giving tab and the only cure was renaming your budget to suit the code.
  The editor opens the box on the EFFECTIVE answer, never the raw stored one:
  opening a row called "Paycheck" to rename it and saving would otherwise store
  `false` and quietly stop it counting.
- **`settings.longTermRateAnnual` is gone.** coerceShape still reads it to seed
  an old plan's Investments rate, then deletes it — nothing else has consulted
  it since accounts became a list. Same treatment `side.retirement` got.
- **Accounts sharing an exact name are ONE account told over the years**
  (`mergeAccountsByName`). The history import made an account per distinct row
  NAME per sheet, so one real brokerage account arrived as four ids — the same
  account under four slightly different wordings — as the spreadsheet's
  wording drifted, and the Who Owns What list read as several identical rows
  each holding a few years. Renaming them to match is how you say they are the
  same thing. Rules that must hold:
  - **It is a SUCCESSION, not a sum.** No month (nor a year's seed) may be
    claimed by two members; where one is, the whole group is left alone and the
    caller is told how many months were in the way. A balance is a fact and
    dropping one to tidy a list is not a trade worth making. This is what makes
    the function safe to run over any state, a restored backup included.
  - **The survivor is the latest incarnation** — still open beats closed, a
    later `until` beats an earlier one. That leaves `until` already correct
    (sorted descending) and means most references need no rewriting, because the
    live account is the one other things point at. `since` widens to the
    earliest, and a member with no `since` outranks any date. `hub` carries
    across: it is a fact about the account, not about the row that won.
  - **Every reference moves**: `creditTo`, `divTo`, a category's `transferTo`,
    `goal.accounts`, a dividends row's `cat.accounts`, and a pane's
    `pf.accounts` (the lists deduplicated — naming both must not list the
    survivor twice). Missing one of the first three leaves a row paying into
    an account that no longer exists, which reads as money vanishing; missing
    one of the two LISTS is worse — coerceShape filters dangling ids from
    them on the next load, so the pane's net-worth link silently vanishes
    (the Total counts the pot twice) or the dividends row quietly stops
    earning on the absorbed account, and nothing ever says so.
  - It runs **once, under the schema 5 gate in `migrate`** — NOT in
    `coerceShape`, for the same reason schema 3's row classification isn't:
    coerceShape runs on every load and this overwrites something you can set by
    hand, so two accounts you deliberately gave one name would be re-merged the
    moment you split them. From then on the **account editor's rename** does the
    job, at the point where you actually said they were the same, and returns a
    toast naming what moved — a merge that silently swallowed four years of
    balances would be indistinguishable from losing them.
  - Verified against Charlie's real data before shipping (2026-08-13): 17
    accounts to 10, all 191 stored figures preserved by name/month, and **all
    402 computed balances across eight years identical** — including 2027's
    closing total. Re-run that comparison if this is ever touched: the reason it
    matters is that a live year opens on the prior December, so moving a
    December balance onto a live account's id could move the year after it.
- **The household is a way of READING the plan, never an input to it.**
  `state.people` is a top-level list beside `goals` (not in `settings`, which is
  the app-preferences bag) — `{id, name, role: 'adult'|'child', birth?, retireAge?}`.
  Accounts, retirement accounts, goals (`for`) and budget rows (`person`) point
  INTO it by id. `computeYear` knows nothing about any of it and must stay that
  way: per-owner figures are derived at render time by `ownerSubtotals()`, the
  way `computeGoals` derives over `computed.balances`. That is what keeps the
  real-data cross-check passing untouched — if it ever moves after a household
  change, the change is wrong.
  - **A brand-new plan starts with one adult called "Me", and that lives in
    `newPlanState()` — NOT in `blankState()`** (2026-08-22). The split is not
    tidiness. `blankState()` is the base of `Object.assign(blankState(), parsed,
    …)` in every load, import, restore and share path, and the baseline
    `buildSharePayload` diffs against; a person put there is handed to any backup
    that predates the household, and an adult appearing in a plan that had none
    re-keys the 401(k) cards from `undefined` to that id (`limitEarners`), so the
    reader watches their contribution limits come back empty from a restore that
    was meant to be lossless. Only the four genuinely-new-plan sites call
    `newPlanState()`: `load()` with nothing saved, `load()`'s unreadable-JSON
    catch, `startFresh()` and Start again. `tests.html` pins both halves,
    including the old-backup merge. The default carries **no birth month** on
    purpose — every age, retirement year and 18th birthday is derived from it, so
    a guessed one prints a wrong date as the app's own answer.
    It also trims the fresh plan's ACCOUNTS to the two the starter budget uses — Cash
    (the hub) and Savings — and puts both in that person's name. `DEFAULT_ACCOUNTS`
    still carries four, because coerceShape rebuilds all four for a backup saved
    before accounts became a list; the other two simply never appeared anywhere on a
    fresh plan, so they read as furniture at $0.00 beside a "+ Add Account" button
    that is the answer for anyone who wants them back.
  - `birth` is a **`YYYY-MM` month**, guarded like `since`/`until`. Age, the
    retirement year and the month a child turns 18 are DERIVED (`ageAt`,
    `retirementYearOf`, `majorityMonthOf`) — a stored age is wrong within a year.
  - **`'joint'` is a reserved owner value, not a person.** Shared money has no
    birthday and doesn't retire. It shares the id space, so `person.save` must
    push somebody actually called Joint onto `joint-2`.
  - **Migration invents nothing.** Schema 4 rewrites no data at all: no people
    are guessed and no account is stamped with an owner, because "we don't know"
    and "it's shared" are different claims. An absent owner is the honest state
    and renders as "Unassigned".
  - **Subtotals must add up to Total.** Every account the year computes lands in
    exactly one bucket, unassigned included; they use the grid's existing
    `.subtotal` style and take their kind from `sumKind` like every other
    added-up figure. Rendered only when there is more than one bucket.
  - Renaming a person NEVER changes their id, and deleting one leaves what was
    theirs unassigned (with a toast saying how much) rather than deleting it.
  - Editors only touch `owner`/`for`/`person` **when the field was on the form** —
    a dialog that never asked the question must not answer it.
  - **No account `purpose`/`kind` tag.** It was considered and rejected: nothing
    branches on it, the goal carries "this is for college" better (a 529 and a
    taxable account can both fund one), and the filter axis is the owner. Expect
    it to be re-proposed.
  - Savings bonds and custodial handovers are deliberately NOT modelled. A flat
    `rate` cannot describe an EE bond doubling at 20 years or an I-bond resetting
    against CPI, and `until` must never be reused for majority — it drops the
    account out of Total, and a UTMA reaching 21 is still real money.
- **The Comp tab is ONE person's career** (`settings.compPerson`, defaulting to
  the first adult). Do not reshape `side.comp` into a per-person map:
  `sinceLastYear()` asks whether this salary picked up where last year's ended,
  and a household total has no answer, because one of you can change jobs while
  the other doesn't. A second earner's pay is a budget income row tagged
  `person`, which is what `takeHomePay(st, computed, y, personId)` filters on.
- **`limitsFor(year)` must keep its exact one-argument behaviour** — there is a
  test pinning it. `limitsFor(year, personId)` reads `side.limits[year].by[personId]`;
  the flat fields stay the single-earner case AND belong to the comp person until
  they have their own, so naming a household can't empty a calculator already
  filled in. `by` is the one key in that record that isn't money — coerceShape
  must not let `num()` flatten it to 0. The 401(k) limit is per person; the Roth
  MAGI check is per household. **Filing status decides whose income is counted
  and NOTHING else here** — it deliberately sets no threshold, because those move
  every year and a figure shipped here would be quietly wrong within twelve
  months while looking authoritative. (Filing status has a second job since the
  Tax tab arrived: it is the innermost key of a bracket table. Same principle —
  it selects between tables the reader typed, and still sets no figure itself.
  That second job is why Preferences ALWAYS asks it, as of 2026-08-19: it was
  hidden until a household existed, back when the Roth check was its only
  reader, which left anyone using the Tax tab without naming a person stuck on
  Single while the bracket editor told them what they were filed under. The
  half that genuinely needs two people — whose income is counted — guards
  itself where it is computed rather than by hiding the question.)
  **Deleting a limits record clears figures, never neighbours**: a second
  earner's delete touches only their `by` entry, and the comp person's delete
  clears the flat record's own fields while `by` still holds somebody — the
  year record itself only goes when nobody else is left in it. It used to
  delete the whole year on the comp person's card, taking the other earner's
  salary and elections with it.
  **The rule this used to state as "the app has no tax model and must not grow
  one" was two rules wearing one coat, and only one of them was ever the
  point** — see "Tax" below. No shipped FIGURE is the real rule and it is
  unchanged. Tax ARITHMETIC was never the point and was never obeyed: `magiCard`
  has always computed a MAGI, measured it against a phase-out band and rendered
  a verdict. What it does not do is *know* the threshold.
- A row's `role` is `normal` / `transfer` (+ `transferTo`) / `passthrough`
  (+ `transferTo` + `creditTiming`). The old fixed names (midTransfer, zelle,
  charitable…) still arrive from backups and hand-built fixtures, so every
  read goes through `normRole()`. **The pass-through timing is load-bearing**:
  the old `zelle` landed BEFORE its account's growth, `charitable` AFTER it —
  the real-data cross-check pins that, so never "simplify" it away.
- **An overflow row keeps `role: 'normal'`** — the engine keys on
  `cat.rule === 'overflow'`, never a new role, so nothing built on roles ever
  moves its money. Its fields, valid only while the rule is `overflow` and
  DELETED otherwise (the Firestore rule — never `undefined`): `overflowFrom`
  (the watched source), `transferTo` (the destination — the transfer field
  reused, so the account-delete guard and the merge already half-knew it; the
  merge's reference-mover must also move `overflowFrom`, and the delete guard
  refuses on BOTH ends), and exactly one of `goalId` (threshold = that goal's
  `target`, read live) or `threshold` (a typed figure, read STRICTLY via
  `rateOrNone` — `num()` would mint junk into a $0 "sweep everything" claim).
  The optional destination cap is the same pair again — `capGoalId` XOR
  `capAmount`, absent meaning uncapped (an absent cap and a $0 cap are
  different claims, which is why junk deletes rather than zeroes).
  `thresholdAccounts`/`capAccounts` exist ONLY as share-freeze artifacts (a
  goal's account set carried as plain ids): coerceShape filters them to real
  accounts and deletes empty lists, the live goal always wins over them, and
  the row editor deletes both on save — what you saved is what the dialog
  showed.
  coerceShape drops dangling ids on both (the goalId pass runs AFTER goal
  coercion, since goals settle after the years loop) and the row degrades to
  blank, never throws; save forces the Transfers section one-way, like a
  transfer role. Deleting a goal still deletes, but toasts which budget rows
  read its target. **Share links**: a budget-only link carries no goals, so
  `freezeOverflowThresholds` (pure, beside `reseedShareYears`) rewrites the
  payload — `goalId` becomes a plain `threshold` at the sender's target — so
  the recipient's figures are IDENTICAL while goal names never leave; a link
  that does carry goals keeps the live tie. privacy.html needed no change: the
  fields ride inside the one `{json}` string sync already stores, no new
  endpoint, nothing new in kind leaves the browser.
- **The grid's hover text is `data-tip` + `wireGridTip()`, never a `title`.**
  A native title bubble needs the POINTER to cross into the cell: scroll the
  grid sideways under a parked cursor, or re-render after a save, and the cell
  under it was never "entered", so no bubble comes — reported as tooltips
  sometimes not showing, unreproducible on a recording because moving the mouse
  to demonstrate heals it. The app's own tip follows pointermove (first pixel of
  movement recovers it), fills through textContent (text however built), hides
  on grid/page scroll and on click (a dialog is about to open over it), and is
  positioned with the zoom rules — event/viewport in screen px, fixed styles in
  pre-zoom px, divide by `zoomScale`; measure at the ORIGIN first, since a tip
  parked against the right edge is squeezed narrow and a width read there
  wraps every later tip into a sliver. **`cellTip(cell)` is pure and tested, and
  reads as THREE BLOCKS separated by a blank line** (settled 2026-08-17), each
  dropped when it has nothing to say: the FIGURE, the amounts it is made of, and
  the NOTE.
  - **A PHONE HAS NO POINTER, and it used to get one anyway** (fixed 2026-08-26).
    A tap on iOS raises a synthetic `mousemove` and THEN a `click`, so the old
    `mousemove` handler put the tip up and the wrap's own click listener took it
    straight back down — reported as the month view's tooltips showing for a
    split second. It was reported THERE rather than on the grid because a grid
    cell answers a tap by opening the cell editor, which hides the flash behind
    a dialog; the month view's derived lines open nothing and leave the flash on
    its own. Touch has its own contract now: the hover path is `pointermove`
    with `pointerType === 'touch'` returned early (a finger dragging is
    scrolling, not hovering), and a TAP on a line that opens nothing pins the
    tip ABOVE that line — `placeGridTipOver`, off the line's rect, because a
    finger is already covering the thing it tapped — until the next tap or
    scroll. `tipOpensEditor` is the rule for which lines those are
    (`td.cell, .mrow[data-cat], .mrow[data-bal]`, and nothing at all in a shared
    view); a line that DOES open one shows no tip, since the dialog says
    everything the tip would have. The click that a tap raised the tip with is
    the one click that does not hide it (`tipHeldByTouch`). `wireGridTip(box)`
    takes an optional box so the suite can wire a probe and replay the whole iOS
    event sequence — nothing shorter tells the fixed behaviour from the broken
    one, since both put the tip up and only one still has it a click later.
  - **A `title` may only ever be the SECOND way to something** (audited across
    every tab, 2026-08-26). It is the quiet half of the same problem: a native
    title does not flash, it simply never appears on a phone at all — so a title
    is fine on a button whose label already says it, or on a row whose editor
    holds the same words, and is a dead end anywhere else. The audit is a DOM
    walk, not a grep, and worth repeating that way: render each tab and collect
    every `[title]` with no `closest('[data-edit],[data-add],[data-note],'
    + '[data-reveal],td.cell,.mrow[data-cat],.mrow[data-bal],button,a,select,'
    + 'input,summary,[role=button]')`. It found six, each fixed by the route it
    needed rather than by one rule:
    - the year grid's derived **Interest & Dividends** row label became
      `data-tip` — it opens no editor, and the month view's own line has
      answered a tap since the fix above, so both lenses now explain the same
      figure the same way. It sits inside `.gridwrap` already, which is why the
      tip did NOT have to be widened past its two boxes to reach it.
    - **Share**, **Interest left** and **% of salary** took the family's help
      dot: each explains a whole COLUMN, which is the job the dot already has.
    - the **year-total** heading had a dot AND a title saying the same thing.
      The title went. Two explanations on one heading is what "one dot, one
      explanation" exists to stop, and the hover copy was the half a phone could
      never read.
    - both "leaves out what has no exchange rate yet" titles were a second copy
      of a sentence the card's own paragraph already prints, and only when it is
      true. They went; the paragraph stands.
    - "percentages of different salaries don't add up" was the only one of the
      six that nothing on screen was carrying. It is now a clause in the Bonuses
      card's paragraph. **A caveat on a total belongs in the open** — a total
      that leaves something out should admit it without being asked.
  - **A ROW'S NOTE IS THE ROW'S HOVER TEXT** (2026-09-12, in two passes on the
    same day). Five tables hold a note against a row — the summary card,
    Property, What You Owe, a trip's lines, a year of donations — and each drew
    a 📝 beside the name with the words hung on it. The first pass moved those
    words off a native `title` and onto the app's own tip, which fixed the two
    things a title gets wrong here (nothing at all on a phone; gone when a
    `.tablewrap` scrolls sideways under a parked cursor) and left the marker
    as the hover TARGET. That was the remaining fault, and Charles named it:
    *"remove the icon and trigger the tooltip off the whole row like in other
    places."* A 15px emoji is a hard thing to point at, and every other hover
    in this app is a whole cell or a whole line — a grid cell, a month row, a
    balance. So the marker is **gone**, and `rowTip(hint, note)` builds the
    row's `data-tip`: the hint is what the row's title used to say ("Click to
    edit", plus the currency a foreign row reads in), the note is a block of its
    own under it with a blank line between, and a row with nothing to say gets
    no attribute at all. It returns the WHOLE attribute for that last reason.
    - **A row with a tip must not also carry a `title`** — two bubbles over one
      line, a moment apart. That took the native titles off all five rows, and
      off **What You Owe's balance cell**, which is the one cell inside a tipped
      row with something of its own to say ("Stated $X in Jan 2026, paid down to
      here"): it is `rowTip(balTitle, l.note)` now, repeating the note so the
      note reads everywhere along the row rather than everywhere but there.
      A title is still right on a row with NO tip — a goal card, a person, a
      budget row label — which is what the 2026-08-26 audit allows, so the test
      reads the rows that changed rather than grepping the file for `.note`.
    - **A note is often a pasted URL, and a URL is one unbreakable word several
      hundred pixels long.** `#gridTip` had `max-width` and nothing else, so an
      Airbnb share link was drawn straight out of the right-hand side of the
      bubble and the rest of it was simply missing (reported with a screenshot,
      same day). `overflow-wrap: anywhere`, which is what the gathered notes box
      already uses on the same text — `.notelist li > .note-text`.
    - **Nothing changed for a phone, deliberately.** The row is a `[data-edit]`
      row, so `tipOpensEditor` still suppresses a tapped tip and the editor
      answers — it holds the note in a box that can be read without holding a
      finger still.
    - **THE MARK CAME BACK AS THE FAMILY'S NOTE DOT, an hour later.** Taking the
      icon out took the only thing on screen that said WHICH rows are annotated,
      which was flagged at the time and then asked for: *"mark the rows that
      have notes with the same little dot as the budget rows."* So `noteDot(note)`
      writes a 5px `.notedot` span after the row's name, out of **one
      declaration** shared with the month page's row dot — same size, same
      `--accent`, so it is the same dot and not a second one that matches today.
      It is `aria-hidden`: a restatement of what the row's own tip and editor
      already say in words. `rowTip` and `noteDot` are one decision, and there
      is a test that every noted row asks for both.
      - **IT HAS TO BE AN ELEMENT, and that cost an hour.** Written the obvious
        way — `tr.noted > th[scope="row"]::after` — it is GENERATED, reports
        5px of `--accent` to `getComputedStyle`, and paints nothing: every one
        of these rows is a `tr.editrow`, whose name cell already spends its
        `::after` on the hover pencil at `opacity: 0`. Nothing in the cascade
        reads as wrong, and a 14px yellow probe square refused to appear
        either. The suite now checks the dot's **opacity**, not just its
        existence, and compares it against the grid's dot rather than against a
        literal — a scan of the CSS would have passed the broken version.
    - The sample plan gained a **trip-line note and a summary-row note**. The tab
      this was asked about had no hover text to find in the demo at all, and a
      feature the demo cannot reach is one nobody finds.
    - **THEN EVERYWHERE, audited (2026-09-12): "add the dot and tooltip
      everywhere there might be notes."** The list is not the rows somebody
      remembers — it is **every editor carrying `noteField`**, which is nine:
      `category`, `property`, `liability`, `person`, `sumrow`, `goal`,
      `retIncome`, `donation`, `tripItem`, plus a trip line's PARTS (which
      declare theirs inline) and the cell dialog's three (a month, one amount of
      a split month, a stated balance — all three already marked). Four had been
      left behind and each is now the same pair:
      - the **budget grid's row label**, whose long native title (`ruleDesc`, the
        due schedule, "stopped Jan 2027", the note, "— click to edit this row")
        became `rowTip`'s hint with the note as its own block. `catHint(cat)`
        builds the hint as PLAIN text now — `rowTip` escapes the lot, where the
        title `esc`'d each piece into the attribute.
      - the **person row** and the **goal card**, both "Click to edit · note"
        titles. The goal's dot goes after the ✓, not between it and the name:
        the tick is part of what a reached goal is called.
      - the **retirement income row**, which had a mark already — a TYPED `•` in
        a muted span — and its note alone in a title. Neither was the family's.
      - **The month page, twice.** It draws no row label, so a note about the
        ROW had nowhere to appear on the phone lens at all: the section line now
        carries it as `rowTip`'s second block under `cellTip`, and so does the
        **"waiting on the bill" line**, which is the same row and month drawn a
        second time and carried neither the note nor the dot. A bill whose note
        says why it is late was the one line on that page that could not say so.
        The dot there answers for either note — on that page the line IS the row.
      - **The test counts the editors**, not the rows: `noteField` occurrences
        must equal the list of rows asserted to carry both `rowTip` and
        `noteDot`, so a tenth editor with a note and no dot fails the build.
      - **AND THE COUNT ALMOST DIDN'T COUNT.** It was anchored `^ {6}noteField,$`
        and read NINE while the file held ten: `holding`'s `fields` is a
        FUNCTION, so its entry sits two spaces deeper, and the guard written to
        catch a tenth editor sailed straight past the tenth editor arriving an
        hour later. `^\s*noteField,$` now. A count is only a guard if it counts
        the thing and not its whitespace — and the way it was caught is the
        rule: the suite was made to FAIL on purpose (drop `holding` from the
        list, watch it read "expected 9, got 10") before being trusted.
    - **The holdings window got the tenth note (2026-09-12): "add a note field
      to the bottom of the holdings window."** `noteField` LAST in its `fields`
      function, so it is the bottom of the dialog, full width under the four
      boxes and three readouts. Three things it had to touch beyond the spec:
      `save` REBUILDS the row from scratch — the retAcct trap the cost basis
      comment already warns about — so the note is carried across by hand;
      `numHolding` trims it at the boundary (a string or nothing, and only a
      string, or an object from a hand-edited backup reaches the tip as
      "[object Object]"); and Find reaches it in BOTH places a holding lives, a
      portfolio and a retirement account, with the note as the snippet.
      - **A MARK BESIDE A NAME MUST WIDEN ITS COLUMN, NEVER GROW ITS ROW**
        (reported with a screenshot the same day: "fix this double line issue").
        A hand-priced `Cash` holding's name cell carries up to THREE marks — the
        ✎ for a typed price, the note dot, and the edit pencil that appears on
        hover — and at 83px of ticker column a four-letter name plus three of
        them does not fit. The browser broke the line instead of widening the
        column: 35px → 63px, with a lone ✎ sitting under the ticker.
        Three separate break opportunities had to go, and only the third
        actually settled it: the hover pencil's `content: ' ✎'` became
        `'\00a0✎'`, `noteDot` lost its leading space and gained a word joiner
        (`\u2060`), and — the one that worked — `.tablewrap th.tick` is
        `white-space: nowrap`, because **min-content sizing treats an
        inline-block as breakable however many word joiners sit in front of
        it**. A ticker is an identifier, not prose, and that table already
        scrolls inside its wrap; the trip card is the opposite case and its item
        names must keep wrapping.
      - **The test for it had to be made to fail twice.** The first version
        measured the row in the suite's 1280px frame — where the cards are wide,
        the marks fit, and the BROKEN code passed. So did 760px. A layout fault
        needs its squeeze stated rather than hoped for: the test pinches
        `.tablewrap` to 300px, then asserts the row is the same height with the
        marks as without them — and on the unfixed CSS it reads "expected 40,
        got 63", which are the numbers off the screenshot.
      - **The ✎ beside a hand-priced ticker stopped being a `title`.** Once the
        row carries a tip, a title inside it is the app's bubble and the
        browser's a moment later over one row. The glyph stays — it marks
        something the dot does not, a price that was typed rather than fetched —
        and says so through `aria-label`, while its words ("Priced by hand — not
        looked up") became the row tip's hint above the note.
  - **The tip's zone is `#views`, wired once**, rather than a class on the grid's
    scrollport and the month view's wrapper. Five more tables across four tabs
    carry a `data-tip` now, and a per-card class is a thing every table written
    after this one would have to remember. Two consequences worth knowing: the
    `scroll` listener CAPTURES, because a scroll event does not bubble and an
    inner `.tablewrap` reaches the panel only on the way down; and the listeners
    are guarded by `#views.dataset.tipwired`, because the panel outlives the
    render that draws into it. `wireGridTip()` moved from `wireBudget` to
    `wireView` with it — every tab passes through there, and the noted rows are
    on four of them.
  - `tipOpensEditor` widened to `[data-edit], [data-add]` at the same time. Now
    that a `data-tip` can sit on a row label, the rule has to cover every way a
    row opens an editor, not just the budget grid's three: a tip pinned under a
    modal is a tip nobody can read.
  - The figure leads. It is what the pointer was aimed at, so it must not be
    hunted for under a list of six. That is why "Total …" sits ABOVE its amounts
    now rather than under them as a sum being built up — they read as the
    working, not the arithmetic.
  - A split month breaks its amounts out one per line; they were once joined
    with " + ", which a three-check month made unreadable.
  - The note is never joined onto the figure with a "·". It is prose the reader
    wrote and is routinely several lines of it — a list of what made the month
    up — so hanging its first line off the end of "-$7,900.00 · your estimate"
    ran the amount, the kind and the first item together as one sentence and
    left the rest dangling under them.
  With no amounts to break out, the note follows the figure directly: one blank
  line, and no gap where a breakdown would have been. Every FIGURE cell carries a data-tip (category, subtotal, owner,
  balance, Total, paycheck, year-total); the row-label `th`s keep native titles
  — theirs is click-affordance prose, not data.
  **An ACCOUNT's cell reads through `balanceTip(st, c, yr, a, m)`** — pure and
  tested like `cellTip`, the balance then what the month EARNED on it. Interest
  and dividends are the two figures that move a balance with no budget row
  saying so, and reading either meant opening the cell editor. Three rules it
  keeps, all of them the house's: **a line only appears when there is something
  to say** (a month that earned nothing is quiet, rather than printing $0.00
  twice on every account with no rate), the **exception being a figure typed
  over the computed one** — a stated $0.00 is a claim somebody made, and it is
  marked the way a stated balance is; and **where the money LANDED is named
  whenever it isn't this account**, since earnings paid elsewhere are the
  likeliest reason a balance didn't move by what it earned.
  **It reads from BOTH ends**, and `receivedInto(st, c, a, m)` is the ONE
  reader for the second — the balance tooltip renders it as "Paid in $102.01
  from Brokerage", one line per account that swept something in, and the cell
  editor says the same thing as a sentence. Two answers to "who paid this in"
  that could disagree is exactly the drift `kindTotals` exists to prevent, so
  neither may re-derive it. It walks the other accounts' `creditTo`/`divTo`
  rather than being handed a map. Without it a hub balance jumps with nothing
  on the tab explaining why, which is the same question the sending lines
  answer from the other side. A source's interest and dividend are ONE figure
  on purpose: the question at this end is where the money came from, and how
  the sender split it is a fact about the sender, said in full on its own cell.
  It mirrors `payInto` rather than assuming — earnings destined for an account
  that isn't running yet stay with the account that earned them, and having a
  balance to hover or edit is the proof the destination is running, since only
  a running account has one.
  **The balance branch carries `⚙ Account settings`**, the mirror of the
  category branch's `⚙ Row settings` — same place in the dialog, same shape of
  edit (the month's figure here, the thing's own rules there). It opens
  `EDITORS.account` through `openRowEditor('account', { bal: id })`, the same
  dataset the account row's LABEL carries, so the two ways in cannot drift. It
  closes the cell dialog first: two open `<dialog>`s stack, and the second's
  Cancel would drop the reader onto a stale copy of the first. Hidden when the
  id names no account — a hand-edited backup can leave a cell behind, and a
  settings button that opens nothing is worse than none.
  **The received figure is deliberately NOT editable in the dialog** — it
  belongs to the account that sent it, and the sentence says so out loud
  ("correct that where it was earned, not here") rather than leaving a reader
  hunting for a box. That is also why the dividend box is labelled **"Dividend
  this month", not "Dividend paid in"**: the two boxes correct what THIS
  account earned while the line above them describes what came IN, and the two
  directions must not share a word.
  **The YEAR-TOTAL column of an account row is its CLOSING balance, never a
  sum** (`closingOf` in gridCard, `balanceYearTip` for the hover, and the same
  rule in `gridToCsv` so the export can't disagree with the screen). Twelve
  monthly balances added together is the same money counted twelve times — a
  meaningless figure in the column a reader trusts most, which is why the
  column sat empty for these rows. It is the last month of THIS calendar year
  that states a balance, so a pinned year recorded through October closes in
  October rather than reading blank. The tooltip says which figure it is and
  at which month — that sentence is what stops the column header ("2026 total")
  reading as a promise it doesn't keep here, and `HELP.rowTotal` carries the
  same exception. Under it ride the YEAR's interest and dividends through
  `earningsOver` (which reads `receivedInto` rather than re-deriving arrivals),
  because "what did this account make me?" is the question the column can
  honestly answer and the monthly tips only answer a twelfth at a time.
  **The Total row drops the arrivals deliberately**: a sweep between two of the
  reader's own accounts is already inside that figure, and naming it there
  would read as money arriving from outside the plan. An owner subtotal shows
  its closing figure alone — what each account earned is on its own row.
  A SUMMARY year has no accounts, so its maps are empty and the extra lines
  fall away with no branch. A PINNED year states its earnings instead of
  computing them, which is why the two earning lines live in
  **`earningLines(st, c, yr, a, m)`** rather than inside `balanceTip`: a past
  year can state what a month EARNED without stating what it HELD, so the blank
  cell's tooltip needs the same two lines. That cell still reads '·' — hovering
  is how every other detail on this grid is found, and a glyph invented for this
  one case is a symbol the reader has to learn.
  Keep it in step with the cell editor's `rateLine`, which answers the same
  question from the account's rates in a live year and, in a past one, says
  instead what the two boxes below it do.
- The month header is pinned by `pinGridHeader()`, not by CSS: `.gridwrap`
  scrolls sideways, which makes it the sticky scroll container, and giving it a
  vertical scroll of its own would put a second scrollbar on screen. The header
  cells (not `<thead>` — a transformed ancestor would break the sticky label
  column inside it) are translated down as the PAGE scrolls, straight off the
  scroll event, because rAF is starved in a background tab.
- Balance chain per month, per account: `base = prior − transfersOut +
  preCredits`; `interest = base × rate/12` (or `yr.balAdjust[bid|m].interest`)
  credited to `creditTo`; then `+ postCredits`, `+ all flows` for the hub,
  `+ balAdjust.dividend`, and **± the overflow sweeps** (below). At the
  defaults this reduces exactly to the old four formulas — there's a test that
  pins it. `overrides` pin a month outright; later months chain from the pin.
- **Overflow sweep rows (`rule: 'overflow'`) resolve INSIDE the balance phase,
  after interest and credit routing — never in `RULES`**, whose entry is a
  stub returning null, because the amount is whatever the SOURCE account would
  end this month holding above a threshold, and that figure doesn't exist
  until phase 2 has run. `overflowOrder(categories)` (pure, tested) walks
  Kahn's algorithm over `overflowFrom → transferTo` edges so a sweep's arrival
  is seen by any row watching the account it lands in — chaining in one month
  — with list order the tie-break for rows sharing a source; a CYCLE is
  refused deterministically (every row in or fed only from it stays blank; the
  cell editor names the fix) rather than iterated. Rules that must hold:
  - **One mechanism, hub included.** Overflow rows are SKIPPED in the phase-2
    partition loop — never `hubFlow`, never `transfersOut`, stored cells
    included — and move money through the month-local `sweepIn`/`sweepOut`
    maps only. The hub's interest base already excludes `hubFlow`, so this is
    arithmetically identical for a hub source, and it means the engine,
    `internalRows`, the tips and the tests reason about one thing.
  - **Post-interest on both ends**: the source keeps its full month of growth
    (the sweep is exactly the excess after it — the account lands ON the
    threshold to the cent), and the money arrives at the destination at month
    end, earning nothing there until the month after.
  - **The optional DESTINATION CAP** (`capGoalId` XOR `capAmount`, the
    threshold pair's twin) clamps the sweep to
    `max(0, cap − endOf(destination))` — Charlie's real shape: two rows both
    drawing from the hub, the first filling Mid-term up to Renovations, the
    row below taking the remainder to Long-term. Rows sharing a source
    resolve in ROW order, each seeing the source already drained. The room is
    measured against the destination's own end-of-month figure, interest
    included, so a full account KEEPS its growth — the cap stops money going
    in, it never sweeps money out — and one that dipped refills before
    anything flows past it. Absent cap = uncapped; a dangling cap goal drops
    to uncapped (coerceShape), and `freezeOverflowThresholds` freezes it like
    the threshold, or an unfrozen cap would sweep past the goal on the
    recipient's copy.
  - **Under threshold → BLANK (`missing`), never $0** — the dividends rule's
    discipline; the resolved cell is written back into `cells` with kind
    `auto` so the grid shows it and "Mark month entered" materialises it, and
    a stored cell beats the rule and moves the stored amount the same way.
  - **Both ends must be `running`** (the `payInto` guard) or the month stays
    blank; the threshold is a goal's target read live (`goalId`) or the row's
    own `threshold`, and a missing/dangling one is blank, never zero.
  - **A goal that names several accounts is measured across the LOT** —
    `overflowMeasure(cat, goals)` (pure, tested) resolves what a row's
    threshold and cap actually watch: the goal's account set when it has one,
    else the row's own end; `thresholdAccounts`/`capAccounts` are the frozen
    lists a share link writes so a recipient measures the same pot. Two
    convergence guards, enforced in the engine and explained in the cell
    editor: the SOURCE must be inside the threshold's measured set and the
    DESTINATION outside it (else the sweep could run for ever and never land
    the pot on its target — blank, deterministically); mirrored for the cap
    (destination in, source out). Ordering edges come from the source and the
    THRESHOLD measure only — **the cap's set is deliberately not an ordering
    input**: a cap is a stopping condition checked in ROW order (the list is
    the reader's transfer priority), and ordering on it would run a catch-all
    before the capped row above it whenever the catch-all's destination sits
    inside the cap's pot. A row below can therefore still pour into a pot a
    row above capped against; the cap bound when its own row ran.
  - **Zero overflow rows must compute bit-identical results to before the
    feature existed** — pinned by 'a sweep that never triggers changes nothing
    at all' plus the untouched engine groups and the real-data cross-check.
  Sign convention: negative = money leaving the source, the transfer-row
  convention; source and destination cancel, so Total never moves. The
  receiving end reads through `sweepArrivals` (pure) — deliberately NOT folded
  into `receivedInto`, which is the one reader for EARNINGS arrivals; a sweep
  has a visible budget row and "Paid in" would be the wrong claim over it.
- **The note dot is `hasNote(cell)`** — the cell's own note OR a note on any of
  its split amounts. Asking only about `cell.note` meant a month annotated
  solely on one of its amounts drew no dot and said nothing on hover, leaving
  the note reachable only by opening that cell. The tooltip breaks the amounts
  out whenever there is more than one OR a single one carries a note. A stated
  balance's note earns the dot the same way.
- A cell may carry `parts: [{v, kind, note?}]`. Its `v` stays the sum and its
  `kind` is derived (all-actual, all-manual, or `mixed`), so the engine,
  subtotals, rollover and the charts never have to know about parts.
- **A per-check row's future months OPEN as their checks** — `paycheckParts(cat,
  n, future)` returns one part per payday, prefilled at `perCheck`, with a
  fractional count's remainder as a part of its own so the split always adds up
  to the estimate (there's a test on that invariant). It is a prefill, not
  stored data: nothing is written until Save, same as the single Amount box.
  Returns null — leaving the plain one-amount view — for any other rule, for
  `perCheck: 0` (the existing warning says more than a column of $0 rows would),
  for an entered month, and for a month with no paydays. `cellSplitBtn` restores
  the same breakdown, but only while the total still equals the rule's estimate,
  so re-splitting can't overwrite a figure typed over it. The disabled Amount
  box now tracks the parts (`partsTotal`) instead of sitting on the total the
  split opened with. Note `parseMoney`, NOT `parseFloat`, when reading that box:
  it holds a formatted figure and parseFloat reads "$1,800.00" as nothing.
- "Mark month entered" **materialises** that month's autos into stored
  actuals (the app's overtyping-in-Numbers); re-opening moves the marker back
  and keeps the numbers. Rollover (`rolloverYear`) copies categories+rules,
  keeps overlap manuals, seeds from computed December, and never touches the
  old year.
- **Goals name the accounts they read.** `goal.accounts` is a list of account
  ids, `goal.count` is `capped` / `all` (how far the bar runs), and
  `goal.overflowOf` — any goal, independent of `count` since 2026-09-05 — names
  the goal paid first. The four fixed sources (cashBank, midCapped, midOverflow,
  long) migrate once into that shape. An id that no longer exists contributes
  nothing rather than breaking the goal — splitting one account into several is
  normal, and the goal has to keep working while you repoint it.
- **The goal's account list is the one checkset with a SELECT ALL button, and
  it does not offer an account closed by now** (2026-09-07). Two asks, one
  window, and each is the other's reason for mattering.
  - **`selectAll` is a field flag on the `checks` type, opt-in and read by
    `buildFields`** — the `applyFieldSpans` bargain inverted, deliberately: an
    automatic button on every checkset would put one under "Months it falls
    in", where a single press fills in a schedule nobody typed. ONE button
    whose word says what pressing it will DO next (the Show/Hide rule), so
    neither end of the range leaves a dead control; a delegated `change`
    listener moves the word when the last box is ticked by hand. It edits the
    FORM, like `link` and the action buttons — nothing commits until Save.
    **`align-self: flex-start` is load-bearing**: `.grid-fields > div` is a
    flex column with no `align-items`, so a bare button stretches to the cell,
    and this cell is `wide` — it drew a button the width of the dialog.
    `.field-row`'s `flex: none` gets away without it because that row sets
    `align-items` itself.
  - **The filter is `a.until && a.until <= thisMonth()`, NOT the transfer
    target's bare `!a.until`.** Those two dropdowns choose where money will go
    in future, which is nowhere for an account with an end date; this list is
    read at THIS month, and an account closing later this year still holds
    money the goal is counting. Hiding that one would drop a real figure.
  - **There is no "a goal already naming one keeps it" exemption**, which is
    the other difference from the dropdowns: this list writes back what it
    showed, so an exemption would put the closed account straight back on the
    page it was asked to leave. `save` reads the dropped ids off the STORED
    record before `Object.assign` overwrites it and NAMES them — no figure
    moves (a closed account has no balance after `until`; `computeYear` drops
    it from `running`), but a claim the reader made is being withdrawn, which
    is the 2026-09-02 standard's case. Appended to `said`, never assigned over
    it: the branches above own that variable for a claim they REFUSED.
  - **The closed-account half is pinned as SOURCE, and that is a constraint
    rather than a preference.** Both halves live inside the editor's spec,
    built at open time; and the live path would need a closed account in
    state, which on this origin means writing over the real plan through the
    frame's shared `fin-state` — the ambient-state trap from the other
    direction. The BUTTON is driven through the real dialog off the sample.
- **Goals queue behind each other, and `goalNeed` / `goalClaim` are the ONE
  arithmetic for it** (2026-09-05, beside `computeGoals`; pure, in the hooks).
  `count` used to be three-way — `overflow` meant "all of it above what
  `overflowOf` claims", always uncapped — so a goal queued behind another could
  never stop at its own target, and every reader took the predecessor's bare
  `target` one level deep. Charles's three goals on one account (Emergencies →
  Renovations → New Car) showed both faults: no capped option for the second,
  and a sweep tied to the third starting at $50k instead of near $120k.
  - `goalNeed(goal, goals, bal)` = target + `goalClaim(pred, goal.accounts)`;
    `goalClaim(pred, accounts)` = max(0, need(pred) − what pred holds in accounts
    OUTSIDE `accounts`). **The shortfall rule is Charles's own decision**: an
    emergency fund counting cash and five bank accounts claims from cash only
    what the bank accounts don't cover, so the goals PARTITION the money.
    Where pred's accounts sit inside the set it reduces to the old arithmetic.
  - **A claim is always by target, whatever pred's `count`** — "all of it" says
    how far pred's own bar runs, never what it takes from the goals behind it.
  - **A GOAL CAN ONLY CLAIM OUT OF ACCOUNTS IT COUNTS** (2026-09-07). Reported:
    an account unticked from an earlier goal and left ticked on a later one,
    and the later goal read $0. The shortfall rule measures what pred holds
    OUTSIDE the successor's set — so the moment pred stops counting the shared
    account, every dollar it holds is "elsewhere", its whole unmet target
    becomes the claim, and it is levied against an account pred does not name
    and cannot reach. On Charles's own plan, moving the first goal off the
    shared account left the second reading a fraction of a balance sitting in an
    account nothing ahead of it could touch (the figures are not recorded here —
    this repo is public). `goalClaim` returns 0 unless
    pred's accounts and the successor's share one.
    - **The test is STRUCTURAL, never a balance, and that is not style.** The
      same claim is the threshold a sweep row starts at and the figure a
      destination cap fills to; a threshold that moved with the balances the
      sweep is computing would be circular. It sits ABOVE the `goalNeed` call
      for the same reason, and a test pins both the shape and the order.
    - **SUPERSEDED by the 2026-09-07 audit's fix 4 (foot of this file): the
      claim walks the WHOLE queue now, the way `goalRemaining` does. The
      paragraph below is kept for the reasoning — its fear was real under the
      set-difference formula and cannot arise under the ordered draw.**
    - **It asks PRED ALONE, not `claimAccounts`, and the chain was weighed.**
      With three queued and a middle goal sharing nothing with the last,
      testing the whole chain lets the MIDDLE goal's own shortfall through on
      the strength of the FIRST goal's overlap — a claim by a goal that still
      cannot reach the account, which is this fault in a hat. Pred alone can
      only ever claim too little. **The cost is real and is written down
      rather than papered over**: that queue drops the first goal's genuine
      claim on an account they do share. A one-level claim cannot express a
      three-way partition, and inventing a number for it is what this fixes.
    - **Nothing moves where the queue meets on an account** — sharing one is
      enough, and from there the arithmetic is untouched. Verified against the
      real plan: with all three goals on one account the tiles read the same
      before and after, and the real-data cross-check passes.
  - **THE GOALS AHEAD DRAW, ACCOUNT BY ACCOUNT, IN THE READER'S ORDER
    (2026-09-07, asked for — and it SUPERSEDES the inferred shortfall rule
    above).** Charles: *"i want the goals to take the order into account or
    let me set the order manually … there's plenty of other money to satisfy
    emergencies without having to touch long-term savings."* The lump claim
    could not say which account it came out of, so a fund sitting on plenty of
    cash still swallowed the Long-term Savings under it.
    - **`goalChain` / `goalDrawOrder` / `goalRemaining`** (pure, hooked). A
      goal ahead takes up to its own TARGET, walking its accounts in
      `accountsOf(st)` order — the Household list, which is draggable, so the
      order is stated rather than inferred. `computeGoals` reads `remaining`
      and sets `claimed = held − remaining`, so **the tile adds up**; the
      brief `mine` field and the ", out of the accounts they share" clause
      were the lump claim apologising for exceeding its own subtrahend and are
      both gone.
    - **`goalClaim` IS ORDER-AWARE TOO, and it had to be.** `computeGoals`
      alone would have left a sweep tied to a goal stopping where the engine
      thought the goal was full while the tile said otherwise — the
      "tile agrees with the grid" test caught exactly that. It now walks
      pred's accounts in the same order, treating an account the successor
      counts as BOTTOMLESS (the question is how much must be there, not how
      much is today), and the claim is what lands on those. **It reduces to
      the old shortfall rule exactly when the accounts to spend first are
      listed above the shared one** — which is now how the rule is stated.
    - **`order` is a 4th argument, before `seen`**, so the pinned three-argument
      calls still work (the `limitsFor` discipline); it defaults to the goal's
      own `accounts` order. Every real caller passes the list: the engine
      (`acctOrder` in `computeYearWith`), `computeGoals`, and
      `freezeOverflowThresholds` — **the SENDER's order travels with a frozen
      threshold**, or the recipient gets a figure the sender's engine never
      computed.
    - **`goalNeed` is still one figure over the whole set and is NOT bounded by
      what a pot holds today** — it is the sweep threshold, and a threshold
      worked out from the accounts being filled would rise as the sweep fills
      them. The tile's `claimed` (money actually taken) and `need` (what must
      be there) answer different questions and are both right; at the point a
      goal is full they agree, which is what the sweep tests pin.
    - **This CHANGES figures for a plan whose queue meets on a shared account
      listed above the goal's other accounts** — four suite tests had to state
      an order to keep their old answers, and each now tests both orders. On
      Charles's plan the four tiles read what he asked for (figures not
      recorded here — this repo is public).
    - **A per-GOAL order was considered and not built.** One list for the plan
      is what he asked for ("or let me set the order manually" — the Household
      list already is manual), and a second ordering UI inside every goal is a
      bigger thing to get wrong. Expect it to be asked for if two goals ever
      want opposite priorities.
    - **SUPERSEDED, kept for the reasoning:** the note below describes the
      shared-pot split that shipped an hour earlier the same day. It was the
      right diagnosis of the wrong layer — the money never needed splitting
      once the goals ahead stopped taking it.
    - **AND THE CLAIM COMES OUT OF THE SHARED POT, NOT OFF THE WHOLE GOAL**
      (2026-09-07, the same fault one step along, reported the same day).
      `computeGoals` subtracted `claimed` from everything the goal held,
      including accounts NO goal ahead of it counts. Retire Early — counting
      Long-term Savings on top of the six accounts the three goals ahead of it
      share — read $0.00 with a five-figure balance sitting in Long-term that nothing
      else had a claim on. `saved` is now `mine + max(0, shared − claimed)`,
      where `shared` is the goal's balances in `claimAccounts(g, goals)` and
      `mine` is the rest. `mine` is 0 for the ordinary queue on one account,
      so that case is byte-for-byte the subtraction it always was.
      - **ONLY THE TILE SPLITS.** `goalNeed` stays one number over the goal's
        whole set, because it is also the sweep threshold and the destination
        cap: bounding it by what a pot holds today would make the threshold
        RISE as the sweep fills the very account it measures. The gap the pace
        check divides is still `need − held` for the same reason — money that
        ARRIVES lands in the swept accounts, where the goals ahead are waiting
        for it. The consequence is that `saved + gap ≠ target` for a queued
        goal, which was already true and is deliberate.
      - **The FOOT had to say so or the tile cannot be added up**: it held
        several times what it showed as saved, under a claim larger than both. `mine > 0` appends
        ", out of the accounts they share"; the ordinary queue's sentence is
        untouched, and `HELP.goalClaims` carries the same rule in words.
    - **A later goal may still read $0 for an honest reason**, and the two
      look identical on the tile: on that plan, unticking Cash Mgmt from
      the first goal lifts the second to the account's whole balance and leaves
      the third at $0, because the second is directly ahead of it on the same
      account and its target is larger than that balance. Check WHICH goal is doing the claiming
      before calling a $0 wrong — the tile's foot names it.
  - **Four readers, one function**: `computeGoals` (the tile's `saved`, plus
    `claimed`/`claimedBy` so the foot says why a goal reads low), the engine's
    sweep THRESHOLD and destination CAP (read at the month's `endOf` figures,
    since a claim can depend on balances held elsewhere), and
    `freezeOverflowThresholds`, which now takes `bal` and freezes a budget-only
    link at the sender's figure TODAY. A `goalId` naming a goal with nobody
    ahead of it needs exactly its target, so a plan with no queued goal
    computes what it always did.
  - **No schema bump**: `coerceShape` normalises a stored `overflow` to `all`
    with its `overflowOf` kept (same figure, spelled the new way), drops a
    dangling or self-pointing `overflowOf`, and breaks a loop by deleting the
    link on the first goal in list order whose chain comes back to it. The
    pure pair also terminates on a loop the boundary never saw.
  - **`SHARE_PAYLOAD_V` went to 2**: a v1 build would read `capped` +
    `overflowOf` as a plain capped goal and draw the claim away.
  - The sample carries `kitchen` queued behind `roof` on Mid-term, so the
    "after $X claimed first by" foot is in the demo.
  - **A target can be `targetMonths` of expenses** (same day). Derived, never
    stored: `goalTargetOf`/`resolveGoals` fill `target` in, and `computeYear`
    is now a WRAPPER over `computeYearWith(st, y, prior, goals)` that runs the
    year TWICE when any goal is on months — once with those goals at $0 to
    learn the year's expense total (the loop resolves categories and balances
    month by month, so January's sweep runs before December's rent exists;
    expense cells never read a balance, so pass one's total is exact), then
    with every target resolved. No months goal ⇒ one pass with `st.goals`
    itself, pinned bit-identical. The computed year carries `goals` and
    `monthlySpend`, and **every reader takes `c.goals`** — computeGoals, the
    sweep step, the share freeze (`C[live].goals`), `liveGoals()` for the
    sweep-row editor's labels and `ruleDesc` — because on `state.goals` a
    months goal is $0. Each year resolves from ITS OWN expenses (clock-free;
    a year built ahead from its projection); the Progress tab reads the live
    year's. `coerceShape` reads months strictly and deletes `target` when
    they are set. `SHARE_PAYLOAD_V` → 3. The sample's emergency fund is
    `targetMonths: 6` — it was named "six months" already.
  - **`goalPace` is the pace check** (same day). gap = `goalNeed − held`, so a
    queued goal counts the goals ahead of it; `monthlyReq` divides THAT gap, at
    `cur`. `renderGoals` reads `aheadMonths`/`eta` off the goal and no longer
    touches `eoyCash` (the long-run chart still does). Total liquidity was the
    rate before and flattered every cash goal with brokerage growth; New Car
    read "4 yr 7 mo ahead" with Renovations still unfilled ahead of it. An
    account that is not growing says so rather than dating the goal.
  - **It WALKS the built years before it extrapolates** (2026-09-11, Charlie:
    "this pill ignores projected years and only considers the current year's
    growth"). It took a context object that day — `{need, held, cur, computed,
    keys, priorC, years, goals, order}` — because it now needs the whole span.
    `keys` is the live year plus every grid year after it, the SAME span
    `goalChartPoints` draws from: the card was printing one future in words and
    drawing another in the curve beside it, tooltip and all. Step 1 asks
    `goalNeed − held ≤ 0` at each month from `cur` to the end of the last built
    year, off that month's own balances — a goal the plan reaches is answered
    EXACTLY, `etaFrom: 'projected'`. Step 2, only past that end, divides the gap
    AS IT STANDS THERE by the LAST built year's rate (`paceMo`, `paceYear`),
    `etaFrom: 'extrapolated'`.
    Three things that are easy to get wrong here:
    (1) **the gap must be NEED-less-held throughout, never the goal's own
    share** — a queued goal's share is flat at zero until the goal in front
    fills, so extrapolating that says "never" for every goal with a predecessor
    still filling, while the pot it waits on is plainly still growing;
    (2) **the months of the walk are counted once** — the old arithmetic
    divided today's gap by a monthly rate from January, which double-counted
    every month whose growth the plan had already stated (three fixture ETAs
    moved on this alone, all later, all correct);
    (3) **`etaFrom` reaches the sentence.** "growing $X/mo this year, so it
    lands about …" describes a division that never happened for a projected
    answer, and `paceWhen(g)` exists so no sentence calls 2027 "this year" —
    same discipline as `PAYCHECK_SOURCE_TIP`. With nothing built ahead,
    `paceYear` IS the live year and every figure is what it always was.
- **`accountShowsInYear(a, yr, c, months, accounts)` decides whether an account
  earns a ROW in a live year** — pure and pinned, and shared with the cell
  editor so the grid and the button that empties a cell cannot disagree about
  whether a row is about to vanish. A Start-fresh budget has no transfers,
  seeds or pins for the accounts beside the hub, and those would sit at $0 for
  ever, so they are hidden until something feeds them.
  **The last test — "it holds money" — was missing until 2026-08-17**, reported
  as "I hit back to estimate and the whole line disappeared". Every other test
  asks whether something POINTS AT the account (a seed, a pin, an adjustment, a
  transfer row, an overflow end, another account's `creditTo`); none noticed a
  balance that had simply carried in, so reverting a stated balance could take
  the row away while the account still had a figure to show.
  **And when the row does legitimately go, the toast says so** (`balRowGoneNote`,
  on both Revert and Clear): emptying the last figure an account had takes its
  row off the grid, and a row vanishing from under the cursor reads as data loss
  — the donation editor's "Moved to 2025" discipline. It is measured AFTER the
  render off the same predicate the grid just used, so the message can never
  claim a disappearance the grid didn't perform.
- **A year can be built before it arrives.** `yearStarted(st, y, today)` is
  derived, never stored: a grid year has begun once today reaches its own
  first month, or once the year before it is entered through December.
  `latestGridYear()` / `startedGridYears()` skip a year that hasn't begun, so
  Progress, Retirement and Comp carry on reading the current year while
  the Budget tab can show next year's projections. `newestGridYear()` includes
  it — that's what the year picker and the Build button use.
- **A balance is an `actual` once its month is ENTERED, never because the date
  has passed.** `computeYear` takes no `today` at all now — what a year computes
  depends on what you have filled in, not on what day it is. The current month
  is part-lived and its category cells are still estimates, so a balance chained
  off them is one too; marking the month entered materialises those cells, which
  is precisely when it stops being a guess. The Accounts **Total** row renders
  `c-${kind}` like the rows it adds up — it used to render no kind at all, so
  the headline figure looked like fact while every account above it said
  otherwise.
- **Every added-up figure says what it is made of**, through one pure function,
  `sumKind(kinds)`: the section subtotals across a month, their year totals, and
  the year-total column down each row — the last being the one that really mixes
  (months entered, then months projected), and the one that was silent about it.
  `missing` is IGNORED, never counted: a blank must not drag a column of real
  figures into looking part-estimated, and all-blank has nothing to describe.
  Anything settled beside anything estimated is `mixed` (the dashed mark split
  months already use, and a `mixed` cell carries its own actual up); `manual`
  and `auto` together are just `auto` — they disagree about who guessed, not
  about whether. `partsKind` is the same question one level down and stays
  separate. All four marks are LINE STYLES already in the grid's legend, so
  nothing here adds a colour.
- A month's opening balance comes from last month, else the PRIOR YEAR's same
  month if that year computed one, else the year's own seed. That ordering is
  what keeps a year built early tracking the current year's projection instead
  of freezing at whatever it was seeded with.
- Prior years: `model: 'pinned'` grids and `kind: 'summary'` years. A pinned
  grid has **no balance chain** — it STATES its balances, straight out of
  `yr.overrides`, kind `pinned`, no interest and no carry-forward, and it draws
  only the accounts that actually have a figure in it (the live year's
  `activeBal` rules don't apply to history: the hub wasn't necessarily the hub
  in 2020). Those balances used to be budget ROWS flagged `isBalance`, editable
  as budget lines and invisible to everything that reads accounts; `coerceShape`
  converts them once — one account per distinct row NAME, folding into an
  existing account where the slug already matches, cells moved to `overrides`,
  rows deleted so it can't run twice.
- **A summary year's rows are classified once, by `migrate`, not `coerceShape`.**
  The old bi-weekly sheets imported with almost every row flagged `isBalance`,
  because the importer decides that by "the row's total isn't the sum of its
  months" — impossible on a sheet whose columns were never months. Nine years
  drew NO bars at all on money in vs out, and every row sat under "Balances &
  derived rows". `summaryRowIsFlow(items)` reads the shape those sheets have: a
  closing block of balances and derived totals at the END, with an income line
  allowed to sit inside it without ending it; each balance label may be claimed
  ONCE, so a second "Savings" reading backwards is money moved into savings and
  ends the block; anything called "Total …" is a closing figure (prefix, not an
  exact name — renaming "Monthly" to "Total Cash" otherwise doubled the year);
  a derived total is never a flow wherever it sits. Validated against the
  sheets' own arithmetic: 2011's flows net to its stated end-of-year figure to
  the cent, 2012's to its closing Checking. It lives in **`migrate` under a
  schema gate (schema 3)** — not coerceShape — precisely because it overwrites
  a flag you can set by hand in the row editor, and re-running it every load
  would undo your corrections.
- **Money in vs money out counts what the accounts EARNED**, not just what the
  budget rows moved. `yearFlows(yr, computed, y)` adds `computed.interest` and
  `computed.dividend` to money in (a negative one counts as money out, same as
  a cell) — it used to read category cells only, so the interest that makes
  total liquidity outrun the budget was invisible, thousands a year and growing
  with the balances. A PINNED year adds nothing: its balances are stated, so
  what they earned is already inside them. It takes its year and computed year
  as arguments rather than reaching for globals, so the tests can pin it.
  **A fourth argument leaves INTERNAL transfers out** — `ui.flowNoTransfers`,
  the card's own checkbox — and the three-argument behaviour is untouched and
  still pinned, the `limitsFor` arrangement. It exists because those bars are
  routinely misread as income and spend: Charlie's 2026 read thousands high
  on both bars until his own sweeps came out — the sweep into savings and the
  part of it that came back were both in there.
  - **`internalRows(yr)` is the ONE test for "is this row internal?"**, read by
    the bars and by the note under them; two answers would put a chart and its
    own caption at odds. It needs **BOTH the Transfers SECTION and an internal
    ROLE** (`transfer`/`passthrough` with a `transferTo`), and each half rules
    out a real row the other gets wrong:
    - **the section**, because that is the reader's own statement of what the
      money IS, and the role under it is only plumbing. Charlie's DAF row is
      filed as an Expense and behaves as a pass-through into Long-term; the
      Zelle and Venmo rows are the same shape. Reading the role alone took a
      real chunk of 2026 spending off his money-out bar — and contradicted a
      call `coerceShape` had already made, since the legacy `charitable` role
      is deliberately NOT among the roles it files under Transfers while
      `zelle` is. He reported it as "I have it set as an expense, why is it a
      transfer?", which is the right question.
    - **the role**, because a Transfers-section row may behave as ordinary Cash
      money when the far side isn't tracked (a Roth IRA contribution). That
      money really left, and dropping it would understate money out by exactly
      what left.
    An absent section falls to `expense`, as renderBudget and yearSpending read
    it, so a pre-sections plan never loses a row silently; coerceShape files
    the legacy transfer roles under Transfers on the way in, which is what
    keeps an imported plan's real sweeps recognised. (`yearSpending` reads
    sections ALONE for its own reason: it must equal the Budget tab's Expenses
    total.)
  - **Interest and dividends are not transfers** and count in both settings.
  - **`flowTransferNote` asks each year whether it has any internal row**, and
    NOT whether it is a summary. That difference was found in the real data:
    the pinned 2020–2025 grids carry forty-odd categories each and not one has
    a transfer role, because the import never recorded which rows were
    transfers. A note naming only the summary years would have left six grid
    years silently unchanged beside a corrected 2026 — and a flat 2024 beside a
    corrected 2026 reads as a fact about 2024.
  - The switch lives in **`ui`**, with the folded boxes and the tab order: it
    describes how you like to READ the plan, so it syncs and follows to the
    phone, and `ui` is the branch a share link trims to three keys. NOT a
    `setting` — those travel in full, and how somebody else likes their chart is
    not something to ship them. Stored ABSENT rather than false when off (both
    in `coerceShape` and at the point of writing), so an untouched plan's `ui`
    is the three keys it has always been. Toggling re-renders the whole view
    rather than rebuilding the one chart — the card's opening sentence and the
    note both change with it — and hands focus back to the fresh checkbox,
    the trap the tab bar and year strip hit before it.
- **`until` closes an account**, the mirror of `since`. Set only on accounts
  built out of history, to the last month ANY year states for that name. Without
  it a bank you left in 2021 keeps its closing balance and rides forward for
  ever, because a live year opens each account on the prior December and history
  is all prior Decembers — it silently inflated Total, which is exactly what the
  real-data cross-check caught. Like `since` it is a fact about the data and has
  no editor field. Closed accounts are also left out of the transfer-target
  dropdown (a row already pointing at one keeps it). The live year is always the newest grid
  that has begun.
  `gridToSummary()` folds a pinned grid into totals — every category is a flow
  now that the old balance rows are accounts, and each account with a stated
  balance keeps its LAST stated month as a balance row (December wherever
  December was recorded), so a folded year shows the same end-of-year
  balances the imported summaries always had. **Every row it writes states the
  id of what it was folded from** — see "A folded row says which row it IS"
  below. `rulesNeedingYear()` warns when
  the next year has `samemonth`/`avglastyear` rows that read the year being
  folded. `migrate_local_data.py` only ever does the one-off strip of
  hand-typed next-year months from the live grid — folding a year is a
  deliberate, per-year click, never something a script does behind your back.
  **IT IS LOSSLESS AND REVERSIBLE SINCE 2026-09-20 — see "Folding a year keeps
  its months" below.**
- **`gridToPinned()` is the step that was MISSING, and its absence was found by
  auditing Charlie's own backup for state the app couldn't produce** (2026-08-16):
  every pinned grid in it came from the import, because nothing anywhere
  assigned `model` and `startFresh`/`rolloverYear` both hard-code `'live'`. So a
  from-scratch reader could never reach a history year — and, since the Convert
  button is only offered on a non-live one, could never reach a summary year
  either. The same audit found `eoyCash` sitting on those grid years with its
  only editor on the SUMMARY card, so six real figures fed the year-by-year
  chart and the pace check while being invisible and uneditable.
  - **Offered exactly where "Mark … entered" runs out** (`canFreeze` is `live &&
    started && !canClose`), and `freezeYear` re-checks it. That is not
    politeness: an unentered month holds AUTO estimates, a pinned year computes
    none, and freezing one would blank them. Entered months have already
    materialised, so from there the change moves no figure at all — which is
    the promise the tests make (`freezing a year states exactly the balances it
    computed` compares every balance and kind before and after).
  - **A balance stated by hand is never restated** from the computed figure —
    same claim, made by the reader — and `eoyCash` is stamped only when the
    year states none.
  - **`pinnedFrom` is what it was before**, `{enteredThrough, overrides,
    eoyStamped}`, so `pinnedToLive()` puts it back rather than approximately
    back. Only a year the app froze carries one, which is why an IMPORTED
    history year is offered no Re-open button: it states its balances outright
    and has no chain to go back to. coerceShape drops a marker on a live year
    or one that can't say what the year was entered through.
    **Correcting the stamped figure clears `eoyStamped`** (in `sumyear.save`) —
    from then on it is the reader's number and re-opening leaves it alone.
  - **The rollover button is deliberately NOT gated on `live`** any more: a year
    frozen with nothing after it would otherwise have no way to build the year
    that follows, and a pinned December is all `rolloverYear` seeds from.
  - Freezing DOES change one thing and the confirm says so: `yearFlows` counts
    no interest for a pinned year, because stated balances already hold it.

## Folding a year keeps its months (2026-09-20)

Charles: *"what if nothing was lost and you could convert back and forth without
any data loss? also, what if there was a 'previous years' tab that showed the
summary for all converted years stacked, instead of a tab for each summary
year."* Both, decided with him the same day, along with four rules: a folded
year is READ-ONLY, growth gets a row, newest at the top, and the fold order is
strict.

- **`foldedFrom` is the whole grid year, written last in the summary object** —
  `pinnedFrom`'s shape one level up. `gridToSummary` deep-clones through JSON
  (which keeps key order, so the round-trip test can make the strongest claim
  there is: the same string out as in), and `summaryToGrid` is its mirror.
  **NULL, never an approximation**, for a summary with none — an imported year,
  or one folded by a build that predates this — and the absence of the Re-open
  button is how that is said, exactly as an imported pinned year is offered no
  "Re-open as live". The stash carries its own `pinnedFrom`, so fold → re-open →
  "Re-open as live" still chains.
- **The stash is read at the boundary exactly like a real year**, because on
  re-open it BECOMES one: `coerceGridYear` was lifted out of `coerceShape`'s
  year loop for that, and `normalizeIds`' per-year body into `oneYear`, so both
  run over `yr.foldedFrom` too. Miss the second and an account id repaired on
  the way in leaves every stated balance in the stash keyed to a name no account
  answers to — invisible until the re-open, months later. **`coerceGridYear` is
  a LOCAL ARROW inside `coerceShape`, deliberately**: it closes over `obj`,
  `arr`, `num`, `rateOrNone`, `acctIds` and `peopleIds`, so not one of its ~30
  call sites changed when it moved. A module-level function plus a context
  object would have meant rewriting every one of them, and a missed `obj(`
  throws inside `load()`, whose catch swallows it and returns a blank state.
  A stash that cannot say it is a grid year is DROPPED (the year is then simply
  one-way), and a stash never nests.
- **A folded year is READ-ONLY, and that is what makes it lossless.** It is a
  view of the grid behind it, so a total typed on the card would be thrown away
  by the next re-open — and a summary that disagrees with its own months is the
  thing the stash exists to make impossible. `summaryCard` draws no `data-edit`,
  no Add Row and no End-of-year Figure; `openRowEditor` refuses `sumrow` and
  `sumyear` on a folded year **for the owner too, not only in a shared view** —
  `stripEditAffordances`' division of labour, applied to one card. An IMPORTED
  summary is the only copy of its year and stays exactly as editable as it was.
  The end-of-year figure is refused for the same reason the rows are: it came
  out of the grid.
## A folded row says which row it IS (2026-09-20)

Found by comparing eight of Charlie's own exports of the same plan, taken while
folding and re-opening 2012–2015: outside `years` the eight differ only in the
schema and the open tab, and every folded total reconciles to the cent — but the
folded form dropped a distinction the grid had. `categoryTotals` was a flat list
of NAMES, and **a transfer row and the account it pays into are called the same
thing**: the savings row is both a flow and a balance in every one of 2012–2015,
with the same figure in both. A reader with only the name in hand saw one row
where there were two.

- **Every row `gridToSummary` writes carries `id`** — the category for a flow,
  the account for a balance or a growth row, and `EARNED_ROW_ID` for the derived
  Interest & Dividends row. The underscore in `_earned` is load-bearing: `slugJs`
  emits only `[a-z0-9-]`, so no id this app mints from a name can ever claim it,
  while `ID_OK` still admits it.
- **The id pairs with the row's KIND and never stands alone.** A category and an
  account are two namespaces, so a flow and a balance may hold the same string
  and still be different rows. Every reader already asks `isBalance`/`isGrowth`
  first, which is what makes one field enough — and it is why the boundary
  de-duplicates **kind by kind**.
- **THE ID IS NOT A HANDLE FOR MATCHING YEARS TO EACH OTHER**, and `spendingMix`
  deliberately goes on matching summary rows by NAME. Checked against the real
  plan before writing a line of it: the history import minted an id per SHEET
  from whatever that sheet's wording was, so the same real row drifts — a utility
  row carries its supplier's name as an id for nine years and a plain one from
  2021; another moves between three spellings of the same thing; an insurance row
  swaps its insurer's name for a generic one and back. Fourteen of the fifteen
  year boundaries carry at least one such move (check it against the real plan
  before doubting it — the repo cannot hold the data that proves it). Keying
  Where the Money Goes on these would read a rename as one row ending and another
  beginning — strictly worse than the names it replaced.
  **Don't "improve" this later.**
- **What the name key DID cost, and this is the one wrong figure the audit
  found:** `spendingMix` keyed rows on the lowercased name, so two rows a summary
  calls the same thing became one — the second never reached the table while its
  money stayed in the total above it, and a breakdown did not add up to the
  figure it was a breakdown of. A repeat is NUMBERED now (`name:other#2`), which
  gives it a line of its own and still pairs the two years row for row because
  both sides are numbered the same way. The keys are worked out **once per list
  and held by row reference**: `k(r)` used to be called three times for the same
  row and has to answer the same thing each time.
- **The boundary reads an id and DROPS a duplicate rather than repairing it.**
  ID_OK or nothing; a second row of the same kind claiming one loses it, because
  two rows answering to one id is worse than one with none — the second row is
  exactly what the id exists to tell apart, and a renumbered `other-2` would be a
  claim the file never made. **Nothing is MINTED there**, unlike
  `side.property`'s `mintIds`: an imported summary's rows have no identity to
  state, and minting from their names would hand a year ids that look meaningful
  and are not.
- **`normalizeIds` moves the rows with the id** — the `foldedFrom` trap one level
  out, and the same miss would be just as invisible, because the card draws the
  NAME. Read AFTER `oneYear(yr.foldedFrom)`, which is where a folded year's
  `movedCat` comes from (the summary has no categories of its own, and `oneYear`
  clears the map at its start). Gated on the STASH, so an imported summary's ids
  — which belong to no namespace this pass moves — are left alone.
- **`sumrow.save` carries the id by hand**, for exactly the reason it carries
  `isGrowth`: it rebuilds the row from a form that never asks. A rename would
  otherwise drop the identity at the one moment the name stops being a way to
  find the row. A NEW row mints one (`uniqueId` over the list); an EXISTING row
  that never had one keeps it that way.
- **No schema bump and no migration** — the `parts`/`keepCents`/`dueMonths`
  precedent. `id` is additive, a build that predates it reads a folded year and
  name-matches as it always did, and the field round-trips through its
  `coerceShape` untouched. The one thing an older build loses is the id of a row
  saved through ITS `sumrow` editor, which falls back to the name: a
  data-quality regression on a stale build, not a corrupt plan.

- **Summaries are an unbroken BLOCK at the front of the plan.** `foldableYear`
  names the oldest grid year that is not live; `unfoldableYear` names the newest
  summary **and only if it holds a stash** — never "the newest summary that
  holds one", which would re-open a year out of the middle and split the block.
  `convertYearToSummary` and `reopenYearFromSummary` both RE-CHECK rather than
  trusting the button (`freezeYear`'s discipline). A plan whose summaries are
  not a block — an import can leave one after a grid — degrades: both answer,
  neither throws, the page lists every summary wherever it sits. Nothing
  asserts the block at read time; it is a rule about what the buttons OFFER.
- **The Previous Years page is `state.ui.activeYear` holding a summary year's
  real key — there is no sentinel, and that is the best decision in it.** Every
  reader of `activeYearKey()` goes on getting a real year (a `'~prev'` sentinel
  falls through to `latestGridYear()`, a silent wrong answer at some fifteen
  call sites); **`wireYearStrip` needed no change at all**, because the Previous
  chip's `data-year` is the newest summary's key and that function has always
  read `chip.dataset.year`; and `goToSearchHit`, the close checklist and a share
  link's `ui.activeYear` all land on the page for free. An older build sees a
  normal year key and draws that one card, as it always did.
- **The chip is FIRST, italic, and reads "Previous"** (`Prev` under 430px — the
  `.now-short` answer applied to the one chip whose label is a word rather than
  four digits). Its `aria-label` names the span it stands for. `chip-now` and
  the "This year" button now ask whether this year is a **grid** year in the
  strip: a folded current year has no chip of its own, and a button pointing at
  one would have nowhere to go.
- **`data-box` per year is mandatory on that page.** `boxKey` strips the DIGITS
  out of a heading, so "2025 — Yearly Summary" and "2024 — Yearly Summary" are
  ONE key — right while one showed at a time, and nine cards folding as one now.
  The year moves out of both card headings and into a `.yearhead` above the
  pair, which is `renderVacations`' shape; the grid page keeps the shared key,
  so folding 2026's notes still finds 2025's folded.
- **Ids stay on the GRID card; the stacked cards go `data-yearact`.** Exactly
  one grid card is ever on screen, and the month-close checklist reaches
  `#csvYearBtn` by name — so those two keep their ids AND gain the attribute,
  and one delegated handler serves both pages. `exportYearCsv(y)` is the
  handler's body, lifted out of `wireBudget`. The checklist's `{kind:'grid'}`
  branch now refuses a year that has been folded since, rather than focusing
  whichever `#csvYearBtn` happens to be on screen.
- **A share link never carries the stash.** A recipient is read-only for ever
  and can never re-open a year — and `fitShareWindow` bisects the YEAR WINDOW to
  fit `SHARE_WARN_AT`, so carrying it would not merely lengthen the link, it
  would silently ship them FEWER YEARS of history to make room for months they
  cannot use. `stripFoldedGrids` is a sibling of `stripStamps`, called beside
  it, walked for the same reason, with a test. **`SHARE_PAYLOAD_V` 4**: a v3
  build would read an `isGrowth` row as an ordinary flow.
- **SCHEMA 10, rewriting nothing** — the schema 8/9 shape. It is earned three
  times: an older build's `sumrow.save` rebuilds a row as `{name, total,
  isBalance?, note?}` and **drops `isGrowth`**, so a paper gain silently becomes
  income; it lets you edit a folded year, whose edits the next re-open here
  throws away; and it offers the fold on any finished year, interleaving
  summaries and grids behind the block rule's back.
- **The sample's PREV is BUILT as a pinned grid and folded by `gridToSummary`
  itself** (`foldSampleYear`), not written out as totals like PREV2 — a
  hand-typed stash would be the one thing in the demo that could drift from what
  the app produces. Its figures come out to the cent where they were typed
  before (each row's total spread over twelve months, the remainder in
  December), the row names still match the live grid's, and `Holiday club` still
  carries its note. What it buys: a two-card Previous page, a read-only folded
  card beside an editable imported one, a live Re-open button, a Growth block,
  and a summary CSV with a Growth row in it.

## Editing

**Every table edits through one dialog** (`#rowDialog`): a section registers
in the `EDITORS` registry with `fields` (spec-driven form), `get`, `save`,
and optionally `del`/`move`. Rows carry `data-edit="<section>"` (+ whatever
keys the section needs — `data-year`, `data-idx`, `data-id`, `data-map`,
`data-list`); add buttons carry `data-add`. ONE delegated listener on
`#views` routes both and passes isNew explicitly — don't add per-row
handlers. New sections: register in EDITORS, stamp the attributes in the
renderer, done. `save`/`del` may RETURN A STRING to be toasted — that is how a
section reports something the reader can't see on the page in front of them;
returning nothing stays silent, and `del` returning `false` still refuses.
**A box you land on has its contents SELECTED**, so typing replaces the figure
rather than running on to the end of it — one delegated `focusin` listener
(`SELECT_ON_FOCUS`), which bubbles where `focus` does not, so it covers every
field `buildFields` creates a moment before showing it with nothing to remember
when adding one. Three things it must keep doing:
- **A TEXTAREA is left alone.** A note is written over several lines and added
  to over time; selecting one on focus puts the whole thing one keystroke from
  gone, and unlike a mistyped amount there is nothing on screen to retype it
  from. The type list is a WHITELIST for the same reason — a type nobody thought
  about is left alone rather than silently swept in.
- **The one-shot `mouseup` guard is load-bearing.** A click focuses on mousedown
  and then places the caret on mouseup, which collapses the selection made a
  moment earlier: without it the feature works from the keyboard and looks
  broken with a mouse, which is how everybody would meet it.
- **That guard is attached only for a POINTER-driven focus** (`focusFromPointer`,
  set on a capturing `pointerdown`). A `{once:true}` listener left hanging after
  a Tab would sit there until the next click on that field and eat the caret
  placement of a later, deliberate one. Clicking a second time places the caret
  normally — the field is focused by then, so no focusin fires — and that is the
  way back in for editing rather than replacing.
**A focused number box ignores the mouse wheel (2026-10-23).** Chrome steps a focused
`type=number` on every wheel or trackpad tick over it, so scrolling a window past a box you
had just typed in changed what it held — in Wine Cellar it saved Bottles 2 as 0. One
passive, capture-phase `wheel` listener right after the select-on-focus block blurs a
focused number box on the first tick, which stops the step and lets the page scroll.
Reproduced headless in this app before the port (5 → 3 over two ticks); the same listener
is in every app in the family, from Wine Cellar's 215c32f. The select-on-focus handler
above is NOT the Wine Cellar one and was left alone: its `mouseup` cancel is attached to
the box and skipped when the value moved, so it has no spin-arrow runaway. Pinned by
`a focused number box ignores the mouse wheel` in tests.html.
**A save hands focus back** (`refocusEditRow` / `refocusGridCell`): the
re-render destroys the element that opened the dialog, the native <dialog>
focus-return lands on the dead node, and a keyboard reader fell to <body> and
tabbed back from the top of the page after every save — the tab bar and year
strip's trap, hit a third time. The fresh element is found by the row's own
data keys (or the cell's type/id/month); a miss (row deleted, year renumbered)
focuses nothing, which is never worse than the old behaviour.
**Budget row edits flow forward into the years built ahead** — a projection
year's figures already track every number you type (the engine recomputes
them), but its ROWS were a snapshot taken at rollover, so adding, deleting,
renaming, re-ruling or reordering a row applies there too, and the toast names
the years. `projectionYearsAfter(st, year, today)` decides which years (grid,
later, NOT yet started, and nothing at all if the edited year is behind the
live one — history doesn't rewrite the future); `applyToRow`/`dropRow`/
`swapRows` do the work over a plain list of year objects, so both halves are
pure and pinned by tests. Only the edited row is touched: a row you set up in
next year alone survives, and one you deleted there stays deleted rather than
reappearing. A row present in both does NOT keep a different rule in each.
Budget grid *cells* are the exception — they keep their own
`#cellDialog` (kind/note/revert semantics the generic editor doesn't have).
In its balance branch **every computed figure is a placeholder, never a value**
— the balance as much as the interest and dividend boxes. Filling the balance
box in would make each visit to the dialog pin the month: correcting the
interest would freeze the balance at what it was a moment before, killing the
recalculation the correction was made for, in that account and every later
month chaining off it. A *stated* balance is a real value, because that one is
the stored number.
**Which left the dialog unable to AGREE with itself**, and `#cellAcceptBtn`
("✓ Accept the Estimates", 2026-08-27) is the answer: agreeing meant reading
three greyed figures and typing them back in, where a slip is indistinguishable
from a real correction. `acceptedFigures(c, type, id, m)` is pure (hook +
tests) and says what the placeholders would say if typed; the handler fills only
the boxes the reader left EMPTY and then calls `cellForm.requestSubmit()`, so
there is still exactly one write path and a correction already in a box is never
overwritten. Two rules it keeps: it is offered on the same condition the
reconciliation note is drawn on (`live && cur !== undefined && !ov` — a pinned
year computes nothing to accept, and a stated month would be agreeing with
itself), and **an earning of zero is left unwritten**, because a stated $0.00 is
a claim ("it paid out, and it was nothing") and silence is not — the same
distinction the amount box makes between a stated zero and nothing recorded. A
computed balance of $0 is not in that argument and is pinned like any other. The
paycheck count gets the same button on the same reasoning; a category cell does
NOT, because its box already opens holding the estimate, so Save is that button.
The grid is keyboard-operable via `wireGridKeys()`: roving tabindex (one tab
stop for the whole grid), arrow keys between cells, Enter/Space to open the cell
editor — the table keeps its own row/column header semantics, so no ARIA grid
roles are layered on.
**Every OTHER clickable editor row is keyboard-operable via `wireEditFocus()`**
(run at the end of `render()`): each `[data-edit]` row/card and `[data-note]`
line outside `.grid` gets `tabindex="0"`, and a delegated keydown on `#views`
turns Enter/Space into the click the delegated click listener already handles.
Two rules it keeps: **no `role="button"` on a `<tr>`** (that strips the row
semantics a screen reader needs to read the table — the `:focus-visible`
outline plus the existing `title` text carry the affordance), and **a
`data-edit` that is itself a `<button>` is skipped** (its native Enter already
clicks, and a second click would call `showModal()` on an open dialog, which
throws). The grid's row labels stay out on purpose: the cell dialog's "⚙ Row
settings" button is the keyboard route to a budget row's editor, and forty more
tab stops in the label column would bury it.
**A select with NOTHING to offer must not throw.** `buildFields` used to read
`f.options[0][0]` unguarded, so "Claimed first by" — which lists the OTHER goals
— took the whole dialog down for anyone who had none, i.e. everybody adding
their first goal. The throw happens before `showModal()`, so the button simply
did nothing.
`side.retirement`/`side.rothLimit` are GONE — the spreadsheet's free-form
"Imported spreadsheet rows" panel and its loose value arrays, which nothing
computed from. `coerceShape` deletes both keys on load so they stop riding
along in every backup; don't reintroduce them. (`side.retirementAccounts` is
the real retirement list and is unrelated despite the near-identical name.)
**A field left ALONE on a row is stretched to fill it; a short row that still
has two or three fields on it is left alone.** `applyFieldSpans` does this
automatically, not opt-in, and that is the point: the gap was reported twice,
both times from the innocent act of adding a full-width field — which forces a
line break and strands whatever narrow field sat above it. An opt-in flag would
be forgotten by whoever adds the next field. Nothing in it knows which fields
exist.
**The "only when alone" half was learned the hard way (2026-08-17).** It used to
stretch the last field of ANY short row, and once every dialog went to one width
that turned into three complaints in a row — "still due looks longer than the
others", "same on nights", and the amounts in a donation. A box is capped at
320px, so an ordinary quarter-width cell shows 256px and a doubled one shows the
full 320: the stretched field ends up visibly wider than the ones beside it, and
reads as a mistake rather than as a filled row. A LONE field has nothing beside
it to look uneven against, and the stretch buys its HINT the full width instead
of a quarter — that case still earns it. **A row that ought to fill the width
says so with `cols`, which is the honest way to ask.**
It has to be WORKED OUT rather than declared: which row a field lands on depends
on how many optional fields above it are showing *at that moment*, and that
changes under the reader as they pick a different rule. `applyFieldVisibility`
calls it last, because spans are only right once visibility has settled, and it
CLEARS previous spans first — a field stretched while its neighbour was hidden
must not stay stretched when that neighbour comes back. Two traps: a closed
`<dialog>` is `display:none`, and `getComputedStyle` on that returns the
SPECIFIED grid (`repeat(2, minmax(0, 1fr))`) rather than resolved tracks, so it
bails on a zero-width grid and `openRowEditor` runs it again after
`showModal()`; and a `wide` field ends whatever row was in progress, so it
closes the row rather than consuming a column.
The **category dialog is `cols: 2`** for the same reason its role field fills:
every option in it is a whole sentence ("Repeat on a cycle (every N months)")
and a quarter of the dialog cuts them off mid-word. Half fits all but the
dividends rule, whose label interpolates two account names and is long by
nature. (It was measured against a third of the old 640px dialog; the reason
outlived the figure, and the half-column is 523px now rather than 293px.)
**EVERY dialog is one width — `--dialog-w-wide` (1100px)** — and there is no
`dialog.wide` class and no per-section `wide` flag any more (asked for
2026-08-17, after Share, then Account Settings and Donation, had each been
widened one at a time; the token already existed to stop the first two drifting
apart). One width is the rule, so there is nothing to opt into and nothing for
whoever adds the next dialog to forget — the `applyFieldSpans` bargain again.
It began with Preferences, which asks fourteen short questions each with a hint
of its own and at the old 640px stacked them into three narrow columns of
heavily wrapped prose with the thing you came to change two screens down.
Things that go with it and will look arbitrary later:
- **The 230px minimum grid track is the load-bearing half**, and it moved onto
  `.grid-fields` itself rather than a `.wide` variant. Left at the old 150px the
  extra room buys MORE columns rather than wider ones, every hint wraps harder,
  and a dialog comes out barely shorter — its height is set by the hints, not by
  the field count.
- **`cols` is layout INSIDE the fixed width, never the width itself.** `2` for a
  dialog whose fields come in pairs. `3` for a block of exactly three things to
  ask (`yearAmount`, and both windows below): auto-fit gives it four tracks and
  leaves a quarter of the row empty, with `applyFieldSpans` stretching the LAST
  box into the gap so the odd one out ends up wider than the two beside it.
  Three equal columns fill the row evenly. Anything else takes auto-fit.
  **The one thing `cols: 2` also does is NARROW the window** (`dialog.twoup`,
  700px), which is why the two long windows below had to leave it.

## Where a figure came from, said out loud (2026-09-02)

Three findings from an audit for the same fault as the `samemonth` rounding: the
app doing something reasonable and the screen not saying so. All three fixed the
same day; the audit's other three are open and listed at the end.

- **THE PAYCHECK COUNT NAMES ITS OWN SOURCE, and this one was a false sentence
  rather than a silence.** `resolvePaychecks` has three answers — the month's
  own figure, the same month a year ago, else two — and the grid's hover tested
  only the first, so every month without a figure of its own said "Estimated
  from the same month last year", including the ones that fell through to the
  default. In the app's own sample plan that is eleven months of twelve. It is
  the count a `paycheck` row MULTIPLIES BY, so two a month is 24 a year against
  a fortnightly 26.
  - It now returns `{ counts, source }`, and `computeYear` carries
    `paycheckSource` beside `paychecks` the way `balanceKinds` sits beside
    `balances`. **The renderer must READ that map**, never re-derive the branch:
    the same three-way test written twice is one that drifts, and the copy that
    drifts is the one on screen.
  - **The source travels down the year chain.** The prior year's RESOLVED counts
    are what get read, so last year's own default arrives as an ordinary figure;
    without carrying the source with it, a plan where nobody ever typed a count
    said "from the same month last year" in every year after the first, about a
    chain resting on nothing. A count somebody really typed still reads as
    `lastyear` a year later — the middle branch is not flattened into the last.
  - `PAYCHECKS_DEFAULT` — the number was typed out in the engine, the cell
    editor's value and its placeholder. `PAYCHECK_SOURCE_TIP` holds the three
    sentences; the assumed one NAMES the figure (a fortnightly reader can only
    know the claim is wrong if they can see it) and says the cell takes an
    answer.
- **BOTH AVERAGES NOW SAY WHICH MONTHS THEY ARE OVER.** `avg` said "the months
  so far", which in a year built ahead is NO months — it falls back to
  `priorYearRun`, so a fresh 2027 reads last year's average under a label
  describing an empty set. `avglastyear` said "last year" and skips any month of
  it that was itself an estimate, so on a plan entered through August it is an
  average of eight. `ruleDesc` answers for both now, which makes three of
  `RULE_LABEL`'s entries unreachable (these two and `samemonth`) — the table
  keeps them so it still lists every rule, and says so in a comment.
  - **Neither can be phrased conditionally**: `ruleDesc` is pure over the ROW and
    knows nothing about which year is on screen, so each says both halves.
  - **No em-dash inside either sentence** — the row label frames it as
    `Utilities — <desc> — click to edit this row`, and a third dash was
    unreadable.
- **The audit's other three, closed the same day**, all on one principle: the
  figure stays, the screen starts saying where it came from.
  - **A percent box reformats itself on blur** to exactly what `readFields`
    will store (`roundTo(n, f.dp ?? 2)`). Nothing is stored differently — the
    rounding was always there; what changes is that a typed 3.456 reads 3.46
    before you leave the field instead of at the next open. `link` is re-run
    after, because setting `.value` fires no input event and a derived pair (the
    bonus and its share) was worked out from the unrounded text. It is
    `asMoneyInput`'s blur, for the other kind of number.
  - **`parseMoney` reads wrapping parentheses as a minus sign.** Every statement
    and export writes a negative that way and this stripped them with the
    currency symbol, so a pasted `(500)` arrived as `+$500` — not a refusal and
    not a warning, the right number pointing the wrong way, in an app where the
    sign IS what a transfer means. Anchored to the whole string (a stray bracket
    is not the accounting form) and a minus already inside them is not flipped
    back.
  - **AND A MINUS IS NOT ALWAYS U+002D (2026-09-02, the same fault one paste
    further out).** The strip keeps ASCII only, so the MINUS SIGN a statement
    PDF, a Word table or anything set in a real typeface writes was DELETED
    rather than read: `−200` in a transfer row arrived as `+200`, and a CSV
    could carry `(130.00)` and `−120.00` on neighbouring rows and read one as
    negative and the other as positive. `MINUS_FORMS` normalises the six
    characters that ARE hyphens or minus signs by their own Unicode names —
    U+2010 HYPHEN, U+2011 NON-BREAKING HYPHEN, U+2012 FIGURE DASH, U+2212 MINUS
    SIGN, U+FE63 SMALL HYPHEN-MINUS, U+FF0D FULLWIDTH HYPHEN-MINUS — before the
    strip, so both spellings land on one code path. **The EN and EM dash are
    deliberately excluded**: they are sentence punctuation, "Rent — $500" is a
    label with a figure after it, and reading that dash as a sign would be a new
    wrong answer of the kind this exists to stop. The percent branch reads with
    `parseFloat`, which rejects all of them, so money was the outlier rather
    than the rule.
  - **The take-home tile names the rows in its denominator** (`payRowsOf`), and
    adds the sentence about "This is my pay" ONLY where a row got in on its NAME
    alone — with every pay row saying so outright there is no guess to correct,
    and explaining one would answer a question the reader hasn't got. Named on
    the actual tile and never on the projected one below it: they share a
    denominator, and saying it twice reads as two separate claims. `PAY_SLUGS`
    stays — it is the only thing that works for a summary year, whose rows carry
    no rule at all.
- **`roundToDollar` replaced `Math.round` in `samemonth` (2026-09-02), and this
  one MOVES FIGURES.** `Math.round` breaks a tie towards +∞, so an identical
  half-dollar went up as income and down as an expense — and the row that got
  the smaller figure was always the expense. Half away from zero is what a
  person means by "to the nearest dollar". A same-month row sitting on exactly
  −$100.50 read −$100 before and reads −$101 now; nothing else in the app
  rounds to whole dollars, so nothing else moved. It returns +0 for zero on
  purpose: `-0` is a value `fmtMoney` renders as "-$0.00".
- **`avg`'s fallback reads the prior year's COMPUTED cells**, estimates included,
  which is the opposite discipline from `avglastyear` ("so an estimate never
  feeds itself"). Only DESCRIBED, not changed — changing it would move figures
  in every projected year, which is the reader's call, not a fix.

## The as-of pair stacks rather than overflowing (2026-09-03)

Charles: *"fix the overflowing pill on mobile."* The Net Worth card's "as of"
switch ran past the right edge of its card at phone width — 360px of nowrap text
against a 305px card body at 375px.

- **Nothing in it could shrink, and that is by design.** Each label carries a
  month AND what that month is — "Aug 2026 · settled", "Sep 2026 · this month" —
  and `.vswitch` is `white-space: nowrap` because breaking a label at its own "·"
  reads as two separate things rather than one qualified month.
- **`flex-wrap` on the frame plus `flex: 1 1 auto` on the buttons is the whole
  fix, and it is deliberately NOT a width test.** The pair stacks exactly when
  the line will not hold it, so a reader whose browser default is 20px gets the
  stack at a width where a 16px reader does not. `flex: 1 1 auto` fills each line
  it lands on, so stacked the two segments are equal.
- **Two things CSS cannot ask about — whether it actually wrapped — are asked of
  the width instead**, at 520px, comfortably below the ~474px where the line
  stops holding it at a 16px root. Get that wrong at an unusual root size and the
  result is a radius that looks dated, never a control that runs off the card.
  - The frame **stops being a pill**: a `--radius-pill` box two rows tall is a
    lozenge whose ends curve through the buttons inside it. Segments take 2px
    less than the frame, the way the heading band does.
  - `.asofrow` **stops wrapping**, so the ⓘ stays BESIDE the pair instead of
    dropping to a line of its own. A help dot stranded under a control reads as
    explaining whatever comes next. Held to one line, the pair shrinks instead —
    which is what makes it stack.

**The test is a SWEEP, not this one control**: at 375px, nothing in `#views` on
any tab may be wider than the window unless it sits in a box that scrolls
sideways on purpose. A width that overflows is a class of bug — it arrives
whenever a label gains a word — and it is invisible on the desktop where the work
is done. The sweep found exactly one offender, which is what made the fix a
one-line answer instead of a hunt.

## Stepping between charts in full screen (2026-09-03)

**A `‹` and a `›` beside the ⤢ walk the charts on the tab without coming back
down.** Charles asked for it on 2026-09-03; built first in Flow Metrics and
ported here the same day. **This app's copy diverges from the siblings' in one
way, for the reason its ⤢ already does.**

- **The arrows sit IN THE BAND, not in the overlay.** Flow Metrics, Sprint
  Predictability and Lottery Portfolio float their arrows over the card's
  top-right corner, where nothing else lives. Here that corner is the FOLD
  CONTROL, so a cluster over it would sit on a control — the same reason the ⤢
  went into the band on 2026-08-30.
- **One nav, moved from band to band.** `maxiNav` is built once; `attachMaxi()`
  mounts it left of the ⤢ and `detachMaxi()` takes it away, so every door in and
  out — open, close, a step, and the suspend/resume a render does — is covered by
  one pair of call sites.
- **The focus is put back BY HAND after a step**, and that is the price of the
  band. Moving the nav to the next card's band drops the keyboard; the buttons
  are the same two elements wherever the nav is, so the one that was pressed gets
  it back. **And if nothing up there holds it afterwards, the new card's ⤢
  takes it** (2026-09-04): a step lands focus on the arrow that pressed it, or
  on the new card's ⤢, never on the page underneath. See the 2026-09-03 audit
  fixes at the end.
- **The way out after a step lands on the NEW card, on purpose** (2026-09-04).
  `closeMaxi` used to put the scroll back where the reader left and then focus
  the ⤢ without `preventScroll`, so after a step the browser dragged the page to
  wherever that button was — the right chart, by accident, with its top nowhere
  in particular. Charles decided the landing IS wanted, so `maxiStepped` (set by
  `maxiStep`, cleared by `openMaxi`) makes it deliberate: the card's top goes to
  `--pin-clear` (re-measured, × zoomScale), a plain `behavior: 'auto'` jump, and
  the ⤢ is focused with `preventScroll`. No step, the return point is untouched.
  See the 2026-09-03 audit fixes at the end, round two.
- **A step's click stops at the button.** `e.stopPropagation()` plus
  `pointer-events: none` on the icon — without both, the band's fold handler sees
  a click it does not recognise and folds the card, which is exactly what the ⤢
  did on the day it shipped.
- **The walk is `#views`**, which IS the tab the reader is on, because this app
  rewrites it wholesale. A `.boxshut` card is not on it — `maxiReady` already
  says a folded card has nothing to show. Read fresh on every press.
- **`maxiCard()` reads `#chartMaxi > .card`, not `firstElementChild`**: the
  overlay now holds the live region the arrows speak through.
- **`.maxi-nav` takes the `margin-left: auto`, and
  `.maxi-nav:not([hidden]) + .chart-max` gives it up.** Two elements both asking
  for an auto margin SPLIT the free space between them, and the cluster comes
  apart in the middle of the band. **The `:not([hidden])` is not tidiness** —
  without it, reported by Charles within the hour on 2026-09-03, the ⤢ jumped
  from the far end of the band to sit against the heading on every card with one
  chart on its tab. A hidden element is still a SIBLING: `display: none` takes it
  out of the flex layout, not out of the selector, so the button handed its auto
  margin to a nav that was not there to take it. The same family as
  `.chart-max[hidden]` from the other direction — there the attribute did not
  reach the layout, here it did not reach the selector. Pinned by RECTANGLE in
  the suite, because a margin is only visible as geometry.
- **The print rule names `.maxi-nav` explicitly.** The siblings' arrows are
  inside `#chartMaxi`, which print already hides; these are not.
- **The arrow-key handler skips ARIA ROLES, not just form controls.** Found here
  the same day: the Net Worth card carries its "as of" radio pair INSIDE the
  card, so it is still on screen and still reachable while that card fills the
  window — and Right both moved the month and stepped the chart. A
  `<button role="radio">` is not an `<input>`. The guard now names radiogroup,
  tablist, listbox, menu, menubar, slider, spinbutton, grid and tree, and **the
  same list went into all four apps**, because the next such control will be the
  same shape and nobody will remember this.

Its own `t()` with its own 1280x900 frame. **A test that holds a card across a
render is holding a node that no longer exists**, so the assertions after the
re-render compare NAMES.

## The three long windows are laid out in SECTIONS (2026-09-02, Preferences 2026-09-03)

`category` (Budget Row) and `account` (Account Settings) were `cols: 2` and
therefore 700px, and Charles read them as "getting pretty long, depending on the
options selected". They were: a budget row with a sweep rule and a due date on it
ran **1,877px** — nearly three screens — and an account 1,045px, both in a window
half the width of Preferences sitting beside them. Now: the common 1100px, three
columns, and cut into blocks with a rule and a small heading between them.

- **Three columns, not the four auto-fit chooses**, and the old `cols: 2` note's
  reason is why: the options here are whole sentences ("Repeat on a cycle (every
  N months)", "Sweep what an account holds above a goal") and a quarter of 1100px
  cuts them mid-word. A third is 340px, **wider than the 320px cap every box in
  the app is held to** — so no box is a pixel narrower than it was at 700px and
  nothing that read before stops reading. Measured, not guessed: the longest
  option strings are `role` 368px, `goalId`/`capGoalId` 323px, `rule` 312px, and
  a 320px select shows about 282px of text, so `role` was already clipped at the
  old width. **That clipping is untouched and is not what this change was
  about** — fixing it means either a second box cap (a box that doesn't match
  the ones beside it reads as a mistake) or shorter option sentences.
- **`{ sec: 'Heading' }` in a spec is the marker**, and everything after it goes
  in that block until the next. It is OPT-IN and invisible to a spec with none:
  with no marker `#rowFields` IS the grid exactly as it was, which is why the
  other seventeen editors needed no thought. With markers it becomes a plain
  block of `.fieldsec`s, each holding a grid of its own.
- **Each block lays out ON ITS OWN, and that is the mechanical half of the
  point.** A block that ends on a short row ends there, instead of pulling the
  next block's first field up beside it and putting the rule through the middle
  of a row. `applyFieldSpans` iterates the grids; `spansInGrid` does the work.
- **A block whose every field is hidden is GONE, rule and heading with it.** A
  sweep row has no money-moves questions left — the rule dictates both — and a
  heading standing over nothing is worse than the fields being missing.
- **`.fieldsec` is `.manage-sec`'s rule to the token** — `--sp-7` above and
  below, `1px solid var(--border-strong)`, first one takes the spacing and not
  the rule; the heading is `.manage-head`'s three values (`--fs-sm`,
  `--fw-semibold`, `--text-primary`). Sprint Predictability, Golf Handicap and
  the dashboard carry that block, written the same week after Flow Metrics'
  Settings window was read as "big and a bit hard to read". **Keep it in step
  with those three.** The name differs only because these hold a field GRID.
- **A sectioned dialog is never `twoup`**, and `applyFieldSpans` only re-toggles
  that class for a grid that fills the dialog (`ownsDialog`) — with several
  grids, no one of them can be asked what the window should be.
- **A marker is not a field, and `readFields` must step over it BEFORE anything
  asks it for a type.** It has no key, so `rf-undefined` finds nothing and
  reading `.value` off that throws — taking the whole save with it. `openRowEditor`'s
  `inRow` count excludes markers too, or an editor with two fields and a marker
  would seed itself two-up.
- **Four fields MOVED, and each was in a block it had nothing to do with:**
  `isPay` ("this is my pay") sat under the projection rule and moves no figure
  the grid computes — it only tells the Giving tab how to count the row, so it is
  a fact about what the row IS. `until` and the note sat after the due block,
  which put them inside "When It's Due" — the one block `until` has nothing to do
  with, under a heading that would suggest it only applies to a bill with a date.
  In the account window, `seed`/`until`/`hub` sat after both rate blocks, which
  put "is this the main account?" under a heading about dividends.
  **`until` is no longer offered while ADDING a budget row**: last in a flat list
  it was out of the way; third in the first block it was the third thing you read
  while creating a row. The account editor already drew its own only on an
  account that exists — this is that rule applied to the other half of the grid.
- **`name` dropped its `wide` in the account window.** A spanning cell holds its
  BOX to one column (`holdBox`), so the span bought 340px of nothing beside a
  320px box at the old width and would have bought 780 at the new one.
- **The headings are meant to read as a SET**, and the first one deliberately
  does not repeat the window title two lines above it: *What It Is · Future
  Months · How The Money Moves · When It's Due*, and *What It Is · Interest ·
  Dividends*. The account's two rate blocks are three questions each — a rate,
  what that rate is, where it goes; then a rate, where it goes, how often — and
  that pair filling a row exactly is what settled on three columns.
- **THE GOAL WINDOW JOINED THEM ON 2026-09-07** — asked for as "time to change the
  goals window to match preferences in size and shape". It was `cols: 2` and
  therefore 700px, holding nine fields, five of them with a hint and one of them
  the whole account list with a button under it. Now the common 1100px, three
  ruled blocks: *What It Is · The Target · What Counts Toward It*.
  - **THREE columns, not Preferences' four**, and it is the budget row's reason
    verbatim: the options are whole sentences ("All of it, however far past the
    target"), a quarter of 1100px cuts them mid-word, and a third is wider than
    the 320px cap every box is held to — so nothing reads worse than it did.
  - **Two fields moved and it is the only rearrangement**: `targetDate` and
    `for` join `name`, because between them they say what the goal IS and when
    it is wanted — the subject the note belongs to, which is where the budget
    row keeps its note too. Everything else is the order it was in.
  - **The width is the whole gain; the HEIGHT is unchanged** (1,084px before,
    1,095px after) and that is not a failure to fix. Every arrangement needs
    the same five rows — two wide fields end their own rows — and the height is
    set by the hints, not by how many columns a row uses. An empty column costs
    nothing vertically. It is still the shortest of the three sectioned
    windows, which the test pins against Preferences.
- **PREFERENCES WAS MISSED BY THAT PASS AND TOOK THE SAME TREATMENT A DAY LATER
  (2026-09-03).** Charles asked why the family's preference windows were ruled
  and this one wasn't; it wasn't, and it is the window that needed it most —
  sixteen settings, four to a row, with nothing but a fresh subject in the label
  to say a new group had started. Five blocks: *Your Plan · How Figures Read ·
  What Each Tab Offers · Rates The Plan Assumes · This Device Only*.
- **`This Device Only` is a heading that makes a CLAIM, and that is what its test
  guards.** `pinBars`, `zoom` and `priceApiKey` live in their own localStorage
  keys — never synced, never in a backup, never in a share link — while `Rates
  The Plan Assumes` directly above it holds four figures that travel with the
  plan. Each of those three hints used to have to say "this device only" alone,
  from three different places in one flat grid. A fourth field landing in that
  block, or one of the three leaving it, makes the heading a false statement
  about where the reader's data goes: `tests.html` pins the block's contents by
  name AND pins `get()` reading them from `savedPin()`/`savedZoom()`/`priceKey()`
  rather than from `state.settings`.
- **Sections RETIRED three layout arguments the spec used to make.** The zoom,
  the lead days and the pin were each PLACED — and two of them made `wide` — for
  a reason that had nothing to do with them: an ordinary field added above the
  three retirement rates shifted them by one column and stranded the first at the
  end of the row above, away from the two it is read against. Each block lays out
  its own grid now, so a field can no longer strand a field in another subject,
  and all three sit where their subject puts them. What still holds: **a `wide`
  field ends the row in progress, so one belongs at the top or the bottom of ITS
  OWN block, never in the middle** (`pinBars` opens its block,
  `dueLeadDays` closes its own).
- **`cols: 4` and `.cols4` (new) — a sectioned window must DECLARE its column
  count.** Auto-fit sizes each block by its own field count, so "How Figures
  Read" (two questions) came out in two half-width columns directly under a block
  drawn in quarters: one window in two layouts, which is exactly what
  `openRowEditor`'s note calls two windows stacked. Four is the first count that
  needs a step on the way down — it is the only one whose columns are narrower
  than a box at the common width — so `.cols4` goes 4 → **2** at 900px → 1 at
  560px. Two, not three: an even split leaves no block ending on a lone field
  beside a gap. `cols2`/`cols3` are untouched.
- **A real frame is what pins it.** `tests.html` opens all three windows in a
  1280x900 iframe and reads the width, the column count of every block, and each
  block's contents by name — a 1x1 frame reads every rectangle as 0 and "it is
  1100px wide" would pass on a window that was never laid out.
- **`#shareDialog` sets no width of its own.** Its two side-by-side panels and a
  link readable in one line are what the common width buys; its own 760px
  two-column breakpoint is untouched, so a phone still stacks as before.
- **`#searchDialog` is 700px on 18px of padding, and every property of it is
  pinned in one block that all six apps carry verbatim (2026-08-23).** It was
  360px sized to a 320px box — the window WAS the box, asked for 2026-08-17 —
  and the box is now the full width of the list under it, which is what a 700px
  window makes right. See the shared note below.
- **THE WINDOW ITSELF IS PINNED, PROPERTY BY PROPERTY, AND THE SAME BLOCK IS IN ALL SIX APPS VERBATIM (2026-08-23).** 700px on 18px of padding — the Back Up & Restore window's size, the family's other fixed-width window — with the heading, the intro line, the box, the hit and its three lines, and the "Nothing matches" line all declared inside the `#searchDialog` block rather than borrowed from whatever quiet-text class the app happens to have. That borrowing is what made one window into six: 360px and 420px wide, a 320px box inside a 360px dialog, a hittab at `--fs-sm` here and `--fs-xs` there, `.04em` typed out beside `--ls-label`, and four different colours on the same sentence. A change to any of it belongs in all six. Two details worth keeping: `#searchDialog > p` is the DIRECT child only (the results list's message is a `<p>` too, and an id in that selector would out-rank `.searchresults .hint` and hand it the intro line's colour), and the block deliberately declares NO dialog chrome — backdrop, shadow, a field's touch-height floor, and the max-height Money Map divides by its own zoom all belong to the app's `dialog` rule and are shared with every other window it opens.
- **A HELP BODY IS AN ARRAY OF PARAGRAPHS, NOT A STRING** (2026-08-23), and a paragraph is
  an array of runs: a plain string, or `b('…')` for bold. `renderHelpBody` walks it with
  `createElement` and `textContent`, so **no part of this is ever parsed as markup** — which
  is the whole reason the shape exists. Five sibling apps write their help as HTML literals
  and are right to; this app holds household names and every figure of a family's finances,
  and the standing rule that help text is copy and not a template was worth keeping. It cost
  one nine-line renderer and bought paragraphs and bold anyway, so there was no trade to
  make. Flow Metrics carries the same pair for the same reason.
  Every entry was ONE paragraph of 200–1,400 characters until this date, which is a wall on
  a phone. Bold carries the thing being defined or the load-bearing claim, **at most one per
  paragraph** — `tests.html` pins that bold stays a minority of the runs, that no paragraph
  is entirely bold, that a body over 450 characters has a break in it, and that every run is
  a string or a `{ b }`. Short entries are deliberately left whole: three sentences split
  into three paragraphs is its own kind of unreadable.
- **THE ROW EDITOR SAVES AS YOU GO WHEN IT IS EDITING, AND STILL ASKS WHEN IT IS ADDING
  (2026-09-07).** One `#rowDialog` serves thirty-two `EDITORS` sections and both modes, and
  the mode is `!isNew && !ed.action` — read once in `openRowEditor`, onto `rowCtx.auto`, and
  never worked out again (`action` is the one section flag that opts out; see the 2026-09-07
  audit's fix 3 at the foot of this file). Editing hides Cancel, shows the "Saved as you go" note and labels the button
  **Done**; adding is untouched, because *Cancel means never create it* and auto-save has no
  way to say that. Four things about it are load-bearing:
  - **`change`, not `input`.** `change` is "finished with this box"; `input` would commit 1,
    18 and 180 on the way to 1,800 and re-render the whole plan at each. The listener is
    delegated on `#rowFields`, which is emptied and rebuilt on every open.
  - **`commitRow` is the ONE write**, reached by a finished field, by Save on a new row, and
    by the window closing. It reads the whole form every time, so committing twice with
    nothing changed in between writes the same thing twice — which is what lets Done and the
    last field's `change` both fire without either needing to know about the other. `speak`
    is only about the FOCUS: the closing commit hands it back to the row on the page, a
    per-field commit leaves it alone (`refocusEditRow` would throw the cursor out of the
    window you are still typing in). Both toast what the section returned, and a per-field
    commit ends by putting every box back to what is stored — see the 2026-09-07 audit's
    fix 1 at the foot of this file.
  - **One window is one undo.** Every `save()` banks the state it replaces, so a window that
    writes eight times would spend eight of the twenty slots in the ring and ⌘Z would walk
    back a BOX at a time — the undo spent on the very thing it exists to cover. The first
    commit THAT BANKS closes the latch; the rest borrow `undoing` (`ctx.banked`, which
    means "the ring grew" — `save()` returns whether it did; the 2026-09-07 audit's fix 2).
    The ring still ends up holding the finished state, because the next `save()` anywhere
    banks `undoSnapshot`, which the latched writes kept current.
  - **A dialog's `close` event is a QUEUED TASK, and the guard on it is not defensive.**
    Found in the browser while this was built, and the same hazard Sprint Velocity's Jira
    auto-save wrote down first: close one editor, open the next before that task runs, and
    the first window's handler arrives to end a context that now belongs to the second —
    leaving a window that looks exactly right and quietly saves nothing. `if
    (rowDialog.open) return;` is the whole test for a stale event. For the same family of
    reason, **`rowDeleteBtn` and `moveRow` clear `rowCtx` before they close**: both have
    already rearranged the rows a closing commit would write back to, so a delete had the
    row it just removed put straight back, and a move left `ds.idx` pointing at whichever
    row took this one's place.
  **`cellDialog` deliberately still asks**, and that is not an oversight: it hosts
  transformations (split into amounts, accept the estimates, revert, clear) rather than a set
  of independent boxes, so Cancel there means "leave this month alone" — a bigger promise
  than any one field.
- **EVERY dialog closes on a backdrop click, and `tests.html` enumerates them out of the
  markup rather than from a list** (2026-08-23). The rule is *the backdrop is the window's
  dismiss button*, not *the backdrop cancels* — on a window that saves as you go it means
  Done, and the figures are already in. `compareDialog` had been missing from the
  registration list — read-only, one Close button, nothing about it that wanted an exception
  — and a hand-written test would have gone on agreeing with the hand-written list. **The
  one documented exception is family-wide and it is `syncChoiceDialog`**: "which copy of
  your data?" has no safe default, so it must be answered rather than dismissed, and the
  test pins that it stays excluded as well as that everything else is included.
  The handler requires **both the press and the release outside**, and tests the pointer
  against the dialog's BOX rather than trusting `e.target`: a click on the backdrop reports
  the dialog as the target, but so does one on the dialog's own 20px of padding. Both
  lottery pages shipped the naive version and had to be fixed the same day.
- **`#helpDialog` is the exception, and the READING MEASURE is what sizes it
  (2026-08-23).** It is the one dialog that is nothing but prose, so `#helpBody`
  (a `<div>` since the bodies became paragraphs — a `<p>` cannot hold them)
  is held to 66ch — at the full 1100px its lines ran to about 150 characters,
  roughly twice a comfortable measure — and the window is `width: fit-content`
  so it takes that measure rather than the common width. The cap came first and
  on its own it only moved the problem: the lines read, but the paragraph hugged
  the left of a 1100px box built for four columns of figures with half the
  window empty beside it, which is the `.twoup` complaint in a dialog with one
  column. Both rules or neither — drop the 66ch and `fit-content` grows the
  window back to 1100px and the 150-character line with it. `max-width` is
  restated as `calc(100% - 32px)` because the base `dialog` rule's `width` is
  the thing being overridden; a phone gets the screen less its margin, as
  before. Left-aligned, unlike `.empty`, because a heading and a button anchor
  the left edge and centring the paragraph would set it adrift of both. All 42
  entries open at the same 666px — the shortest still runs several lines at this
  measure — so the window does not resize as you read your way round the app.
  **WIDTH IS SETTLED; HEIGHT IS THE ONE STILL WORTH WATCHING.** `max-height:
  calc(100vh - 32px)` is the other cap, and an entry long enough to hit it opens
  a window that scrolls — which reads as one whose second half nobody gets to.
  Measured 2026-08-27: the prose runs about 0.35px of height per character at
  this measure, so roughly 2,600 characters is what a 950px-tall window can
  show and about 1,900 is what a 720px laptop can. `monthDue` was 3,539 and
  stood 1,249px tall; it is two entries now (see the due block, below).
  `tests.html` pins a 2,600 ceiling per entry. **The fix when one reaches it is
  a SECOND DOT beside the second heading, never a wider window** — the measure
  would have to go to 106ch to fit an entry that size, which is a 128-character
  line, and the measure is there precisely to stop that. `monthRows` (2,000
  characters) still scrolls on a 720px screen and is the next candidate if it
  grows.
  `tests.html` pins the pair, and pins the HELP table against the dots that open
  it in both directions: a key with no entry opens a sheet with no words in it
  and nothing on screen can say so, and an entry no `helpBtn` points at is a
  second copy waiting to drift. `HELP` is on `__finTestHooks` for that.
  **BOTH RULES ARE FAMILY-WIDE AS OF 2026-08-23, AND SO IS THE `.tile-help` DOT
  BLOCK ABOVE** — the same declarations are in Sprint Predictability, Flow
  Metrics, Golf Handicap and the NY calculator, and a change to any of them
  belongs in all five. Two things moved in this app to get there. The type came
  out of a `style` attribute on the `<p>` and into `#helpBody` in the block, and
  the `.helpbody` class went with it: a shared block cannot key off a class only
  one app has. And **the dot's hover is Flow Metrics' now, not this app's** — it
  fills with `--surface-alt` where this app reached for `--focus-border`, which
  says "focused" to anybody reading the two states side by side. The third rule,
  `#helpBody p, #helpBody li { font-size: inherit }`, does nothing here (the box
  IS the paragraph) and is carried anyway so the block stays whole; Golf Handicap
  and the NY calculator write real `<p>` tags into theirs and need it.
  **THE TYPE, THE COLOUR AND THE PADDING ARE IN THE BLOCK TOO** (2026-08-23, a second pass
  after Charles spotted differences between the windows). Measured across all seven windows,
  four things were drifting on inheritance alone: the heading came out at **700** on the two
  lottery pages, where nothing sets a weight and an `<h2>`/`<h3>` defaults to bold; the prose
  came out at `--text-primary` on the NY calculator, where no `dialog p` rule reaches it, so
  it read brighter than everywhere else AND its `<strong>` had nothing to contrast with;
  Golf Handicap's paragraphs were spaced by the browser's 1em (15px) against 10px elsewhere;
  and the window's own padding was 24px there and 18px in PAPTrack, which is what made three
  different window widths out of one measure. `#helpTitle`, `#helpBody`'s colour, the
  paragraph margins, `#helpBody strong` and `padding: 20px` are all declared now, so none of
  it depends on what the app happens to style a dialog with. All seven windows are 666px.
- **A dialog laid out TWO-UP is narrowed to 700px** (asked for 2026-08-17), and
  only two: three and four columns already fill the common width, and a single
  column never had the problem. At 1100px a two-question dialog put each box at
  the left of a 523px half with 200px of nothing beside it, which read as adrift
  rather than as roomy. 700px is the layout written out — 20px padding, a 320px
  box, 20px, a 320px box, 20px padding — so the space either side of the pair
  and between them is the same; `dialog.twoup` also widens the COLUMN gap to
  that 20px, leaving the row gap alone since that is vertical rhythm.
  The class is set from the RESOLVED grid in `applyFieldSpans`, which is the
  only place that knows how auto-fit landed, and seeded from the spec in
  `openRowEditor` so the dialog opens at its final width instead of snapping a
  frame later. It is only ever on `rowDialog`: Share, Back up, the help sheet
  and the rest keep the common width.
- **Count columns by DROPPING zero-width tracks.** `auto-fit` lays out as many
  tracks as fit and collapses the ones nothing lands in, so a two-field section
  reads back as `"523px 523px 0px 0px"`. Counting the string's words says four,
  which makes every row look short to `applyFieldSpans` and puts its
  one-column measure on a track that isn't there. Only tracks with a width are
  columns — which is also what makes the two-up test above true for a section
  that never asked for `cols: 2`, like the PTO year.
- No media query is needed: `width: calc(100% - 32px)` already wins on a small
  screen and auto-fit falls back to one column at 375px, where `twoup` resolves
  to false on its own.
**A BOX IS SIZED BY ITS INPUT TYPE, never by a per-field setting** — text,
money, number and select all 320px, date/month 180px, all of them a `max-width`
OVER the existing `width: 100%`, so a narrow column still wins and nothing can
push a box past its own cell. It is the `applyFieldSpans` bargain a third time:
an opt-in width is the one whoever adds the next field forgets, and then that
field is the odd one out. 320px is where it is because it takes the longest
thing any text box here really holds — a 32-character API key, whole.
**A NUMBER used to be 130px and no longer is (2026-08-17).** That figure was
right while a dialog was 640px and a column a third of it — a box the length of
a paragraph asking for four characters reads as though the app expects far more
than it does. At the common 1100px a column is ~255px and the reasoning stops
paying: a share count sat as a stub with a gap between it and the price beside
it, and the two percentages in the contribution figures were half the width of
the salary box next to them. Both were reported as boxes that don't line up, and
**consistency across a ROW is what a form is read by**. The cap survives only to
stop a box running the whole width of a two-column dialog.
**A DATE was 180px and no longer is either.** Same reasoning, same outcome: a
date box does have a fixed natural content width with a picker glued to its
right edge, so widening it only opens a gap between the text and the icon — and
it lost anyway, because in a donation the Date box was visibly shorter than
Foundation, Event and Cause on the same line, and one short box in a row of four
is more obviously wrong than a little air inside it.
**A cell that SPANS the row keeps that width for its hint and not for its box.**
`applyFieldSpans` writes an inline `max-width` of one column onto the box in any
spanning cell — a `wide` field, or a lone field it stretched — so a long
explanation still reads across the dialog while the box matches every other box.
It clamps to the SMALLER of the column and the stylesheet's own cap, which is
not fussiness: at two or three columns a column is wider than the cap, and an
inline width set to the column would override that cap upwards and make the box
bigger than its neighbours — the very fault it exists to fix.
**The HINT keeps the full column width** and that is the point of the split: the
long measure is what holds these dialogs to a few rows. A checkbox (sized by the inline style that
centres it) and a textarea (prose) are caught by neither rule. The category
dialog's documented reason for `cols: 2` survives it — 320px is wider than the
293px half-column those sentence-long options were measured against.
**A `wide` field belongs at the TOP or the BOTTOM of a section's list.** It ends
whatever row is in progress, so one in the middle strands its predecessors on a
row of their own — Preferences' subtitle sat second and left the filing-status
select alone, stretched across the whole dialog by `applyFieldSpans` to hide the
gap. Preferences' own order is otherwise by SUBJECT, nearest thing to nearest
thing: the household and tax questions, then how figures and rows read, then the
three switches that turn a tab's machinery on, then the dividend fallback rate,
then the three retirement rates, and last the price key.
**It bit `donation` the moment that dialog went wide, which is the lesson worth
keeping: a mid-list `wide` field is INVISIBLE at 640px and only shows up when
there are enough columns for it to break.** `foundation` sat second and carried
`wide: true`; at four columns it stranded Date alone on a full-width row and split
the three amounts two-and-one, when the dialog's own sub-line tells you to choose
between those three. Dropping the flag cost the field nothing — a text box is
capped at 320px by type either way — and fixed both. Check every `wide` field in a
section before widening its dialog.
**`donation`'s two checkboxes sit together on the closing line, after the
note.** They were briefly split — one riding the end of the amounts row, the
other alone underneath — which made the three amounts read as four things and
gave a lone checkbox a row of its own. The note is `wide`, so it ends its row
and the two ticks start a fresh one: two questions ABOUT the donation, asked
together after everything the donation is.
**The zoom is the exception and is placed by LAYOUT, not by subject** — it
belongs to no group, so it is the one field that can be spent closing a row.
Without it the three retirement rates start one column short of a fresh row and
`retirementReturnAnnual` is stranded at the end of the row above, away from the
two that are read against it: "if it goes worse" and "if it goes better" mean
nothing except beside the figure they are worse and better than. **Anything
added to the group above the zoom must keep that in step.** The alignment is
exact at four columns; a narrower dialog wraps as it always did.
A field spec may be **`type: 'readout'`** — a figure the dialog WORKS OUT and
the reader never types. It renders as a `<p class="field-readout">` rather than
an input, so `readFields` skips it (a `<p>` has no `.value` and asking for one
throws) and nothing about it reaches `save()`; it is filled by `link` like any
other derived box, so it keeps up as you type. Its label uses
`aria-labelledby`, not `for`, because `for` cannot point at a `<p>`. It obeys
the rule that computed values are never persisted — this is the read-only end of
the same principle the balance branch applies with placeholders.
The **holding editor** uses two: Value (shares × price) and Share of account.
The dialog opened by saying "value is shares × price" and then never showed it,
and the second readout is measured against the pane as it WOULD be once saved —
every other row as stored, plus whatever is in the boxes right now — because a
share worked out against the old total disagrees with the table at the exact
moment it is being read. Both show an em dash, never `$0.00`, while a box is
empty: a half-filled row has no value yet, and a confident zero is a different
claim from "you haven't said". Its lookup checkbox is labelled "Look its price
up", NOT "…automatically": the longer label measured 193px into a 191px column,
wrapped, outgrew `label.field`'s `min-height: 2.5em` and pushed its checkbox
below the two figures beside it. The column is over 230px now that every dialog
is the one width, so that particular label fits — but the FAILURE MODE is the
thing to remember, not the figure: a label that wraps outgrows the two-line
allowance and drags its control out of line with its neighbours. Measure before
lengthening one.
A field spec may carry an **`action`** — a small button beside its box for a
move you'd otherwise make by hand across two fields, like the trip line's
"✓ Paid" folding Still due into Paid. It edits the FORM, like `link` does, so
nothing commits until Save; `type="button"` keeps it from submitting. The CSS
puts it UNDER its input, because alongside it shortens that one box and leaves
the row ragged against its neighbours.
A field spec may also carry **`newRow`** — this field starts a line rather than
completing the one above it, for a group of boxes that has to be read ACROSS
(the trip line's Paid / Credits / Still due). It is NOT `wide`: `wide` takes the
whole row, `newRow` only refuses to share the previous one. Two halves, both
required — `grid-column-start: 1` in the CSS, and a `closeRow()` in
`spansInGrid`, or the row arithmetic goes on counting the broken row as open.
And remember what `wide` is actually for: a text or money box is capped at 320px
whatever its cell is, so spanning a cell buys room for its **hint**, never for
its box. See the trip line under [A trip line splits into
parts](#a-trip-line-splits-into-parts-2026-09-12).
**Budget rows drag into place within their section** (`wireRowDrag`), the same
gesture as the tab bar and for the same reason — pointer events, not HTML5
drag-and-drop, which does nothing on a touchscreen. It takes three lessons from
the tabs: the capture goes on a container that never moves (`tbody`), because
`insertBefore` detaches the dragged element and a captured element leaving the
document loses its capture; the row is only picked up after 6px of travel, so an
ordinary click still opens its editor; and only the LABEL cell is a handle,
since every month cell already opens a cell editor of its own.
**One thing it does differently on purpose: the capture is taken when the drag
STARTS, not on pointerdown.** The tab bar owns its own clicks, but a row label
is routed by the delegated `data-edit` listener on `#views`, and a captured
container swallows the click that listener needs — capturing up front meant a
label that no longer opened its editor. For the same reason the trailing click
cannot be swallowed on the tbody: `render()` replaces that element before the
click arrives, so `rowDragEndedAt` tells the delegated listener to skip one.
**Accounts drag the same way**, in their own `data-sec="accounts"` group, and
the two lists cannot be dragged into each other. They are ONE list shared by
every year (`settings.accounts`), so reordering them in 2026 reorders them in
2019 — an account has one place in the plan — whereas budget rows are per year
and carry their new order into the years built ahead. Accounts are NOT gated on
`rowSort`, which sorts budget rows only. Both use `moveInList(arr, id,
beforeId)`; `moveRowBefore` is just that applied across a list of years.
`data-move` names the thing being moved in whichever list it belongs to, and
`data-sec` is the whole permission model: no stamp, no drag. It is absent under `rowSort === 'alpha'` (a display sort over an untouched
stored order — a row dragged there would spring back on the next render) and in
`viewOnly`. `moveRowBefore(yrs, id, beforeId)` is the persistence, and it is NOT
`swapRows`: a drag lands a row anywhere, which two neighbours trading places
cannot express. It matches by ID against each year's own list, never by index —
the years ahead are a rollover snapshot and a row can sit at a different
position in each — and it finds the destination AFTER removing the row, because
taking it out shifts everything below it up by one.
**Touch scrolls rather than drags, deliberately.** No `touch-action` is set on
the label, so a finger still scrolls the grid; the ↑↓ buttons in the row editor
remain the touch and keyboard path. Blocking `touch-action` on the pinned label
column would have cost vertical scrolling to gain a gesture that already has a
working alternative.
Deleting a budget category also deletes its orphaned cells — keep that.
**Every dialog sets `overscroll-behavior: contain`, and it is not cosmetic.** A
scroll container that has run out of scroll hands the rest of the gesture to its
parent, so reaching the foot of a dialog carried straight on into the page behind
it — the plan scrolling away under a dialog still open and still covering it.
Reported on a phone, where a dialog nearly always scrolls and the gesture is a
flick that does not stop at the boundary. `contain`, never `none`: the dialog's
own scrolling is untouched, only the hand-off is. **A new scrollable region that
sits OVER the page needs the same.** The inner `.checklist` deliberately does not
have it — chaining from it to the dialog around it is wanted, and the dialog is
what stops the page. Mirrored into Sprint Velocity, Flow Metrics and Golf
Handicap, which all carried the same default.
**Verifying this needs a real device, and the desktop preview pane will lie to
you.** Its synthetic scroll events are not hit-tested to the element under the
cursor — they go straight to the document, so the page moves and the dialog never
does, which looks exactly like the bug whether or not the bug is there. It was
reproduced, and the fix confirmed, in real iOS Safari on the simulator: same five
swipes, two of them past the dialog's end, then close and see where the page is.
**The toast is a POPOVER (`popover="manual"`), and that is the only way it can
be seen while a dialog is open.** A modal `<dialog>` sits in the browser's TOP
LAYER, which paints above every z-index in the ordinary document, so a toast
fired from an open dialog was drawn under it AND under its 55%-black backdrop —
invisible, indistinguishable from a button that does nothing. It was reported
that way, about the Share dialog's "Copy link", which is the case that has to
work: copying deliberately leaves the dialog open, so the toast is the only
thing that says it happened. **Anything else that has to appear over a dialog
needs the same treatment** — a bigger z-index cannot reach the top layer. Four
things `toast()` keeps doing: it raises the popover BEFORE writing the text (a
popover is `display:none` until shown, and a live region announces a change it
was present for); it reads a layout property in between, or the `display` flip
means the `opacity:0` state is never painted and the fade is skipped; it drops
out of the top layer 250ms after fading, so a spent toast is never parked above
whatever opens next; and it is `manual`, so nothing else can dismiss it and
Escape still belongs to the dialog underneath. The CSS undoes the UA's own
`[popover]` rules (`inset: 0`, `margin: auto`, a border and a background), which
would otherwise park it in a box in the middle of the screen. On a browser with
no popover support the attribute is inert and the toast is exactly the fixed
element it always was. **The same fix belongs in Sprint Velocity, Flow Metrics
and Golf Handicap** — all four share this chrome and all four had the bug.
- **Mirrored into Sprint Predictability, Flow Metrics, Golf Handicap and the two
  lottery calculators on 2026-08-20**, block for block. Two of those needed
  something this file did not: a single-line PROSE field that the TEXTAREA rule
  cannot catch (Golf's round note, PAPTrack's supply note), so the shared block
  now honours a `data-keep-caret` attribute as a by-hand opt-out. Nothing here
  carries it — every prose box in Money Map is a real TEXTAREA — but the
  attribute is wired here too so the block stays identical across the family.

Budget rows carry `section` (income/expense/transfer — display grouping,
inferred once in `coerceShape` for pre-section data, a stored value is never
re-guessed) and `role` (the balance math). Consistency is enforced ONE way:
a transfer role forces the Transfers section, but a Transfers-section row may
keep role `normal` (Roth IRA transfers — the far account isn't tracked, so
its money is ordinary cash-out). Row reorder moves within a section, and is
hidden when `settings.rowSort === 'alpha'` (which sorts at render time and
never touches the stored order). Accounts edit through the `account` section
(click an account row); deleting one is refused while a category still moves
money into it. **Everything user-typed goes through `esc()` on its way into HTML** — the app
builds markup with template literals, so an unescaped interpolation is an XSS
hole. That includes values you might not think of as user input: year keys and
account ids come out of a restored file. JSON that didn't come from this code
(`safeParse`, and the same reviver in the sync module) drops `__proto__`,
because `Object.assign` copies it with [[Set]] and would reassign a prototype.
Numeric fields that reach the page WITHOUT `esc()` (holding shares, trip/PTO
nights, PTO days, allowances) are forced to numbers in `coerceShape` (`num()`) —
several renderers interpolate them raw, so a string of markup in a hand-edited
or corrupted backup would otherwise execute. Coerce the field, don't just esc
the one sink: it closes the whole class. The money maps (comp, bonuses, limits,
donations, retirement amounts/contribs) are num()'d too — a string there is
only ever $NaN on screen, never markup, but NaN poisons every total it reaches.
**Prices come from Twelve Data (`api.twelvedata.com/quote`), not Alpha Vantage.**
The swap happened 2026-08-13 for two reasons that were never going to be fixed
by tuning: AV allowed 25 lookups a day against Twelve Data's 800, and AV's free
tier did not quote MUTUAL FUNDS at all, so a fund could never be priced however
much allowance was left. Twelve Data also answers with an HTTP status and a
`code` (401 wrong key, 404 unknown symbol, 429 out of credits) where AV returned
200 and a paragraph of English that had to be pattern-matched. **Yahoo was
evaluated and rejected on evidence, not taste**: it quotes funds with no key at
all, but sends no `Access-Control-Allow-Origin` header, so no browser page can
read it — reaching it needs a proxy, and a proxy puts the holdings on somebody
else's server. Stooq has no CORS either. Don't re-litigate this without
re-testing CORS first.
- `classifyQuote(status, data)` is the single pure decision — price / noQuote /
  throttled / limited / badKey / failed — and it is table-tested. The response is
  parsed **even when `res.ok` is false**, which is the whole benefit of the new
  supplier: a 401, 404 and 429 each say what happened, and bailing on `res.ok`
  would flatten them back into one shrug.
- **`throttled` and `limited` are both 429 and must never be merged** — the
  per-minute allowance clears while you read the message, the daily one doesn't.
  Twelve Data names which in its message ("the current minute"), so the test is
  a word rather than guesswork. Reporting a transient throttle as the daily cap
  told the reader to come back tomorrow when the fix was to press the button
  again; that bug predates the swap and must not be reintroduced by it.
- **`badKey` is its own outcome**, which AV could never express. Crucially it
  writes NO `noQuote` marker — a mistyped key must not blacklist every ticker.
- The key lives in localStorage **`fin-pricekey`** (named for the job, not the
  supplier). The old `fin-avkey` is deleted on load: nothing can call that host
  any more, and a credential that can't be used is only a liability.
- **Syncing the key was weighed and turned down (2026-08-26).** In `state` it
  would leave a plaintext copy in the Firestore doc — and since that doc is one
  opaque JSON string, no rule could ever protect the key on its own — plus a
  copy in every backup file, one careless line from `settings` and therefore
  from every share link. Encrypting it first (a passphrase through PBKDF2 into
  AES-GCM) closes the at-rest hole honestly, but it swaps typing a key per
  device for typing a passphrase per device and buys a forgot-passphrase path,
  a ciphertext version and a rotation story with it. For a free, read-only,
  quota-limited key that is a bad trade.
- **What carries it between devices instead is the BROWSER.** The Preferences
  field is `type: 'password'` — masked, `name`d, `autocomplete="current-password"`
  — so a password manager offers to save it and iCloud Keychain (or its
  equivalent) syncs it end to end encrypted, on a path this app never touches.
  `current-password` and not `new-password`: this is one existing key re-entered
  on a second device, and `new-password` makes Safari offer to invent one.
  `spellcheck=false` + `autocapitalize=off` + `autocorrect=off` are iOS, which
  otherwise capitalises the first letter of a 32-character key and autocorrects
  the rest — and the only report of that arrives a day later as "Twelve Data
  rejected the API key".
- **`password` is a field type in `buildFields`, not a one-off.** It carries a
  Show/Hide button in the same `.field-row` the action fields use (a masked key
  you cannot read back is a typo you cannot find), the button is `type="button"`
  so it never submits the dialog, and its accessible name is `${word} ${f.label}`
  with the visible word FIRST so voice control still matches what it can see.
- **It also carries a clipped ACCOUNT NAME (`autocomplete="username"`), and that
  is a bug report, not a nicety.** Charles's first real Safari save (2026-08-26)
  filed the key under the field NEXT DOOR as its username. Preferences is one
  `<form>`, so every text box in it was a username candidate and the manager took
  the nearest — which would change again the day somebody reorders the dialog. A
  password-only form has to name its own account. The field is `readonly`,
  `tabIndex = -1`, `aria-hidden`, and carries no `name`, so it reaches no
  submission and `readFields` (which looks up by id) never sees it.
- **The `.sr-only` goes on a WRAPPER `<span>`, not on that input** — on the input
  it LOSES: `.grid-fields > div > .field-row > input` is the more specific
  selector, so the "1px" field computed to 20×40. Clipped, so it looked right on
  screen while occupying a real 40px of the flex column. A clipped wrapper is
  absolutely positioned, so the input inside is invisible at any size and out of
  the flow entirely.
- **`input[type="password"]` had to be added to the 320px `max-width` list.** That
  figure was measured on THIS field — a 32-character key held whole — and changing
  its type silently dropped it out of the rule that exists for it. A test pins it.
  The field stays LAST in Preferences partly for this: a password cell is a row
  taller than its neighbours, and the last row is the one place that costs
  nothing. A test pins all of it against the source — the dialog is built from a
  spec at open time, so none of it is reachable through the hooks.
- **The CACHE, unlike the key, is `state.quotes` and therefore SYNCS** (asked for
  2026-08-17). The six-hour clock is a fact about the QUOTE, and the quote is the
  same on every device — left in localStorage it meant the laptop fetched a
  price, the phone received the price (holdings are state) but not its
  timestamp, judged the lot stale and spent the allowance fetching it all again.
  Things that hold it together:
  - **The key stays local and must never follow it.** That is the security rule
    above, not an oversight, and it is why the two live in different places
    despite being one feature. The consequence is worth knowing: a second device
    with no key still shows the synced prices and their "as of" line, and simply
    cannot refresh — which is the right trade.
  - **Top level, not `settings` and not `side`.** `settings` travels in FULL in
    every share link, and the cache is a list of the tickers somebody holds;
    `side` is tab data gated by SECTION_NEEDS. `buildSharePayload` assembles from
    a WHITELIST of top-level keys, so being top-level and unlisted keeps it out
    of a link by construction. There is a test on the placement, because the
    whitelist itself can't be reached from the harness.
  - **`coerceQuotes` is the boundary** — pure and pinned. A price is read
    STRICTLY, never through `num()`: a corrupt field turned into a
    deliberate-looking 0 is copied straight onto a holding by the write-back in
    `refreshPrices`, and a $0 holding is a wrong figure that looks like a real
    one. A `noQuote` marker carries no price. No `ts` means no clock, so the
    entry goes. **A ts more than an hour in the FUTURE is dropped** — this is the
    one field where another device's clock reaches ours, and a badly-set one
    would otherwise pin a price as "fresh" for years, since `freshWithin`
    measures `now - ts`.
  - **`coreOf` nulls `quotes` alongside `ui`**, or a quiet pass that learned
    nothing but a "no quote" marker mints an undo entry and ⌘Z walks back
    through lookups before reaching the edit somebody regrets.
  - **`writeQuoteCache` returns whether anything MOVED, and `refreshPrices`
    saves once** for the cache and the price write-back together. Without that a
    quiet pass pushes a byte-identical document to Firestore on a timer.
  - **The run report `fin-quote-run` deliberately stays local.** It says what
    happened on THIS device a moment ago — throttled, out of credits, offline —
    and `runIsToday`/`runIsRecent` age it; syncing it would have the phone
    announce a throttle it never hit against an allowance it never spent.
  - `adoptLegacyQuoteCache()` folds a browser's old `fin-quotes` in ONCE and
    removes the key. Entries already in state win (they came from a device on
    the newer arrangement), and a second run is a no-op, so a failed removal in
    private mode costs nothing.
  - Adopting a cloud copy written by a build that predates this EMPTIES the
    cache, because `finAdopt` assigns top-level keys wholesale and old builds
    carry no `quotes`. That costs one refresh, never a figure — the prices
    themselves live on the holdings — and it stops once both devices are current.
- **`priceProvenance()` puts the fetch time in the holding editor**, as the
  Price field's own `hint`, and the holding editor's `fields` is a FUNCTION
  rather than a list so it can be computed per row. This exists because the bar
  above the tables reports one time for the whole table and deliberately the
  OLDEST of them (`pricesAsOf` is a `Math.min`) — honest as a summary, "nothing
  here is older than this", and useless as provenance. Two holdings fetched
  hours apart both sit under the older heading, which is precisely what made a
  working mutual-fund lookup look like it had never run on 2026-08-13 and cost
  an hour of misdiagnosis. It distinguishes five states, and the one that earns
  its keep is **"you typed this over $X, fetched at…"**: a fetched price is
  copied into the holding but you may type over it, so a hint claiming "fetched"
  above a figure the reader corrected themselves would be the same class of lie
  it was added to stop. Compare, don't assume. Pure over the cache entry with an
  injectable `now`, so the wording is pinned by tests without a clock.

**The price bar is `priceBar(lists, whatItFetches)` and belongs to no one tab.**
It lived inside `renderInvestments` until 2026-09-17, which is the whole of the
bug Charles reported as "the donations tab doesn't appear to trigger the twelve
data lookup like investments and retirement": the giving fund is a holdings
table like any other and `priceLists()` always included it, so its ticker WAS
fetched — but only by a visit to another tab, and the Giving tab itself offered
no Refresh and said nothing about how old the price on screen was. Investments
was the only place in the app that ever asked. **The Retirement tab had the
identical gap and was fixed in the same pass** — its accounts list holdings and
it could neither date them nor ask for a price — so the rule now reads: a tab
that shows a holdings table carries the bar for it.
- `allTickers`, `stalePrices`, `pricesAsOf`, `priceBar`, `wirePriceBar` (the old
  `wireInvestments`) and `refreshPrices` all take the same optional `lists`, and
  default to `priceLists()` — all three tables. Giving passes
  `dafPriceLists()` and Retirement `retPriceLists()`, so each tab's count, its
  "as of", its per-ticker notes and the allowance its Refresh spends are its
  own. **Investments stays unscoped on purpose**: it is the price machinery's
  home tab, its title says "every holding", and one press that fetches the whole
  plan is worth having somewhere.
- **Scope what is ASKED FOR, never what a price is written to.** The write-back
  stays over `priceLists()` on purpose. Scoping it too was tried the same day
  and left the fund's VTI at $400 beside the brokerage's $333 on the next tab
  with nothing to reconcile them — the quiet pass looks up STALE tickers, and
  that ticker's quote was now fresh. A price is a fact about the TICKER.
- The three notes that are facts about the DEVICE — a rejected key, a throttle,
  a spent allowance — are shown whole on every bar; `missing` and `left` are
  per ticker and filtered to the scope. A fund whose one holding is fine must
  not report a failure that belongs to a table it doesn't show.
- **No holdings, no bar** — `state.settings.givingFund` on Giving, and
  `accts.some(a => a.rows.length)` on Retirement, where an account using the
  balance typed on it has no ticker to fetch. The quiet pass is wired either
  way and costs nothing: an empty scope has nothing stale. Four tests in "Every
  holdings tab's own price bar" pin the scoping and both empty cases.

The price lookup records its result per ticker (`fin-quote-run`) and every price
bar reports it: a count alone can't say WHICH ticker failed, and
the reasons differ. A holding carries `lookup: false` when it shouldn't be
quoted at all; a row called "Cash" otherwise fetches the real listed company
CASH and overwrites the balance with its share price. A tab with a bar tops
up its own stale prices when it opens, but a ticker that can never be quoted (a wrong
symbol, a wrong key, the daily limit, being offline) stays stale — and
`refreshPrices()` ends in `render()`, which re-opens the tab. Two separate
things keep that from becoming a request loop, and **they are not
interchangeable**:
- **`priceAutoTried`** is per ticker, and a ticker joins it only on a
  DETERMINATE answer — a price, or a genuine "no quote for that". It used to be
  stamped across the whole batch up front, including tickers the loop broke
  before ever reaching, which is why a run cut short after one quote gave up on
  every remaining holding for the rest of the page's life. That was the "it only
  does one at a time" complaint: the quiet pass never went back for them.
- **`priceCoolOffUntil`** is per run, and holds the quiet pass off for a minute
  after a batch ends throttled, capped or failed. That is what actually stops
  the render→refresh loop, which is what frees `priceAutoTried` to be honest
  about what was really asked. The manual Refresh button ignores both.
- **A NEWLY TYPED TICKER is looked up on the spot, on its own**
  (`refreshPrices(false, [ticker])` from `holding.save`). The six-hour cache is
  about the QUIET pass — it exists to stop the automatic top-up spending the
  allowance re-asking about prices that cannot have moved — and typing a ticker
  in is not the quiet pass; it is a deliberate request about one holding, as
  much as pressing Refresh is. Without it a new row sat at $0.00 until something
  else happened to trigger a batch, which reads as the lookup being broken.
  Three things keep it honest:
  - **Only when the TICKER is new or changed.** Correcting the share count on a
    row whose price you typed over yourself must not fetch over the top of it —
    that figure is a decision, and this dialog's provenance hint exists to
    record it.
  - **A named run writes back ONLY the tickers it fetched.** A whole-table
    refresh still restates every holding with a fresh quote, which is what
    pressing Refresh asks for; looking up one new ticker must not quietly
    restate a price you typed over elsewhere on the tab.
  - **`pendingLookups` remembers a named ticker asked for while a run is in
    flight**, and the finishing run kicks it off. A quiet background pass
    routinely holds the latch at exactly the moment a ticker is typed, and the
    run in flight was assembled before that ticker existed — dropping it there
    made the feature look intermittent, which is the worst way for it to fail.
- **The manual button also ignores the six-hour cache** (`stalePrices()` takes a
  TTL; a press passes `MANUAL_FRESH_MS`, two minutes, instead of
  `QUOTE_TTL_MS`). The six hours only ever existed to stop the AUTOMATIC pass
  spending the allowance on prices that can't have moved — refusing a deliberate
  press with "everything is less than six hours old" is the app arguing with an
  instruction. **The two minutes are not a token gesture and must not go to
  zero**: when a batch stops at the per-minute limit, the next press is how you
  carry on, and re-asking from the top would spend the whole next minute
  re-fetching what the last press already got and never reach the holdings it
  missed. Long enough for that hand-over, far too short to be a cache.
- **A `noQuote` marker in the quote cache** is the third, and the one that
  actually protects the daily allowance. `priceAutoTried` dies with the page,
  so a holding that can NEVER be quoted — a mistyped symbol, a row that isn't a
  security — was asked about again on every page load, spending a lookup each
  time and never getting anything back. It emptied Alpha Vantage's 25-a-day tier
  in an afternoon; it is kept at 800 for the same reason, since the drain is
  per page load and unbounded. A determinate "no price" writes
  `{ noQuote: true, ts }` into `fin-quotes` beside the real prices, and the quiet
  pass skips it for `NO_QUOTE_TTL_MS` (a day, so a symbol that starts being
  covered is still retried). The manual button ignores it like the others, and
  a `badKey` deliberately writes no marker at all.
  Two consequences to keep: `quoteFresh` must never read a marker as a price
  (it has none), and `pricesAsOf()` counts only entries that hold a price —
  a marker is stamped with the moment we ASKED, so letting it through dates the
  whole "prices as of" line from the last time a lookup failed.

**The refresh latch is a clock, not a flag, and that is not a refinement.**
`refreshingPrices` guards against two runs at once, but it was released only on
the line after the awaited fetch loop — and a `fetch` that never settles never
reaches any release at all: the await simply parks, nothing throws, so the latch
stayed true for the life of the page. From that moment `refreshPrices()` returned
at its own first line and **every press of ↻ Refresh did nothing, silently**,
while the bar went on showing the last completed run — which is how a daily-cap
message from the previous morning came to read as a live refusal. Three things
fix it and all three are needed:
- `AbortSignal.timeout(PRICE_TIMEOUT_MS)` on the request, guarded for browsers
  without it (an outright call would throw into the catch and break lookups
  entirely on the oldest browsers). This handles the ordinary case only.
- **The guard expires on wall-clock time** (`priceRunStartedAt` +
  `PRICE_RUN_STALE_MS`). This is the load-bearing one, because the timer above
  is exactly what cannot be trusted here: `AbortSignal.timeout` is throttled in
  a hidden document and may not fire while the tab is in the background or the
  laptop is asleep — the very situation that strands a request. Nothing has to
  fire for the button to come back.
- **`priceRunToken`**, so a stranded run that finally wakes hours later releases
  nothing it no longer owns and publishes nothing at all — it still holds its own
  `cache` snapshot and tally, and writing either would clobber whatever ran since.
A manual press during a genuine run now toasts instead of returning in silence:
a button that does nothing without saying so is how this hid for a whole day.

**The two failure notes are aged; the third is not.** `runIsToday` gates the
daily-cap note (the allowance resets each day, so yesterday's cap says nothing
about today) and `runIsRecent` gates the throttle note (it clears in about a
minute). The `missing` note has no clock on purpose — that a fund has no quote
is a durable fact about the fund, not news about this minute.

**Mutual funds DO have a free source, and it is the one now in use.** This
paragraph previously concluded the opposite and was wrong — Twelve Data's free
plan quotes FSKAX and VTSAX, proven against a real key before the swap, which is
what made replacing Alpha Vantage worth doing rather than merely tidier. A fund
returns the last NAV struck after the close (identical open/high/low/close,
dated the previous session), so a fund price is never live and never can be;
that is the instrument, not a fault in the lookup. The six-hour cache is
therefore more than fast enough for one.

The throttle/cap distinction now lives in `classifyQuote` (see above) rather
than in pattern-matched prose, but the RULE it protects is unchanged and is the
reason that function is table-tested: a transient throttle reported as the daily
cap tells the reader to come back tomorrow when the fix was to press the button
again. `run.left` is what the batch never
reached, so the tab can say how many are still to come rather than leaving a
bare "5 out of date" reading as a failure.
All three long-run charts (on the Progress tab) carry a `.chartkey` under them for the dashed projected
outline — the signal was explained only in the prose above the chart, which is
not where you look when wondering why two bars are drawn differently. Its swatch
is neutral, not either series colour: the DASH is the meaning.
**`yearSpending(yr, computed, y)` is a different question from `yearFlows`, not a
slice of it.** Money out counts every dollar that moved, transfers between the
reader's own accounts included, so a year that swept $40,000 into the brokerage
reads as a $40,000 year — which is why "what did I spend" needed its own figure.
It reads the row SECTIONS (`expense` and nothing else, unsectioned falling to
`expense` exactly as `renderBudget` does) rather than re-deciding what counts,
and that is the load-bearing part: the bar must equal the year's **Expenses total
on the Budget tab**, which the sub-line promises out loud and which was checked
against Charlie's real 2024/2025/2026 to the cent before shipping. Rows are
NETTED across the year, so a refund reduces what the year spent. A summary year
has no sections — the old sheets predate them — so it falls back to everything
that went out, i.e. the same figure as money out; the sub-line names the first
grid year and says so, rather than leaving 2019 and 2020 silently measured by
different rules. The reference line averages the RECORDED years only (a
projection is the plan's own guess, and averaging it in would move the line the
guess is measured against; an empty year is left out too — a zero there says the
sheet is blank, not that nothing was spent) and is **dotted, not dashed**,
because a dash already means "projected" on the bars and in the key beneath
them. Its legend is `reverse: true` for the reason the Giving chart's is:
`order` puts the line in front when it draws, and the legend follows the same
ordering unless told otherwise.
**The hovered bar fills SOLID (`hoverBackgroundColor`), and that is a fix, not a
flourish.** The tooltip is about five bars wide against 41px of bar spacing, and
Chart.js flips it to whichever side of the year it fits on — so from the middle
of the chart onwards it sits to the LEFT of the bar it describes, covers four or
five others and stops just short of its own. It was reported as the chart showing
the previous year's figures; the figures were right every time, hover-tested
across the row (2023 → title "2023", box spanning x 380–577, i.e. over 2018–2022).
The box cannot be narrower than its own sentence, so the BAR carries the
association: nothing else on the chart is solid, and `caretSize: 8` makes the one
part of the box that points at its year hold its own. Watch for this whenever a
tooltip grows a second line — the flip is silent and the chart looks fine in a
screenshot taken at the left-hand end. On a projected bar the fill hides the
dashed edge for as long as the pointer is on it, which is acceptable only because
the tooltip says "(projected)" in words at that moment.
Charts get a `summary` argument: a `<canvas>` announces nothing to a screen
reader, and a chart that can't be drawn shouldn't render an empty one. Chart.js
4's BAR element ignores `borderDash` (only lines and arcs honour it), so the
projected-year "dashed edge" on the flow bars is drawn by the `dashedBarEdge`
plugin, and those bars' solid border is turned off (a dash over a same-colour
solid reads as solid). The signal must never be colour alone — Charlie is
red-green colourblind.
- **`afterRaise(c)` is the one place a year's ending salary is worked out** —
  it was written out in seven, and Total comp, the "since last year" join and
  the bonus percentage are all built on it, so a second copy that drifted would
  be its own quiet bug.
- **Bonus % is derived, never stored** — `bonusShare(bonus, bonusBase(c))`,
  measured against the salary the year OPENED on, not what it closed on. A
  bonus arrives with February's merit raise but is earned against the pay you
  were on through the year before it, which is the opening figure — and that
  makes it agree to the basis point with the payroll system, which files the
  same payment under the plan year it was FOR and divides by that year's
  closing salary. Same number: every year opens where the last one closed.
  (Total comp still uses `afterRaise` — that is a total for the year, a
  different question.) It appears as a column in Bonuses by year and as a
  linked box in
  BOTH dialogs (the comp year's `bonus`, a bonus row's `amount`) via the shared
  `linkBonusPct(which, base, moneyKey)`. Ordering rule: type the percentage and
  the dollars follow; type the dollars, or move the SALARY box, and the dollars
  stand while the percentage re-derives — a bonus is what was actually paid.
  Changing the raise leaves it alone: the raise is not part of its base. A year
  with no comp record has no base, so the box disables itself and says why
  rather than showing a stale figure, and the grid shows an em dash.
- **One bonus, one place: `side.bonuses[year]`.** It used to be stored twice —
  there and again as `comp[year].bonus` — and nobody keeps two copies of a
  number in step by hand, so "Where comp stands" reported a $0 bonus and a
  Total comp short by the whole of it for every year the comp dialog had never
  been opened on. `coerceShape` carries a comp year's own figure into the map
  where the map has nothing, the MAP WINS where both exist (it is the one
  described as what actually landed, and it covers years with no comp record),
  and the source field is deleted so a deletion can't resurrect it. The comp
  editor's Bonus box and the Bonuses-by-year row are now two doors onto the
  same figure; renumbering a comp year takes its bonus with it, deleting one
  leaves it (what landed is still true), and an empty box removes the row
  while a typed 0 is kept as a statement — BOTH doors (`comp.save` AND
  `yearAmount.save`) enforce that last rule; the year-row door briefly stored
  0 for an empty box, minting a $0 bonus the reader never claimed. `limitsFor()` reads the map too, so
  the 401(k)/MAGI calculator can borrow a bonus for a year with no comp row.
**"Since last year" on the Comp tab is not a year-on-year comparison** — that
is the raise itself, one row up. `sinceLastYear()` checks the JOIN between two
years: did this salary pick up where the year before ended? The ordinary answer
is yes, so it reads **"as planned"**; a figure appears only when something other
than the annual raise moved the pay. It used to print `+$0.00 (0.00%)` for the
ordinary case, which made a column of perfectly normal years look like failed
sums — that was reported as a bug, and it was a presentation one, not an
arithmetic one. `against` names the year compared whenever a year is missing
from the table (2021 sitting under 2019), because calling that "last year"
without saying so is a lie.
**Figures show cents — `fmtMoney`, everywhere a number is a value.** The
whole-dollar `fmtMoney0` survives for exactly one job: CHART AXIS TICKS, where
`$100,000.00` on every gridline is clutter on a scale rather than precision. If
you add a table, card or chart tooltip, use `fmtMoney`. Rounding a salary to
the dollar was hiding the cents that "salary after the raise" turns on.
Percentages on the Comp tab are `.toFixed(2)`; the progress-bar `width:` styles
keep `.toFixed(1)` because they are layout, not figures.
Money fields are TEXT inputs, not number ones: a number input can render
neither `$` nor a thousands separator. `asMoneyInput()` formats on blur and
`parseMoney()` reads leniently — symbol, commas and spaces all fall away, and
an empty box is null rather than zero. Anything counted rather than paid (the
paycheck count) opts out with `data-money="off"`.
`.grid-fields > div` sets `display: flex`, which outranks the browser's own
`[hidden] { display: none }` — the explicit `div[hidden]` rule is what actually
hides a field, and without it `showIf` looks like it works while changing
nothing on screen. A field spec may carry `showIf(values)` — `buildFields()`
re-evaluates on every select change, which is how each rule shows only its
own setting — and `hint`, a line under the input for a field whose label can't
carry the whole story. Retirement accounts are a generic list
(`side.retirementAccounts`) with a `type` and their own `contribs` by year;
the old fixed `k401` fields and the separate `rothContribs` map migrate once
in `coerceShape` and the sources are emptied so deletions can't resurrect
them. Nothing about Roth IRAs is special-cased in code.
A section may carry **`link(key)`**, called on every keystroke in any input AND
on any select change (picking from a list is as much "one box filling in
another" as typing is — it is what suggests a child's goal target date): one
box filling in another as you type. It reads and writes the FORM, never the
state — nothing is committed until Save, and setting `.value` fires no `input`
event, so there is no loop. The comp editor is the user: **Raise % and Salary
after the raise are one fact written two ways**, so typing either fills the
other, and changing the Salary moves whichever of the two followed from it (the
raise you were given is the fact, so the new salary re-derives — unless there is
no raise yet, in which case salary + the quoted figure are what give it).
`after` is NEVER stored; it is `salary × (1 + raisePct)`, exactly as the Comp
tab has always computed it. Going the other way, `raiseFor(salary, after)`
returns the ROUNDEST percentage that still reproduces `after` to the cent — a
letter says 2.5%, not the 2.500004% the rounded cents imply — falling through to
6dp only for a genuinely flat new salary. That is why `raisePct`'s field spec
sets `dp: 6`: `percent` fields default to 2dp (0.01%), which is plenty for a
rate you type but loses dollars on one derived from a salary.
`EDITORS[x].fields` is called with `(ds, isNew)`, which is how a section can
offer something only while adding — the trip editor's template picker is the
one that uses it. PTO entries carry `from`/`to` ISO days rather than a free-text range; the old
text is read once in `coerceShape` using the year it's filed under, and text
that doesn't parse is kept and still displayed. Dates are formatted by slicing
the ISO string, never by building a Date — a bare ISO day parses as UTC
midnight, which renders as the day before west of Greenwich.
**A year with no donations in it is not drawn** — `renderGiving` filters empty
buckets (needed at render time: deleting the last row of a year empties one
mid-session) and `coerceShape` + `dropDonation()` delete the bucket outright, so
an emptied year can't sit in a backup and come back on restore.
**`settings.givingFund` shows or hides the donor-advised fund section** — not
everyone has one, and the donations themselves have nothing to do with it, which
is why they are always drawn and the paragraph explaining how they file lives
outside that card. Defaulted once from the data like `paycheckRule`: on if there
is a holding in the fund or any donation with a `funding`/`grant`, off for
cash-only giving, and never overruling a choice already made. Turning it off
HIDES, never deletes — the holdings come back intact.
**Donations sort by date, oldest first, undated last** — `data-idx` stays the
position in the STORED list, which is what every edit, delete and move keys off,
so never sort the array itself. A donation carries `pending`: planned, not yet
made. Planned ones are OUT of the year's totals (counting money you haven't
given would overstate the year and the deduction) and called out after them;
the row reads italic plus the word "Planned", the estimate convention, never
colour.
**Giving as a share of income counts what LEFT YOUR OWN ACCOUNTS** —
`givenOutOfPocket()` is fund deposits + cash gifts, magnitudes (a cash gift is
typed +1000 one year and −1000 the next in real data), planned rows excluded. A
**GRANT is deliberately not added**: that dollar was given the day it went into
the fund and is already counted, so folding the grant in would double every
percentage on the tab. The denominators: gross is the Comp tab's total comp
(`afterRaise` + the bonus), take-home is the year's PAY rows only, through
`isPayRow` (the paycheck rule, or a name whose slug is in `PAY_SLUGS` — which is
what makes a history year, whose rows all carry rule `none`, work). A tax
refund, a dividend or a reimbursement is money in but is not pay. `takeHomePay`
reads the COMPUTED cells for the same reason `yearFlows` does — a year still
running must count its projected months, or the share of income reads several
times the truth for eleven months and then snaps back. **A missing denominator
is a dash, never a guess**: no comp record, or nothing in the budget that looks
like pay, and the tile says which. `givingStats` is the ONE pass both the year
cards and the chart read, so the two can't drift; every meter is scaled to
`givingCeiling` — the biggest share any year reaches, rounded up to a whole
percent, floored at 5% — so a year's two bars compare with each other AND with
the years above and below. The over-time chart is drawn only from a second year
(one point is not a trend), mixes bars on a dollar axis with two lines on a
percentage axis, and tells the lines apart by DASH as well as colour; the
diamond points and dashed bar edge mark a year that hasn't finished, keyed off
the calendar year rather than `yearIsProjected` — what matters there is that the
DONATIONS are partial, not that the grid is. `dashedBarEdge` skips non-bar
datasets: a line's points have no `base` or `width`, and `strokeRect` would be
handed NaN on every frame.
**A year still running PROJECTS to what it is heading for, because the two
halves of that fraction were being measured over different spans.**
`takeHomePay` reads the COMPUTED cells, so the denominator has always been the
whole year — twelve months of pay, most of them projected. The numerator was
what had actually left by today. Eight months of giving over twelve months of
pay is not a share of anything: it read low all year and jumped in December,
which is the one shape a reader takes as news. `plannedOutOfPocket` is the
mirror of `givenOutOfPocket` — planned fund deposits and cash gifts,
magnitudes, **a planned GRANT deliberately left out for exactly the reason a
made one is**: that dollar left the account the day its deposit did, and
folding it in would count the deposit twice. This is why the projected tile and
the sub's "more is planned" line name different figures without either being
wrong, and both say which they are counting; don't "fix" the discrepancy by
making them agree.
`givingStats` grew `running`, `planned`, `projected`, `projGrossPct` and
`projTakePct`, and took an injectable `today` for the reason `drawdownYears`
has one — whether a year is running decides whether it projects, and a test
that cannot move the date can only pin the answer for the year it runs in.
`buildGivingChart` reads `running` off the stats instead of working it out
again; the tiles and the chart answering that question separately is exactly
how the two would come to disagree. **`projected` is ABSENT, never equal to
`given`, when there is nothing to project** — a finished year, or a running one
with nothing planned — which is what leaves the tab untouched for anyone who
doesn't plan giving ahead, and what stops a fourth tile appearing to repeat the
first. A planned row in a year that is OVER is stale, not forward-looking:
`planned` still counts it so the sub can name it, `projected` stays null.
`givingCeiling` takes the projected shares into its max or the biggest figure
on the tab is the one thing the scale wasn't drawn to hold.
**The projection never displaces a figure of record, and it is read DOWN a
column.** The row of three actuals is exactly what it was; a year with giving
still planned in it grows a SECOND ROW under it saying the same three things
about where the year is heading — dollars over dollars, share over share, so a
projection sits directly beneath the figure it projects. Six tiles or three,
never a mixture, and no second figure hidden inside a tile: the first attempt
folded the projected shares into the actual tiles' feet and it was overlooked
on screen, because a foot is where a tile explains itself, not where it makes a
second claim.
`.goalgrid.pairs` is `repeat(3, minmax(0, 1fr))` — FIXED thirds, never
auto-fit, for the reason `.cards2.pairs` is fixed halves: auto-fit would put
all six on one line on a wide screen and break the pairing at most widths in
between, and the whole point is that the columns line up. One breakpoint at
760px drops it to a single column rather than letting it pass through two,
which would pair each tile with the wrong partner.
A projected tile is the SAME tile with `est` on it — one shape, so the two ends
of a column cannot drift into being different things. `est` carries the
estimate convention: italic figures and a DASHED meter rail (`.goal.est .bar`),
which is the charts' "dashed means not settled yet" said in the vocabulary a
tile has. Never a colour.
**A missing denominator is explained ONCE per column, on the actual tile.**
`givingStats` guarantees a projected share is null wherever its actual one is,
so the tile underneath renders its dash with no `.foot` at all — repeating "No
salary recorded for this year" directly below itself says nothing and reads as
two separate faults rather than one. This is the case a 2027 with planned
giving and no comp record hits, so it is not hypothetical.
**A year of giving CLONES FORWARD, and the copy is a plan.** Each year card's
addbar carries "⧉ Clone to 2027" beside Add donation, and the button names the
year it will write — because that year is `nextUnplannedYear()`, the first one
with NOTHING in it, which is two along once 2027 already holds a plan. That
walk is the safety property, not a nicety: cloning into a year that already had
one would double every figure in it silently, so a clone can only ever CREATE.
It also means the button can be sat next to Add donation without a guard.
`cloneDonationsForward(st, from)` copies EVERY row, the done ones and the ones
already only planned — what is being cloned is the SHAPE of a year's giving,
and last year's intentions are as much a part of that as its receipts. Every
copy lands `pending`, which is the point rather than a detail: it can never
inflate a figure of record, and it feeds the PROJECTION instead, which is the
honest place for giving you have decided on and not yet done. `deductible` and
`note` carry; the source year is not touched.
**`reDate` moves a date by STRING and never builds a Date** — a bare ISO day
parses as UTC midnight and renders as the day before west of Greenwich, the
rule this whole app formats dates by, and `setFullYear` walks straight into it.
**29 February lands on the 28th**, never 1 March: rolling forward would move a
gift into another month to preserve a day-of-year nobody chose. Anything that
isn't a full ISO day stays dateless and keeps sitting in the bucket it is in.
**`dropDonationYear(st, y)` is the counterpart** — "🗑 Delete 2026", the house
shape `deleteYearBtn` already uses. It takes the BUCKET, not just the rows, for
the reason `dropDonation` does: an emptied bucket would ride along in a backup
taken before the next reload and bring the card back on restore. It returns the
count removed and **null, never 0, when there was nothing there**, so the
caller can tell "I deleted none" from "there was nothing to delete" and skip
announcing an edit that never happened.
**Its confirm says undo covers it, and that is TRUE here** — `coreOf` excludes
only `ui` and `quotes`, so a year of giving is in the undo ring like any other
edit (proven on screen: delete, ↩, all seven rows back and still planned).
Don't copy the budget year's "no undo beyond a backup file" wording across;
for this action it would be a lie.
Both buttons live inside `.addbar`, which `stripEditAffordances` removes
wholesale — so a shared read-only link carries neither, with nothing extra to
remember. Both refocus the button that was pressed after the re-render, the
trap every other re-rendering control here already avoids.
**On the chart the projection is DRAWN, not plotted**, so `dashedBarEdge` grew
`opts.to` — per-index values the dashed rectangle reaches instead of the bar's
own top, absent everywhere else so the two Progress charts are bit-for-bit what
they were. Two traps, both found on screen:
- **the bar's own top must be stroked SOLID first** (`if (top !== y)`). A
  running bar carries a transparent border — this plugin is what outlines it —
  so with only the dashed rectangle the end of the real figure was marked by a
  change of fill two shades apart, the gap the caption promises was invisible,
  and the whole bar read as the projected total. Solid box below, dashed box
  carrying on above; they share a base and a width, so the sides say the same
  thing as the tops.
- **the y scale has to be told**, via `suggestedMax`. No dataset holds the
  projected value, so the scale would happily end below the dashed outline and
  clip the one thing it is there to show.
The two percentage LINES stay on the actual figures — a line point cannot be
two values at one x, and a second dashed line on a plot whose lines are already
told apart by dash would be two signals in one costume. The percentages get
their projection in the tiles, the tooltip (in whichever unit the hovered
dataset is in) and the aria summary.
**A projection is marked per MONTH, not per year — `enteredThroughOf(st, y)` is
the one boundary and `yearIsProjected` is now just a question asked of it.**
The Goals tab's "Where the Total Is Heading" line dashed whole years built ahead
and drew the live year solid to December, so next August — a figure chained off
eleven months of estimated category cells — was drawn exactly like last January.
That is the same lie the `kindAt` rule exists to prevent one level down, and the
chart was the last place still telling it. `goalChartPoints()` is pure so the
boundary is pinned by tests, and `renderGoals` reads its caption ("Entered
through Jul 26 — everything after that…") off the SAME points the chart is drawn
from, so the sentence and the curve cannot drift apart. A pinned or summary year
returns `${y}-12`, which is what keeps history solid all the way through. The
tooltip still distinguishes "(estimate)" from "(year built ahead)" — both are
projections, but they are not the same news.
**The retirement projection carries a dotted rule per person, and the horizon
now bends to fit them.** `retirementMarkers(st, labels)` is pure and takes the
CHART'S OWN LABELS, so a rule can never be drawn at a year the chart hasn't got
— a marker clamped to the edge would be a lie told in the one place nobody
would check. Only an adult with both a birth month and a retirement age gets
one (`retirementYearOf` already refuses everyone else, children included);
people retiring in the same year share ONE line, because two rules a pixel
apart is a smudge. The rule is DOTTED and neutral for the reason the spending
chart's average line is: the projection itself is dashed, and a second dashed
thing on the same plot would be two signals in one costume. The name carries
the meaning, never a hue.
`retirementHorizon()` is why the 25 years became a FLOOR: somebody in their
thirties retires past the end of a 25-year chart, which is the reader whose
marker matters most and the only one who would never see it. It stretches to
two years past the last datable retirement — the headroom is not cosmetic, a
rule against the right-hand edge has nowhere to put its name — capped at
`RET_YEARS_MAX`, because a mistyped retirement age must not flatten twenty-five
real years into the left-hand inch. `retMarkerNote()` says out loud who has no
rule and why; a marker that silently isn't drawn reads as the app lacking the
feature rather than as a question nobody has answered.
**The retirement projection SPENDS THE POT DOWN, and the arithmetic is one pure
function.** `drawdownYears(st, thisYear, span)` returns one record a year
(`{y, open, growth, contrib, income, spend, draw, short, close, phase}`), and
the chart, the year-by-year table and the three tiles are three views of
exactly those records — the `givingStats` arrangement, pure over state with an
injectable today. `drawdownOutlook` and `drawdownMarkers` read the same rows.
Things that are load-bearing and will look arbitrary later:
- **Growth on the OPENING balance, then contributions** — bit for bit the old
  `bal * (1 + r) + contribs[y]`. The accumulation half of this chart must not
  move by a cent: a reader who knows their 2045 figure would find it changed by
  a feature about 2060. **`the accumulation half is exactly what it always was`
  recomputes the old formula inside the test and compares** — it is the
  regression guard the whole feature rests on, and it must never be relaxed.
- **`spend` and `safeRate` are ABSENT, never 0, when unset.** Absent is what
  leaves an untouched plan's projection climbing exactly as it always did; a
  stored 0 would be a claim that the household spends nothing. The editor
  DELETES on an empty box for the same reason.
- **"Retires at 55" is four dates, and the reader picks one.** The first version
  silently chose 1 January of the year you turn 55 — the only one of the four
  nobody means — because `retirementYearOf` sliced the year off the birthday
  month and the drawdown started at the top of it. `person.retireWhen` is
  `birthday` (the default, and absent when it is), `jan-that-year` or
  `jan-after`; `retirementMonthOf` is now the primitive and `retirementYearOf`
  is its year, so every existing caller moved with it for free. `retireAge`
  takes halves, because "not a day before 59½" is a real decision made for real
  tax reasons and it only needs month resolution to express.
- **The first year of retirement is usually a PART year, and is pro-rated.**
  `retiredShareOf(y, fromMonth)` is `(13 - month)/12` in the year they go and 1
  after it. Retiring in November is two months of spending; calling it twelve
  overstated that first withdrawal six-fold. Income is deliberately NOT
  pro-rated with it — an income row's start year is the reader's own statement,
  not something to be second-guessed by somebody else's retirement month.
  **The safe-rate check is measured on the first WHOLE year** (`outlook.rateYear`,
  distinct from `firstDrawYear`), or it would call a plan safe on the strength
  of a two-month year; `outlook.partYear` is what makes the card say the two are
  different years instead of quietly showing one under the other's label. The
  year-by-year table's age column reads December, not mid-year, so the row where
  somebody retires at 55 doesn't say 54.
- **The projection can be drawn three ways** — `drawdownScenarios` returns the
  plan at your rate plus the optional `settings.retirementReturnLow`/`High`.
  **Both absent by default**, so the chart is the single line it always was
  until there is something extra to say. `shiftRates(st, delta)` SHIFTS every
  rate by the same points rather than replacing them: an account you said grows
  at 3% while the plan assumes 7% is a statement about how it is invested, and
  a worse market should knock both down rather than flattening them to one
  figure. It returns a copy, and `delta === 0` returns the state untouched.
  **Drawn as a BAND, not three lines**, and that is the design: three curves
  would need three ways of telling them apart, and the only ones left are
  colours (none to spare, and hue may never carry meaning alone here) and more
  dash patterns (loose is saving, tight is drawing — both spoken for). A filled
  range reads by POSITION and leaves the existing line untouched; `--accent-bg`
  inside, `--border-strong` on the edges, no colour invented. The band's two
  datasets must stay adjacent and ahead of the main line, since `fill: '-1'`
  fills to the dataset before it, and the tooltip checks `datasetIndex` so an
  edge never borrows the middle line's story about a withdrawal it never made.
  **THREE ASSUMPTIONS, NOT A PROBABILITY BAND** — said in the chart key, in the
  costs card and in the Preferences hint, because the app has no distribution
  behind these and a band that read as a confidence interval would be the most
  authoritative-looking wrong thing on the tab. Do not add one without a model
  that earns it.
- **The projection grows POTS, not one balance** (`retirementPots`). Each
  retirement account is a pot with its own `rate` (`accountRate` — the account's
  own, else Preferences; **absent means follow Preferences, and a 0 is a real
  statement**, so `coerceShape` reads it strictly rather than through `num()`,
  which would turn a corrupt field into a deliberate-looking 0%). Two extra pots
  carry the 401(k) deferral, which no account owns: the app has never asked
  which of five 401(k)s it lands in, and nominating one would invent an answer.
  **BALANCES follow each account's own type** — the accounts have distinguished
  a pre-tax 401(k) from a Roth one since the day they had types, and saying the
  deferral "counts as Traditional" over the top of that was rightly called
  confusing. The one thing that could not say which was the LIMIT CHECK, which
  holds a single percentage; **`limits[year].rothShare`** (and `.by[personId]`)
  settles it, splitting the deferral into a Roth pot and a pre-tax one.
  **It is 0 unless set — exactly the old behaviour** — and is clamped to 0–1 in
  `limitsForIn`, the single read point, so a hand-edited 500% cannot drive the
  pre-tax side negative. It changes two things and deliberately not the third:
  the Roth part lands on the Roth side of the split, and it does NOT come off
  the MAGI (a Roth contribution is made from income already counted, and
  subtracting it would understate that check in the direction that says "you're
  fine"). The yearly 401(k) limit is untouched — it covers both together, which
  is why "You put in" adds them up. A typed contribution row against a named
  account still wins, at that account's rate.
  **Each pot is rounded to the cent every year** — with one pot that makes the
  loop bit-for-bit the single balance it used to carry, which is what the
  accumulation guard pins.
  **The withdrawal is taken PRO RATA across the pots** and that is deliberate:
  which account you would spend first is a tax decision, this app models no tax,
  and proportional drawing is the only split that expresses no opinion. Do not
  "improve" it into a withdrawal-order strategy.
  `retirementSplit(st, thisYear)` is Traditional against Roth today AND at the
  month the pot starts paying — the mix being what decides how much of a
  retirement is taxable, and the top-of-tab bar only ever showing today. Its
  loop compounds rounded-to-the-cent per pot per year EXACTLY as
  `drawdownYears` does (it briefly compounded unrounded, which agreed on
  round fixtures and drifted by cents on real ones). There is a test that its
  total equals the pot the chart draws that year — cent for cent, odd rates
  on purpose; if those ever disagree, one of them is lying about somebody's
  retirement.
- **`RET_TYPES` lives ABOVE `let state = load()`** because `coerceShape` reads it
  to settle an account that arrived with no `kind`. A const below that line is
  in its temporal dead zone at load time and the ReferenceError is swallowed —
  the whole workbook comes up empty. It was moved for exactly this reason.
- **Contributions come from BOTH places the app records them.**
  `plannedContribs(st, thisYear, span)` is the one source the projection reads:
  the per-year IRA rows (`contribYears`), an IRA's latest figure CARRIED into
  the years it has nothing typed for, PLUS each 401(k) card's RATE, which is how
  most people actually hold the figure.
  **A typed year always wins, in both directions** — that is the escape hatch
  that makes the carry safe, and a typed 0 is a year they really skipped. **A 0
  in the NEWEST year stops the carry entirely**: the last thing you said about
  an account is the current statement of it, and understating what goes in is
  the safe direction for a retirement projection to be wrong in.
  **Only an IRA carries** (`isIra`) — a 401(k)'s pay-in comes from its
  percentage, so carrying its typed rows too would count the same money twice.
  An IRA stops at its OWNER's retirement, or at the household's first for one
  nobody has been assigned; unlike a 401(k) rate, a dollar figure still means
  something on a plan that never named anybody.
  `iraOutlook(st, thisYear)` is the per-account view behind "Where the IRAs
  Land" — balance now, what is still to go in, and what it is worth by the month
  the paying-in stops. **It copies `drawdownYears`' growth convention exactly**
  (year zero untouched, then growth on the opening balance, contribution on
  top): two views of the same money compounding differently is the sort of
  disagreement nobody catches until the figures are years old, and there is a
  test that both count the identical contribution stream. The rate is
  carried forward in today's money until that person's own retirement and
  pro-rated across the year they go — the mirror of `retiredShareOf`, so ten
  months' pay-in and two months' spending add to one year. The projection read
  only the first source at first, and a plan with its percentages filled in
  showed "Paid in —" for forty years while understating itself badly; that is
  how it was found. Two traps worth keeping: **only an earner the plan can DATE
  gets projected contributions** (no retirement month, nothing to stop
  contributing at, and a projection paying in at 95 is worse than one paying in
  never), and **`plannedDeferral` carries the latest year that records a RATE,
  not the latest year of any kind** — a comp year added ahead has a salary and
  no percentages, so reading the last year of any kind would silently carry a
  zero and empty the whole projection.
  `limitsFor(year, personId)` keeps its exact pinned one-argument behaviour; the
  state-taking core is `limitsForIn(st, …)` underneath, the same arrangement
  `contribYears` got.
- **The pot starts paying at the FIRST retirement in the household**, never a
  year in the past. Two people retiring in different years is a DATA question,
  not a branch: the one still working puts their pay in Other Retirement Income
  with an end year. Splitting the spending target by who has retired needs a
  model of who pays for what share of a household, and every household would
  disagree with whatever ratio shipped — don't build it.
- **Income only ever offsets a withdrawal.** Before the drawdown starts `spend`
  is 0, so income does nothing to the pot: money received while working is
  spent, not saved, and the app cannot know otherwise. The record still carries
  it so the table can show it.
- **A year has to be a YEAR.** `num()` turns anything it can't read into 0,
  which is right for an amount and a disaster for `from` — `from: 0` matches
  every year on the chart and would pour a pension into 2026. `coerceShape`
  drops an implausible year instead, and a row with no start year never
  arrives. There is a test.
- **`side.drawdown`, never `side.retirement`** — `coerceShape` does
  `delete s.retirement` on every load (the old imported free-form rows), so a
  branch by that name would vanish on the next refresh.
- **Not in `settings`.** `buildSharePayload` sends `settings: state.settings`
  unconditionally, so anything there rides in EVERY link, including a
  holidays-only one. What a household spends is not that.
- **No RMDs and no Roth-vs-traditional withdrawal order, ever.** Same rule as the
  MAGI threshold and for the same reason: every one of them is a figure with a
  year attached. **Tax itself is no longer on that list** — the drawdown is
  growing a gross-up off the bracket tables the reader types (see "Tax" below).
  Until a table exists the projection is exactly what it always was, and the
  `.note info` above the chart still says the pot is one pot.
- **`SAFE_RATE_DEFAULT` is where the box starts, not advice.** 4% assumes a
  particular mix, a particular length of retirement and one country's history,
  none of which this app checks, and the hint says exactly that.
- **`planToYearOf` shares `retirementYearOf`'s guard** — a plan-to year exists
  exactly where a retirement year does, which is what stops a half-filled
  person stretching the chart forty years for a drawdown they aren't in. The
  default is applied at the point of use and NEVER stored: a stored 95 would be
  a figure the reader never typed sitting in their backup looking like a
  decision. `RET_YEARS_MAX` went 50 → 75 because at 50 a thirty-year-old
  planning to 95 loses fifteen years of their own drawdown.
- **The chart carries three marks and none of them is a colour**: a loose dash
  while saving, a tighter dash while drawing, a dotted rule for a retirement, a
  solid one for the pot running out (`retirementMarkerLines` reads `m.dash`).
  `drawdownMarkers` is concatenated with `retirementMarkers` rather than folded
  into it, so that function keeps its signature and its tests. **Other income
  is deliberately not a second series** — a flow in tens of thousands against a
  balance in millions draws as a flat line on the floor, and there is no colour
  to spare; it lives in the tooltip and its own table.
**A paragraph explaining a section is a `.note info`, never a `.card`.** A card
promises figures underneath it; one holding nothing but prose leaves the reader
waiting for a table that never comes, which is what the Donations intro was.
The class is **lifted verbatim from Team Dashboard's `.note`** rather than
invented here — the family already had the shape, and a second one would be
exactly the drift the theme rules exist to stop. Only the `info` variant is
carried across; if this app ever needs a status note, copy TD's `ok`/`err`
variants across too rather than re-deriving them. Same reasoning put the giving
tiles' info dot on the LABEL, which is where Sprint Velocity and Team Dashboard
put one on a `.tile`: trailing the foot it landed wherever the sentence happened
to wrap.
**A donation carries an `event`** — the walk, ride or appeal it was given
through — between the foundation and the cause, in the dialog and in the grid.
It is a plain text field, escaped at the sink like `foundation` and `cause`, and
older rows simply have none; nothing tries to split an existing foundation name
into the two, because " - " in a charity's own name is not a separator.
**A field explains itself in its own `hint`, not in the dialog's `sub`.**
Preferences had grown an eight-line paragraph describing five settings at once —
one more sentence each time a setting was added — until the thing you came to
change was unfindable. Its sub is one line now. A `type: 'check'` box is
centred in the 40px an input occupies (`margin-top:10px`), NOT `margin-top:auto`
— that pinned it to the bottom of its cell, so it drifted with however many
lines its hint ran to.
**A donation is filed under the year its DATE falls in**, so editing one whose
date sits outside the table it was in moves it to another table further down
the page — which reads as the row vanishing, especially when you only came to
fix a name. `donation.save` returns a "Moved to 2025 — dated Nov 1 2025" toast
whenever the bucket changes (and "Added to" for a new one). Don't make the move
silent again; a dateless row stays put and says nothing, which is right.
IRA contributions edit through the `contrib` section — one row per (account,
year) so each one is clickable, rather than a field buried in the account
editor. `side.limits[year]` holds the inputs to the two calculators (401(k) limit,
Roth MAGI) and prefills from `side.comp` on first open. App-wide preferences
(currency code — validated against `Intl.supportedValuesOf('currency')`,
since Intl renders unknown codes literally rather than throwing — PTO
default, row sort, the paycheck-rule toggle, the dividend fallback rate, the
assumed retirement return, and the price-lookup key) live behind the header's
Preferences button; `buildMoneyFormats()` rebuilds the formatters on every
render.
**Every note a year holds is gathered at its foot** by `notesOfYear(st, y)` —
row notes, cell notes, the per-part notes of a split month, the note on an
account month (`balAdjust[bid|m].note`, stated balance or not — see A Note On A
Balance Month), and the `extraNotes` that arrived with the import (whose `where`
carries a redundant "2015!" sheet prefix, stripped on the way out). A note is
written where it belongs and then impossible to find again: one dot in a
twelve-by-forty grid. The collector is pure over state so it can be tested;
`yearNotes(y)` renders it, and returns '' when there are none so the section
isn't drawn at all rather than sitting empty. Each line carries the cell it
came from and opens it on click — wired in `wireBudget`, because the list sits
outside `.grid` and the grid's own listener can't reach it. The list is GROUPED BY MONTH
(`<h3>` per month, "Not tied to a month" for row and imported notes, and no
headings at all in a summary year, which has none) and the GROUPS flow into
columns so a year of them fills the card. `break-inside: avoid` keeps a month
whole, which is what makes columns safe here — a plain two-column list of notes
read as one line, which is why it isn't that. A summary year is one unheaded
group, so `.notegroups.flat` moves the columns down onto the LIST; leaving them
on the group would park the whole thing in column one. The month lives in the
heading only — `notesOfYear` hands back `where`/`extra`/`m` separately rather
than one pre-joined label, so it isn't repeated on every line. The note text is
`white-space: pre-wrap` — a note
is typed into a textarea over several lines and has to read back the way it was
written, which collapsing it to a paragraph destroyed. A multi-line note puts
its label on a line of its own (`li.multiline`); a one-liner keeps the label
inline after an em dash, because giving every short note two lines doubles the
list for nothing.
**The notes are their own BOX under the budget**, not a panel inside it: they
answer a different question from the grid, and a box nested in a box gives the
reader two headers to fold and no way to guess which one they shut. `renderBudget`
appends `yearNotes(y)` after the grid or summary card; both fold through the one
mechanism below.

## A trip line splits into parts (2026-09-12)

Asked for by Charles, looking at a `$134.90` "Excursions" line that was three
excursions: *"being able to split trip lines like budget rows would be helpful"*
— plus a **merchant** field, asked for in the same breath.

**It is the split month's bargain, one money column wider.** A budget cell may
carry `parts`, its `v` stays their sum, and the engine, the subtotals and every
chart go on reading one number per month. A trip line carries `parts` the same
way, and its THREE figures — `paid`, `credits`, `due` — are the sums. So the
card's footer, `vacationYearStats`, the year chart, Find and a share link all go
on reading a line exactly as they did, and not one of them was touched. There is
a test that says so outright: the same trip written plain and written split
charts the same figure.

- **A part is a miniature line, not a bare amount, and that is the whole reason
  to split one.** `{ label, merchant?, paid, due, credits?, note? }` and its own
  **✓ Paid** — so a split can say "the snorkel trip is paid and the catamaran
  still isn't". A part that could only carry one amount would break a figure
  down without being able to break its SETTLEMENT down, which is the question a
  trip line is actually asked.
- **AND ITS OWN NOTE, added the same day it shipped without one.** The first cut
  gave the parts five facts and withheld the sixth on the reasoning that "a note
  is prose about the WHOLE line, and five sentences hidden one per part is a
  place for something to be written and never read again". The first real split
  line disproved it inside a day: `Stays`, three of them, each a different
  Airbnb, all three booking links stacked in the LINE's note with nothing to say
  which was which. Charles: *"give each part its own notes section similar to
  the budget row breakouts. it can be a text box under each that spans the whole
  window since there are 5 inputs already"* — and the budget's split month had
  had a note per amount all along, which is the precedent that settles it.
  - The spec entry is `{ key: 'note', label: 'Note', type: 'note' }`, LAST, so
    it draws under the five boxes; `buildPartBox` grows a `textarea` branch and
    `label.partnote` takes it across the grid (`grid-column: 1 / -1`). Prose in
    one 150px track of a five-column auto-fit grid is a slot nobody can read a
    sentence in, and a note here is most often a pasted link — longer than any
    box above it.
  - **`setPartsValue` reads `input, textarea` now.** Its boxes are indexed
    against `f.part`, so a spec whose sixth entry is a textarea goes out of step
    with the DOM the moment a part carries a note.
  - **A note counts as something on the part**, in both empty-part filters (the
    editor's `save` and `coerceShape`'s): somebody who splits a line to keep
    three links apart has written the only thing that part is for.
  - It reaches everything a line's note reaches: **the part row's own hover
    text** (`rowTip('', p.note)`), **Find** (`has(p.note)`, with the note as the
    snippet), and **`stripNotes`** — which needed no change at all, because it
    walks the payload rather than listing the places it knows about. There is a
    test that says a link shared without notes carries no part note.
- **`tripPart` is the one normaliser, shared by the editor and the boundary**,
  so a part typed into the dialog and a part arriving in a backup end up the
  same shape. It coerces its own figures — `coerceShape`'s `num` is local to it
  — because a part's three numbers reach the card through `fmtMoney` and are
  interpolated RAW: a string from a hand-edited backup poisons every total it is
  added into (`"60" + "74.9"` is a four-character string) and a string of markup
  would execute. Only a string is a name, or an object renders as
  "[object Object]" and looks like something somebody typed.
- **The line's figures are RE-DERIVED at the boundary, never trusted.** A line
  and its parts are two ways of saying the same thing, and the whole bargain
  rests on their never disagreeing — so `coerceShape` recomputes the sums from
  the parts, which are the working. A plan written by a build that knows about
  parts and then nudged by one that doesn't cannot leave the two adrift.
- **An empty part is never written.** A line made of nothing — no label, no
  merchant, no figure and no note — is not a claim anybody meant to file, so
  `save` drops it — which is what makes an emptied
  list come back as one plain row rather than as a line claiming it is nothing.
- **A split of ONE that repeats its line is not DRAWN, and is still stored.**
  Pressing "✂ Split into parts" opens on a single part carrying the line's own
  name and figures — the state a split passes through on the way to being one —
  and a window closed there would leave the card saying the same thing twice.
  The split month's rule exactly: break the amounts out when there is more than
  one, OR when the only one carries something its line does not (a different
  name, a merchant, or — since notes arrived — a note of its own, which is the
  commonest reason of all to split a line into exactly one part). Shown the
  moment it earns the room.
- **Every row of the group opens the SAME window.** A part is an `editrow`
  carrying its LINE'S index, never one of its own: the parts live in the line's
  editor, nothing on the card can address a part on its own, and the group moves
  and deletes as one.
- **The indent is marked by a DRAWN rule and said in WORDS**, not by a `↳`
  glyph: CSS `content` is announced by some screen readers, and a part already
  says "Part of Excursions —" in visually hidden text. An indent alone is
  invisible to anyone reading one row at a time; a rule is visible to everyone
  who can see the card and silent to everyone who can't. Nothing carries meaning
  by colour.
- **Item and Merchant share the first line of the window, and Paid / Credits /
  Still due begin their own** (Charles, 2026-09-12: *"there's room for these on
  the same line"*). They shipped as two `wide` rows, and that was the wrong
  instinct twice over: **`wide` buys a text field nothing**, because a box is
  capped at 320px whatever its cell is — so each was one box against two thirds
  of an empty line. Widening a cell only ever buys room for its HINT.
  Taking `wide` off them is what needed the new flag: with those two no longer
  claiming a row each, Paid flowed up beside Merchant and left Credits and Still
  due stranded on the next line. **`newRow` is a field that BEGINS a line** —
  not the same thing as `wide`, which takes the whole of one; this one just
  refuses to finish somebody else's. It is `grid-column-start: 1` in CSS **and**
  a `closeRow()` in `spansInGrid`, and both halves are needed: without the
  second, the row arithmetic still counts the broken row as open and stretches
  the field left alone above it across a line it no longer ends.
- **The merchant is not stripped from a share link without notes.** It is a fact
  about the purchase, like the item's own label — the note stays the place for
  anything that needs a sentence — and a share that kept "Airfare" and dropped
  "Delta" would be telling half of one fact.
- **The merchant is a COLUMN on the card, and it shipped stacked under the item
  first** (Charles, 2026-09-12, on his real cruise: *"it's getting too long as I
  add splits and merchants"*). **Stacking ADDS.** "Hotel" over a hotel whose name
  runs to three lines is a four-line row for one purchase; side by side a row is
  as tall as the LONGER of the two. Measured on a ten-row trip: 904px to 611px,
  a third of the card's height, with seven of its ten rows now a single line.
  Two things make the column work, and both are the existing rules applied
  rather than new ones: it appears only once something in the trip has a
  merchant (the "column of nothing is noise" rule Paid, Credits and Due keep) and
  **the PARTS are asked as well as the lines**, because a split line usually
  carries the generic name — "Excursions" — while its parts carry the shops. And
  it WRAPS, the item column's exception extended to the only other column
  holding words: a `nowrap` hotel name would push the table wider than its card,
  and a trip card that scrolls inside itself is what the whole
  row-scrolls-instead bargain exists to prevent.
- **`.card.trip`'s cap went 560px → 820px in the same change**, and that is the
  cost Charles took knowingly: fewer wordy trips stand side by side before a
  year's row scrolls. Six columns of a real itinerary do not fit in 560 without
  wrapping every name in the card, and wrapping is the fault being fixed. It is
  a CAP, not a width — `flex: 0 0 auto` still sizes each card to its own table,
  so a trip with three lines and no merchants is as narrow as it ever was (330px
  in the sample) and nothing in an existing plan moves.
- **Folding a split line's parts away was OFFERED AND DECLINED** (2026-09-12),
  twice — once when the feature was designed and again when the card got too
  long. Both times the answer was the same: the parts stay open. Do not add a
  disclosure triangle to a trip line; the height was fixed by the merchant
  column and the wider cap instead.
- **No schema bump.** A build that has never heard of `parts` reads the line's
  own three figures — which are the sums — and simply shows one row instead of
  four. Degrading, not corrupting, is the test for whether a bump is owed.

### `type: 'parts'`, and the two faults it took to get right

A new field type in the generic row editor (spec: `part` — one part's boxes;
`sums` — the outer keys it drives; `settle`; `carry`). The outer money boxes go
**disabled and filled with the sums** while a split is on, not hidden: hiding a
control does not withdraw what it claims, and the figure is still the answer to
"what did this line cost". Dimmed with `opacity` and `not-allowed`, the same way
every other disabled control in the app says so — no new colour, and no
background of its own, or an inert box reads as a different KIND of field.

Both faults below were found by USING the editor, not by reading it, both live
in the join between **a window that saves as you go** and **a field that holds a
list**, and both left the boxes looking exactly right. There is a live test for
each.

1. **`＋ Add a part` committed, and `save` dropped the empty part it had just
   added** — the re-prime that followed took the new row away again, so the
   button looked dead. An empty part is a box the reader has just opened, not a
   fact: it is written by the first box in it that gets finished, like every
   other field in this window. `setPartsValue` therefore has to tolerate a form
   holding a part the state does not, and carries the empty rows across at the
   positions they are in while the stored parts line up with the FILLED ones.
2. **A re-prime replaced the parts array with fresh copies while the boxes went
   on writing into the OLD objects.** Everything typed into part one was
   silently restored by the next redraw. So the stored values are copied INTO
   the objects already on screen and the array keeps its identity — and the list
   is reused rather than rebuilt, because a rebuild on every committed box would
   throw the focus out of the part being filled in (the picker-inside-a-card
   trap, one layer down). The box that currently has focus is never written to.

The list lives on the element (`el._parts`), **not** in a module-level variable
like the cell editor's `cellParts`: one dialog serves thirty-odd sections, and a
global left behind by the last window is a bug waiting for the next one.

**A live test cannot read the frame's plan.** `state` is a top-level `let`, so
it is not on `window`, and the app's own CSP forbids `eval` — which turned out
to be the better constraint: both live tests assert from the CARD, which is what
a reader actually sees, and "the figure on screen is the parts added up" is the
claim worth pinning.

## A sideways scroll survives a render (2026-09-12)

Charles: *"every time I edit a row, the side-scrolling resets back to the left."*
A year of trips is a row that scrolls, the row editor **saves as you go**, and
every committed box calls `render()` — which does `#views.innerHTML = fn()` and
takes every scroll position inside it to zero. The fourth trip in a year could
not be edited at all: each field you finished threw the card you were working on
off the screen.

- **A container opts in with `data-scrollx="<key>"`**, and `render()` reads the
  positions just before the rewrite and puts them back at the end. The key has
  to be STABLE, because the element read from and the element written back to
  are two different elements with the same job — `trips-2026`, not an index.
- **Measured, not remembered on a scroll listener.** This runs either side of
  one statement; a listener would fire on every frame of every flick to keep a
  figure that is read once.
- **Restored LAST, after `wireView`**, and that is `scrollGridToNow`'s lesson
  rather than a guess: folding a box reparents its contents into `.card-body`,
  and reinserting a scroll container resets it to zero — a position put back any
  earlier is silently thrown away. A row that has lost a card simply lands at
  its end; the browser clamps.
- **The budget grid is NOT opted in, and that is deliberate.** It resets too on
  a window narrow enough to scroll it, but it resets to the CURRENT MONTH rather
  than to the left, because `scrollGridToNow` puts it there on purpose ("a
  narrow screen opens the grid on January with the current month seven swipes
  away"). Opting it in would mean deciding which of the two wins — remembered
  position, or the month you came for — and that is a decision to take with
  Charles, not a bug to fix quietly. Raised with him 2026-09-12; the trips row
  was the reported fault and the only one changed.

## Growth is not income (2026-08-31)

**An account's rate produces one of two things, and the account says which.**
`account.earns` is `'interest'` or `'growth'`, defaulting to interest. Interest
is money the account earned; growth is an investment rising on paper, which
moves the balance and is income nowhere. Asked for from life: an investment
account carried a growth rate, all of it market appreciation, and every figure
that counts income was counting it — Money In overstated by thousands a year,
and a savings rate flattered by a gain nobody can spend.

The app was already half-agreeing: the settings field was labelled "Interest /
growth %/yr" and the cell editor's prose said "Grows X%/yr" while the box beside
it said Interest and the money was counted as pay. The label and the accounting
disagreed; this is which one was wrong.

- **THE SPLIT HAPPENS IN `computeYear`, NOT AT THE READERS, AND THE REASON IS
  WHICH WAY THE MISTAKE FALLS.** There is a third map, `growth`, keyed like the
  other two, and an account's rate feeds `interest` OR `growth` and never both.
  Because they are disjoint, every reader that must EXCLUDE growth needed no
  change at all — `accountEarnings` and `yearFlows` read interest+dividend and
  simply never see it. So a reader nobody taught prints one line too few in a
  tooltip: visible, harmless. The alternative (one map plus a `growthIds` set on
  the computed result) inverts that — a missed reader goes on quietly calling a
  paper gain income, which is the exact bug, invisible, in the savings rate.
  It also preserves `accountEarnings`'s stated contract of reading the maps
  rather than walking `accountsOf`, so its callers still need only
  `(computed, yr)`.
- **`accountGrowth(c, yr, months)` is the one reader for the other question**,
  shaped like `accountEarnings` and sharing `sumEarningMaps` with it — the
  difference between them is which money it is and nothing else, so two loops
  that could drift on how a month is MARKED would be two too many.
- **The override key is still `balAdjust[key].interest`.** One stored field
  meaning "what the rate came to this month", with `earns` saying what to call
  it — the way `rate` has always been dual-purpose. A second `adj.growth` would
  mean a month typed in before an account was marked `growth` quietly stopped
  counting.
- **`coerceShape` forces `creditTo = a.id` on a growth account.** Sweeping an
  unrealized gain into spendable cash would be a SALE, and a percentage does not
  say you sold. That rule is also what lets `receivedInto` stay untouched:
  growth has no receiving end, so no account can report it as money paid in.
  The editor HIDES the destination dropdown rather than disabling it, and that
  is allowed here precisely because the claim is genuinely withdrawn in the data
  — the readout beside it states the rule rather than leaving a gap.
- **A PINNED YEAR CLASSIFIES BY THE ACCOUNT, deliberately unlike
  `creditTo`/`divTo`.** Those are ignored in a past year on the grounds that
  today's routing says nothing about 2021's — and the two are different kinds of
  fact. Where money was SENT is an arrangement; whether an account holds paper
  gains is what the account IS, and an investment that appreciates today
  appreciated then. Reading it forward is also the only option that does not put
  the same money on both sides of the question.
- **`gridToPinned` stamps growth into `adj.interest` too.** Without it, freezing
  a year silently loses the appreciation: the pinned branch computes nothing, so
  the Growth row would empty while the balances it moved stayed put.
- **`gridToSummary` EXCLUDES growth from the Interest & Dividends row**, and
  that exclusion is mandatory rather than tidy — `adj.interest` is the stored
  field for whatever the rate produced, so summing it blind folds a paper gain
  into an income row at the one moment nobody would look again.
  **IT IS CARRIED ACROSS AS A ROW OF ITS OWN SINCE 2026-09-20** (`isGrowth`,
  one per account that made any), which is the third kind of row a summary has:
  flows, growth, balances. It was the one thing a fold genuinely destroyed —
  the money was never lost, the balance rows being December's closing figures,
  but the figure saying how much of the climb was appreciation went. Two things
  about it that must not be "tidied": it may NEVER wear `isBalance` instead
  (that flag's name says balance and the row would be listed among the account
  balances as though growth were one), and every reader that counts a summary's
  rows has to skip it — `yearFlows`, `yearIncome`, `yearSpending` and
  `categorySpend` are the load-bearing four, and `yearSpending` on a NEGATIVE
  growth row is the one that inverts. The CSV names each row's block for the
  same reason: a bare `Brokerage,9200` in a flat list of flows reads as income
  in the one file nobody re-checks.
- **NEITHER LENS GIVES GROWTH A ROW, and that is the decision.** Both had one
  for a few hours on 2026-08-31 and both came straight back out, on Charles's
  reading, which was right twice:
  - The MONTH page's sat in `.mrows` — *"i don't like growth listed as it's own
    account. plus it's already there on the account row anyway."* `.mrows` IS
    the account list, so a row in it reads as an account called Growth holding
    $88.40; and `earningLines` already said it on the account three lines above.
  - The YEAR grid's sat under Total, and fails the same way one level up: the
    Accounts block is a stack of BALANCES (Total is a balance, Paychecks a
    count), so twelve monthly growth figures in it read as tiny balances under
    a large one.
  **The real shape of the problem: growth is a FLOW that is not income, and the
  grid has no block for one** — Income is the wrong claim outright and Accounts
  is the wrong kind of figure. Rather than invent a third block for one line, it
  is said where it happened: `earningLines` per month under the balance it
  moved, `earningsOver` → `balanceYearTip` for the year on the account's
  year-total cell. One answer, on the account that made it.
  **The Income earnings row is not the precedent it looks like** — that list is
  CATEGORY ROWS, and interest and dividends have no other home on the grid,
  where growth has a perfectly good one.
  **The CSV mirrors the screen and carries no Growth row either**: the rule cuts
  both ways, and a line the file invents that the screen never drew is the same
  disagreement as one it drops.
  **`accountGrowth`, `growthTip` and the `sumEarningMaps` split all went with
  the rows.** They had no reader left, and an unread figure on this file's
  arithmetic is the second copy every other note here warns about;
  `accountEarnings` took its own loop back. The general rule earned twice in one
  day: **before adding a derived row, ask what the list around it is a list OF.**
- **STATING A BALANCE DOES NOT RESTATE THAT MONTH'S GROWTH — BUT THE DIALOG
  OFFERS THE FIGURE** (2026-08-31). Growth is computed off `base` (the opening
  balance after transfers), which an override does not touch, so the pinned
  month keeps the figure the rate implied while every LATER month chains from
  the stated number. Measured: pinning February at 12,000 over an expected
  10,201 leaves February's growth at 101 and moves March's from 102.01 to 120.
  - **`impliedGrowth(typed, computed, growthNow)` = `growthNow + (typed −
    computed)`**, and it is EXACT rather than a guess at the shape of the
    answer: everything else the month did to that balance is already inside
    `computed`, so the residual is precisely what growth would have had to be.
    It is also INVARIANT to whatever is in the Growth box — measured against
    what the plan computed, not against what is typed over it — which is what
    stops the offer chasing its own tail as the reader edits.
  - **THIS IS THE ONE EXCEPTION TO `reconcileNote`'s "state the gap and stop",
    and it does not generalise.** That rule exists because the app cannot know
    what a missing sum was. On a GROWTH account it nearly can: every other
    figure in the month is known, and the one candidate left is the one thing
    nobody can read off a statement line by line. So it is **offered on a growth
    account only** — on a cash account the likelier explanation is an unrecorded
    transaction, and a button there would teach people to bury one in "growth".
  - **It only ever OFFERS.** No auto-fill: `link`-style filling would decide
    that the difference was the market. It is hidden when the month already
    agrees, and hidden when the Growth box already holds a figure — filling a
    box the reader has written in is the one thing an offer must never do.
  - **`updateReconcile` re-reads the note against a typed growth figure**, so
    taking the offer flips the line to "Matches the plan exactly" instead of
    going on quoting a gap just explained. Safe ONLY because a growth account's
    `creditTo` is forced to itself, so its earnings move its own balance one for
    one; do not extend that arithmetic to interest accounts, whose earnings may
    be paid somewhere else entirely.
  - **`growthOfferLabel` puts the DIRECTION in the verb** — "Say This Month Fell
    $6,330.00", never "Grew -$6,330.00", which puts the minus sign where the
    word should be. A fall is half of what the feature is for. Zero reads "Grew
    Nothing", which is a claim rather than a blank.
  - Both are pure and pinned, and the button fills the box and nothing else —
    nothing commits until Save, exactly like `link` and Accept the Estimates.

## Tax

**The principle: the app may COMPUTE tax; it may not KNOW a tax figure.** That
is the rule the old "no tax model" line was reaching for and stating too widely.
Brackets you type are the same shape as `magiLimit`/`k401Limit` — year-keyed and
reader-owned — and the arithmetic over them is the same arithmetic `magiCard`
has always done.

Honoured concretely, and this is the part to hold the line on: **no bracket
amount, rate or deduction is a literal ANYWHERE** — not a default, not a
placeholder, not a realistic-looking fixture. The tests use 10/20/30% on round
thousands, because a realistic figure in a fixture is a shipped figure somebody
copies out one day. `LIMIT_DEFAULTS` is the one pre-existing exception and is
deliberately NOT extended: a wrong limit is one card reading wrong, a wrong
bracket table is forty years quietly reshaped. **A year with no table means no
tax**, which is what makes the no-brackets promise true by construction rather
than by good intentions.

Still forbidden, for the original reason — each is a figure with a year
attached: RMDs, a Roth-vs-traditional withdrawal order, the Social Security
provisional-income formula, SALT/itemising, capital gains, NIIT, IRMAA.

**The whole feature is built.** The regression guard it rests on is that **`the
accumulation half is exactly what it always was` passes UNEDITED** — it does,
and it must keep doing. Its sibling, `with no tables the drawing half is what it
always was, to the cent`, recomputes the old drawing formula inline and compares
every field; between them a plan with no brackets is pinned in both phases.

```js
side.tax = {
  federal: { "2026": { joint: { bands: [{upTo, rate}, … {upTo: null, rate}],
                                deduction?, source? } } },
  state:   { "2026": { … } },
  stateLabel?,          // absent by default — see the looksEmpty trap
  check?: { income }    // the calculator's scratch figure
}
```

- **Jurisdiction outermost** — federal and state move on different clocks, so
  the carry-forward is per jurisdiction. **Year next**, so one trim does each.
  **Filing status innermost**, keyed to `FILING_STATUSES` (written out once, and
  the same list `settings.filingStatus` is validated against — the two drifting
  would file a table under a status the app then refuses to select). **A table
  for a status you have left is KEPT**: filing status changes, and the schedule
  you typed for the year you were single is still the truth about that year.
- **`bands` must be OBJECTS.** `arr()` filters to objects, so a hand-edited
  `bands: [20000, 0.10]` empties SILENTLY — a table that reads "no tax" on
  screen while looking perfectly full in the backup it came from. That is why
  `coerceTaxBands` is its own function with its own tests rather than a line in
  coerceShape's `arr()` loop.
- **`upTo` is read STRICTLY, never through `num()`** — the trap that already bit
  `account.rate` and an income row's `from`. num() turns garbage into a
  deliberate-looking 0, and a 0 top edge is a band that taxes nothing.
  **`upTo: null` is the open band, never `Infinity`** (which round-trips to null
  through JSON anyway); `Infinity` is *accepted* on the way in for that exact
  reason, so a table built in memory doesn't lose its top band.
- **`rate` is CLAMPED to 0–1, and the clamp is the gross-up solver's
  PRECONDITION, not tidiness** — the bisection relies on
  `net'(G) = 1 − m·tradShare ≥ 0`, which holds only while every marginal rate
  does. Pin it with its own test when the solver lands.
- Bands are sorted with the open band last and overlaps dropped. **A record with
  no readable band is deleted**, and so is a year left empty by that — half a
  table standing would tax at rates the reader never managed to enter.
- **`blankState().side.tax` is EXACTLY `{federal:{}, state:{}}` with no string
  fields.** `looksEmpty` returns false for *any* string, so an empty
  `stateLabel` would offer a Tax link to every plan in existence. coerceShape
  deletes an empty one rather than keeping `''`, the branch has a CLOSED key set
  (anything else is deleted), and `BRANCH_HAS_DATA['side.tax']` judges the tab
  on its TABLES as belt to that braces — a number typed into the calculator is
  not a reason to send anybody anything.
- **`SECTION_NEEDS.tax` carries Retirement's whole set beside `side.tax`**,
  because "What the Pot Has to Pay" is read off `drawdownYears` and therefore
  reads everything the drawdown does. They were deliberately absent while the
  tab drew nothing and were added in the same commit as that card — the rule
  either way is that the table describes what the tab ACTUALLY reads: too
  little shows the recipient blanks, too much ships data the tab never displays,
  and only the second is a privacy bug. `shareCarriesNote` names them, since
  Retirement owns them.
- **`trimTaxYearMap`, not `trimShareYearMap`** — and both differences follow
  from a table being an ASSUMPTION about a year rather than a record of one.
  The **CUTOFF applies, the CEILING does not** (a table dated ahead is a
  projection assumption like the assumed return; dropping it would change the
  recipient's figures rather than shorten their link — omitting this is a
  privacy bug in reverse). And **the newest table always travels**, whatever the
  window: every projected year reads the newest table at or before it, so a
  reader whose only table is dated 2020 sending "the last 1 year" would
  otherwise hand over a silently tax-free retirement. `side.tax` is deliberately
  **out of `shareYearUniverse`** for the same reason — a table dated 2028 must
  not stretch what "the last 3 years" means for the budget grid beside it.
- **`VIEWS`, `FILING_STATUSES` and `TAX_JURISDICTIONS` all sit ABOVE `let state
  = load()`** — the temporal-dead-zone rule at the top of this file. coerceShape
  reads all three, `load()` swallows the ReferenceError, and the whole workbook
  comes up blank.

### What the brackets say

- **`taxOn` taxes income above a TRUNCATED table's top band at that band's
  rate, never at 0.** A schedule somebody typed only as far as they read must
  not make the next dollar free; that silent cliff is the one failure this
  could not afford. Unreachable when the table ends in an open band, which is
  the normal case.
- **Two layers, and the split is load-bearing.** `taxRaw`/`taxableAfterRaw`/
  `taxBillRaw` are UNROUNDED and exist for the solver; everything user-facing
  goes through the rounded pair. **`round2` inside the solver turns a strictly
  increasing function into a staircase**, and a bisection chasing a staircase
  lands wherever it happens to stop. The one rounding is `Math.ceil` on the
  final answer.
- **`effectiveRateOn` returns NULL, not 0**, with no income or no table — the
  house rule `impliedRate` already follows. A 0% reads as "you pay no tax"; the
  truth is that the question has not been asked.
- **`taxTableFor` reads the CURRENT filing status only** and never borrows
  another's — taxing a married couple on a single filer's schedule is a wrong
  answer wearing a right one's clothes. `taxStatusGap` is what says so out loud,
  on the tab and in the brackets card.

### The gross-up

- **`grossUpDraw` solves `income + G − tax(taxableOther + G·tradShare) ≥ spend`
  BY BISECTION.** The closed form is exactly solvable and was rejected: it needs
  four special cases nobody gets right twice, and the bisection's test is
  stronger than either — **`net(G) ≥ spend` and `net(G − 0.01) < spend`**, which
  is the definition of the answer rather than a re-derivation of the arithmetic.
  There is a test that checks it as a PROPERTY over a grid.
- **The 0–1 rate clamp in `coerceTaxBands` is this function's PRECONDITION**,
  not tidiness: `net'(G) = 1 − m·tradShare ≥ 0` holds only while every marginal
  rate does. There is a test pinning the two together.
- **Two early returns carry the whole no-tax invariant.** No tables returns
  `Math.max(0, round2(spend − income))` — the literal expression it replaced,
  character for character. `spend === 0` returns 0, without which a TAXABLE
  income row would start draining the pot at 45.
- Brackets by doubling, capped at 60 → `capped: true` rather than hanging, for a
  table that can never reach the target (everything at 100% against a pre-tax
  pot).
- **`taxAtDraw` reports NOTHING TAXABLE when there is no table** — not "nothing
  taxed on an income of X". With no brackets there is no measure, and a record
  carrying a taxable income beside a tax of zero reads as a bug.

### In `drawdownYears`

- **`tradShare` is read off `before`** — after the year's growth and
  contributions, because that is the money being drawn. **Nothing feeds back:**
  drawing pro rata takes the same proportion from every pot, so the draw cannot
  change its own taxable share. That is the strongest argument yet against ever
  making this a withdrawal-order strategy — the moment it became one, this
  figure would depend on the answer it is used to compute.
- **`short` stays GROSS** (what the pot could not produce, which is what
  `runsOutYear` keys off), and `phase` still keys off `spend`, so no existing
  test moved.
- **The bill is measured on the ACTUAL draw, not the wanted one** — a pot that
  ran dry pays tax on the smaller sum it managed.
- New record fields `{tax, taxable, tradShare, want}`; nothing removed.

### The parser

- **Refuses whole, never half** — the JSON-restore discipline. `ok:false`
  carries **no `bands` key at all**, not an empty one, so there is nothing to
  store by accident. Refusals: no percentages, zero bands, not strictly
  increasing (quoting both edges), a rate over 100%, more than 25 bands, two
  rates on a line, an open band that isn't last, and **a last band that isn't
  open-ended** (a pasted schedule that lost its top row is a paste error, where
  a hand-typed truncated table is a deliberate act `taxOn` already handles).
- **Cut each line at "of the amount"/"of the excess"** — what follows is a LOWER
  edge, and reading it as an upper one is an off-by-one-band error that looks
  right in the preview. **NOT cut at "plus"** — that is where the rate lives.
- **Exactly one percentage per line, with the `%` sign.** A bare `0.10` is
  indistinguishable from an amount and guessing is how tables go quietly wrong.
- **An open-ended marker discards its number** (`$80,000+` names the FLOOR).
- **The upper edge comes off an explicit RANGE where there is one, not off the
  largest number.** Taking the largest also works for every well-formed
  schedule, but it silently REPAIRS a reversed range into the figure beside it,
  and a paste that came in backwards has to be refused rather than tidied.
- **`parseBrackets(text, filing)` takes the filing status as an ARGUMENT.** It
  briefly read `state.settings` for one refusal message, which is the
  ambient-state trap in the Tests section above wearing a different hat: the
  same paste would behave differently depending on what the browser held.
- **Three things a real clipboard does, all found by pasting real schedules in
  and all pinned by tests.** Each is a deterministic repair, never a guess —
  which is what makes doing any of them acceptable:
  - **A copy flattens the table onto ONE line** ("…Single Filers10%: Up to
    $12,30012%: $12,301 to…"). Put back by two rules: a digit after a complete
    `,NNN` group starts a new token (a comma-formatted amount's last group is
    exactly three digits, so `$12,30012` can only be `$12,300` then `12`), and a
    digit straight after a LETTER starts one (a heading glued to the first
    band). **Do not "take the last two digits before the %"** — that turns
    `$50,3007%` into `$50,30`, an edge wrong by a factor of ten. Applied only to
    a line carrying more than one percentage, so anything that already parsed is
    untouched.
  - **Markdown bullets and citation footnotes** ride along — `[[1](https://…)]`
    hanging off the last band. **URLs are stripped first and whole**: they are
    full of digits and hyphens (`…/2026-federal-income-tax-brackets…`) and every
    one is something the band reader could take for an edge or a range. Stripped
    rather than ignored as a LINE, because the debris sits on the same line as a
    real band and dropping it would lose the top band.
  - **A wide rate-by-status table** — one row per rate, a column per filing
    status — is narrowed to the reader's own column BEFORE any number is read
    (`pickFilingColumn`). Every other column is somebody else's schedule.
    **Gated on finding a HEADER**, not on the text merely looking wide, or a
    dot-leader schedule or a gutter-separated table would be torn into columns
    that were never there. No column for the current status is a refusal that
    names the ones it did have.
- **An open band with more bands after it means TWO SCHEDULES were pasted**, not
  a band-order mistake — the published pages stack single above married and a
  copy takes both. The message says so and names which one to keep; "put the
  and-above band at the bottom" was advice about a mistake nobody made.
- **Confirm-before-store with NO new dialog**: a `readout` filled by `link()` on
  every keystroke says what will be stored or why nothing will be. That needed
  two small widenings of the dialog machinery, both of which are general fixes
  rather than tax special cases: **`link` now fires on TEXTAREA as well as
  INPUT**, and **a CHECKBOX now re-evaluates `showIf`** like a select always
  has (without it a tick did nothing, which reads as a dead control).

### Other retirement income

- **Store the PERCENTAGES only and derive the tick.** `taxed: true, pct: 0` is a
  pair that cannot mean anything, and one half would eventually contradict the
  other.
- **`stateTaxPct` falls back to the FEDERAL figure, not to zero** — defaulting a
  state share to nothing would quietly halve the bill.
- **Absent is 0% and is SAID OUT LOUD** — an em dash in the Taxable column and a
  line counting the rows nobody has answered for. "Untaxed" and "nobody has
  said" are different claims, and only one of them is the app's to make.
- The fields only appear once a table exists, and `retIncome.save` carries any
  existing shares across untouched when they don't — **a dialog that never asked
  the question must not answer it.**

## One vertical gap: 18px (2026-08-23)

**Every seam between two blocks in this app is 18px** — card to card, card to
a `.cards2` grid, that grid's own `row-gap`, and a toolbar strip to whatever it
sits above. There is no second number to reach for. Measured across all nine
tabs on 2026-08-23 and pinned there.

The one exception is a heading WELDED to the thing it names: `.yearhead` keeps
8px under it, because the label and its trip row are one object and the seam is
the air ABOVE the label. `.cards2 > .yearhead` (Retirement's Now / Later rules)
has its own `8px 0 -8px` and is untouched by the base rule.

Vacations is the tab to watch, because its four seams are each built a
different way and will drift apart again if one is edited alone:

| seam | how the 18px is made |
|---|---|
| add bar → the chart card | the bar's own inline `margin: 0 0 18px` |
| chart card → first year's heading | the card's 18px collapsing into `.yearhead`'s 12px — the same collapse the add bar used to make, so the seam is unchanged |
| trip card → next year's heading | `.triprow`'s 12px collapsing into `.yearhead`'s 12px, **plus the row's 6px `padding-bottom`** |
| trip card → the leave planner | that same 6px, with nothing to collapse into, over `.triprow`'s 12px |
| one tail card → the next | the plain `.card` margin |

**The row's `padding-bottom` is part of every gap you see**, because what a
reader measures is the last trip card's border to the next block's — and the
padding sits between them. Measuring the `.triprow` box instead of the CARDS
inside it is what made three attempts at this land on three different numbers.
Measure card border to card border.

### The add bars are 16px, all of them (2026-08-31)

**`.addbar { margin-top: 16px }` and no overrides.** It was 10px, and the 10px
was only ever true under a TABLE: measured across all 38 bars in the app, 25 sat
at 10px, 7 at 16px, one at 12px and one at 18px. **Two of those four were nobody's
decision** — a bar following a paragraph collapses to `.sub`'s 16px bottom
margin, and one following a card collapses to the card's 18px. The gap was a
property of whatever happened to sit above the button.

- **16 rather than 10** because it is the interval the page already reads by: it
  is `.sub`'s own bottom margin, so a card whose add bar follows a total or a
  paragraph now **opens and closes on the same gap**, and it was already the real
  figure in seven places rather than a new number.
- **Both overrides were deleted**, not kept: `.monthgrid .addbar` (added hours
  earlier for the month cards, and made redundant by the rule) and
  `.note .addbar`'s 12px. One value means one rule.
- **The one surviving 18px is correct and must not be "fixed"** — that bar
  follows a whole `.card`, so it is a seam between two BLOCKS, and 18px is this
  app's block rhythm (see "One vertical gap: 18px" above). It is the collapse
  agreeing with the house rule rather than defying it.
- The measurement is worth repeating rather than trusting the CSS, because
  **margin collapse means the declared value is not the gap**. Walk every tab,
  find each `.addbar`, and measure `bar.top - previousElementSibling.bottom`.

## Card order: the thing you DO leads (2026-08-23)

A tab's first card is the one it is for, not the one that summarises it. Four
tabs were re-ordered on 2026-08-23 because a derived summary or a long-run
chart had drifted to the top and pushed the working card below the fold:

- **Progress** — Savings Goals first, then Net Worth, then Savings Rate &
  Runway, then the four long-run charts, then Where the Money Goes.
- **Vacations** — the add bar, then the trips by year, then the PTO cards,
  then Trip Spending, Year by Year. Leave counting follows the trips it counts.
  **REVERSED on 2026-09-04, for this tab only, and DELIBERATELY** — Charlie
  asked for it, agreed the rule is right elsewhere, and wants this kept as a
  documented exception rather than quietly restored. His reason first, because
  it is the one that decided it: *it looks better than just boxes at the top.*
  The newest year is usually trips that are still only titles — "Not Planned
  Yet" — so the tab opened on a row of collapsed boxes with no figures in them,
  which is a poor first screen however correct the ordering rule is. The rest
  agrees: the trips are a horizontal row per year, newest first, so the working
  card is at the top of the page either way, while at the foot the chart sat
  under every year of trips AND every PTO table, several screens down on a full
  plan — the one card comparing this year with the last few was the one card
  nobody saw. The add bar still leads: it is the tab's toolbar, not a card. The
  other three tabs keep the rule; do not "fix" this one back to match them.
- **Giving** — the filing note (it carries the CSV export and says a year's
  table appears *below*, so it stays welded to them), then the year tables,
  then the Giving Fund, then Giving over Time.
- **Tax** — the disclaimer note, then What ⟨year⟩ Owes / What You'd Pay / What
  the Pot Has to Pay, then the bracket cards and Years You've Stored.
  **With no table stored the order FLIPS** and the tables come first. That is
  not tidiness: `taxNowCard` and `taxCheckCard` both return `''` without a
  table, so answers-first would open the tab on "nothing is being drawn down
  yet" sitting above the very tables that would fill it in.

Two tabs deliberately keep a summary near the top and are not a bug to fix.
**Household** pairs the two SHORT tables in `.cards2 pairs` (pairing the long
account list with the people card stretched it to nine accounts of empty
space), and **Retirement** is explicitly split by two `.yearhead` rules into
"Now — Where You Stand" and "Later — the Projection". **Investments** already
reads the right way round: the panes you edit, then the `Everything You Hold`
roll-up.

The cost to watch when moving a card is empty space, not scroll depth: a card
lifted OUT of a `.cards2` pair leaves its partner half-width with nothing
beside it. All four moves above are between full-width cards, which is why
none of them needed a layout change.

## Content wells (2026-10-31) — theme pack rule 21

**Every table on a page card is a `--surface-alt` box, the tiles' fill.** One
rule under the table defaults: `#views :is(.tablewrap, .gridwrap)` gets a
`--border` edge, `--radius-sm` and `--surface-alt`; inside a `.tablewrap` the
`thead th` band and `tbody tr:hover` are `--surface`. That one selector covers
every table on all nine tabs (each is rendered in a `.tablewrap`; the sample
draws at least one on every tab, and none bare). Never `--bg` or a bare
`--surface` — the pack's ladder runs the other way in Light/Sepia.
**The budget grid's cells that paint themselves moved with it:** the two pinned
columns (`th.lbl`/`td.lbl`, `rowtot`) are `--surface-alt` in the body and
`--surface` in the month row, or they would stand as two stripes once the months
scroll under them; the cell hover, the section bands (`tr.sechead`, incl. its
pinned cells) and the dragged row (`tr.rowdrag`) went `--bg-card-alt` →
`--surface`. Colours only — no scroll, zoom or pinning code changed.
**Left as they were:** the current-month column (`td.now`, `--accent-bg`, a
column of figures — pre-dates the rule, and its landmark job outranks it),
the selected-block tint (`td.selrange`), and the Compare window's table (a
`<dialog>`, not a page card). Print sets no colour (pack rule 13) and was not
touched.
**The Month lens's lists are wells too** (`#views .mrows:has(> :not([hidden]))`
— a list with every line hidden draws no empty box): same fill, edge and
radius, lines padded `0 var(--sp-3)` inside the box (League Night's list
padding), and the `.mrow` hover `--bg-card-alt` → `--surface`. The reveal line
(`.revealrows`) hovers `--surface` only INSIDE a list — the Close pointer under
the summary tiles is the same button sitting on the card, and keeps
`--bg-card-alt` there. Known nit: the Close card's two-column list keeps a rule
under every line, the last included (`.closecols`), so its box's bottom edge
sits under a line rule. Pinned by "content wells: every table on every tab, and
the Month lens's lists…" in four themes, which also scrolls the grid sideways,
reads both pinned cells, and switches to the Month lens to read its lists.

**The year's notes (same day, Charles approved a mock-up):** each `.notegroup` is a well —
`--surface-alt`, `--border`, `--radius-sm` — and its month `h3` a `--surface` band across the
top (the rule that used to sit under the heading is the band's edge now). A flat group (a
summary year, the Month lens's own notes) has no heading and is just the box. The
content-wells test reads both groups of the sample's notes in all four themes.

**Charts are wells too (same day, pack rule 21's "charts are wells too").** The card keeps
the chart's name and sub; the `.chartbox` the canvas sits in is the well — `--surface-alt`,
`--border`, `--radius-sm`, padding `--sp-4 --sp-5` — via `#views .chartbox, #chartMaxi
.chartbox`, so all fourteen charts (Budget's Left Over in both lenses; Goals' Net Worth,
goal, end-of-year, flow, spending and mix; Vacations; Giving; Investments' Where It's Held
and drift; Retirement's Roth ladder and Where the Pot Is Heading; Comp's Raises over Time)
and the full-screen (⤢) view are covered by one rule. Household and Tax draw no chart.
**`box-sizing: content-box` on purpose:** each box's height (an inline style on most) is the
CHART's height, and Chart.js sizes to the parent's content box — so the padding and edge go
outside and no chart got shorter (measured: every canvas kept its height; widths lose the
26px of padding + edge). **What the charts paint on their own ground reads
`chartWellFill()`** (= `cssVar('--surface-alt')`): the month-net bars' "avg" chip
(`avgRule.ground`) and the retirement names' backing in `retirementMarkerLines` — both were
`--bg-card` and would have been card-coloured patches on the well. **Not changed:**
`tintOf()` still mixes bar tints toward `--surface` (that is the series' fill, not a plate;
moving it would shift every ramp bar's colour), and the tooltip was already `--surface-alt`
(its `--border-strong` edge separates it from the well). No doughnuts in this app, no chart
inside a non-full-screen dialog. Print: the box's fill drops with every background (only
`canvas` is `print-color-adjust: exact`), so the plot prints white — but the two painted
plates are canvas, so they print as small `--surface-alt` chips on white paper. Pinned by
"content wells: every chart on every tab…" in four themes: every `.chartbox` on every tab is
the tile fill and edged, no canvas outside one, the avg chip's PIXELS equal the tile fill,
the full-screen box keeps the well, and no `cssVar('--bg-card')` is left in the script.

**Plates on paper:** the chart box prints white (its fill is a background), so while printing
`chartWellFill()` returns the card colour (`--surface`) via the `printing` flag that
`printForPaper()` sets — otherwise the avg chip and the retirement-name backings printed as grey
chips on white. Light and Sepia now re-render for print too (still keeping their palette), since
their plates move. Pinned in the chart-wells test.

## The tile rows (2026-08-23)

**A `.goalgrid` fills ONE line when the line has room for every tile, and splits
into EQUAL rows when it does not.** Six net-worth tiles in a 1,283px card used
to come out five across with the sixth stranded underneath: plain `auto-fit`
takes as many as fit and drops the remainder wherever it lands. A lone tile
after a full row reads as a mistake — the eye finishes the row, finds a gap, and
goes looking for the thing that should have been there.
- **The count comes from `:has(> :nth-child(N):last-child)`**, which is "exactly
  N children" — the idiom the old four-tile rule already used, so nothing that
  isn't a grid of that size is touched.
- **The width comes from a CONTAINER query, never the viewport.** The same card
  is 1,283px wide on a desktop Progress tab, 710px in a `.cards2` half on
  Retirement, and a phone's width on a phone; a viewport breakpoint would answer
  the wrong question in two of those three. `:has(> .goalgrid)` makes the grid's
  own parent the named container `tiles` — a `.card-body` once `wireBoxes()` has
  run, a `.card` before that — so the width asked about is the width the tiles
  actually get, with no card padding counted in. Where no container is found the
  grid keeps the plain auto-fit line, which is what it always had.
- **The thresholds are the 230px minimum tile and the 12px gap, multiplied
  out**: 2→472, 3→714, 4→956, 5→1198, 6→1440, 7→1682, 8→1924. Narrowest first,
  so the widest rule that matches wins. The tests read those two numbers back
  out of the CSS and check every threshold against them rather than pinning the
  figures a second time, so a change to the tile floor fails the suite instead
  of quietly making a row too tight.
- **Only counts that leave rows differing by at most one tile are offered, and
  never a row holding a single tile.** Five tiles go 5, or 3 + 2, or one per
  line — never 2 + 2 + 1. Seven go 7 or 4 + 3; eight go 8, 4 + 4, 3 + 3 + 2 or
  2 + 2 + 2 + 2. Where the only alternative would strand a single tile the grid
  drops to ONE column and stacks, which is why three tiles between 472px and
  714px are stacked rather than laid out 2 + 1. **It is the same table in every
  app in the family** (2026-08-23), worked out against each one's own minimum
  tile: Sprint Predictability's `.tiles` and the starter's `.stats` at 160px,
  Flow Metrics' `.tiles.group` at 200px. A change to the table belongs in all of
  them.
- **A SHORT LAST ROW IS STRETCHED TO FINISH THE LINE**, never left with a hole
  at the end of it. `lcm(columns, last row)` tracks, the full rows' tiles
  spanning `lcm/columns` and the last row's `lcm/last row`: 3 + 2 is six tracks
  at span 2 and span 3. That is Golf Handicap's hand-counted grid — which its
  own file says has to be redone by hand if a tile is ever added — generalised
  to every count. The stretch is undone at the width where the tiles all fit on
  one line, and **undone on BOTH selectors**: `:nth-child` out-ranks a bare
  `> *` and would otherwise carry its span into the wider layout, which is a
  four-column row with two tiles spanning three tracks apiece. The test walks
  the queries in cascade order keeping each count's state, so that mistake fails
  as "the row is not full" rather than passing unnoticed.
- **Nine or more tiles fall back to auto-fit.** Only the Savings Goals grid can
  get there, and a list that long is a scroll at every width.
- **FOUR tiles are no longer pinned to 2 × 2.** The old rule forced two columns
  at every width to avoid 3 + 1; it also stopped four tiles ever using a wide
  screen, which is what "one line when it fits" asked for on 2026-08-23. They go
  2 × 2 below 956px and four across above it, and the Tax tab's two check-a-
  figure cards are where that shows.
- **`.pairs` is excluded by name from every one of these rules.** Its columns
  pair a projection with the figure it projects (see the Giving section); re-
  flowing them by count would pair each tile with the wrong partner. A test
  walks the rules and fails if any of them forgets the `:not(.pairs)`.
- **ROWS OF CARDS TAKE THE SAME TABLE — `.cards2` since 2026-09-14** (the family
  sweep that followed the Month page's cards, Charles: *"never just one orphaned
  card"*). Measured on every tab with the sample, in windows from 390px to
  2560px: Retirement's holdings row — one card per account, four in the sample —
  went **3 + 1** from about 1,090px to 1,450px, and Investments' panes are the
  same shape one brokerage account later. `.cards2:not(.pairs)` now answers the
  2–8 table at its own 340px floor and 18px gap (698 / 1056 / 1414 / 1772 /
  2130 / 2488 / 2846 — the last two wider than `.wrap` gets, kept so the table is
  whole), from `@container cardrow` on a **`.cardrow` wrapper** round each row,
  not on `#views`: a container is a stacking context and a containing block, and
  `#views` holds the pinned strips. The tile-row walker test checks all three
  grids (`goalgrid`, `monthgrid`, `cards2`).
- **A `.cards2.pairs` row can strand a card too, inside a RUN.** Full-width items
  (Retirement's headings, its note, its holdings row, the wide projection cards)
  break a pairs row into runs, and the run before "Later" is one 401(k) limit
  check per earner plus Roth IRA Eligibility — two earners made three, and Roth
  sat in the left half beside an empty one at every desktop width. `:has()` cannot
  count a run, so **`stretchLonePairs()`**, called from `wireView`, clears and
  re-adds `.pair-solo` (`grid-column: 1 / -1`) on the odd card of each run, reading
  full width off the specified `grid-column-end` so a phone marks the same card.
  Structural on purpose: the next card added to any run is handled unasked.
- **The live test sweeps every tab** at 900px and 1300px: the last item of each
  row of every grid under `#views` must reach the grid's right edge, rows grouped
  by LEFT resetting, with a floor on the grids reached so an empty walk fails.
  Both new checks were confirmed red on the old layout.

## Keeping the cents on a same-month row (2026-09-02)

`samemonth` is the ONE rule that rounds, and until now nothing on screen said
so. It was found the way an undocumented behaviour always is: a Taxes row that
read −$1,741.72 in 2026 came back as −$1,742.00 in the year built ahead, and the
only way to learn why was to read the source. The rounding itself is right — it
came from the sheet's `ROUND()`, and an electric bill estimated to the dollar
reads as an estimate, which is what it is. It is wrong on a row where the cents
ARE the figure, where the same rounding reads as a number somebody got wrong by
28 cents. So the answer is per-row, not per-app.

- **`cat.keepCents`, a boolean, stored only when TRUE and only while the row is
  a `samemonth` one.** `duePayAhead`'s discipline exactly: `false` and absent
  are one claim, junk deletes, and a row moved off the rule leaves the answer
  behind rather than carrying it into a rule that never asked.
- **No schema bump and no migration** — the `dueMonths` precedent, and here it
  is load-bearing rather than merely convenient. An absent key has to keep
  meaning "round", because that is what every plan written before the tick
  already does; a migration that wrote `keepCents: true` onto existing rows
  would be the same behaviour spelled a second way, and a migration that wrote
  `false` would silently move figures in a plan nobody had touched.
- **The tick is worded for what it DOES, not for the key's sense** — "Keep the
  cents", ticked meaning don't round. A box labelled "Round to whole dollars"
  would have to store the inverse of what it shows, and the inversion is exactly
  the kind of thing that survives one edit and not the next.
- **`ruleDesc` says which way the row rounds on BOTH answers.** A sentence that
  appeared only on the exception would leave the rounding rows — the ones whose
  figures surprise you — as silent as they were. `RULE_LABEL.samemonth` is now
  unreachable and says so in a comment; the table keeps the entry so it still
  lists every rule.
- **Nothing else rounds**, and adding a second rounding rule would make this a
  row-level setting shared by two rules with one name — think about whether
  `keepCents` should widen or whether the new rule should just not round.
- **Known and deliberately left alone: `Math.round` is asymmetric on negatives.**
  An expense of exactly −$100.50 rounds to −$100 while an income of $100.50
  rounds to $101. Half-dollar figures are rare enough that fixing it would move
  more real figures than it would correct, and the tick is now the way out for
  any row where that matters.

## The month view (2026-08-24)

**The Budget has two lenses on one object, and the second one lives INSIDE the
Budget tab rather than as a tenth tab.** `ui.budgetView` picks between them
(`'month'`, or absent for the grid) and `ui.activeMonth` says which month. The
grid is the right shape for planning a year on a wide screen — it is the
Numbers file this app replaces — and the wrong shape for the question a phone
gets asked, which is "what is this month doing, and can I fix that one row
while I'm standing in a shop": on a phone that meant pinching into a
thirteen-column table to reach one cell.

- **The four cards (Income, Expenses, Transfers, Accounts) follow the tile-row
  table, never auto-fit's leftovers** (Charles, 2026-09-14, calculator docked:
  *"accounts is still on its own row"*, then *"there's never just one orphaned
  card. it should be 4x1 or 2x2 or 1x4"*). The floor went 320px → **260px**:
  a docked calculator leaves his 1,585px window a 1,181px grid, which fits
  three 320px cards and stranded Accounts. Measured with the sample: four
  across there is 281.75px a card with nothing overflowing, 262px still reads
  (longer names wrap), content bottoms out near 200px. Four go 4 / 2+2 / 1 per
  line, three go 3 / 1, two go 2 / 1 — `:has(> :nth-child(N):last-child)`
  counts, `@container monthcards` widths at N × 260 + (N − 1) × 18
  (538 / 816 / 1094), exactly `.goalgrid`'s shape. The container is a
  `.monthcards` WRAPPER around the grid, not `.tipzone`: `container-type`
  makes a stacking context and a containing block, and `.tipzone` also holds
  the pinned year strip. The tile-row test walks both grids.
- **Why not a tenth tab.** The two are one object read two ways, the tab bar
  already wraps at nine, and a share link's own tab list, `SECTION_NEEDS`,
  `tabOrder`, `allowedViews` and the search's view filter would all have needed
  a tenth entry to say something the Budget tab already says. The switch sits
  in the year strip's row, where the Budget keeps its chrome, and it is a
  RADIOGROUP for the strip's own reason — it redraws the panel the Budget tab
  already labels rather than revealing one of its own. Neither a `.tab`'s
  rectangle nor a `.yearchip`'s bare pill: a segmented pair inside one hairline
  frame, which is what says the two words are alternatives to each other.
- **Nothing on it computes anything.** Every figure comes out of `C`, the same
  computed year `gridCard` draws from. `monthTotals(c, yr, m, prior)` is the
  ONE place a month is added up and it is pure — it takes no state, because
  everything it needs is the computed year and the year's own rows. The test
  that matters holds it against the grid's own subtotals over every month of
  `sampleState()`: two lenses on one object disagreeing is the only way this
  can be wrong while both pages look right.
- **Income ADDS `accountEarnings`**, exactly as the grid's Income subtotal
  does — that function stays the one reader for "what did the accounts earn?"
  and this must not become a second.
- **NO TRANSFER COUNTS AGAINST `net`** (2026-08-24, a day after it shipped the
  other way), and it is the one piece of arithmetic here worth arguing about.
  **Expenses means gone; Transfers means moved**, and the reader has already
  said which by choosing the section — so whether the far end is an account this
  app tracks decides only whether the other side of the move can be SHOWN, never
  whether the money counts as lost. It shipped adding the EXTERNAL transfers, on
  the reasoning that money leaving the tracked accounts had left; the first real
  month it met held a $7,500 Roth IRA contribution, and Left Over read
  −$7,275.89 IN RED over a month that earned $6,071.90, spent $5,847.79 and
  saved seven and a half thousand — while the same month's $1,000 sweep to
  Mid-term was excluded merely because that account is on this tab. Same act,
  opposite verdict, decided by where the far end is filed. `internal` and
  `external` are still reported (the Moved tile says how much stayed inside);
  `net` reads neither. A transfer that genuinely stops being yours belongs in
  Expenses, and the help says so.
- **The Moved tile shows exactly what the Transfers card totals, sign and all.**
  It used to show the internal part alone, NEGATED — two numbers on one screen
  computed differently and signed differently, which is what got asked about.
  Which rows stayed inside the reader's own accounts is marked on the rows
  themselves. Drawn whenever a transfer row carries a FIGURE rather than when
  the total is non-zero: two moves that cancel still moved money.
- **A row pointing the other way from its section is a REFUND** — cash back, a
  reimbursement, a returned purchase — and its line says it reduced the section
  rather than making it up. "2% of expenses" on a reimbursement said the
  opposite of what happened; `yearSpending` already netted these, only the
  sentence was wrong. For the same reason the Money Out tile's "most of it X"
  considers only rows that actually went OUT — a large refund sorts to the top
  by size and would otherwise be announced as the month's biggest spend.
- **`prior` is the year before's computed object**, for the same reason
  `computeYear` takes one: January's previous month is last December, which
  lives in another year's maps. Absent, the change is simply not reported —
  never zero, which would claim the balance stood still.
- **Editing is the grid's editor.** A row opens `openCellEditor` with the same
  three arguments the grid passes it, which is why notes, split months, the
  revert button and the reconcile note all work with no code of their own. Two
  things had to learn about these rows: `refocusGridCell` (after a save the
  view redraws and the element that opened the dialog is a dead node — the trap
  the tab bar and the year strip both hit) and `stripEditAffordances`, which
  takes `data-cat`/`data-bal` off in a shared view. Removing those attributes
  is what closes the door: the pointer, the hover and the tab stop all key off
  them in CSS, and `wireMonthRows` looks for them too.
- **`yearOfMonth` decides which grid a month is read from** — its own calendar
  year whenever there is a grid HOLDING it, else the year whose projection tail
  reaches it. Membership is checked rather than assumed off the key, because a
  grid year need not start in January. Getting this backwards would draw
  January's cells out of December's projection while the editor wrote them into
  January, and the two would disagree for ever.
- **The two lenses stay on the same place**, and that is a PAIR of moves:
  `pickMonth` sets `ui.activeYear` from the month, and the switch, on the way
  into the month lens, moves `ui.activeMonth` into the active year when it
  isn't already there. Without both, switching lenses teleported the reader to
  whatever the other one was last left on.
- **Rows are sorted BIGGEST FIRST**, and that ordering is the view's whole
  argument — a grid keeps the order you arranged because you read ACROSS it; a
  month is read DOWN. `settings.rowSort` is deliberately not consulted here.
  A row with nothing recorded sinks to the bottom rather than disappearing:
  opening one is how a month gets filled in, and on a phone this list is the
  way in. **THREE EXCEPTIONS now**, and they are written down here because the
  sentence above it is no longer true at all: since 2026-08-26 a row with
  NOTHING RECORDED in the month is hidden, whatever the reason, and the only
  blank row left on the page is one with a bill due in that month. See "An
  empty row drops off the Month page" below — `rowHideable` is the one place
  that decides, `monthUntouched` keeps every row on a month you have not
  started, and the reveal sticks.
- **The estimate kinds are the GRID's**, and the `.c-*` selectors name both
  readers (`.grid td.c-auto, .mamt.c-auto`) rather than being copied — a line
  style that drifted between the lenses would be one month claiming to be
  settled in one and estimated in the other. The tiles italicise, the section
  totals wear the same marks, the chart's projected months are outlined by
  `dashedBarEdge` (Chart.js 4's bar element ignores `borderDash`), and the month
  you are reading is the one bar filled solid.
- **The chart has ONE dataset on purpose.** "Left over" is one figure that can
  go either way, so the two directions are two ends of one series rather than
  two series to tell apart.
- **THE CHART IS ON BOTH LENSES since 2026-10-24** (Charles: *"this should
  probably be on the year view and include the average and total"*), and it is
  the one card the two share — `monthTrendCard(y, lens)` draws it, `data-box`
  `month-trend` or `year-trend` so each lens folds its own copy. This is NOT the
  chrome-moving the month-lens memory warns about: the chart's subject was
  always the YEAR (twelve bars), so the Year lens is its natural home and the
  Month lens keeps it as context. On the Year lens `buildMonthNetChart(y, null)`
  fills no bar solid, and a click sets `budgetView = 'month'` and `pickMonth`s
  — the chart is the bridge between the lenses. `pickMonth` returning false
  (the month already stored) still renders, because the LENS changed.
- **`monthNetSummary(pts)` adds the bars up, pure and pinned.** The AVERAGE is
  over the months that have HAPPENED only (`!ahead`) — an estimate is the plan
  repeating its own rules — while the YEAR figure takes the estimates in, and
  `monthNetSummaryLine` says which is which. `avg` is null under two months
  (`avgTipLine`'s rule). The average is drawn by the `avgRule` plugin as a
  DOTTED rule in `--chart-tick` with an "avg $X" chip on `--bg-card` at its
  right end: dotted because dashed already means "still to come" on this
  chart (the Spending chart's average line made the same call), and no hue,
  because it is a reference mark like the zero line, not a series.
- **THE ZERO LINE IS DRAWN HEAVY, and this is the only chart in the app where
  that is right.** Above it a month added to your money, below it the month cost
  you some — every other chart here measures a quantity that cannot go
  backwards, so the emphasis is local to `buildMonthNetChart` rather than in the
  shared `chartAxes()`, where it would put a rule through the middle of charts
  with no crossing to mark. The mark is WEIGHT: `--chart-tick` (the axis label's
  own ink, against `--chart-grid`'s near-background hairline) at 2px, with the
  `$0` label bold to match. Both colours resolve ONCE outside the scriptable
  options — those run per tick per frame, and `getComputedStyle` has no business
  on that path.
- **The bars carry RAG, and it is the one chart entitled to it** (2026-08-24, at
  Charlie's request). The file's standing rule is that hue may never carry a
  meaning ON ITS OWN — he reads none of the four palettes by colour. Here it
  does not have to: the bar's SIDE of the zero line already says which way the
  month went, and the line above is drawn heavy for exactly that reason, so the
  colour is redundancy laid over a signal that is already there. `--ok` (the
  pack's green at hue ~150) and `--err`, full strength for the edge and the
  `-bg` tints for the fill; nothing is invented, and the key under the chart
  says what the two sides mean in words. **Do not copy this to another chart**
  without first asking what non-hue signal is carrying the meaning there.
- **The LEFT OVER tile wears the same pair** (`.goal.up` / `.goal.down`,
  `.goal.done`'s grammar applied to a figure whose SIGN is the question). It is
  the only tile that reports a direction — money in, money out and a closing
  balance have none of their own — and the same condition is met: the figure
  carries its own minus sign, and it is read beside a chart saying the same
  thing by which side of zero a bar sits on. Exactly $0 is neither and stays
  plain. The rules sit AFTER `.goal.est` deliberately: both selectors weigh the
  same, so source order decides, and an estimated month keeps the status ink
  rather than going quiet — which matches the chart, where a projected month is
  just as green or red and says it is projected with a DASH. `.goal.est`'s
  italic still applies and is what carries "not settled yet" on the tile.
  `--text-secondary` on both tints was measured before shipping: the worst pair
  across the four palettes is 4.63:1, so the label and the foot clear AA
  everywhere.
- **The strip's two chip marks are SHARED, and `monthAhead` is why they can be**
  (2026-08-24). `y-future` — the dotted underline — is on a year that has not
  begun AND on a month still to come; `chip-now` is on this year and on this
  month. Three places make the "still to come" claim on one page (the chip, the
  chart's dashed bar, and the estimate kind on every figure), so `monthAhead(yr,
  m)` is the ONE reader: past the entered marker on a live year, never on a
  finished one, which computes nothing. `monthNetPoints` reads it too rather
  than keeping the inline comparison it was born with. `y-summary` stays
  year-only, because a month is never a summary.
- **Clicking a bar SCROLLS THE PAGE TO THE TOP**, and that is not decoration:
  the month changes at the top of the page and the bar is at the bottom of it,
  so the only visible effect was the bar under the pointer going solid — which
  reads as the click doing nothing, and was reported that way. The family's rule
  for an action that moves you somewhere is to put the place you moved to in
  view (`scrollGridToNow`, the year strip's settle, the tab bar's nudge). It is
  INSTANT, never smooth — an animated scroll is a silent no-op in some engines —
  and `pickMonth` returns a boolean so a click on the month you are already
  reading does not throw the page about.
- **ONE INFO DOT PER THING IT EXPLAINS.** The five tiles, the three section
  cards, Accounts and the chart each carry their own, and each opens a sheet
  about that heading alone. It shipped as ONE entry behind ONE dot on the Money
  In tile, which put the explanation of the closing total three paragraphs deep
  in a window opened from a different figure — the dot convention says a dot
  answers for the heading beside it, and a five-part sheet under the first of
  five tiles was not keeping it. The three section cards share `monthRows`,
  which is where the estimate-italic convention is explained now.
- **The due block is TWO dots, and the line between them is WHO IS ASKING**
  (2026-08-27). `monthDue` was one 3,539-character entry answering two questions
  that are never asked together: in the row editor you are SETTING a due date
  (the day, the months, which month the money leaves), and on the Month page it
  is already set and you want to know why a row is on the card and what makes it
  go quiet. Whichever half you came for, the other was in the way — and the
  window scrolled. `rowDue` ("Setting a Due Date") hangs off the due block's own
  opener in the row editor, `monthDue` ("Due and Waiting, Explained") stays on
  the card of that name, and each points at the other in one sentence so the
  half you did not get is still findable. **The window is named for the HEADING
  it sits beside, not for half of it** — it was "How Due Dates Work", which
  named the Due half of a card called Due and Waiting while the entry covered
  the warnings, what the card gathers, and both ways a bill that never arrived
  is handled. Neither restates the other: the projection rule
  is explained only where you tick the months that feed it, the warnings only on
  the card that shows them. Pinned both ways in `tests.html`.
- **A ROW EDITOR FIELD CAN CARRY AN INFO DOT** — `help: 'key'` in its spec
  (plus optional `helpLabel` for the aria-label), rendered by `buildFields` into
  the label with `helpBtn`, for a setting whose explanation has outgrown the
  `hint` under its box. Three things are load-bearing. It goes INSIDE the
  `<label>`, because `.grid-fields > div > label.field` sizes the label as a
  DIRECT child and a wrapper would break that — and a `<button>` is interactive
  content, so the label does not activate its control for a click on one, which
  is what keeps the dot on a CHECKBOX from ticking the box it explains (verified
  in Chrome: the accessible name stays "It has a due date", the dot is a
  separately-named button, and clicking it leaves the box alone). It needs its
  OWN listener on `rowDialog` — the one that routes every other dot is on
  `#views`, and the dialog is not in it. And the help sheet opens ON TOP as a
  second modal in the top layer; Escape closes the upper one first and the
  editor is still there underneath with nothing lost. Golf Handicap has had the
  same shape on its Holes played field since before this.
- **`summaryBalances` was the same fault, found by sweeping the family** (2026-08-27).
  "Balances in a Summary Year" under a heading reading "Balances & Derived Rows" — and
  unlike the due block, the BODY was half an answer too: one paragraph about balance
  rows and not a word about a derived one. It is "Balances & Derived Rows, Explained"
  now, and says what a derived row is (a subtotal the old sheet worked out from rows
  already listed), why both kinds are held out of the year's flows (counting a subtotal
  beside the rows it sums counts that money twice), and which tick moves a row between
  the groups. **A rename over a body that still answers half the heading is the same
  fault in a better hat** — the test checks the words, not just the title.
  **The sweep's verdict on the rest: they are fine.** About a dozen windows describe the
  ANSWER rather than repeating the heading (`safeRate` under What Retirement Costs,
  `taxCheck` under What You'd Pay, `liabilities` under What You Owe). That is not this
  fault and must not be "fixed": the heading asks a question and the title answers it,
  which excludes nobody. The rule is narrow on purpose — it bites when a title names a
  proper SUBSET of a compound heading, because that is what tells half the readers the
  window is not theirs.
  **The dot-coverage test's scan knows both call sites** (`helpBtn('key'` and
  `help: 'key'`); a new way to ask for a dot must be added to it or the entry
  reads as one nothing renders.
- **`dashedBarEdge`'s `_trueBorder` may be a LIST**, one colour per bar, because
  of the above — a scalar is the old behaviour and is what the three earlier
  callers pass. The plugin must never fall through to `ds.borderColor` on a
  per-bar dataset: that is an array there, and it would stroke every projected
  month in whatever colour index 0 happened to be.
- **The tooltip is the grid's.** `wireGridTip` looks for `.gridwrap, .tipzone`
  now — one selector rather than a second copy of a handler that never asked
  what kind of box it was in. The month view wraps itself in `.tipzone`.
- **The strip is ONE LINE at every width** (Charles, 2026-09-14, a 690px
  window: *"don't drop the years and months to a second line"*). It used to
  stack under 700px — switch and arrows on the line above, rail full-width
  underneath — because the switch takes more than half of a 430px screen. That
  trade was reversed the evening the header and tab bar became single scrolling
  lines: the rail scrolls, its arrows step the selection and the chosen period is
  always brought into view. Measured: the strip went 89px → 45 at 690 and 480,
  91 → 47 on phones; the cost is the rail's width on a phone — 120px at 390,
  90px at 360, about one period in view. The test reads both lenses at 375 and
  690. **The chosen segment is a pill inside the pill frame**: the "as of"
  pair's under-520px `border-radius: calc(var(--radius) - 2px)` was written on
  bare `.vswitch`, which is also this switch's class, so once the switch sat in a
  narrow row its 8px corners cut through the 999px frame (Charles, a
  screenshot, the same evening). Scoped to `.asofswitch .vswitch`; the test
  checks the chosen segment's corners are at least half its height.
- **A share link sends `ui: {}`**, so a link always opens on the grid, which is
  what somebody sending "the budget" means by it. The switch still draws in a
  shared view — choosing how to read someone's figures is reading.

## Due dates (2026-08-25)

**A budget row can say WHEN its money is owed** — a day of the month, and which
months it falls in. Four flat fields on the category, the overflow row's shape:
`duePay` (`'manual'`/`'auto'`), `dueMonths` (absent = every month), `dueDay`
(absent = no fixed day), `dueHold` (a `YYYY-MM`, reminders paused). All four
DELETED when inapplicable, never `undefined` — the Firestore rule.

- **`duePay` is the MARKER.** A row either names how it is paid or has no
  schedule at all, which makes "is this row scheduled?" one whitelisted-
  vocabulary check (`DUE_PAY`, above `let state = load()` with the other
  vocabularies — the temporal-dead-zone rule). A bad `duePay` deletes the other
  three; a bad `dueMonths` drops on its own and leaves the schedule standing.
  This is deliberately the discipline `cat.rule` still lacks.
- **NOTHING HERE REACHES THE ENGINE.** `computeYear` does not know the fields
  exist, so a corrupt or hostile schedule can make the page quieter or noisier
  and can never move a figure. That is what makes it safe to be display-only,
  to ride in a share link unchanged, and to need **no schema bump and no
  migration** — the `a.buckets` precedent.
- **THE SCHEDULE DRIVES THE ESTIMATE ENGINE (2026-08-25), and this is the one
  place due dates DO reach computed figures.** It shipped orthogonal — the
  `quarterly` rule taking its beat from the last month a figure was TYPED into,
  `dueMonths` describing when the money is owed, and the editor telling the
  reader they were two questions. That was wrong in the way a thing is wrong
  when the reader has already answered it: a bill due Jan/Apr/Jul/Oct but paid
  late in March estimated itself into Mar/Jun/Sep/Dec, and the row's own ticked
  months said one thing while the grid said another.
  - **`paysIn(cat, m)` is the gate**, applied in `computeYear` around the RULES
    dispatch: an estimate is placed only where the row says its money moves. A
    ticked list is a statement that it does NOT move in the other months.
  - **`quarterly` hands back the figure and lets the gate place it** when a list
    is set — `every` steps aside. The two are answers to one question and the
    list is the better one: stated rather than inferred, and it cannot drift.
    The modulo beat is measured from the last month with a figure, so ONE bill
    paid late re-phases the whole row — which is exactly what happens to a bill
    whose biller is behind, the case a cycle rule is most often used for.
  - **It makes `carry` safe on a bill that is not monthly**, which the engine
    section's note said it could never be ("the sheet types Phone/Parking/Water
    into each month they apply, so a carry rule there would invent charges").
    With a ticked list it invents nothing.
  - **A TYPED FIGURE IS NEVER GATED.** It wins above the gate, the way a typed
    figure wins everywhere here — a bill that turned up in a month the schedule
    did not expect is a fact.
  - **A plan with no ticked list computes byte for byte what it always did**,
    because `paysIn` is true for every row without one. That is what keeps the
    real-data cross-check honest, and it has a test of its own shouting about
    it. Verified against the eight imported years before shipping.
- **`dueStatus` is the one verdict** and everything on screen reads it — the
  `accountEarnings` discipline. Check order, and every step is a decision: no
  schedule → not one of its months → **not a live grid year** → an `actual`
  cell → held → autopay → the calendar.
  - **THERE IS NO "the month is entered, so it is paid" SHORT-CUT, and its
    absence is load-bearing.** An entered month with no stored cell resolves
    `missing`, NOT `actual` (`computeYear`'s entered branch) — so that
    short-cut would announce the bill was paid in precisely the case the
    feature exists for: October closed, the water bill never came, the row
    blank. Everything the marker genuinely settles arrives as an `actual`
    anyway, because `markMonthEntered` mints the month's estimates. It was
    written that way first and a test pins the fix.
  - **A non-live year returns `null`, never `'paid'`.** A pinned year states its
    balances and every category cell in it resolves `missing`; measuring one
    against today would put four figures of days-late on every scheduled row of
    2021.
  - `mixed` is **not** paid — a split month with one part still an estimate has
    not finished happening.
  - `paid` beats `held` (a fact beats a request for quiet), and `dueFootWords`
    still says "autopay" on a paid autopay row: the verdict is about the state,
    the sentence is about the arrangement.
- **`duePayAhead` — "the money leaves the month before" (2026-08-25).** A bill
  due on the 3rd is one you settle a week earlier, which is in the PREVIOUS
  month. **Nothing in the figures can tell an early payer from an on-the-day
  one**: a rent cell in August is August's rent to one and September's to the
  other, and both are one payment a month. So the row has to say, and a boolean
  is the honest shape.
  - **Getting it wrong is the worst way a reminder can fail.** Left unshifted, a
    consistent early payer reads LATE every single month for ever, which teaches
    you to ignore the warning.
  - **`dueOn` is the one place the shift lives**, and that is what makes it
    safe. Everything downstream asks that function the same question — "does
    this row's money move in month m, and against what deadline?" — so the hide
    rule, the estimate gate, the outstanding count and the reminder all move
    together rather than three moving and one being forgotten.
  - **The look-ahead SKIPS a shifted row.** It is already reported in the month
    it pays, which is the month you are reading; letting the look-ahead have it
    too would report the month after next.
  - The lead counts to the DUE date, not to the paying month — so "a week before
    the 3rd" starts warning on the 27th of the month before, which is right.
  - Stored only when `true`: `false` and absent are one claim, and an absent key
    leaves a row that was never asked exactly as it was.
- **A row with no fixed day never counts down.** Its deadline is the month's
  last day — a date the app chose, not one the reader gave — so the pill reads
  "Due this month" / "Was due Apr 2026" and prints no day count. `exact: false`
  carries it.
- **`markMonthEntered` skips a HELD row**, and without that the outstanding
  count is dead on arrival. A quarterly bill on a beat month resolves `auto`,
  so entering the month stamps it `actual` — "paid, at the estimate" — for a
  bill that never arrived. Entering a month happens every month, so this is the
  default path, not an edge. The toast says how many rows it left alone.
- **`outstandingDues` is bounded by the plan's own months AND, since
  2026-08-26, by the years that actually carry the schedule** (`scheduledIn` —
  it was only the first of those for a day, and on Charlie's real file that cost
  36 imaginary unpaid quarters back to 2012; the measurement is in "What never
  got paid, on the page you actually open" below). It takes a month
  list and an `at(month) → {cell, has}` lookup rather than reaching for `C`,
  which is both what lets it span a year boundary (January's previous quarter
  is in last year's computed object) and what stops it walking off the front of
  the plan inventing unpaid periods. `has: false` for a month whose grid does
  not carry the row — absent is not unpaid.
  **The AMOUNT is the hard part**: a held row's past months are usually blank
  and summing blanks gives $0.00, which is a figure and is wrong. The row's most
  recent real figure stands in, and `estimated` says so out loud; with no figure
  anywhere, `total` is NULL — the savingsPulse rule.
- **THE CARD LOOKS ONE MONTH AHEAD, and only forward.** A bill due the 1st is
  one you pay in the month BEFORE it, and a lead time exists to tell you while
  there is still time to act — so asking only about the month being read put
  the 1 September rent on the September page, which nobody opens on 25 August,
  while the August page showed August's own rent 24 days late and said nothing
  about the one worth doing something about. `dueStatus` was always right about
  it; it was simply never asked.
  - **Only `soon` and `due` travel back**, and that filter IS the guard — no
    "is this the current month" test exists anywhere. A deadline that has not
    arrived cannot be late, so a past month's page can never drag a later
    bill onto itself; and a late bill belongs on its own month's page, which
    is a click away.
  - **One month deep, by construction.** A sixty-day lead makes more deadlines
    `soon`, but the card still only asks about `m` and `monthAdd(m, 1)` — a
    bill two months out is not one you can pay before this month turns.
  - The line **names its month and points at that month's cell**
    (`data-m`/`data-year`), so opening it records the payment where the money
    will actually go, and the figure beside it is honestly next month's rather
    than a number on an August page that looks like an arithmetic error.
  - `lookIn(month)` is the one lookup the look-ahead and `outstandingDues`
    share — both need a month in whatever year holds it, which is why neither
    reaches for `C` directly.
- **A held row is reported in EVERY month, not only its own.** What is stacking
  up behind it is a fact about the ROW. Reporting a quarterly bill only in
  January, April, July and October hides three unpaid quarters for eight months
  of the year and then announces them in the month you would have noticed
  anyway.
- **The hide rule keys on the KIND, not the value.** `rowHideable` needs all
  three: a schedule, a month it excludes, and `kind === 'missing'` with no note
  and no split parts. `r.v === 0` was the first version and it is wrong three
  ways, ALL of which leave the section total untouched — so a totals test would
  pass while a real record vanished: a split month netting to zero, a STATED
  $0.00 (a claim somebody made), and a note on a zero cell (whose dot goes with
  it).
  - **The rows are RENDERED and merely `hidden`**, never omitted, so search,
    `refocusGridCell` and a screen reader's own find still reach them.
  - **`.mrow[hidden] { display: none }` is required.** `[hidden]` lives in the
    BROWSER's stylesheet, where a class selector out-ranks it, so `.mrow`'s
    `display: grid` wins and the attribute becomes a lie — `el.hidden` reads
    true while the row is on screen. Found exactly that way.
  - The reveal is **`ui.showNotDue`**, beside `ui.collapsed`, absent when
    untouched. A DOM-only toggle was the first idea and it dies on the next
    render — every cell edit ends in `save(); render()` — so catching up three
    quarters of a bill would be reveal, tap, save, reveal, tap, save.
- **IN A SHARED VIEW EVERY COUNTDOWN IS SILENT, and that is the price-bar rule
  rather than a permissions decision.** "Due in 3 days" measures the SENDER's
  frozen deadlines against the READER's clock, so six months after a link is
  made every scheduled row announces that somebody else's bills are half a year
  overdue. No card, no pills. The schedule itself is a fact about the plan and
  stays in the footer. **Rows are not hidden either**: a recipient has no reveal
  button they would think to press.
- **`settings.dueLeadDays` is read STRICTLY through `rateOrNone`, never
  `num()`** — and it is the one free scalar where that distinction bites.
  `num('junk')` is 0, and 0 is INSIDE this field's range ("warn me on the day"),
  so the ordinary clamp would mint a real-looking setting nobody chose. Clamped
  0–60 at three places: the boundary, the Preferences save, and `leadDaysOf` at
  the point of use — the `limitsFor` discipline, because `settings` travels in
  full in every share link and a payload need not have been through the
  boundary this build runs.
- **`dueLeadDays` sits in Preferences by LAYOUT, `wide`, directly above the
  retirement trio.** An ordinary field added to the group above the zoom shifts
  those three by one column and strands the first of them at the end of the row
  above — the alignment the zoom exists to protect. A wide field ends the row
  in progress instead, so the trio still starts one, and `applyFieldSpans`
  holds its BOX to one column while its long hint gets the width.
- **`rolloverYear` copies a row's LIST fields, not just the row.** `{ ...cat }`
  is shallow, so the two years shared one `dueMonths` array and editing this
  year silently rewrote next year's. `cat.accounts`, `thresholdAccounts` and
  `capAccounts` had the same latent bug and are copied now too — the row editor
  was only safe because it assigns a freshly built array rather than pushing
  into the old one, which is a property of one call site rather than of the
  data. A test pins it.
- **The months picker is `wide` and LAST in its block.** A wide field ends the
  row in progress, and every field in the due block shows together — unlike the
  dividends `accounts` picker, whose `showIf` never co-occurs with a neighbour,
  which is why that one gets away with sitting mid-list.
- **Deliberately out of scope**: any notification outside the Month lens (no
  push — a notification that only fires while the page is open is not a
  reminder, and background sync is unsupported where it would matter); a
  separate "mark as paid" tick (paid IS `kind: 'actual'`, and a second door to
  one fact is the drift this file exists to prevent); per-row lead times;
  anything finer than monthly (the plan's unit is `YYYY-MM`); autopay
  VERIFICATION (`duePay: 'auto'` describes an arrangement and claims nothing
  about whether the payment cleared — the help says so); and letting the
  schedule drive the estimate engine, which is a real follow-up (`dueMonths`
  would make `carry` safe on a quarterly bill) but changes computed figures and
  therefore sits behind the real-data cross-check.

## A row that stopped (2026-08-26)

**A budget row can say the last month it had money in it** — `cat.until`, a
`YYYY-MM` string, absent while the row is still in use. Asked for from life:
Charlie changed credit cards and stopped redeeming cash back every month (the
new card collects points, which the budget never sees), so a row that was right
for four months of 2026 is wrong for every month after it — and left alone it
kept estimating itself forward, kept its place on every Month page, and got
copied into next year for him to delete by hand.

- **It is the SAME key, shape and words an account already uses** (`a.until`,
  "Stopped using it"). Two objects answering one question the same way is one
  vocabulary rather than two, and the account field's own hint was the model for
  this one's. Guarded at the boundary exactly like `dueHold`, and deleted when
  inapplicable — never `''`, never `undefined` (the Firestore rule).
- **STATED, never inferred, and that was a real fork.** "The last month with a
  figure" was the other option and it is worse in the way inference usually is:
  the row's whole behaviour would move every time a cell was typed or cleared,
  clearing the last figure would silently un-stop the row, and a bill that
  simply has not been paid yet is indistinguishable from one that never will be.
  Charlie picked the stated month.
- **`rowEnded(cat, m)` is the one reader**, and it lands in exactly three
  places — `rowHideable` deliberately not among them, see below:
  - **`paysIn`, ABOVE the ticked month list.** This is the one thing here that
    reaches `computeYear`, and it has to — a `carry` row that kept repeating
    would never be empty, and a row that is never empty can never drop off the
    Month page, which is the whole point. Above the list because most rows have
    no schedule at all and the row this was built for is one of them.
  - **`dueOn`, gated on `m` (the month the money MOVES, not the deadline).**
    One line, and it silences the reminder, the hide rule, the outstanding count
    and the estimate gate together — the `duePayAhead` discipline. Without it a
    cancelled bill reads late every month for ever, which is the failure that
    teaches you to ignore the warning.
    Between the two of them they are also what makes the row DROP OFF the Month
    page, and they do it at ONE REMOVE rather than by the hide rule naming
    `until`: no estimate and no deadline means an empty cell, and an empty cell
    is what hides. That indirection is deliberate — see "An empty row drops off
    the Month page".
  - **`rolloverYear`**, which filters the categories BEFORE the cells loop reads
    them, so no orphan cell is minted either. Compared against the new year's
    first month rather than assumed: a row stopping inside the new year is still
    that year's row for as long as it lasts.
- **A TYPED FIGURE STILL WINS**, above the gate, the way it wins everywhere in
  this file. A charge that turned up after you stopped is a fact and it keeps
  the row on that month's page.
- **The drop into the years ahead runs at the END of the window, never per box
  (2026-10-30)** — `EDITORS.category.finish`, called through `finishRow` from
  `commitRow(ctx, true)` and from the close handler's nothing-left branch.
  Reported by Charlie planning a car loan: he typed "December 2029" and the row
  vanished from every year ahead. Chrome fires `change` on each year digit
  (0002-12, 0020-12, 0202-12, 2029-12 — measured with real keystrokes), the row
  editor saves on `change`, and the 0002 commit deleted the row from 2027+; the
  final 2029 could not bring a deleted row back. Two guards: `partialMonth(raw)`
  (leading-zero year) is skipped by the auto-save and refused on close like
  unreadable text, and the delete waits for the last word so a wrong calendar
  click can't cost a row either. **Verify close-dependent paths with Playwright**
  — the Browser pane never fires the dialog's `close`.
- **And the row comes BACK when the stop is cleared or moved later** (same day,
  Charlie: "removing that date should add it back to future projected years").
  `yearsRestoringRow(st, years, id, was, now)` is the pure twin of
  `yearsDroppingRow`; `was` is `rowCtx.initial` — the window's OPENING values,
  which no commit moves — so only a stop THIS window moved later restores
  anything, and a row missing from a year for another reason (deleted from that
  year alone) is never resurrected by an unrelated edit. `restoreRow` puts a
  fresh copy after the nearest row above it that the year has. No cells come
  back; the rule estimates from the prior year.
- **`yearsDroppingRow` is the OTHER half of "it doesn't carry over"** — the
  years already built ahead, which `rolloverYear` can never reach. Pure and
  exported so its two guards can be pinned, and both guards are about not
  deleting something somebody said: a year holding the stop month keeps the row,
  and a year holding any stored cell for it keeps it (dropping a row takes its
  cells with it, and a typed figure is the one thing here that is never ours to
  throw away). Said out loud in the save toast, because losing a row from a year
  you weren't looking at is a bigger surprise than gaining one.
- **No schema bump and no migration** — the `dueMonths` precedent. An absent key
  is what every existing plan already has, and it means exactly what those plans
  currently do; a test pins that a plan with no stopped rows computes byte for
  byte what it always did.
- **It says so in two places on screen, and both are about a row you can see.**
  The grid's row label ("· stopped Apr 2026", beside the schedule) is what stops
  a row whose figures end halfway across from reading as an oversight. The Month
  page's row footer says the same thing — worth the words there precisely
  because the row is hidden by default, so the only reason you are reading it is
  that you pressed Show and want to know what it is doing on the page.
  "Nothing recorded" alone answers the wrong question: every hidden row has
  nothing recorded.
- **The editor field is AFTER the due block and unconditional.** A row that
  stops need never have had a due date. `dueMonths` above it is `wide`, which
  ends the row in progress, and `noteField` below it is wide too — so `until` is
  alone on its row and `applyFieldSpans` stretches the CELL while holding the
  BOX to one column, which is the existing answer to a lone field and needed
  nothing new.
- **The sample carries one** (`cash-back`, an INCOME row on `carry`, stopped in
  April with four months of figures) — a stopped row is not always a bill, and a
  `carry` rule is what makes the demo worth having: without the stop it would
  repeat April into every remaining month, ride into next year and sit on eight
  Month pages saying nothing.

## An empty row drops off the Month page (2026-08-26)

**A row with nothing recorded in the month is hidden, whatever the reason it is
empty.** This shipped twice on the same day and the second version is the one
that matters, so the first is written down here as the mistake it was.

**What shipped first**: the schedule's months, plus a stopped row, plus "the
month is entered or the year is pinned" — three conditions, `rowHideable` with
a `finalized` argument, `monthDues` taking one more parameter. **What killed
it**: a phone screenshot from Charlie. One Expenses list, four rows reading
"nothing recorded" (an ATM row, a Checks row and two Zelle rows) sitting directly above
a line offering to hide two OTHER blank rows — with nothing on the page to tell
the two groups apart, because the difference was an invisible fact about the
month. His words: "with the new wording it's confusing to see some empty rows
hidden while others aren't." **The lesson worth keeping: a rule the page cannot
explain to the person reading it is not a rule worth having**, and "the month is
entered" is exactly that kind of rule — the reader cannot see it from the rows.

- **`rowHideable(cat, r, m)` is two lines now.** Is the cell empty, and is a
  bill due here. The entered marker and `until` lost their say; they still gate
  the estimate engine, the reminders and the outstanding count, and `until` is
  what EMPTIES the later cells in the first place — two steps, one visible
  result, and no mention of `until` in the hide rule at all.
- **THE ONE EXCEPTION IS A BILL DUE IN THIS MONTH, and it earns it by being
  visible.** Such a row's footer reads "due the 20th" or "autopay, the 1st"
  where a hidden one would read "nothing recorded", and three of its states wear
  a pill besides — so every row left on the page with no figure says why it is
  there, which is the thing the screenshot was missing. Hiding these instead
  would have taken Charlie's water bill off Expenses in the months it is
  actually owed, on the grounds that he had not paid it yet.
- **`dueOn`, not `dueStatus`, is what the exception asks.** That keeps it true
  in a year that is not live (a pinned year has no verdicts, and a bill it says
  fell in March still fell in March), and it is also why a STOPPED row hides
  with no word about `until` here — `dueOn` is null after the stop.
- **WHAT COUNTS AS EMPTY is unchanged and is the part that can lose money**: a
  stated $0.00 (`kind: 'actual'`), a note on a zero cell, and a split month
  netting to zero all keep the row. That is what keeps the visible list adding
  up to the total under it, and it is the only reason a totals test would not
  have caught the first version of this predicate.
- **`monthUntouched` — A MONTH YOU HAVE NOT STARTED KEEPS ALL ITS ROWS.** Found
  by loading a fresh plan: the starter budget arrives with twelve expense rows
  and no figures in any of them, so the Month page a new reader opened was three
  headings, a $0.00 total apiece and a button offering to show them the budget
  they had just made.
  **It shipped PER SECTION and that was wrong for about an hour** — Charlie
  spotted it on his own plan, where Transfers listed three untouched accounts in
  a month whose Income and Expenses had hidden theirs. A per-section guard fires
  on whichever section happens to be entirely empty while the rest of the page
  is full, which is precisely the inconsistency the hide rule exists to remove;
  the guard meant to protect the rewrite was reintroducing it. Asked about the
  MONTH now, once, and handed down to all three sections.
  **A section may therefore collapse to its heading, its total and a reveal
  line, and that is the right answer**: $0.00 moved is a fact worth printing and
  three rows saying "nothing recorded" underneath it are not. Only CATEGORY rows
  are counted — account balances are computed and always there, so they can
  never say whether you have started.
- **`ui.showNotDue` KEEPS ITS NAME** though it now means "show the empty rows".
  Renaming it would orphan the setting in every stored plan and every backup for
  a word nobody sees. The reveal STICKS, and that is what answers the old
  argument for keeping blank rows on the page ("opening one is how a month gets
  filled in"): filling a month in is one tap and then an ordinary list.
- **`monthDues` asks EVERY row now, not only the scheduled ones.** The
  `continue` on a row with no `duePay` used to skip the `quiet` pass with it,
  which is why the hide rule could only ever be about schedules.
- **Still nothing in a shared view.** `viewOnly` forces `quiet: []`, and the
  reason is unchanged: a recipient has no reveal button they would think to
  press, and a section that silently drops rows out of a plan somebody sent them
  is worse than a long list.

## What never got paid, on the page you actually open (2026-08-26)

**On the CURRENT month only, the Due and Waiting card also lists what is still
unpaid from earlier months.** Found by Charlie asking why his missing water bill
wasn't warning him: it was. The July quarter was correctly marked 54 days late —
on the JUNE page, because his row is `duePayAhead` and the money should have
left in June. Two pages back from the one he opens. A warning nobody is shown
is not a warning.

- **The old rule still holds everywhere else.** "A late bill belongs on its own
  month's page" was protecting against reading July next year and being told
  about this April, and `m !== thisMonth()` is the whole guard: no past page and
  no future page gains a thing. THIS month is the page you open, so it is the
  one page where "still unpaid" is a fact about you rather than about somewhere
  you are visiting.
- **`outstandingDues` already worked it out.** Nothing but a held row had ever
  asked it — the function has been right since it was written and was simply
  wired to one caller.
- **A HELD ROW IS SKIPPED.** It is already reported in every month, with a count
  and a figure, by the waiting line. Two accounts of one backlog is how they
  come to disagree.
- **`live: true` is passed to `dueStatus` for these lines** even though the
  month may sit in a year pinned since. That looks like the thing `dueStatus`'s
  third check forbids and it is the opposite: that check stops a pinned year
  measuring EVERY scheduled row against today, and these months have been
  selected one at a time by `outFor` as genuinely outstanding. A quarter that
  went unpaid did not stop being unpaid when the year was frozen.
- **`dueRow` learned a second direction.** `aheadrow` and `backrow` wear the
  SAME mark — a rule down the leading edge — because the mark says "not this
  month" and which way is a question the sentence answers better than a border.
  The back line says "still unpaid, from Jun 2026" and carries `data-m` for that
  month, so opening it records the payment where the money will actually go.

### The bound that made it safe: a schedule is stored PER YEAR

**This is the bug the feature would have shipped on top of, and it was already
live in the held path.** `outstandingDues` walks `planMonths(state)` — every
month the plan holds, 2012 to 2027 on Charlie's file. Its `has` lambda asked
whether the year CARRIES THE ROW, and that is not the same question: a schedule
lives on the row **in each year separately**, so ticking "quarterly, the 3rd" on
Water in 2026 leaves all fourteen earlier copies of that row with no `duePay` at
all. His imported history types the water bill in Jan/Apr/Aug/Nov; his 2026
schedule pays it in Mar/Jun/Sep/Dec. Every one of those older quarters read as
an unpaid period.

**Measured on his real file: 36 outstanding periods, oldest 2012-03. The true
answer is 1.** He never saw it only because he had not set `dueHold` yet —
pausing reminders on that row would have announced fourteen years of imaginary
arrears.

`scheduledIn(yr, id)` is the fix and both readers share it, so the count in the
waiting line and the list of what never got paid can never disagree about which
periods are real. **A year whose plan never said when the money was owed cannot
be behind on it** — the `has: false` rule the function already had, asked about
the right fact. Two tests put the old lookup and the new one side by side over
the same months.

**The general lesson**: a row field added today is stamped on THIS year's copy
of the row (and, through `applyToRow`, on the projection years ahead) — never
backwards. Anything that walks the whole plan's months has to ask each year's
own copy what it says, not assume the row it started from speaks for all of
them.

## The waiting line opens the period it is about (2026-09-08)

Charles, of the "Waiting on the bill" line: **"this should probably be
clickable."** It was the one row on the Due and Waiting card that answered a
press with silence — on a card whose whole reason for appearing is that there
is something to go and DO.

**The reason it was left out is real and is not a reason to leave it out.**
Every other row there is about ONE month and opens that month; this line is
about a row across several, and the figure beside it is a total. So it opens
`out.months[0]` — **the oldest period still unpaid**, the one you would go and
fill in — and filling that in drops it out of the count, so the next press
lands on the period behind it. With nothing outstanding (the row is on the page
because this month is one of its own) it opens THIS month, like the rows above
it.

- **The month is NAMED whenever it is not the one you are reading**, which is
  `dueRow`'s rule and matters more here: a line that opens April from the
  September page must say so BEFORE it does it, and the total in the column
  cannot say it, being nobody's month in particular. The sentence reads "The
  oldest unpaid period is Apr 2026." — or "The unpaid period is…" when there is
  only one.
- **The year comes from `lookIn`, never from the page.** January's previous
  quarter is last year's cell and `outstandingDues` already spans years; a
  `data-year` taken from the page would open the wrong grid.
- **No wiring of its own.** `wireMonthRows` reads the same three attributes off
  this row as off any other, and `stripEditAffordances` takes them off in a
  shared view — the card is not drawn there at all, so that is belt and braces.
- **The `derived` class had to go with it.** That class is what gives a line the
  default cursor and no hover, which is the markup contract `tipOpensEditor`
  reads: a `.mrow` that opens an editor shows no tooltip on a tap, because the
  dialog is the answer. Its `data-tip` (the schedule words) is still there for a
  mouse, and Row Settings inside the cell editor is where the pause itself lives.

## A note with no figure (2026-08-26)

**`kind: 'missing'` is a legal STORED cell now — a note on a month where
nothing happened.** Asked for the same afternoon the back-dues shipped: Charlie
wanted to write "the bill never came" on the month his water bill went missing,
and doing so silenced the warning he had just asked for. Three separate things
conspired, and every one of them was ours:

1. **The amount box opened showing `$0.00`.** `missing` is worth 0 because
   nothing was recorded, and the prefill read `resolvedCell.v` without asking
   what kind it was — so a blank month invited you to save a figure it had
   invented. It opens EMPTY now (placeholder "Nothing recorded"), and the
   context line stops appending "· currently $0.00" to the words "nothing
   recorded", which was a contradiction printed on one line.
2. **Clearing the amount deleted the whole cell, note included.** So the only
   way to keep the words was to type a figure, and the only figure that fits is
   0 — a STATED $0.00, which in this file means the bill came and was nothing.
   `dueStatus` reads `kind === 'actual'` as paid, so the warning went out.
3. **The boundary would have undone the fix on the next reload.** `coerceShape`
   coerced any kind outside `['actual','manual','mixed']` to `'actual'`.

- **THE DISTINCTION IS THE POINT.** A stated $0.00 and nothing recorded are two
  different claims, and this file already treats them that way everywhere —
  `rowHideable` refuses to hide a stated zero, `dueStatus` counts one as paid.
  A note-only cell is the third state that was missing: *something written on a
  month that still records nothing*.
- **`computeYear` BRANCHES rather than treating it as a stored cell**, and that
  is the load-bearing part. Falling into the stored branch would SUPPRESS a
  future month's estimate, so annotating next March would silently empty it.
  The note rides along on whatever the month would have resolved to anyway —
  `missing` in an entered month, the rule's `auto` figure in a future one.
- **`markMonthEntered` treats it as no cell too**, and carries the note onto
  the actual it mints. Otherwise writing "check this one" on next month would
  quietly stop that row being entered at all.
- **The boundary deletes a `missing` cell with nothing written on it**, and
  strips any `v` or `parts` off one that has: one spelling of nothing, and a
  kind that claims no figure may not smuggle one.
- **`cellTip` prints no figure for a `missing` cell.** "$0.00 · nothing
  recorded" is the same contradiction as the context line, and it only started
  being seen once a blank month could carry a note worth hovering over.
- **Everything downstream was already right** — EXCEPT the four rules that read
  back along `yr.cells` with `if (cell)`: `carry`, `grow`, `quarterly` and
  `avg` read a note-only month as a stored $0 and carried it forward, and the
  overflow sweep took the stored branch on one (found by the 2026-09-01 audit,
  see Six Fixes From the 2026-09-01 Audit; `isFigure(cell)` is the test now).
  `notesOfYear` reads `yr.cells` for any note whatever the kind, `hasNote`
  earns the grid dot, `rowHideable`'s note guard keeps the row on the Month
  page, and `outstandingDues` still counts the period as owing.
- No schema bump: no existing plan has one, and a build that predates this
  reads a note-only cell as a stated $0.00 — the state it would have been in
  anyway.

## A note on a balance month (2026-09-17)

**The balance half of the same fault, sixteen days later.** Charles: *"i've
tried to add comments to this account a couple of times and it doesn't save"* —
about Cash Mgmt, September, with the Amount box sitting empty the way it
normally does, the plan's own $36,745.55 showing in it as a placeholder. He had
no quarrel with the figure; he had something to say about it.

**The note was stored ON THE PIN** (`yr.overrides[bid|m].note`), so it could
only exist where a balance had been stated. Save with the amount empty and the
branch ran `delete yr.overrides[key]` — the pin went, and the words with it.
Reopening the dialog showed an empty box and said nothing had happened, which
is exactly what "it doesn't save" describes. The only way to keep a sentence
was to pin a figure, which is a claim about the account made to keep a sentence,
and it would then freeze that month against every earlier change.

- **It lives on `balAdjust` now** — the map beside the pin that holds the
  month's corrections and states no balance of its own. One home, not two:
  `balNoteOf(yr, id, m)` is the single reader (the cell's dot, its tip, the
  Notes list, Find, the summary conversion), and `coerceShape` moves a note
  written before this off the override on the way in.
- **Schema 9, and the bump is earned.** A build that predates this reads notes
  only off the pin, so the note would be invisible there — and worse, its
  balance editor rewrites `balAdjust` from its two number boxes alone, so the
  first save on that month would DELETE the note silently. `SHARE_PAYLOAD_V`
  stays at 3 deliberately: a shared view cannot write, so an older recipient
  sees every figure correctly and simply no annotation.
- **Three readers had to be told the difference between a figure and a
  sentence** (`balAdjStatesFigure`): `accountBeginsAt`, or a note on an early
  month would move when the account starts and change every balance downstream
  — a comment with an arithmetic side effect; the convert-to-summary confirm,
  which promised an "Interest & Dividends" row for a year whose only entry was
  words; and `gridToPinned`, which skipped stamping the computed earnings of
  any month that already had an entry, so freezing a year would have LOST a
  noted month's earnings (a pinned year computes none of its own).
- **A month with no tracked balance can carry one too** — a past year, before
  the account's first stated figure. Both lenses draw the dot and read the note
  on their `·` cell; a note nothing draws is a note lost, which is the whole
  fault.
- **Emptying the box is how it comes off**, since Revert and Clear speak for the
  figures and stay hidden on a month that only has words on it.
- **THE NOTE IS THE LAST BLOCK OF THE TIP, AFTER A BLANK LINE** (`tipWithNote`,
  shared by the balance tip and both lenses' untracked-month tips). The first
  cut appended it to the head line with a ' · ', which put the sentence in
  among the figures — on the very line that states one. Charles: *"the note
  should be at the bottom with an empty line between like all of my other
  notes"*, which is `cellTip`'s shape and now the only one. The old ' · note'
  wording had a test pinning it; that test is the new shape's now.
- **The box is only offered where a note can be kept, and says the right thing
  there.** Found in the same pass: `#cellDialog` is one reused dialog, so the
  Note box was on the PAYCHECKS branch too — and a paycheck count is a bare
  number in `yr.paychecks` with nowhere for words beside it, so that branch's
  save read the amount and dropped the note exactly as the balance branch did.
  `#cellNoteWrap` is hidden there now. The placeholder also follows the branch,
  because an empty Amount means two different things: "nothing came" on a
  budget row, "the plan's figure stands" on a balance. The markup keeps the
  budget row's wording as the attribute — the accessibility sweep enumerates
  `[placeholder]`, so a box that only got one on open would quietly drop out of
  it.
- The regression test drives the real dialog and reads the note BACK through it
  after a save — the check he made. It failed on the shipped page with
  `got ""`, which is the empty box he saw.

## The month view can act, not just read (2026-08-31)

**The month lens is the PHONE lens, and it was the one place you could read the
plan and change nothing about it.** Marking a month entered, or adding a row,
meant switching to a twelve-column spreadsheet to press a button about one of
its columns.

**THE GRID'S BUTTON STRIP WAS DELIBERATELY NOT IMPORTED, and that was the whole
design question.** The first attempt extracted `gridCard`'s bar into a shared
`budgetActionsHtml(y, month)` and drew a trimmed version here. That reasoning
was about not duplicating code and never asked whether a button strip belongs
on this page at all. It does not: the month view is a page of CARDS, the grid's
bar is a spreadsheet's chrome, and eleven of its buttons are about the YEAR —
being offered "Delete 2026" while reading one month is a scope mismatch and a
footgun. **`gridCard` is untouched by this change; nothing is shared.**

Each action sits where the thing it acts on is:

- **`＋ Add an Income Row` / `an Expense Row` / `a Transfer Row`** — an `.addbar`
  at the foot of each section card, carrying `data-sec`. `EDITORS.category.blank`
  was already CALLED as `ed.blank(ds)` and simply never read it; it now opens on
  the section you added from. The section is checked against `SECTION_LABEL`
  rather than trusted — a dataset is markup, and a hand-edited share payload must
  not mint a section that does not exist. The grid's own Add Row passes no
  `data-sec`, which is what keeps its default exactly `expense`.
  **The word is in the LABEL, never a `title`** — this is the phone lens, and a
  title never shows on a phone, so three buttons reading "Add Row" would be
  three identical labels doing three different things. `ADD_ROW_WORD` is written
  out rather than built from `SECTION_LABEL`, whose values are PLURAL and give
  "Add Expenses Row"; a button adds one row.
- **`＋ Add Account`** — the Household tab's own `.addbar` line, verbatim, at the
  foot of the Accounts card.
- **`✓ Mark ⟨month⟩ entered` / `↩ Re-open ⟨month⟩`** — on the month's own STATUS
  LINE, not in a bar. That placement is what makes them unambiguous: the grid
  shows twelve columns, so its button naming one month is fine, but on a page
  about ONE month a button naming another would be the page acting somewhere
  else. Attached to this month's status it can only mean this month, the
  sentence and the button explain each other ("Still to come" → mark it;
  "Entered" → re-open), and there is no rule left to explain.

- **`monthActionsFor(yr, m, started)` is the gating, and it is PURE** because it
  is the one part of this a rendered page cannot easily be asked about. Months
  are entered in ORDER (`markMonthEntered` always takes `enteredThrough + 1`),
  so each action belongs to exactly one month and a month further ahead offers
  neither — not a restriction, the truth. **`reopen` asks
  `enteredThrough === m`, NOT "is this month entered"**, which is true of every
  month at or before the marker; only the last one can go back, which is all
  `reopenMonth` does.
- **NO NEW WIRING, and that is why the ids are the grid's.** `wireBudget`
  already wires `closeMonthBtn`/`reopenMonthBtn` behind `if (btn)` guards and
  already runs for this lens; `data-add` is delegated on `#views`. Both handlers
  key off `activeYearKey()`, which `pickMonth` keeps in step with the month on
  screen.
- **`toEnter`, never `nextM`.** `renderMonthView` already has a `nextM` meaning
  something else — the month AFTER the one on screen, which the due card looks
  ahead into. Two different "next"s in one scope is how they come to be read as
  the same thing; the collision was caught by `node --check`, not by a test.
- **PRINT NEEDED THE TWO IDS NAMED.** On the grid they sit inside
  `.gridactions-wrap`, which the print block already hides; here they are on a
  `<p class="sub">`, so a printed month carried a "Mark Aug 26 entered" button
  until `#closeMonthBtn, #reopenMonthBtn` joined that list.
- **Read-only needed nothing**: `stripEditAffordances` already removes `.addbar`,
  `[data-add]` and both ids. Verified by running it over a clone of the drawn
  page — four affordances before, none after.
- **Accepted limitation:** `sectionCard` returns `''` for a section with no rows
  and no earnings, so a plan with zero transfer rows shows no Transfers card and
  no way to add one *from here*. The grid's general Add Row still covers it, and
  drawing an otherwise-empty card just to hold a button would contradict the
  rule that a section with nothing in it is not drawn.

## Closing a month (2026-09-19)

Charles: *"there are a lot of things to do at the end of each month/year to ensure
data remains in sync. i'm thinking a checklist that automatically generates and
checks items off as they are completed might be useful."* Decided with him: a card
on the Month page (not a tab, not a header button), "last updated" dates for the
chores that left no trace, a **✓ Checked, No Change** button, and a one-line pointer
on the current month.

- **`closeChecklist(st, computed, y, m, today)` is the whole rule, and it is PURE**
  (beside `monthActionsFor`, hooked, 15 tests in "Closing a month"). Every line is a
  QUESTION ASKED OF THE PLAN — never a stored tick — so it cannot say Done about
  something that isn't. Returns `null` or `{m, y, items}`; each item carries a `go`
  the renderer turns into a door (`cell`, `bal`, `view`, `enter`, `month`, `grid`,
  `backup`). The rows DO nothing themselves.
- **When there is a card: every month up to this one** (never a month to come). It
  shipped on last month and the current month's last week only, to stop old months
  nagging, and Charles asked the same day why it was hidden. Right: an old month's
  lines mostly tick themselves (a stamp or backup SINCE counts, `asOf >= m`, a pinned
  year is entered, an undatable net worth is left out), so the hiding bought nothing.
  **A month whose every line is done folds to ONE line** in the summary card
  (`data-close="expand"`), unfolded by a press and remembered only in the page-level
  `closeListOpen` — a glance, not a setting; another month folds it again.
  **The year's lines are only on this December and last** (`recentDec`): an imported
  2015 December has no CSV stamp and never will.
- **Each line's rule, and the traps in them:**
  - *bills* — every row with `dueOn(cat, m)` has an `actual` cell (a stated $0.00 is
    one; `manual`/`auto`/`mixed`/`missing` are not). `dueOn` already applies
    pay-a-month-ahead and `until`. A held row is NAMED, not counted.
  - *balances* — the month page's own account set (`accountShowsInYear` and a balance
    that month in a live year; "states a figure" in a pinned one), each with
    `overrides[id|m]`.
  - *entered* — `enteredThrough >= m` as a STRING, which is what makes coerceShape's
    backfilled month-before-the-year read as not entered. Months go in order, so an
    earlier open month is where the line goes.
  - *worth* — a snapshot dated `monthEndISO(m)`. **The Record button can only write
    that date on the last day itself, or with the card on the settled month**
    (`worthAsOf`, whose answer the line ASKS rather than re-deriving), so the line
    is LEFT OUT once neither is possible — never drawn as a chore nobody can do.
    Last December stays recordable through January (see the Net Worth notes), so
    its line survives the year end.
  - *debts* — `asOf >= m`, "at or after": a later statement replaces the earlier one.
  - *invested / retirement / giving / property / backup* — a date stamp on or after
    the **6th** (`CLOSE_GRACE_DAYS` = 5, 2026-10-02). It was the 1st, and closing
    September on 1 October ticked October's lines the day it began — a stamp
    carries a day, not the month it was meant for. Days 1–5 now count for the
    month before only (its own `>= from` takes them); while a month is in those
    five days its open lines say when checks start counting. Cost, accepted by
    Charles: a genuine early-month check must be repeated from the 6th. The
    year's CSV line is untouched (`>= YYYY-12-01`).
  - *December* — `nextYear` (a `years[y+1]`), `figures` (each of comp, limits, the
    EXACT-YEAR federal/state bands, PTO, donations that year y had, present for
    y+1 — **not `taxTableFor`, which falls back to older years**; bonuses are left out
    because one is recorded when paid), `history` (`model !== 'live'`), `csv`.
    **These only navigate** — the year's actions stay on the grid (the month lens
    rule), and the `grid` door opens ⋯ Actions on a phone and focuses the button.
- **The stamps: dates only, validated by `stampDay` (a real calendar day).**
  `pf.checkedOn`, `a.checkedOn` (a retirement account — on the OBJECT, because these
  accounts are addressed by index and a key would strand on a reorder), `p.checkedOn`,
  `side.dafCheckedOn`, and a new top-level `state.exported = {backup?, csv?: {YYYY}}`.
  Absent until first written (`flowNoTransfers`); `coerceShape` drops a bad one and
  `coerceExported` an empty branch.
  - **`stampDay` reaches for NOTHING** — it inlines the leap-year test. It runs inside
    `load()`, and `daysInMonth` leans on `isLeapYear`, a const thousands of lines
    below: the first cut called it, and a plan with a stamp would have opened blank.
  - **Written only on a real change** (`holdingChanged`: new row, or ticker/shares/
    price moved; a changed retirement `amount`; a bucket added, removed or re-amounted;
    a property's value, compared BEFORE `Object.assign`), and by `markChecked` from
    the button. **`retAcct.save` rebuilds the row, so it carries `checkedOn` by hand**
    (the trap); `foldAccounts` keeps the newest. **A price refresh or a month-end
    close never stamps** — a source test pins both bodies.
  - `downloadBackup` stamps BEFORE the file is built (the file carries its own day);
    the year CSV button stamps `csv[y]`; the donations CSV does not.
- **No schema bump**, and that is the `keepCents`/`dueMonths` precedent: an older
  build ignores unknown keys (and `retAcct.save` there drops one, which only un-ticks
  a line). A bump would make every older cached copy halt for nothing.
- **Never in a share link:** `stripStamps` walks the payload and runs on EVERY link,
  not only one without notes; `exported` is also outside the whitelist.
- **Not an undo step:** `coreOf` nulls `exported`, and `undoLast` runs
  `carryExported` so undoing an older edit keeps the downloads since. A `checkedOn`
  IS part of the edit that wrote it, and undoes with it. **Known limit:** the
  two-copies guard compares through `coreOf`, so a download in one window can be
  overwritten by the other's next save — the line un-ticks and a second download
  fixes it (`closes` accepts the same trade).
- **✓ Checked, No Change** (`checkedBtn(target)`, `data-check`, one delegated branch
  on `#views` before `data-add`) sits in the holdings table's `.addbar` (a retirement
  account's even with no holdings — its typed balance is what is confirmed) and the
  Property card's, so shared views and print lose it with the bar. Undoable.
- **Drawn UNDER the four month cards** (`.monthcards`, moved there at Charles's asking
  the same day — the figures are what the page is for), its lines in `.closecols`:
  the notes list's `columns: 2 290px`, `break-inside: avoid`, and the LAST line keeps
  its rule so both columns end alike. `data-box="month-close"`, never in
  `viewOnly`, hidden in print with the pointer (`[data-close]`). Rows are `.mrow`s:
  `pill good` with ✓ for done, a plain pill with ○ for open — the tick is never colour
  alone. December's list is a `.sub.closeyear` paragraph, not a second `<h2>` (the
  fold machinery re-parents a second heading). `HELP.monthClose`.
- **`closePointer` is declared ABOVE `head`** — the summary card reads it, and the
  first cut declared it below and threw a TDZ error on every Month page. The smoke
  walk caught it.

## Folding a box up

**Every card on every tab collapses to its heading, and the renderers know
nothing about it.** `wireBoxes(view)` walks the freshly drawn markup at the end
of `wireView` and builds the shape: the heading becomes a shaded band carrying a
`.box-toggle` button, everything under it moves into a `.card-body`. That is the
bargain `applyFieldSpans` strikes in the dialogs and for the same reason — an
opt-in flag is the one whoever adds the next card forgets, and "this box doesn't
fold and every other one does" arrives months later.
- **A card with no heading of its own is left alone**, which is what keeps the
  welcome card out of it: its `<h2>` sits inside `.empty`, as every empty
  state's does. Folding "Welcome to Money Map" would leave a first-time
  reader looking at a title bar that explains nothing.
- **`.card-body` is listed beside `.card` in every `.card > x` rule.** The wrap
  reparents a card's second `<h2>` and every one of its `.sub` lines, so a rule
  written only against `.card >` silently stops applying to them — which is
  exactly what happened to `.sub` the first time round, on every tab at once. It
  is also the element a tile grid's container query measures, since the wrap
  puts it between the grid and the card — see "The tile rows" above.
- **The set of folded boxes is `state.ui.collapsed`**, beside `ui.tabOrder`, so
  it syncs and follows you to the phone — a deliberate reversal of the old
  `fin-open` localStorage key. The argument for keeping it local was that
  folding a box is not an edit and shouldn't push a new version of your
  finances; that is still true, and it pushes one anyway, because "the boxes I
  never look at stay shut wherever I open this" is worth a debounced write.
  Being in `ui` keeps it out of share links, which send a MINIMAL `ui`
  (`activeYear`, `activeTab`, `tabOrder` — so a shared view opens on the
  sender's first shared tab in the sender's arrangement) with `collapsed`
  deliberately not among them.
- **Stored SHUT, never open.** A card that doesn't exist yet — one added in a
  later version, a year's Notes box appearing the first time a note is written —
  opens by default, and a corrupt list means everything visible rather than
  everything hidden. `cleanBoxKeys`/`isBoxShut`/`withBox` are pure and pinned by
  tests; `coerceShape` runs the list through `cleanBoxKeys`, and they are
  function DECLARATIONS for the temporal-dead-zone reason at the top of this file.
- **`boxKey(view, heading)` strips the DIGITS out of the heading**, so "2026
  Budget" and "2025 Budget" are one box: folding it in one year and finding it
  open in the next is the annoyance that avoids. Same for the count in "Notes
  for 2026 (5)". A renamed heading gets a new key and so re-opens, which is the
  harmless direction to fail.
- **A tab that draws the same heading several times writes `data-box` itself** —
  a donations table per year, a PTO year, a 401(k) check per earner, a portfolio
  pane, a trip. The tie-break for a collision is an ORDINAL, and an ordinal
  moves: fold 2024's donations, add one dated 2026, and a different year is
  folded. It is an OVERRIDE, never an opt-in — a card that says nothing still
  folds, so nothing is forgotten, only occasionally keyed loosely.
- **Two things measure themselves and must be told when a box opens**: a chart
  in a `display:none` card sizes its canvas to nothing, and the grid's pinned
  month header positions off a rectangle that was zero high. `setBoxShut` calls
  `resize()` on the charts inside the card and re-runs `pinGridHeader`, on the
  way open only. For the same reason `wireBoxes` runs LAST in `wireView`, after
  the chart builders — a chart drawn before its box is folded is already the
  right size when the box comes back.
- **The heading's own buttons stay OUTSIDE the toggle** (a trip's ✎ Edit, an
  info dot): a `<button>` inside a `<button>` is invalid and the inner one stops
  being clickable. The toggle does not stretch across the band either, or those
  buttons get shoved out to the far edge of the card instead of sitting beside
  the words where they always have. The whole band is still the hit area — the
  click handler is on the `<h2>` and ignores anything landing on a control.
- **The hover mark is a band shade, a colour and an underline, and the
  underline is not belt-and-braces**: in Dark and Sepia the theme pack's
  `--accent` is essentially `--text-primary`, so the colour change is a no-op
  there. No new colour is invented — `--accent` on `--accent-bg` is the pack's
  own contrast-checked pairing — and open-or-shut is carried by the ANGLE of the
  chevron, never by hue.

The Venmo and large-purchase ledgers are gone entirely, entries
included; `coerceShape` also strips the copies an earlier version folded into
`extraNotes`, matching on `where`, leaving the import's own notes alone.
Investment panes are `side.portfolios` — `{id, name, rows}` each, add/rename/
reorder through the `portfolio` section; the old fixed `taxable`/`hsa` lists
migrate once and are emptied. A holdings table reads through `holdingList()`,
whose key is either `pf:<id>` or a plain side key (`daf`, on the Giving tab).
**Headings are Title Case** — card `<h2>`s, dialog `<h3>`s and help-sheet
titles — with the small words left lowercase ("Bonuses by Year", "Money in vs
Money Out", "Raises over Time", "Average of Last Year") unless they lead. Done
as literals, NOT `text-transform: capitalize`: that would give "DAF Grant" and
"Of", and it would title-case the interpolated names — a portfolio, a trip, a
budget row — which belong to the user and are shown exactly as typed.
Info dots (`helpBtn(key, label)` + the `HELP` table + `#helpDialog`) explain
arithmetic the reader can't see; clicking outside any dialog except the
sync-choice one closes it without saving.

## Chart text is on the ramp, and in the app's face (2026-08-30)

**`applyChartTextDefaults()` sets four Chart.js defaults before every
construction: `color`, `borderColor`, `font.family` and `font.size = fsPx('xs')`.**
Sprint Predictability's block, ported the same day the tooltip was themed, so a
chart in one app and a chart in another are the same text beside each other.

Until then every chart here ran at **Chart.js's built-in 12px in Chart.js's
built-in Helvetica** — a size off the pack's ramp entirely, and a typeface the
page is not set in. Chart text is painted onto a canvas, so it inherits nothing:
every size in a Chart.js config is a raw NUMBER OF PIXELS, which is the one thing
the rem ramp exists to stop the page containing. `fsPx(step)` resolves a `--fs-*`
step against the **live** root font size, so a reader who has set their browser's
default to 20px gets 16.25px axis ticks instead of a pinned 12 (measured).

Three things to keep:
- **Set BEFORE the construction.** Chart.js copies the defaults into the chart at
  that moment and never looks at them again, which is why the call sits in
  `newChart` immediately above `new Chart(...)` rather than once at boot.
- **`xs` is the chrome step** — what ticks, legends and tooltips are family-wide.
- **The page zoom is NOT applied here**, and the suite asserts it isn't. `zoom`
  scales the whole document, canvas included, so a 13px label is drawn at 13
  units and comes out at 19.5 on screen at 150% — exactly what happens to the
  body text beside it. Dividing by `zoomScale` would make chart text the one
  thing on the page that refuses to zoom. (Everything else that touches a chart
  in this file DOES need that correction — hit-testing, sizing, the tooltip's
  position — which is what makes this the exception worth writing down.)

## The chart tooltip wears the theme (2026-08-30)

**`chartTooltipTheme()` — six values, and `newChart` merges them into every
chart's `plugins.tooltip`.** Chart.js's own bubble is a hard-coded 80%-black box
with white text: legible on Midnight, and the wrong object on Light and Sepia —
a slab of near-black over a paper-coloured card, the one thing on the page that
did not follow the theme picker. Flow Metrics and Sprint Predictability have
shipped these exact values for a long time; ported here and to the Lottery
Portfolio on 2026-08-30, property by property.

- **`--surface-alt` / `--text-primary` / `--text-secondary` / `--border-strong`,
  `borderWidth: 1`, `padding: 10`.** Sprint Predictability writes
  `--bg-card-alt`, which `theme.css` declares as an alias of `--surface-alt` in
  one place — the same colour under two names, not a divergence. No new colour.
- **MERGED one level deeper than the `Object.assign` above it, and that is the
  whole reason it is not simply another default there.** Nearly every chart in
  this app passes its own `plugins.tooltip` with a `label` callback, and the
  shallow assign would replace the themed object with that one. The order is the
  assertion the suite pins: theme first, the chart's own keys over it, so a
  `caretSize: 8` set beside a wide chart still wins.
- Read at construction like every other `cssVar()` here — a theme change
  re-renders, which rebuilds every chart at the new palette.
- **Colour boxes stay on**, unlike Flow Metrics (whose charts are mostly one
  series): half the tooltips here list several lines at once and the swatch is
  what ties each figure to its line.

The tooltip's REACHABILITY is a separate rule and predates this: a line chart
takes `interaction: { mode: 'index', intersect: false }` so the reader can hover
anywhere in the column, and a bar keeps the default because a bar is its own
target. That rule is this app's, and the family was swept for it the same day.

## One chart, filling the window (2026-08-30)

**Every card that draws a chart carries a ⤢ button that lifts the card into a
fixed overlay filling the window under the header.** Flow Metrics' feature
(2026-08-21), which the starter also carries — if the behaviour changes in one
of the three, mirror it. It is NOT the Fullscreen API and NOT a modal
`<dialog>`: the phrase that shaped it is "with the menu still visible", and both
of those take the header away — `requestFullscreen()` takes the browser's chrome
with it, and a modal dialog is promoted to the top layer, which paints over the
header and makes it inert. `#chartMaxi` is an ordinary fixed div at z-index 15
against the header's 20, starting at `--maxi-top` (the header's MEASURED height)
and outside `.wrap`, which goes `inert` while it is open.

**The card is MOVED, not copied.** Every chart is drawn into a canvas found by
id and a theme or zoom change rebuilds all of them; a second canvas up there
would leave those redraws painting the copy left on the page. A hidden
`.chart-slot` holds the card's seat.

Two things this app has to do that its two siblings do not:
- **`render()` replaces the whole of `#views`,** so the maximised card would be
  orphaned and its placeholder thrown away with the markup round it. `render()`
  calls `maxiSuspend()` as its first line and `maxiResume(id)` at both of its
  exits: the card comes down, the tab is drawn again, and the card carrying the
  same CANVAS ID goes back up. Nothing paints in between, so there is no
  flicker. This is the ordinary path, not an edge case — the ZOOM picker sits in
  the header that deliberately stays live, and changing it re-renders.
- **Cards are rebuilt every render, so their buttons are too.**
  `syncMaxiButtons()` runs at the end of every render and adds what is missing;
  Flow Metrics builds its buttons once at boot because its cards are static
  markup. It also runs from `setBoxShut` — folding is the other thing that
  changes what is drawable, and it does not re-render.

Three more decisions worth keeping:
- **The button lives in the heading BAND**, pushed to the far end with
  `margin-left: auto`, not floating over the card's top-right corner as in the
  siblings: here that corner IS the fold control. The far end is also what keeps
  it clear of the ⓘ, which stays beside the words it explains. A `:has()` rule
  cancels the band's own hover while the button is hovered — the band's hover
  says "this folds the card", which is not what the button does.
- **`.tablewrap` and `.addbar` are hidden in a maximised card.** Four of the
  twelve cards carry a table under their chart; letting forty rows of spending
  push the bars into a strip answers the opposite question to the one asked. The
  `.sub` goes too, but ONLY at ≤640px, where it is a third of the window.
- **`measureMaxiTop()` divides by `zoomScale`.** A rectangle is read in visual
  pixels, which the page zoom has already scaled; `top` is written in layout
  pixels, which it is about to scale again. Same correction as `pinGridHeader`
  and the cell tooltip.

Openable from the console for a test: `maxiCard()`, `openMaxi(card)`,
`closeMaxi()`, `maxiReady(card)`, `chartIn(card)` are all top-level function
declarations, so the suite drives the real thing through the frame's window.

## Read-only share links

Ported from Sprint Velocity, which owns the family pattern — if a share rule
changes there, mirror it here. `#share=<marker>.<base64url>`; marker 1 is
deflate-raw, 0 is plain JSON (older Safari has no `CompressionStream`, and an
uncompressed link can be read by hand when one looks wrong). The payload rides
in the FRAGMENT, which is never sent to a server: no Firestore rules, no
account, no network on either side. `privacy.html` says so and must stay in
step.

**The payload carries its own version, `v: SHARE_PAYLOAD_V`** — a different
thing from `SHARE_FORMAT`, which says how the bytes are packed; this says what
shape is inside them (the SV pattern, mirrored 2026-08-18). `decodeShare`
refuses a HIGHER one, before the shape check (a newer build may well have
changed the shape), with `err.newerVersion` set — and `renderShareError` reads
that mark to say "reload for the current version" instead of telling somebody
their perfectly intact link looks cut in half. Bump the constant whenever the
payload's shape changes in a way an older build would silently misread.

- **`viewOnly` does two jobs**: it strips every edit affordance, and — the
  load-bearing one — it makes `save()` a no-op, which is what guarantees a
  borrowed link can never overwrite the plan of whoever opened it. The flag is
  mirrored onto `window.finViewOnly` so the sync module (a separate
  `<script type="module">`) can refuse to initialise: without that,
  `onAuthStateChanged` → `finAdopt()` would replace the visitor's shared payload
  with their own cloud copy under a banner still claiming to be somebody else's
  plan.
- **Read-only is enforced at one chokepoint, not nine renderers.**
  `stripEditAffordances()` runs on the freshly drawn markup inside `render()` and
  takes out `data-add`, `data-edit`, `.addbar`, `.h-edit` and the year buttons;
  `openRowEditor`/`openCellEditor` refuse outright. Adding a renderer needs no
  new gate. The imperative COPY is gated per renderer (`viewOnly ? '' : ' Click
  a row to edit it.'`) — a read-only view that tells you to click things is a
  bug in the writing.
- **`settings` travels in FULL, and is the one thing `SECTION_NEEDS` does not
  gate.** Deliberate, decided 2026-08-14, and the opposite of what this file
  used to imply: currency, the rates the projections assume are
  what make the shared figures mean what the sender meant — a recipient reading
  a plan in their own default currency at their own assumed return is reading
  different numbers. **The only credential that must never be shared is the
  Twelve Data price key, and it cannot be**: it lives in localStorage under
  `fin-pricekey` and has never been part of `state`, so it reaches neither a
  link nor a backup nor Firestore. That is the whole reason it is kept there
  rather than in `settings`, and it must stay there — syncing it was weighed
  and turned down on 2026-08-26, and the browser's password manager carries it
  between devices instead (see the price-lookup section). The zoom is out for the
  same reason in a smaller key: it describes a screen, not a plan.
  **`state.quotes` is the case that shows why the whitelist matters**: the price
  cache IS state — it syncs and rides in a backup on purpose — but it is a list
  of the tickers somebody holds, so it must never reach a link. It is kept out
  by being a top-level key `buildSharePayload` does not name, which is why that
  object is assembled from a whitelist rather than by copying `state` and
  deleting from it.
  **So anything added to `settings` is shared by default — if it must not be,
  it does not belong in `settings`.** That is why the drawdown's spending target
  is `side.drawdown` and not a setting: it is data about a household, gated per
  tab like every other branch. The one trim is `settings.accounts`, emptied when
  no grid is going, since a holdings link has no business carrying the names of
  somebody's bank accounts.
- **`SECTION_NEEDS` is the whole privacy model for state BRANCHES.** It maps
  each tab to the branches it actually reads, and nothing else decides what
  travels. Start reading a new branch in a renderer and it must be added there,
  or the shared copy of that tab shows blanks. `BRANCH_OWNERS` says which tab a branch belongs
  to; a branch travelling for a tab that doesn't own it is named out loud in the
  dialog (`shareCarriesNote`) — Giving measures donations against `side.comp`, so
  a Giving link carries the salary history, and the sender is told before they
  send. There is a test that fails the moment a tab is added without an entry.
- **The year window applies to EVERYTHING year-keyed**, not just `state.years`:
  `side.comp`, `bonuses`, `limits`, `donations`, each retirement account's
  `contribs`, `vacations.pto` and dated trips. Trimming only the grid was the
  first version and it was wrong — "the last 3 years" shipped twenty years of
  salary beside it.
- **The window has two ends and they are two different questions.** The CUTOFF
  ("How many years") is how much history goes in. The CEILING (the "years you've
  built ahead" box, unticked by default) is whether the projections ride along at
  all — `shareCeilingYear` is null when they do. `keepShareYear(y, cutoff,
  ceiling)` is the one predicate; either end may be null, which keeps "everything"
  on the same code path as a window rather than a branch around it.
- **The cutoff is ALWAYS measured to `shareStartedYear()`, whichever way the box
  is set** — and getting this wrong made a link worthless rather than merely
  short. A year built ahead has no cells of its own; every month of it is derived
  from the year before through `priorYearRun`. Counting projections as part of
  the window meant "the most recent year" plus projections handed over a 2027
  grid with 2026 cut away, and every carry/quarterly/average rule in it read
  blank. **The window is history; the projections sit on top of it.** There is a
  test pinning that the year a projection is built on always travels with it.
- **"Built ahead" is `yearStarted()`, not the calendar.** A 2027 grid becomes the
  live year the moment December 2026 is marked entered, and from then on it goes
  in either way — the box disables itself when there is nothing left to hold
  back. Deriving it the same way the tabs do is what stops the two disagreeing.
- **Trimming shortens the LINK, never the figures.** Balances chain — a January
  opens on the previous grid year's December, and only the first year falls back
  to `yr.seeds` — so a cut history would silently show the recipient a Cash line
  tens of thousands of dollars off. `reseedShareYears()` rewrites the oldest
  kept year's seeds from `C`'s balances for the December that was cut. There is
  a test that the sender's and the recipient's balances match exactly. The one
  thing a window really does change is the estimate rules that read the prior
  year, and `shareYearNote()` says which rows, reusing `rulesNeedingYear()` —
  the app's own existing answer to that question.
- **Names and notes leave by default** (both boxes start unticked, and every
  choice resets on each open — a link is a decision about THAT link). Names are
  the most sensitive thing the app holds, children's among them: `anonymisePeople`
  rewrites `people[].name` to "Adult 1"/"Child 1" and drops their notes. Ids,
  birth months and every owner reference are untouched, so ages and who-owns-what
  still work. A goal or account the sender NAMED after somebody keeps what they
  typed — the dialog says so rather than guessing which words are a name.
  `stripNotes` WALKS the payload rather than listing the places a note can be:
  the failure mode of a list is that it silently ships one.
- **Nothing the sender typed reaches the recipient's banner.** The label is
  rebuilt from the section list (a fixed vocabulary, filtered against `VIEWS`),
  and the range is two numbers — so a hand-edited link has no text to inject.
  `decodeShare` runs the payload through the same `coerceShape`/`migrate` gate a
  restored backup gets — and parses with `safeParse`, not bare JSON.parse: a
  link is the least trusted input the app has, coerceShape mutates in place
  without stripping unknown keys, and a crafted `__proto__` would otherwise
  survive into the Object.assign merges downstream.
- Tabs not in a link are REMOVED from the bar, not hidden — `render()` reads the
  bar back to decide whether to reorder, and a hidden button would still be in
  that list, so `want` and `have` could never agree and every render would
  re-append (and so blur) the whole bar. `allowedViews()` filters `want` to match.
- **A shared view makes NO network call, and that is a promise in writing.**
  `privacy.html` says creating and opening a link both involve no upload, so
  anything that reaches the wire in `viewOnly` makes the policy false. The one
  that did was the holding price lookup: `allTickers()` reads the SENDER's
  holdings while `priceKey()` and the quote cache are the READER's, so opening a
  shared Investments tab put somebody else's tickers on the wire under the
  reader's own key — spending their own free tier and overwriting the prices
  the sender chose to show. `refreshPrices()` refuses in `viewOnly` (the
  load-bearing guard), `wireInvestments()` returns early, and the whole price bar
  is omitted from the render — every line of it describes the reader's own cache,
  key and last run measured against the sender's tickers, so each would be
  meaningless or a lie. Before adding anything that fetches, ask what it does in
  a shared view.
- **`squeeze()` catches the WRITER's promises as well as awaiting the reader.** A
  truncated link reaches `DecompressionStream` as invalid deflate and the writable
  side rejects too; only the readable side is awaited, so without those catches
  the same failure also surfaced twice as red "Uncaught (in promise)" on a page
  that had already caught it and drawn the "couldn't be opened" card.
- The price-lookup key is in its own localStorage key, not in state, so it can
  never reach a link. Keep it that way.

## Sync

Optional Google sign-in + Firestore, the family pattern (ported from Sprint
Velocity). Project **financialplan-60c6e**; one doc per user at
`financialplan/{uid}` — the collection name must always match the published
Firestore rules. `firestore.rules` in this repo is the audit-trail copy of
what the console publishes (sibling convention); the console enforces, the
file records — keep them in step. `FIREBASE_CONFIG` (public client config, not a secret) and
`GOOGLE_CLIENT_ID` sit at the top of the sync module; the OAuth client's
Authorized JavaScript origins list `https://eagleadams86.github.io` and
`http://localhost:8016` — a new local port needs registering there or sign-in
fails with origin_mismatch. Sign-in is GIS → `signInWithCredential`
(`initializeAuth`, never `getAuth` — see the comment in the module).
**The cloud doc stores the state as ONE JSON string** (`{ json, updatedAt, rev }` — `rev` since the 2026-10-26 offline-overwrite fix),
never as Firestore fields: Firestore rejects arrays nested inside arrays
(invalid-argument), and the free-form tables are exactly that. Charlie's real
data hit this on the first sign-in — don't "improve" the doc back to
field-per-field. There is a **second, quieter reason that string is
load-bearing**: Firestore also rejects a document holding a single `undefined`
anywhere in it (same `invalid-argument` code), and this app's live state
routinely carries several — 10 of them on 2026-08-12, in `people[].retireAge`,
`side.comp[].raisePct`, `side.donations`, `side.retirementAccounts[].amount`
and `vacations.pto[].allowance`, all perfectly normal half-filled rows.
`JSON.stringify` drops them on the way out, so sync works; hand the object
straight to `setDoc()` and **every push fails from the first one**. Sprint
Velocity lost its sync to exactly that on 2026-08-12, and the local copy looked
perfect throughout because `localStorage` drops the same keys silently. Also:
`invalid-argument` does **not** mean "too big" — Firestore uses that one code
for both, so `describeSyncError()` only says size when Firestore's own message
does, rather than telling the user to delete a year over an app bug.
`remotePayload()` is the single reader (it also accepts the
old `{ data }` shape). Rules the
module keeps: localStorage is the source of truth and the cloud only mirrors
it; the first-sign-in "which copy?" dialog is load-bearing; **an empty copy
never silently beats one with data**; sync failures surface in the button and
privacy note, with no retry button by design; `save()` is the one chokepoint
that calls `cloudPush()`. `privacy.html` must be
updated in the same commit as any change to what sync stores.
**A version number decides which copy is newer, not a clock (2026-10-26)** —
Golf Handicap's offline-overwrite fix, ported verbatim: `syncDecision` (new
here — this module used to write its four branches inline, and the function is
exactly them), `cloudTag`/`sameTag`/`syncPlan`/`makeCloudSync` in the classic
script. Every push is a `runTransaction` that writes `{ json, updatedAt, rev }`
only while the cloud is still this device's base (`fin-cloud-base`, `{uid, rev,
at}`; dirty = `fin-updated` ≠ `fin-cloud-sent`), else the which-copy question.
**There is no `setDoc` left in the module.** The engine's `uid` hook answers null
on a halted page (`finViewOnly`), so neither a push nor a question can start
there — `pushNow` keeps its own send-time check too, and the halt tests pin both.
`adoptFrom` is gone: the engine's `adopt` hook keeps what `finAdopt` said and its
`toast` hook joins it to the news, still one toast. This module had NO push gate
before; it has the simplest one now (`verdictIn`/`pushWanted`, reset on every
auth report). `catchUp()` sends an unsent edit on `online` / visible / a minute
after a failed push (`pushFailed`), and re-runs a sign-in whose verdict never
came. The suite runs Golf's `runSyncSim` verbatim. Golf's CLAUDE.md has the full
note.

**Two changed copies are MERGED, not chosen between (2026-10-29).** Charlie
kept finding typed figures gone. The version engine above was right that both
copies had moved, but its only answer was "pick one whole copy" — and nearly
every press saves (a tab, a fold, a price refresh), so both devices were
"changed" far more often than either had real work the other lacked, and the
edits were usually to DIFFERENT things. Now:
- **`fin-cloud-base-copy`** (`{uid, rev, at, json}`) is the CONTENT of the
  engine's base, recorded in the module's io hooks only — `adopt`, a
  successful `transact` write, and a `read`/snapshot whose tag IS the base. The
  engine (`makeCloudSync`, Golf's verbatim) is untouched. `baseCopy()` returns
  it only while its tag equals `fin-cloud-base`; anything else is no base.
  Delete-all removes it (it is a whole second copy of the figures).
- **`settleTwoCopies`** is the engine's `ask` hook. With a base and data on
  both sides, `mergePlans(base, local, remote)` (classic script, pure, pinned):
  a change on one side only is kept; lists merge BY ID (order follows the side
  that reordered; a delete lands unless the other side edited the item — then
  it is a conflict); `ui` is this device's; `quotes`/`closes`/`exported` merge
  key by key, newest `ts`, never a conflict. No conflicts → the merged plan is
  adopted here and the engine's `keep()` pushes it (toast "Combined changes
  from both devices"; silent when only layout/caches differed). Conflicts →
  the dialog lists ONLY them (`describeChanges`: cut to one cell / balance /
  row / goal, named from either copy, a figure only for money cells), and the
  choice resolves those alone. No base (first sync, or a device not synced
  since this shipped) → the old whole-copy choice, now listing `diffPlans`
  and both save times. **An empty copy never merges** (empty-never-wins
  outranks this), and a NEWER-build copy is never merged (`mergePlans` → null)
  so `finAdopt`'s halt sees it untouched.
- **A FETCHED price is never a conflict** (`syncSettleFetchedPrices`,
  2026-12-06). A refresh writes the quote onto every holding carrying the
  ticker, so two devices that each looked a fund up at different times both
  "changed" `price` — Charles was asked to choose a copy of "Side · Daf" over
  a figure nobody typed. A `…price` conflict on a holding (same ticker both
  sides, `lookup !== false`) is settled to the merged cache's newest quote
  when EACH side's price equals its OWN copy's cached quote; a hand-typed
  price or a lookups-off row is still asked about. Reordering "sync before
  lookup" was considered and not done: it narrows the window but an offline
  device still fetches before it can sync, and this closes the case outright.
  Not yet handled: the NO-base whole-copy path still lists a fetched price as
  a difference (`diffPlans`).
- Every plan goes through `syncNormal` (= `planFrom(migrate(coerceShape()))`)
  before comparing, so a default filled in on one side is never a change.
- The dialog's device time is `fin-updated`, which a tab press also moves —
  it says "last saved", never "last edited", for that reason.

**Two windows of one browser are ONE device to sync** (shared `fin-updated`, so
only the first adopts a snapshot) — the second is kept current by the `storage`
listener, and `finAdopt` must keep `storedRaw` true: see *Two Open Copies No
Longer Overwrite Each Other (2026-09-18)*.

**Delete-all goes through `save()` + `window.cloudFlush`, NOT a document
deletion — `window.cloudWipe` is gone and must not come back.** It called
`deleteDoc()`, forgot `fin-sync-uid` and signed you out, and the sign-out was
load-bearing: staying signed in would have re-created the document on the next
save a second later. What it never did was tell the OTHER devices. The phone
kept every year, goal and balance, and its next edit re-created the document
from its own copy — so signing back in on the laptop poured the whole plan
back, which is the opposite of what the button says. Pushing an emptied plan
instead lands on the listener's "another device has cleared its data — clear
this one too?" branch, which already existed here and was simply unused by the
wipe path. The surviving document is `{ json: "<blankState>", updatedAt }` —
no name, no month, no figure — so deleting it outright bought appearance rather
than privacy. Same behaviour as Sprint Predictability, Flow Metrics, PAPTrack
and Golf Handicap. (Charlie asked for this on 2026-08-14; the sign-out was the
complaint, the silent phone was the real fault.)

## The import script

`import_xlsx.py` — stdlib only (no openpyxl), reads the Numbers-exported
xlsx and emits the two gitignored JSONs. It contains cell addresses and row
labels, never numbers; its stdout reports counts only. The import JSON *is*
the backup JSON — one format, one Restore path. `expected-2026.json` carries
the sheet's cached values + formula text for every live formula cell, which
is what the tests diff the JS engine against.

## Tests

`tests.html` (SV harness: hidden iframe onto the real `index.html`,
`window.__finTestHooks` hands over the consts). Synthetic fixtures only.
**`run()` is async and `await`s each test**, because the share-link encode/decode
goes through `CompressionStream`; `await` on an ordinary return value is a no-op,
so every synchronous test is untouched.
**tests.html busts its own cache, on the frame AND on the source fetches
(2026-08-22), and that is not tidiness.** `const BUST = '?t=' + Date.now()` goes
on the hidden `iframe.src` and through `bustFetch()` on every read of a file this
repo serves — `index.html`, `sw.js`, `privacy.html`, `package.json`,
`chart.min.js` and the two gitignored JSONs. The frame cache and the HTTP cache
are different caches and they can disagree: in the lottery repo the same harness
reported **all-green against a page three features out of date**, because the
source-level tests were reading the file off the server while the frame ran a
copy the browser had cached. Nothing errored; the new code was simply never run.
A suite that can pass against a build which exists nowhere is worse than no
suite — it turns "untested" into "verified". **If a test passes when you expected
it to fail, check `document.getElementById('app').contentWindow` has the function
you just wrote before believing anything.** `api.github.com` is deliberately left
un-busted: somebody else's endpoint, not a file we serve.
**A TEST FRAME IS ASKED FOR BY ITS VIEWPORT, NOT BY ITS BOX** (2026-09-20).
`auditFrame(375, 812)` means a SCREEN 375px wide — what the media queries answer
to and what every `100%` inside resolves against — and it was written as a 375px
ELEMENT, which is the same thing only where a scrollbar takes no room. macOS and
CI's headless Chromium draw OVERLAY scrollbars (0px); a Chromium drawing CLASSIC
ones takes 15px out of the inside of every frame, and **five tests went red at
once while the app was right in all five** — a docked calculator "failing" to
reach 1280 by landing at 1265, a sheet "failing" to be 900 wide by being 885.
`scrollbarW()` measures it once off a probe in the suite's own document and
`frameBox(w)` widens the box by it, so the viewport is the width that was asked
for; both are 0 in CI, where every frame stays byte for byte what it was. **Size
it BEFORE the frame loads**: a first cut corrected the width afterwards, and
resizing a loaded frame fires the app's own resize path (`syncCalcSheet`,
`syncDockAttr`, the tab row's nudge) in the middle of a test that was not
expecting one — it broke two unrelated tests. The four places a test narrows a
frame live to watch a media query fire take the same arithmetic.
**A `:focus-visible` assertion is modality-dependent and cannot be forced.**
`wireScrollRow`'s reveal is guarded by `:focus-visible` on purpose — a mouse
click must not yank a half-visible tab out from under the pointer — and a
script's `.focus()` matches that guard only where the browser is in KEYBOARD
modality. CI is; a Chromium whose page has been clicked in is not, and there the
handler is right not to fire. `focus({ focusVisible: true })` is not honoured.
The test asks `matches(':focus-visible')` and asserts the half of the rule it is
in, which is one more guarantee than the unconditional version had.

**A test must never depend on the app's AMBIENT state.** The harness frames the
real `index.html`, so the app inside it loads whatever is in that browser's
`fin-state` — and while testing a feature by hand that is routinely Charlie's
real plan. A test that calls a function reading the global `state` therefore
passes locally and fails in CI on a blank one. It happened with
`shareCarriesNote` (which skips branches with nothing in them): green here, red
in CI, and the local green was the WRONG answer. Build the state a test needs
and pass it in; where a function reads the global, assert over the pure tables
behind it instead. Real data loaded into the harness is not a fixture.
**Nor on the CALENDAR (2026-10-23).** The sample counts its dates back from
the reader's clock — that is what keeps the demo current — so a test asserting
how many things have gone by under it is asserting today's date. "Two quarters
stacked up behind the water bill" held from late July and went red in CI on 23
October, when October's quarter went unpaid too. `auditFrame(w, h, tag, { now })`
freezes the frame's `Date` (no-argument constructor and `Date.now`) BEFORE the
sample loads, so the sample and every reader of "today" agree on one fixed day;
the two waiting-line tests pin `HELD_TODAY`. Any new count-of-periods test over
the sample takes a `now` too.
**It only runs on localhost, and enforces that itself** — the family rule from
Team Dashboard: the iframe is created by the gate at the foot of the script
(never in the markup — don't put it back), because on the published site the
invisible frame is a live session and a signed-in browser would start real
sync traffic. The iframe carries `data-fin-tests`, which the sync module in
`index.html` checks so it never initialises inside the harness.
**`file://` is deliberately NOT in `LOCAL_HOSTS`**: it has no hostname, and `''` used to sit
in that list on the reasoning that the suite couldn't run there anyway — but that sent it down
the iframe branch, where the frame silently fails to load and the suite blamed the app.
Opening the file off disk now gets the advice that fixes it, and a frame that never loaded the
app is reported as one setup problem rather than as every test failing at once. CI reaches the
page on `localhost:8016`, so the gate lets it through. The
"Real data (local only)" group fetches the gitignored JSONs and SKIPS on 404
— green in CI and on the public site by design. It compares the LIVE YEAR's
own months only: the grid runs a year past that as a projection now, where the
sheet had those months typed in, so they are not meant to agree. It also skips
`total|` once an account with a `since` has joined, because the sheet's SUM
covers the original four accounts only. When an engine rule changes, change
the matching test in the same commit, re-run the import, and make the local
cross-check pass again. CI: `.github/workflows/tests.yml` (Playwright
Chromium against `python3 -m http.server 8016`).

## Installing it as an app

`manifest.webmanifest` + the PNG install icons + `manifest-src 'self'` in the
CSP. That is the whole feature; it adds no runtime code beyond one line in
`applyTheme`.

- **`scope` is `"./"`, and it is the security-relevant line.** All the family's
  apps share ONE origin, so a scope of `/` would capture Sprint Velocity and
  Flow Metrics into this app's installed window. Relative also keeps it correct
  on the local server, where the app is at the root rather than under
  `/financial-plan/` — an absolute scope would simply be invalid there and the
  browser would fall back, which is a bug you cannot see locally. `id` is
  absolute (`/financial-plan/`) because an id resolves against the ORIGIN, not
  the manifest's directory: `"./"` there would resolve to `/` and collide with
  every sibling app.
- **No `file_handlers`, `protocol_handlers` or `share_target`.** They deliver
  outside data into a page on an origin holding work figures. Nothing needs them.
- **There IS a service worker now (`sw.js`), and this app is the only one in the
  family with one.** It was refused for a long time, and the three objections on
  record were right to be made — what changed is that two of them turned out to
  be answerable by design rather than by abstention. Recorded in full because
  the next person to touch this needs the reasoning, not just the outcome:
  - *"A resident process on the shared origin."* Bounded, in the end. A worker's
    scope cannot exceed its own directory without the `Service-Worker-Allowed`
    header, and GitHub Pages cannot send headers — so this one structurally
    cannot see Sprint Velocity or Flow Metrics traffic. Locally, where the app
    is served from the root, it does control `tests.html`; the allowlist is what
    makes that harmless, not the scope.
  - *"Caches are ORIGIN-wide, not per app."* True, and it does not go away — any
    page on the origin can read this cache, and a future SV/TD worker could too.
    The answer is the rule in `sw.js`: **only files that are already public in
    this repo are ever cached.** Nothing in there is anything an attacker could
    not read straight off GitHub. The plan stays in localStorage, which every
    page on the origin could already reach, so the threat model does not move.
    It cuts the other way too — `activate` must only ever delete caches with
    this app's `fin-shell-` prefix, or it would wipe a sibling's.
  - *"A caching bug serves stale code to an app whose data schema moves."* Still
    the real risk, and the one the design is built around. **The worker is
    network-first for everything**: the cache is a fallback for a network that
    actually failed, never a first choice. You can only be served cached code
    on a visit where the network did not answer. The braces to that belt is
    `haltForNewerData` in index.html — if a plan turns out to carry a NEWER
    schema than the running build knows, the app refuses to open it rather than
    letting `migrate` (whose gates are all `<`) wave it through to be rendered
    by code that predates its fields.
- **The page's CSP does not apply to the worker.** A worker takes its policy
  from the HTTP response headers of its own script, and Pages cannot set
  headers, so `sw.js` runs with **no CSP at all**, permanently installed. That
  is why it is tiny, has no `eval`/`importScripts`/dynamic import, and never
  touches a cross-origin URL — and why the CSP now spells out `worker-src
  'self'` instead of letting it resolve through the `worker-src → child-src →
  script-src` fallback chain (which reaches `'self'` anyway, but only by
  accident of ordering, and would otherwise inherit script-src's gstatic and
  accounts.google.com hosts).
- **`sw-kill.js` is the escape hatch, and it exists BEFORE it is needed.** A bad
  page is fixed by pushing a new one; a bad worker is resident and can keep
  serving itself. `cp sw-kill.js sw.js`, commit, push — every installed copy
  then clears this app's caches, unregisters itself and reloads its windows, and
  the app is back to being the ordinary online-only page it was before.
- **Two traps found while building it, both of which fail silently:**
  `cache.addAll` is all-or-nothing (one 404 rejects the whole precache, install
  fails, and there is no offline at all while the app looks perfectly healthy
  online); and **`install` fires once per script version**, so if the cache is
  later evicted nothing rebuilds it and offline quietly decays to "whatever the
  last online visit happened to request". Hence `topUp()`, which fetches
  entries individually and is pinged by the page on every load via a
  `shell-check` message — the repair has to be able to run without a new worker
  version to hang it on.
- Registration is guarded three ways, all load-bearing: **not in a frame** (or a
  `tests.html` run would install a worker and then start testing whatever that
  worker had cached), **not in a shared view** (a borrowed read of a plan should
  leave nothing resident in a stranger's browser), and **on `load`**.
- **Testing it locally will mislead you.** The browser holds its own copy of
  `sw.js` and a byte-identical script fires no `install`, so edits appear to do
  nothing and an emptied cache appears not to refill. `await reg.update()`
  before judging any of it — this cost an hour, and the symptom looks exactly
  like a broken worker.
- **Installing is a window, not a sandbox.** Chrome's installed app shares the
  browser's profile storage — it reads `sv-state` and `td-state` exactly like
  any tab on the origin already can. Don't describe it as isolation anywhere.
  **Safari's Add to Dock is the exception and the trap**: a macOS web app gets
  its own storage container, shares no localStorage with Safari, and so opens
  EMPTY — sync is how a plan gets into it. Say so wherever it's documented; it
  reads as data loss otherwise.
- `<meta name="theme-color">` is rewritten by `applyTheme()` from the pack's
  `--bg`, so an installed window's title bar follows the theme instead of
  sitting at midnight above a Light page. Read back from the token, never
  listed here — no new colour, and a pack palette change carries automatically.
- `make_favicon.py` draws every icon from the one set of coordinates, at
  `k=1.0` for the ordinary ones and `MASKABLE_SCALE` for the maskable. The
  maskable is drawn by SCALING THE GEOMETRY, not by pasting the finished tile
  smaller: the first version pasted, and the glow disc — which is drawn to bleed
  off the bottom-left corner — came back with the pasted tile's straight edges
  cut through it. Its `favicon.ico` output is byte-identical to before that
  refactor, which is the check to re-run if the drawing code is ever touched.

## Working rules

- Browser-test locally first (`.claude/launch.json` → port 8016, or
  `python3 -m http.server 8016`), then commit, push, verify the Pages deploy.
- **The boot script carries a frame-buster** (top of `<head>`): GitHub Pages
  cannot send `frame-ancestors` (meta CSP ignores it), so a hostile origin
  could otherwise iframe the app and redress the reader's own figures. The
  ONE legitimate framer is tests.html — same-origin, identified by
  `data-fin-tests` on the frame element; a cross-origin framer reads as
  `frameElement === null` and gets navigated over (or, if sandboxed against
  that, the page hides itself). Don't add frames without teaching this check.
- Commit subjects are plain English for a reader, not a diff. The Recent
  changes box that listed them verbatim was removed 2026-08-18, across the
  whole app family, and the GitHub API went out of the CSP with it.
- CSP `connect-src`: `'self'`, the Firebase/Google sign-in hosts and
  `https://api.twelvedata.com` (holding prices — ticker only). A new feature that talks to a new endpoint must add it to the CSP in
  the same commit, and update `privacy.html` if it changes what leaves the
  browser. **Every page in this repo ships its own CSP meta tag** — index.html,
  privacy.html AND tests.html (which GitHub Pages publishes beside the app, so
  it is as much a page on the shared origin as the app is). A new page starts
  with one; the harness iframe's content is governed by index.html's own CSP,
  not the parent page's. The price-lookup key lives in localStorage `fin-pricekey`, NOT in
  state: state syncs to Firestore and rides along in every backup file, and a
  credential belongs in neither.
- Keep README.md current whenever the app meaningfully changes.
- Help/info icons never sit flush against the word they follow (standing
  preference).
- **`package.json` is a Dependabot manifest, not a build step.** It installs nothing, declares nothing but the vendored `chart.min.js` and the Firebase SDK the page loads by URL, is `private: true` with no scripts, and CI passes `--omit=dev` so npm never downloads it. **Dependabot cannot re-vendor a file**, so a version-bump PR would raise the manifest while the app kept serving the old bytes — `tests.html` pins the manifest's pin to the version string inside the bundle, which makes a manifest-only bump fail and turns the PR into the right instruction: update the file too, in all four repos that carry it (lottery, team-dashboard, financial-plan, sprint-velocity). Never add a `scripts` block, and never let the pin become a `^` range — a range cannot be checked against a file.

## The Nine Gaps (2026-08-22)

Nine things the app could not do, built in one pass. Each one is written up
where it lives; what follows is the reasoning a later reader would otherwise
have to re-derive, and the traps that are already paid for.

- **`side.liabilities` is the big one, and schema 7 is its migration.** A debt
  was `property.owed` — one number, retyped by hand or left to rot, while every
  other figure in the file computes itself; and a loan not secured on a house or
  a car had nowhere to live at all. `drawdownYears` even says so in a comment:
  *"a debt the app has no way to model and no business inventing."*
  - **The split is the load-bearing decision.** A debt `securedOn` a property
    comes off that property's EQUITY (which is what `owed` did, so a migrated
    plan's net worth is unchanged to the cent); anything else is its own tile.
    **The total is the same figure either way**, which is what makes a dangling
    `securedOn` safe to degrade to unsecured rather than an error to handle.
    There is a test pinning exactly that.
  - **`netWorthParts` takes a MONTH now.** `liabilityAt(l, month)` walks the
    schedule forward from `asOf`, so what net worth counts is what is owed
    today rather than what was stated in December. `netWorthTotals` already had
    `cur` to hand and passes it down; the parameter is optional so nothing else
    had to change.
  - **`amortize` returns three shapes, not one.** `null` = not enough said
    (no payment); `{never: true}` = the payment does not cover the first
    month's interest, which is REAL and must be said in words rather than drawn
    as a line climbing away; otherwise the schedule. Interest-LEFT re-walks from
    the current balance — reading `a.interest` printed a mortgage's whole
    lifetime cost under a column headed "left", which was the first thing this
    got wrong on screen.
  - **`p.owed` is still coerced and still counted.** A backup from before
    schema 7 is coerced BEFORE it is migrated, and `netWorthParts` runs over
    both states. Don't tidy it away.
  - Property rows have IDS now (`mintIds` in coerceShape — mints only where one
    is absent, never moves a well-formed one, and numbers collisions, because
    two cars called "Car" is exactly the ambiguity `securedOn` cannot survive).
    `uniqueId(list, name, fallback)` beside `slugJs` replaces the five hand-
    written copies of that loop.

- **`grow` is `carry` with a clock.** Steps up once per CALENDAR YEAR, never
  monthly: a 3%/yr rent compounding monthly grows by cents every month, which is
  not a thing a landlord does, and a year built ahead would read twelve figures
  where the reader typed one. Inside a year the exponent is 0 and it IS carry,
  which is what lets a typed month take over mid-year. Its rate is `cat.growth`,
  its OWN key rather than sharing `rate` with the dividends rule — a row moved
  between the two would otherwise carry the other's figure into an answer that
  looked typed.

- **`spendingMix` is the card the data had always been able to feed.** Eleven
  years of per-category monthly figures and one bar a year drawn off them.
  `categorySpend` copies `yearSpending`'s reading rules exactly (computed cells,
  netted, summary years off `categoryTotals`) so the parts always add to the
  total — there is a test asserting that. Matching between years is by row ID
  where both are grids and by NAME where either is a summary; the choice is made
  ONCE for the whole table, because a mixed answer would match half of it.
  `prevDetailed` is the distinction that matters: a summary year with no rows is
  "nothing to compare", not "every row is new", and those are claims about
  different things.
  - **The sample's history years were three dead scalars** (`income`,
    `spending`, `saved`) that nothing in the app has ever read, so every
    long-run chart drew them at $0.00. They are real `categoryTotals` now. That
    was a live defect in the demo, not scope creep for this card.

- **Comp grew `equity` and `match`, and they reach `grossIncome`.** That figure
  is the DENOMINATOR of every giving percentage, which is why both are absent
  rather than 0 and read with `rateOrNone` rather than `num` — `num('junk')` is
  0, and a 0 here is the claim "nothing vested". There is a test that a plan
  without them is unchanged to the cent.

- **`taxNowCard` is the nearest question, finally asked.** The tab had brackets
  and used them only for a withdrawal forty years out. It reads the newest year
  with a comp record rather than the calendar year (a raise letter arrives when
  it arrives) and says in the card what it is NOT — no credits, no itemising, no
  payroll tax, nothing withheld. Say that or a number under a heading with the
  word Tax on it gets read as an answer.

- **The print block declares NO COLOUR, and there is a test that fails if one
  ever appears in it.** The palettes belong to the theme pack; a print palette
  here would be a fifth theme with no contrast gate over it. Printing borrows
  the pack's own `light` theme in JS (`printUsesLightTheme`, on `beforeprint` /
  `afterprint` AND `matchMedia('print')` for Safari) and gives it back. Nothing
  is saved, and the restore reads `themeId()` rather than a remembered value so
  two restores agree. Charts are deliberately NOT rebuilt — a `render()` inside
  a print handler can land after the page is snapshotted, and would leave the
  screen mid-rebuild on a cancelled print.
  - **A `@media print` block probably belongs in the PACK**, so the other four
    apps get one. Flagged rather than done: it is a family-wide change.

- **CSV comes back in.** `csvRows` is a real parser (quotes, doubled quotes,
  CRLF, and it strips the BOM the export itself writes). `readGridCsv` refuses
  WHOLE and names what is wrong — the tax-paste rule.
  - **THE "ROW OF WORDS" GUARD TRACKS TWO FLAGS, and cannot be written as a
    test over `values` (2026-09-02).** It asks whether every month of a row held
    words rather than a figure, and `values` cannot answer: `parseMoney` returns
    a number or NULL, and null is also what an EMPTY column stores — the two
    states the guard exists to separate arrive spelled the same. It shipped as
    `values[m] !== null && Number.isNaN(values[m])`, which parseMoney can never
    satisfy, so the guard **never fired once**: a line of prose (a header
    repeated mid-export, a column the reader added) reached `applyGridCsv`,
    matched no category, and was ADDED to the budget as a row of its own —
    reported in the confirmation as a row gained rather than one skipped.
    `parsedAny`/`wordsOnly` are set as each cell is read. **`wordsOnly` is the
    half that must not be dropped**: a row of empty columns is a round trip
    CLEARING every month it names, and skipping it would silently refuse a
    deletion. Both halves have a test. It skips the Accounts
  block and the Interest & Dividends line because both are computed, and counts
  them as skipped rather than ignoring them silently. `applyGridCsv` decides the
  cell kind exactly as the cell editor does, which is the point: this is typing,
  done faster. The handler rehearses on a deep copy so the confirmation can
  quote real figures before anything moves.

- **`side.rates` makes `settings.currency` mean something.** It was a symbol in
  front of every figure and nothing else. Property, debts and investment PANES
  can carry `cur`; the budget grid deliberately cannot, because its balances
  chain month to month and an edited rate would rewrite years of history.
  - **Each card reads in its OWN money** (`fmtMoneyIn`), and only totals
    convert. Printing £96,000 as "$96,000.00" was the first version of this and
    it is the exact failure the whole table exists to prevent — the wrong figure
    wearing the right symbol.
  - **An unrated currency is EXCLUDED and named** (`nw.unconverted`), never
    converted at 1:1. A foreign flat added in at whatever number happens to be
    typed is the one answer worse than "I can't count this yet".
  - `side.rates` rides in share links with anything that can be held abroad: it
    is the least personal branch in the file, and without it a shared Progress
    tab shows the sender's flat as something it cannot value.

- **A scenario is a FILE, not a second plan in the state.** `comparePlans` reads
  a backup and writes nothing. A plan-inside-a-plan doubles what syncs, doubles
  what a backup carries, and gives the app two answers to "what am I worth" —
  and the whole file is built on there being one. `planHeadlines` reads every
  figure from the function the owning tab draws, so a comparison cannot quote a
  number the app doesn't show; it takes the date DOWN into `startedGridYears`,
  or a fixture year that hasn't happened yet filters itself out and the whole
  plan reports empty. `COMPARE_ROWS.higher` is `false` for spending and owed and
  `null` for a year — a comparison that drew every increase as good would be
  worse than none. A percentage gap is rounded at 6dp and stated in POINTS;
  `round2` on a rate turned a 10.8-point gap into 11.0.

## The Privacy Page Carries the Family Footer (2026-08-21)

Every public page in this account carries the same three things at the foot: the privacy
policy, the repo under the label **How it works**, and the authorship line. The APP's footer
has had all three for a while. `privacy.html` had **none** of them until now — and it is a
public page reached by a link in that very footer, so anybody who followed it landed on a
document with no way back to the thing it documents and no statement of who wrote it. The
lottery site's privacy page had grown the footer first and was the only one; the other four
were brought into line together rather than one at a time, because a convention held by one
page out of five is not a convention.

- **No privacy link in it**, unlike the app's own footer — you are standing on that page. That
  absence is asserted, not just omitted: the test checks there is no `href="privacy.html"`.
- **The authorship line is the app's own, verbatim.** When this was written the repo had no
  NOTICE, so *independent personal project* was plain text; the NOTICE arrived 2026-08-23
  (the app-ownership pattern) and both footers now use the two-link form — *independent
  personal project* links the NOTICE, *MIT licensed* links the LICENSE, still identical to
  the app's own footer.
- `.foot` and `.foot a` are copied from the lottery page's stylesheet unchanged, so all five
  read identically. Muted, inheriting the link colour — provenance at the foot of a document
  rather than something to click on the way in.
- **Pinned in `tests.html`**, so the next page added to this repo cannot quietly ship without
  it.
- **It is a real `<footer>`, and the policy is in a real `<main>`** (2026-08-21, a day after
  the footer itself). A styled `<p>` is not a landmark, and a page whose only landmark is
  contentinfo is worse than one with none — the actual policy would sit in no landmark at all.
  So both went in together.
  - **`</main>` closes BEFORE the `<footer>`, and that ordering is the whole thing.** A
    `<footer>` nested inside `main`, `article` or `section` is **not** contentinfo — it is a
    plain footer for that section. So `.wrap` stays an ordinary `<div>` rather than becoming
    the `<main>`, which would have swallowed the footer and left the page with no contentinfo
    at all while looking correct in the source. A test asserts the ORDER, not just the tags.
  - The back link stays outside `<main>` — it is navigation, not the document.
  - **The tests strip HTML comments and match the footer by its class**, because the notes
    beside both elements name them in prose and one of those notes lives in the `<style>`
    block, which an HTML-comment strip does not reach. Without both, a page that had lost the
    element and kept the comment explaining it would still pass. That is not hypothetical —
    it is how the first version of this test failed.
  - **The strip is a LOOP, not a single `.replace()`** (2026-08-21, `stripHtmlComments`).
    One pass over a multi-character delimiter can leave a NEW opener behind that the pass has
    already gone past, so a single pass is only as good as the input is well-formed — CodeQL's
    `js/incomplete-multi-character-sanitization` flagged exactly this line, and it was open on
    five of the nine public repos at once. Nothing here renders what it strips, so there was
    no vulnerability; the reason to fix it is that a helper that can be fooled about what is
    commented out is one that can miss a live off-origin script, which is what these suites
    exist to catch. Same helper, same wording, in every sibling repo's suite.
  - `.foot` sets `margin`, not `margin-top`, so the rule no longer depends on which element
    carries it: a `<p>` brought a UA bottom margin with it and a `<footer>` does not.

- **`<main>` opens ABOVE the tab strip (2026-08-21), not around the panel alone.** Two things
  were wrong with the old placement: the tabs were in no landmark (axe-core's `region` rule),
  and the skip link jumped straight past them — a keyboard user who took "Skip to content"
  had the whole tab row behind them and could only reach it by shift-tabbing back. The tabs
  and the panel they drive are one widget, so the landmark goes round both, and `#shareBar`
  comes inside with them because it describes what is on screen. `role="tabpanel"` still goes
  on the inner div and NEVER on `<main>`: putting a role on an element is its role, and it
  would silently replace the landmark. Every page here now passes axe-core at WCAG 2.1 A/AA
  plus best-practice, in all four themes, with data loaded, on every tab and with every
  header dialog open.

- **The privacy page's back link lives in a `<nav>` (2026-08-21).** It stays OUTSIDE `<main>`
  — it is navigation, not the document — but "outside main" is not the same as "outside every
  landmark", which is where it sat: axe-core's `region` rule found it on all six privacy pages
  at once. The `<nav>` carries an `aria-label` naming where it goes back to.
- **The base field rule's TYPE LIST is the theme pack's own** (2026-08-22). `select,
  textarea, input[type=text|number|date|month|search|tel|url|email|password]` — the same
  list the pack enumerates in its coarse-pointer rule. It has to stay a whitelist (a
  checkbox handed a surface, a border and padding stops being a checkbox), but a whitelist
  grown by hand is a field that arrives silently UNSTYLED, wearing the browser's own box
  beside fields wearing the theme's. Nothing fails and nothing logs. It has happened twice
  in this family in opposite directions: Flow Metrics was missing `date`, Golf Handicap was
  missing `search`. Borrowing the pack's list is what stops it being a fresh discovery each
  time, since it answers the same question ("is this a thing you type into?") in the one
  place that should. **Adding a type to one means adding it to the other.**
  `input[type=search]` also takes `appearance: none`, like the pack's date fields, because
  the native inset shape ignores the border and radius — that removes Chromium's native ×
  too, so a search box with no other way to clear itself should offer one.
  **Sprint Predictability is the design lead**; Flow Metrics, Money Map and Golf Handicap
  carry the identical list. PAPTrack and the dashboard style fields by CONTAINER
  (`.field input`) and by class (`.ctl`) instead — element selectors, which have no
  equivalent gap — and the lottery pages style their few fields per component. Those three
  are deliberately NOT converted; don't "finish the job" by giving them a type list.
- **Decorative glyphs on buttons are `aria-hidden` everywhere, not just in the header.** The
  header row got the treatment on 2026-08-21 and the rest of the app did not, so a screen
  reader still read "downwards black arrow, Export JSON" in every dialog. Around 50 buttons
  across the family were wrapped in the same pass. The sync button is the exception that
  proves it: its label is rewritten with `textContent` as the state changes, so a span there
  would be blown away — it carries an `aria-label`, re-stated in every branch of `updateUI()`
  so it can never be left describing the previous state.

- **Google's code is fetched when it is asked for, not on every visit (2026-08-22).** `init()`
  used to run unconditionally, so Firebase and the sign-in client were downloaded before
  anyone had touched anything — which is what made the privacy page's wording false. The boot
  branch now asks `shouldBootSync()`, which reads `fin-sync-live`: `'1'` load now, `'0'`
  load nothing, absent → fall back to the legacy `fin-sync-uid` marker (the migration, worth
  at most ONE eager load per browser). `onAuthStateChanged` writes the flag on EVERY report,
  including the null one after signing out — that is what makes signing out stop the requests
  rather than just the syncing.
  - **The warming is load-bearing.** `requestAccessToken()` must be called inside the click
    handler or the popup is blocked, and awaiting a cold import would spend the gesture — so
    the load starts on `pointerenter` / `pointerdown` / `focus`, which all fire before click.
    `onClick` still awaits `ensureInit()` for a keyboard user who never hovers.
  - **The click listener is wired at the boot branch, not at the end of `init()`** — `init()`
    may not have run, and the button has to be pressable in order to be what runs it.
  - `ensureInit()` is idempotent, or a hover and a click start two Firebase apps.
- **Firebase is pinned in `package.json` AND in the `firebasejs/…` URL, and a test holds them
  equal.** Dependabot cannot rewrite a URL, so a manifest-only bump has to fail. All three sync
  apps move to the same version together, like the vendored Chart.js.
- **There is no header strapline (2026-10-24).** "· Charlie's Epic Money Map" was a Preference
  (`settings.tagline`, `DEFAULT_TAGLINE`, filled once by schema 6); it went when the whole
  family dropped its subtitles. `coerceShape` now deletes `tagline` on every load, and the
  schema-6 step only stamps the version. Do not bring a subtitle back as a Preference.

## Six Fixes From the 2026-09-01 Audit

A bug audit of the three work apps on 2026-09-01 (three auditors, each finding
reproduced headless before it was reported) found six here that the suite did not
cover. Each has a test now, proven to fail first by reverting the fix.

- **The four look-back rules ask `isFigure(cell)`, never `if (cell)` (fix 1).** A note-only cell is STORED as `{ v: 0, kind: 'missing', note }` (the 2026-08-26 rule),
  and `carry`, `grow`, `quarterly` and `avg` asked `if (cell)` of `yr.cells` — so a note on a
  blank March was a real $0: April's `carry` went to $0.00 "auto", `grow` rent to $0, the
  `avg` card figure dropped by a third, the `quarterly` bill re-phased onto March and paid
  nothing in June, and December's cash balance moved by thousands, invisibly (kind still said
  auto estimate). `priorYearLast`/`priorYearRun` had it right; `isFigure(cell)` names their
  rule and every rule reading `yr.cells` for a figure goes through it. The question for any
  new rule: does it read `yr.cells`? Then it asks `isFigure`.

- **The overflow sweep asks `isFigure` too (fix 2).** The sweep step's `if (yr.cells[key])` took the stored branch on a note-only cell — moved
  `-resolved.v` = $0 and `continue`d past the estimate — so "remember to do this" written on
  January's sweep cancelled the $4,000 move and every later month inherited the error. Same
  fix as the rules: `isFigure(yr.cells[key])`.

- **The `dividends` rule falls back to `ctx.prior.balances` (fix 3).** `ctx.balances` holds the current year only, so January's `prev` (December) always missed,
  even when `prior.balances` had it — the balance chain itself reads `prior.balances` at the
  same boundary. January was `missing` every year: a year built ahead lost 1/12 of its
  dividend income, and the live year's January stayed blank until typed. The first year of a
  plan, with no prior at all, is still honestly blank.

- **Entering a month settles typed estimates too — `enteredCellFor` (fix 4).** `markMonthEntered` minted only `auto` cells to `actual`; a stored `manual` (the amount
  box's default kind on a future month) kept its kind, and `dueStatus` treats only `actual`
  as paid — so a water bill typed ahead read "late, 35 days" for ever, `outstandingDues`
  counted it, and the month page called the total "your estimate". The marker's own comment
  ("everything the marker settles arrives as actual") was false for typed estimates. The
  per-row decision is now `enteredCellFor(cat, stored, resolved, target)` — PURE, exported in
  the hooks, pinned: actual → leave; held row → waiting (a typed estimate on a held row is
  NOT stamped paid); manual/mixed → actual with every part stamped; note-only → the estimate
  with its note; nothing → nothing.

- **`finAdopt` resets `undoCore` through `coreOf` (fix 5).** It built the baseline by hand as `JSON.stringify({...state, ui: null})`, but `coreOf` also
  nulls `quotes`, so the two strings never matched: the first ui-only `save()` after an adopt
  (a tab click) banked a snapshot and showed Undo over a change that changed nothing, and
  pressing it re-applied the same state with "Put back the way it was". One line: `undoCore =
  coreOf(state)`. Pinned as source, like the halt ordering beside it — the live finAdopt
  writes this browser's fin-state.

- **A dropped Firestore listener is re-opened (fix 6).** On listener error the module set `unsub = null` and nothing re-subscribed until the next
  auth change; the next successful `pushNow` then called `clearSyncError()` → "Syncing again"
  while incoming changes were lost until reload. The listener is `listen()` now: re-opened by
  a successful push (`if (!unsub) listen()` after `clearSyncError()`) and by a `RELISTEN_MS`
  (60 s) timer while it is down; sign-out cancels the timer; `listen()` refuses with nobody
  signed in. Module-scoped, so pinned over the source. The same pattern exists in Golf
  Handicap and PAPTrack and is NOT fixed there — worth a pass if either shows the symptom.

## Fixes From the 2026-09-03 Audit

A bug audit of the three work apps on 2026-09-03 (three auditors, each finding
reproduced headless before it was reported) looked hardest at the code that had
shipped the day before — full-screen stepping, the pinned tab row, the phone tab
row — and found these here. Each has a test now, written first and proven red
against the unfixed page; the commit that fixed it quotes the row.

- **A step by ARROW KEY lands the focus on the new card's ⤢ (fix 1).** `maxiStep` handed the focus back only to a step BUTTON that had held it. Open
  a chart with the ⤢ — which is what holds the focus on opening — and press Right,
  and the element that had it was the old card's ⤢, which the swap had just carried
  back into the inert page: the browser let go, `activeElement` was `<body>`, and the
  next Tab started at the top of a page the reader could not see. After the hand-back
  the function now asks "is the focus a connected element inside `#chartMaxi`?" and if
  not, focuses the new card's `.chart-max` with `{ preventScroll: true }`. The rule in
  one sentence: a step lands focus on the arrow that pressed it, or on the new card's
  ⤢, never on the page underneath. Family-wide; the same shape went into Sprint
  Velocity and Flow Metrics the same day.

- **Printing closes the full-screen window first (fix 2).** `@media print` hides `#chartMaxi`, and the maximised card was INSIDE it — so ⌘P
  over a full-screen chart printed every card but the one the reader was looking at,
  with the page inert behind it. `printForPaper(true)` now calls `closeMaxi()` as its
  first line, ABOVE the Light/Sepia early return (those two skip the theme swap and
  must not skip this) — the line Flow Metrics' `beforePrint()` has always had. The CSS
  comment that said "the card prints where it sits" was wrong and says so now; the
  rule stays as the belt to the closing's braces. Driven through the real
  `beforeprint` event in the suite and read back off the DOM.

- **The phone's tab scroller leaves the focus ring room on every side (fix 3).** At ≤700px `.tabs` is a sideways scroller, and a scroller clips at its padding
  edge: with only `padding-bottom: 4px` the family's 2px ring at 2px offset was sliced
  off along the top, the left of the first tab and the right of the last. Now `padding:
  4px; margin: -4px -4px 0` — the `.yearrail` shape, padding bought back with a negative
  margin so nothing moves. **The bottom margin is 0, not -4px, on purpose**: that 4px was
  already inside the row's height, which `measurePinTops` reads for `--strip-top`, and
  taking it out would have made the pinned band 4px shorter. Measured before and after
  at 375px: row 46px unpinned / 56px pinned, first tab at the row's own top-left, all
  unchanged; only the scroller's own box grew. The test pins the row's height as a RULE
  (tab + 4) rather than as a number, and starts from unpinned and restores the pin it
  found — the pin is a device setting on the harness's origin, and a run that threw
  half-way once left the next run measuring a pinned row.
  **Completed 2026-09-04: the CSS bought the room and `renderTabs`' own nudge spent
  it again.** Picking a tab that sits off an end scrolls the row, and that arithmetic
  measured against the scroller's BORDER edge — so it landed the tab flush and took
  back exactly the 4px the padding had just paid for: tap the last tab and the ring
  was sliced down its right, come back to the first and down its left. The nudge now
  measures against the PADDING edge, reading the figure off `getComputedStyle` so the
  two can never drift. The test passed throughout because it only ever measured the
  row AT REST, which is not the state a reader is in; it now taps the last tab and
  the first and measures after each.
  Two things in that test were also environment-blind, and both read as a false red
  on a Mac while CI stayed green: the 4px checks were exact, where scrolling to an
  end lands a fraction short (3.984375px here — `scrollWidth`/`clientWidth` are
  integers over fractional content), and the row-height rule assumed an overlay
  scrollbar, where `.tabs` asks for `scrollbar-width: thin` on purpose and a machine
  drawing classic scrollbars puts ~11px under the row. The checks now allow the
  sub-pixel and measure the scrollbar rather than assuming it. **A local red that CI
  calls green is worth reading before it is dismissed** — under these two there was a
  real bug.

- **The ⓘ dots answer on a maximised card (fix 4).** Every info dot is answered by one delegated listener on `#views` (the row editor's
  dialog has its own), and `attachMaxi()` MOVES the card into `#chartMaxi`, outside both —
  so on five cards (Net Worth's band dot and its as-of row dot, Where the Money Goes, Where
  the Pot Is Heading, Giving over Time, Raises over Time) the dot did nothing while the
  chart filled the window, though the Escape handler's own comment assumed it did.
  `#chartMaxi` carries the same three-line handler now — read the dot, `stopPropagation`
  (the band's click folds the card), `openHelp` — a third copy on the root of a subtree
  the other two cannot reach. The same dot opens the same window from any of them, so one
  dot still has one explanation. The test presses the dot through `elementFromPoint` and
  shows the Escape handler yielding while the dialog is open; the dialog's own cancel is
  the browser's, exercised by a real key in `mm-verify-f4-helpdot.mjs` rather than by a
  synthetic one that cannot drive it.

- **`$ (1,234.56)` is the accounting form too (fix 5).** `parseMoney`'s bracket test wanted the brackets to wrap the WHOLE string, and Excel's
  Accounting format — and most statement exports — put the currency symbol OUTSIDE them,
  so `$ (1,234.56)` and `$(1,234.56)` arrived POSITIVE, in a typed box and through
  `readGridCsv` alike: the right number pointing the wrong way. `BRACKETED` now admits a
  run of currency symbols (`\p{Sc}`) and whitespace before the opening bracket and nothing
  else — `a(500)b` is still not the form, and the dash boundary above `MINUS_FORMS`
  (en/em dash are punctuation, "Rent — $500" is +500) is untouched. **A trailing minus
  (`500-`) and a `CR` suffix are deliberately NOT read** — they were the audit's
  unconfirmed items, and each is a spelling with its own false positives to think
  about first.

### Round two, 2026-09-04

The audit's leftovers Charles chose to fix the next day — the same routine, a
test first and proven red, the commit quoting the row.

- **A drift with no prices behind it says "no prices", not "on target" (round two, 1).** The Drift column is `value − target × total`, and with no price on any
  holding both are 0 — so the move was 0 and the cell read "on target", a claim with
  nothing behind it (the 2026-09-02 rule: a figure the app cannot know says so where it
  is read). The Furthest From Target chart's tooltip and spoken text are the second
  reader of the same fact and said the same. Now `allHoldings` marks each rollup row
  `priced` (any holding in it with a price above 0), `classRollup` carries the flag up
  to a class when its rows carry it, and one `driftMove(r, total)` answers NULL for a
  total of 0 or an unpriced row — the column and the chart both read it, where before
  each did the subtraction itself. Null rather than 0 on purpose: every reader has to
  say "no prices" instead of rounding it into a number. The cell is muted (an absence,
  not a figure); a null bar draws nothing and sorts last. **An unpriced holding among
  priced ones is covered too** — its move used to be the whole of its target, read as
  "under". Fixture rows that never carried `priced` behave exactly as before, which is
  why the flag is read as `=== false` and not as falsy.

- **A percent is stored as the fraction you typed, not the fraction plus float noise (round two, 2).** `readFields` rounded the PERCENT to `dp` and then divided:
  `roundTo(4.57, 2) / 100`, and 4.57 / 100 is 0.045700000000000005 in floating
  point. Nobody saw it — the display branch rounds the fraction back to 4.57 on the
  way in — but that long form was what the state held, what a backup carried, and
  what every figure computed from the rate started with. Now the FRACTION is rounded
  after the division, to `dp + 2` places (two more than the percent asked for, which
  is exactly what the division took): `roundTo(n / 100, (f.dp ?? 2) + 2)`, so 4.57
  stores as 0.0457 and the raise field's six places store as eight. The same shape
  went into the two other places a fraction made from a percent is STORED — a pasted
  tax schedule's rate (`parseBrackets`, a real 5.85% landed as 0.058499999999999996)
  and the comp editor's raise fallback (`raiseFor(...) / 100`). A `/ 100` that only
  feeds a readout (the drawdown editor's safe-rate line, the salary-after preview)
  is left alone: nothing is stored there. Nothing already in a plan is rewritten —
  every reader has always coped with the long form, and the next save of that row
  writes it clean.

- **Closing after a step lands on the chart you were looking at — deliberately (round two, 3).** `closeMaxi` restored `maxiScrollY` and then called `btn.focus()` with no
  `preventScroll`, so with no step the page went back to its place and after a
  step it went back and was then dragged to wherever the NEW card's ⤢ was — the
  right card by accident, its top at 424px in the test that caught it. Charles
  decided on 2026-09-04 that landing on that chart IS what a reader wants, so it
  is now stated: `maxiStep` sets `maxiStepped`, `openMaxi` clears it, and on the
  way out a stepped close re-measures the pin (`measurePinTops`), reads
  `--pin-clear` — the same clearance a Tab landing uses to stay out from under the
  pinned band, header + whatever is stuck + 8 — and scrolls so the card's top sits
  there (`× zoomScale`, because the property is in layout pixels for the zoomed
  root and the rect is visual; the pinGridHeader lesson the other way round).
  `scrollTo({ behavior: 'auto' })` spells the jump out, and the ⤢ is focused with
  `{ preventScroll: true }` like every other focus() the app makes, so nothing
  moves the page after the landing. With no step the return point is exactly where
  the reader left, as before. **The test sets the pin both ways and restores it**:
  the frame shares the origin's localStorage, and the first draft ran "unpinned"
  with the pin on — the ambient-state trap, again.

- **The Find window: Enter opens the first hit, and the keyboard lands somewhere visible (round two, FF — family-wide).** Two faults. The box had only an `input`
  listener, so Enter did nothing; now a `keydown` listener beside it opens
  `searchHits[0]` the way a click does, `preventDefault`ed, and does nothing at all
  when there is no hit (a plain Enter only — a modified one is left to the box).
  And the dialog closing handed the focus to whatever had it before, which after a
  ⌘K from nowhere in particular was <body>, while the hit had just changed the tab
  underneath — so `goToSearchHit`, after `render()`, asks "is the focus on
  something the reader can see?" and if not (body, or an element with no client
  rects) focuses `#tab-<state.ui.activeTab>` with `preventScroll`. A visible focus —
  the Find button after a click on it — is left alone. The landing happens BEFORE
  a cell hit's editor opens, so the editor takes the focus as it always did and has
  a real place to hand it back to. Flow Metrics' 6183b71 is the model; Sprint
  Velocity got the same shape the same day. The test reads hits through the pure
  `searchPlan` — `searchHits` and `F` are top-level bindings the test frame cannot
  reach, which cost the first two runs of the red-row proof.

## Fixes From the 2026-09-04 Evening Audit

Charles asked for a bug check the evening the Vacations chart moved to the top of its tab and the
two card switches dropped under their charts. One fix per commit, a test proven red against the
pre-fix `index.html` first, README and this file in the same commit.

- **A year with money still due can still grow (fix 1).** The chart's key promised that a
  dashed edge meant "its bar can still grow", and only the calendar year and later were dashed —
  a past year with a trip still owing $740 drew solid, and was averaged as FINISHED, pulling the
  dotted line down by a bill nobody had paid. `vacationYearStats` now carries `due` per year and
  `vacationYearRunning(stats, thisYear)` — pure, in the test hooks — says which bars are still
  forming: the current year and after, and any year with money due. The key says "a trip with
  money still due" instead of "trips still being planned". Three checks in "a year with money
  still due can still grow, whatever the calendar says", including the year that settles once the
  calendar passes it with nothing owed.

- **The sample plan has two years of trips (fix 2).** The chart needs two bars to be a trend, it
  became the tab's first card the same day, and the sample had one trip — so the demo's Vacations
  tab opened with its lead card missing, against the rule that sample data reaches every feature.
  A settled trip the year before (fully paid, so it draws solid and gives the average line a
  finished year to stand on) joins this year's still-forming one, so the key's two states are both
  on show; the Sample data group's collection count moves from one trip to two.

- **The sample's cash back is a refund, not income (fix 3, 2026-09-05).** The audit had left the
  Spending table's "less back" wording without a sample row, on the reasoning that the sample's
  cash back was an income row by its own comment. Charles: *"cash back isn't income though. isn't
  that just showing a new user the incorrect way to classify it?"* — yes. A rebate on spending
  is an expense row whose figures point the other way, which is what the README has said about
  cash back since the Month page's refund line landed; the sample contradicted its own manual.
  The row is `section: 'expense'` now with the SAME positive cells, so the demo shows all three
  faces of a refund — the grid's line under Expenses, the Month page's "reduced the section",
  and a negative row in Where the Money Goes — and it is still the row that stopped. Three checks
  added to "the sample carries a row that STOPPED". What is still true: "less back" needs the
  row in BOTH years, and the sample's history years are yearly summaries, which carry no section
  and so cannot say a refund (`categorySpend` keeps only a summary's negative totals) — a grid
  history year is the only way to demo that sentence, and that is a bigger change than a
  classification.

## Fixes From the 2026-09-05 Accessibility Audit

Charles asked for an accessibility check of this app, Sprint Predictability and Flow Metrics. The harness was the one
`~/.claude/.../memory/axe-audit-harness.md` describes, run from a scratchpad and never from the
repo: axe-core at WCAG 2.1 A/AA, 2.2 AA and best-practice over every tab and both budget lenses, all four themes,
every `<dialog>` forced open AND every one opened for real from its own button so it was populated
— 77 plus one per populated dialog axe runs, clean. Then the pass axe cannot do: a Tab through every view reading the ring's
colour against both sides of it, every dialog opened from the keyboard (focus in, Esc, focus back),
a name walk with the dialogs forced open, 2.5.3 visible-label-vs-name on every input, hover-only
titles, 320px reflow, the 1.4.12 text-spacing overrides, `prefers-reduced-motion`, hover contrast
on 1,412 controls, and a keyboard activation of every non-destructive control reading where the
focus ended up. One finding, fixed:

- **The cell editor's note box was the one placeholder still in the browser's grey.** `#757575`
  at the UA's own opacity measured 3.84:1 on Midnight, 3.58 on Dark and 4.24 on Sepia (Light
  passes at 4.61), while the Find box already drew its hint in `--text-hint` (5.05 / 5.17 / 5.17
  / 5.33). One `::placeholder` rule in that token now, for every box, so a new field cannot
  arrive at the grey again. **It is a family fault** — the theme pack carries no placeholder rule
  and Sprint Predictability and Flow Metrics had the same grey on 8 and 17 boxes — **Charles
  moved it into the pack the same day — rule 16 — and this app's own copy went**; the test
  stays, on the computed colour. One test, the placeholder colour on every box on every theme.

Recorded as PASSING so they are not re-audited: every stop on every tab has a visible ring that
clears 3:1 on both sides; the Tab loop closes on every view with no trap; every dialog — header
and in-view alike — takes the focus in, closes on Esc and returns it to its trigger; no unnamed
control and no placeholder-only name; no hover-only title outside the actor list the 2026-08-26 audit above documents (59 row and cell titles walked, 0 dead ends); no horizontal scroll at 320px;
nothing clipped under the text-spacing overrides; nothing animates under reduced motion; hover
states all clear AA. Three harness traps worth knowing before trusting a re-run: a
`<details>` that is closed hides its fields from Tab and from a naive visibility filter, so
"3 of 39 unreached" was the collapsed forecast card, not a finding; Chromium's date input is
four Tab stops with one id, so a loop keyed on element identity "closes" after four; and a
regex helper read out of a template literal by `readFileSync` keeps its doubled backslashes,
so every colour parsed as null and every backdrop came back white — 372 "failures" that were
one bug in the harness.

## Fixes From the 2026-09-05 Code Review

A code review of the two PRs merged that day (queued goals, months-of-expenses
targets, the pace check) found ten things; Charles asked for all of them fixed.
Same routine as the audits above: one commit per finding, a test written first
and proven red against the pre-fix page, README and this file in the commit.

- **A closed account no longer poisons a goal-tied sweep (fix 1).** `running`
  was a latch set once and never cleared, while an account past its `until`
  drops out of the month's `accounts` list and so has no `base` — `endOf` read
  `undefined + 0` = NaN, `sumEnd` had no guard, `amount` was NaN and the row
  went blank for the rest of the year with nothing saying why. The latch is
  cleared the month after `until`, in the one place the account is filtered
  out. Earnings routing never read the latch (`payInto` asks `liveThisMonth`),
  so nothing else moves; a test sweeps a February after Investments closed.
- **The sweep step orders on, and refuses to fill, the accounts a queued
  goal's claim reads (fix 2).** `goalClaim` measures what the goal ahead holds
  in accounts OUTSIDE the queued goal's set, but `overflowOrder` only knew the
  source and the goal's own measure — so a row tied to a queued goal could run
  before another row deposited into one of those accounts and read a threshold
  the month-end figures (and the Progress tab) never agreed with, every month;
  and with the destination itself among them the line depended on the sweep
  being decided. `claimAccounts(goal, goals)` (pure, hooks) lists the chain's
  accounts; `overflowMeasure` returns them as `claim`/`capClaim` minus what the
  measure already shares; `overflowOrder` adds `claim` to a row's `ins`; the
  sweep step refuses `claim.includes(dst)` and, for the cap, `capClaim
  .includes(src)`; the cell editor has a sentence for each. The test deposits
  into the earlier goal's account from a LATER row and pins that the tied row
  now reads the post-deposit figure the tile shows.
- **The engine iterates to a fixed point, and `monthlySpend` is always the
  returned year's own spend (fix 3).** Pass one ran with the months goals at
  $0 and rested on "expense cells never read a balance", which nothing
  enforced: the rule select offers `dividends` on any row and `save` never
  forces it to Income, so a fee row on that rule under Expense read a balance
  the $0 thresholds had swept away — `c.monthlySpend` (pass one) and
  `yearSpending(c)` (pass two) disagreed, and with them the Six-months tile
  and the Runway divisor. `computeYear` now recomputes until the spend a pass
  produces resolves the targets that pass ran on (one extra pass in the
  ordinary case — the old cost), gives up at eight with the targets resolved
  from the LAST pass's spend, and `monthlySpend` is by construction the
  returned year's. Two smaller things ride with it: a year with no sweep row
  tied to a goal computes ONCE whatever the goals say (the goals reach the
  engine through that door alone — the efficiency finding), and `coerceShape`
  files an overflow row under Transfers, which the editor always did and a
  hand-edited file could dodge. `onMonthsGoal(g)` is the one predicate.
- **`goalPace` divides by the grid's own span, and ahead/behind is read from
  `cur` (fix 4).** `paceMo` was growth over a fixed 12 while `end` was the
  grid's LAST month — a 24-month grid (the importer's shape, the one
  `migrate_local_data.py` trims) doubled the pace and halved the ETA; it is
  `months.length` now, twelve for every grid the app builds. And
  `aheadMonths` was `monthsLeft − etaMonths` with `monthsLeft` counted from
  TODAY and the ETA from `cur`, which clamps to the grid's last month: in a
  January with no new grid built the line read a month more behind than its
  own landing date. Both are counted from `cur` now, so `aheadMonths` is
  exactly `monthDiff(eta, targetDate)`. `goalPace` takes `cur` in place of
  `monthsLeft`; the tile's "(1 yr 2 mo)" still counts from today, which is
  the question it answers. The pace fixtures set `monthCount: 12` so their
  figures did not move.
- **Every reader with a year in hand reads THAT year's resolved goals
  (fix 5).** `computeYear` resolves a months goal per year, but `ruleDesc`'s
  default, the sweep-row editor's two pickers and `buildSharePayload` all
  read `liveGoals()` — the LIVE year's list — so a row in a year built ahead
  was labelled, offered and frozen at a figure its own engine never used, and
  a budget-only link handed the recipient a 2027 row at 2026's spend.
  `goalsOfYear(y)` is the reader now (`C[y].goals`, else `liveGoals()`); the
  three `ruleDesc` call sites pass it (the grid label and Month page with
  `y`, the cell editor with `yearKey`), the pickers pass `ds.year`, the cell
  editor's own diagnostics read it, and `freezeOverflowThresholds` takes a
  list OR a function of the year key and resolves each carried year through
  it. The second instance: `liveGoals()` fell to `state.goals` when no grid
  year had STARTED (a plan built for next January), where a months goal has
  no `target` at all, so every label read $0 and a link froze `threshold: 0`
  — the recipient's row swept every dollar. `latestGridYear() ||
  newestGridYear()` closes it; the newest grid is computed like any other.
  Also `computeYearWith` orders its rows on the goals it was handed rather
  than `st.goals` (ids only, so no figure moved — one list in the engine).
- **The goal editor refuses a claim that would loop (fix 6).** The picker
  excluded only the goal itself, and `save` stored whatever was picked, so
  "A claimed first by B, then B claimed first by A" was two saves away: in
  session `goalNeed` terminated but each goal claimed the other (both tiles
  "after $20,000 claimed first by …", a tied sweep at the doubled line), and
  the next load's loop-breaker dropped whichever link came first — different
  figures for one saved file, and a synced device on the reload figures while
  the editing one sat on the loop's. `goalChainReaches(fromId, targetId,
  goals)` (pure, hooks, above `load()`) is the question: the picker leaves out
  any goal whose chain already passes through this one, and `save` refuses
  the same thing with a toast, keeping the rest of the edit. The boundary's
  rule is `pruneGoalLinks(goals)` now — the coerceShape block lifted out
  whole, returning the ids it dropped — so the delete path (fix 7) can run it.
  Also `uniqueId`, not `slugJs`, for a new goal's id: a second "Roof" took
  `roof` again, and every id-keyed reader found the first one.
- **Deleting a goal prunes the claims that named it, and says so (fix 7).**
  `EDITORS.goal.del` toasted only the budget rows whose `goalId`/`capGoalId`
  named the deleted goal; a goal whose `overflowOf` named it was left dangling
  until the next load, and `goalNeed` reads a missing predecessor as "nobody
  ahead" — so its need, and any sweep threshold or cap tied to it, dropped by
  the whole claim on the next render with nothing said. The delete runs
  `pruneGoalLinks(state.goals)` now and names every goal it freed ("counts
  from the first dollar now") beside the rows it already named. The figure
  itself is unchanged — it was already what a reload produced — which is
  what makes this the 2026-09-02 standard's case: a changed figure must be
  shown.
- **`targetMonths` is bounded, and a non-positive one is refused (fix 8).**
  `rateOrNone` accepts any finite number and `coerceShape` asked only `> 0`,
  so `1e300` — typed, or in a share link's attacker-controlled goals — put
  "1e+300 months of this year's expenses" on the tile and `monthAdd(cur,
  1e300)` printed a garbage landing month. `TARGET_MONTHS_MAX` (120, ten
  years; above `load()` for the TDZ rule) clamps at the boundary, in `save`,
  and as `min`/`max` on the box — `buildFields` now hands a number field's
  `min`/`max` to the browser — the `dueLeadDays` discipline. And a months
  figure at or below zero took `save`'s else-branch, which stored the
  resolved figure the box had been filled with as a plain target: the live
  tie dropped with no word. It is refused with a toast now and the goal keeps
  the claim it had.
- **The Target box is read-only while Months of expenses is set (fix 9).**
  It stayed editable, and its "Use 6 months" button live, while `save`
  deleted `target` and stored months — a figure typed there was thrown away
  with no toast, under a hint ("Filled in for you while Months of expenses
  is set") that described a lock the box did not have. `link` sets
  `readOnly` on open (`''`), on every Months keystroke and after the button
  (`'target'`), so the lock matches the box beside it; the button clears
  Months first, since a plain figure is the opposite of the tie; the hint
  says so. Driven through the real dialog in a 1280x900 frame off the
  sample's emergency fund — a source test could not see `readOnly` change.
- **The pace line follows the soonest dated goal even when it cannot be
  paced (fix 10).** The filter dropped any goal whose `aheadMonths` was null
  BEFORE sorting by date, so a flat Roof was skipped and New Car announced
  as "Next dated goal" — the opposite of the help's promise — and a goal
  with `paceMo === null` (no account of it holds a year-end balance: closed,
  or not begun) printed neither an ETA nor "not growing" on its tile. The
  line takes the soonest dated unmet goal whatever its pace and, with no
  landing month, says which of the two reasons applies; the tile carries
  "no balance to pace it by this year" for the null case beside the
  existing "not growing this year".

## Fixes From the 2026-09-07 Audit

The row editor started saving as you go that morning, and the audit that
afternoon drove every window that had changed. Six findings, all confirmed by
driving the app headless; Charles asked for all six fixed. Same routine as the
audits above: one commit per finding, a test written first and proven red
against the pre-fix page (served from `git archive main` on a second port, the
whole archive, with the new `tests.html` copied over it), README and this file
in the commit.

- **"Combine Into One Account" is an action window and does not auto-save
  (fix 3, done first).** `rowCtx.auto` was `!isNew`, so every `data-edit`
  window saved as you go — including `foldAccounts`, whose boxes are the
  ARGUMENTS of one fold. Ticking the first account folded it on the spot and
  silently, Cancel was gone, the form still listed the indexes the fold had
  just shifted, a second tick sent `from=[1,2]` against the re-indexed list,
  and "Nothing to fold" fired on the first select change. A section may now
  declare `action: true`; `openRowEditor` reads `auto = !isNew && !ed.action`
  and the closing row follows `auto` (Cancel shown, note hidden, button
  "Save"), so the window commits once, through `onsubmit`, exactly as an add
  window does. **The survey of all thirty-two sections found exactly one
  action**: every other window, `taxCheck` included, edits something that is
  stored — `taxCheck`'s one box IS `side.tax.check`, and its "Use this year"
  button already commits like a finished field, so it stays auto-saving. The
  test opens the fold window on the sample's four retirement accounts, reads
  the closing row, ticks an account and pins that nothing folds until Save
  and that Cancel folds nothing.
- **A refusal is heard the moment it happens, and the box goes back to what is
  stored (fix 1).** `commitRow` had `if (!speak) return;` ahead of
  `toast(said)`, so a per-field commit swallowed every sentence a section
  returned — and because that commit set `ctx.opened` to the values it had
  just handed to `save`, the closing commit saw `rowMoved()` false and never
  ran, so the speaking path never happened either. Every refusal an editor can
  make went unheard: `closeBlockedNote`, the hub-untick refusal, the merge
  refused, goal months ≤ 0 and the loop refusal, the snapshot's "needs its
  date", the four `foldAccounts` results, and every "stopped after… /
  updated to match / paid earnings into it" consequence. Worse, the box kept
  showing the refused value while the state held the old one. Three things
  changed:
  - **`speak` is now only about the focus.** Both kinds of commit toast a
    returned string; the closing commit alone calls `refocusEditRow`.
  - **`setFieldValue(f, input, values)` is the ONE setter** — lifted out of
    `buildFields`' per-type branches — and **`reprimeRow(ctx)`** runs it over
    every field from the section's own `get` after each per-field commit,
    re-runs `link('')` for the derived boxes, re-applies visibility and
    re-reads `opened`. It is "close and reopen the window" without losing the
    cursor, so the form can never show a value the state does not hold; a
    normalisation the section makes (a trimmed name, a clamped months figure)
    shows the same way. A field may say `transient: true` to be left alone —
    the tax band's paste box is an instruction, not a stored value, and
    clearing it after a refused paste would throw away the thing about to be
    corrected. A checkset is sent a non-bubbling `change` so the "Select all"
    button's word follows the boxes. And a `get` that throws (a rename that
    merged this account INTO another — the merge survivor is the later
    incarnation) means the record is gone: the window is ended rather than
    left editing a ghost.
  - **The renamed-onto-an-existing-name case is still a stored rename** with
    the merge refused, as it was under Save; the finding was the silence, and
    the sentence now names it.
  Three tests drive the real `#rowDialog` in a 1280x900 frame with `W.toast`
  captured: a refused `until` toasts "Kept Savings open — it still states a
  balance in Jun…", leaves `until` unset and the box reads open; months = 0
  on the sample's six-months goal toasts, keeps `targetMonths` 6 and the box
  reads 6 again; a rename onto an account sharing a stated month toasts
  "Kept … separate".
- **`ctx.banked` means the ring grew, not that `save()` ran (fix 2).**
  `commitRow` set it unconditionally after the first `save()`, but `save()`
  banks only when `coreOf` moved (`undoBankable`) — so a window whose first
  commit was refused (fix 1's cases) or normalised back to what was stored
  banked nothing, every later commit sat inside the `undoing` latch, and the
  window's real change was never banked: ⌘Z skipped it and reverted the
  window BEFORE it. `save()` now returns `banked`, and `commitRow` does `if
  (banked) ctx.banked = true;`. Nothing else reads the return. The test runs
  the REAL `save()` in a frame with `Storage.prototype.setItem` stubbed (a
  stubbed `save` has no ring to grow — the trap the "glance writes nothing"
  test wrote down): rename a goal in window A, then in window B refuse a
  close and change a rate, and one undo puts the rate back while the rename
  stands; the next undo is window A. Two traps inside it: seed the override
  and `save()` BEFORE window A, or the seed itself is what the first commit
  banks; and read the state through `finGet()` on every assertion, because
  `undoLast` replaces the object and a captured reference reports the state
  it undid.
- **Text that is not a number is refused, not read as "clear this" (fix 5).**
  `parseMoney('abc')` is null — the same null an emptied box hands `save` —
  and every section treats null as "delete the figure", so a typo in the
  sweep's threshold deleted the figure, the row went blank, the box emptied
  itself on blur (`asMoneyInput`) and nothing was said. `unreadableFields
  (spec)` (beside `readFields`) lists the money, number and percent boxes
  whose text is non-empty and reads as no number; `commitRow` swaps in the
  value the box HELD (`JSON.parse(ctx.opened)` — what it opened with, or what
  the last commit left — so an add window is covered too), puts the box back
  through `setFieldValue`, and toasts "“abc” in Above this amount isn’t a
  number — left it as it was", joined ahead of whatever the section returned
  because `toast` shows one message at a time. An EMPTY box is a different
  statement and still clears — the test pins both halves on the sample's
  sweep row. `parseMoney` reads "12abc" as 12, so only text with no figure in
  it lands here; a `type=number` box's own validation already refuses most of
  it, and the money box is a text box on purpose. One thing the audit listed
  that is NOT a loss: `thresholdAccounts` goes on every save of the row
  editor by design — it is a share link's frozen measure, and "what you saved
  is what it showed" — so the test does not pin it.
- **Select all / Clear all commits like the money action button (fix 6).**
  Both buttons write the FORM and fire no `change` of their own; the money
  action button was given a commit for exactly that reason when the editor
  went auto-saving, and the checkset's button was not — so every box ticked
  while the tile behind stayed on the old list until Done. The same one line
  (`if (rowCtx && rowCtx.auto && rowMoved(rowCtx)) commitRow(rowCtx,
  false)`) follows `sync()` and `link`. `reprimeRow` then sends the checkset
  its non-bubbling `change`, so the button's word follows what was stored.
  The test presses the button in the sample's first goal and reads
  `state.goals[idx].accounts` before anything else happens, both ways.
- **The sweep line walks the same queue the tile does, and the foot names the
  taker (fix 4, the judgement call, done last).** `goalRemaining` replayed
  the WHOLE chain ahead of a goal; `goalClaim` read the immediate predecessor
  alone and returned 0 when that one shared no account. Roof (mid) ← Kitchen
  (emergency) ← College (mid): the tile took $14,000 off College for Roof and
  said "claimed first by Kitchen", while `goalNeed(college)` was its bare
  $90,000 — a sweep tied to College stopped $14,000 short of where the tile
  said it was full, and this file claimed the two "agree where it matters".
  - **The decision.** The 2026-09-05 "pred alone" rule was written against a
    real fault of the SET-DIFFERENCE formula: testing the whole chain let a
    middle goal's own shortfall through on the first goal's overlap. That
    fault cannot arise under the ordered draw — each goal ahead draws its OWN
    target over its OWN accounts, so a middle goal sharing nothing never
    reaches an account of the successor's and its shortfall lands nowhere.
    With the reason gone, the least surprising rule is the one the tile
    already used: `goalClaim` walks `[...goalChain(pred), pred]` front first
    with a `left` map, treating the successor's accounts as bottomless as
    before, and the claim is what lands on them. `held − remaining` and
    `goalNeed − target` are now the same replay and agree by construction.
    Every previously pinned answer is unchanged (the one-account queue, the
    shortfall-by-order cases, the structural no-shared-account zero, the
    by-target rule, the loop — `seen` carries the successor's id into
    `goalChain`, which is what keeps `goalNeed(p)` at 3 on a two-goal loop).
    The engine's threshold and cap, `freezeOverflowThresholds` and
    `computeGoals` all call `goalNeed` unchanged, so a shared link freezes the
    walked figure.
  - **`goalDraw(goal, goals, order, bal)`** (pure, hooked) is the replay and
    returns `{ remaining, taken: [{ id, name, amount }] }`; `goalRemaining` is
    its `remaining`. `computeGoals` sets `claimedBy` to `andList` of the
    takers' names, front of the queue first — "claimed first by Roof and
    Kitchen refresh" — and falls back to the link's name when nothing was
    taken, because the tile foot is not shown then and the existing pin ("the
    link itself is untouched — the goal is still queued") reads `claimedBy`
    as truthy. `HELP.goalClaims` gained one paragraph saying the whole queue
    is walked and the foot names who took money.
  - **Two tests.** The pure one runs the audit's fixture through `goalClaim`,
    `goalNeed` and `goalRemaining` and pins that need − target equals held −
    remaining, that a starving middle goal still claims nothing, that two
    goals ahead on one account both land, that a goal spending an unshared
    account first takes that much less, and the unchanged answers. The tile
    one runs `computeGoals` on `fixtureState()` and pins `claimedBy` for one
    taker, two takers, and none, plus the rendered foot.

## The Calculator (2026-09-13)

Asked for by Charlie: *"a calculator that opens as a sidebar or a moveable
window that can interact with data in the app … select values and add /
multiply / average / total … or copy results from the calculator to a field."*
Decided with him the same day: a **floating window with a Dock toggle** (both,
not one), **click-to-pick AND a selection sweep**, and it **remembers its
position, mode, open state and tape on this device**. `#calcWin`, its CSS beside
`#chartMaxi`, the four pure functions beside `parseMoney`, the wiring block
after the backdrop registration list, `HELP.calculator`, `fin-calc`.

- **IT IS NOT A `<dialog>`, AND THE REASON WAS MEASURED.** Every editor here is a
  modal dialog, and a modal makes every node outside itself inert — **a
  `popover="manual"` in the top layer included**: probed in Chromium 152 before
  a line was written, it paints ABOVE the dialog and a click never arrives
  (`elementFromPoint` returns the dialog). A DESCENDANT of the dialog is not
  inert, positions against the viewport, and is not clipped by the dialog's
  `overflow: auto`. So `openModal()` calls `calcFollowModal(dlg)`, which MOVES
  the window into the dialog, and it comes back out when the dialog closes —
  to the next dialog still open (help over a row editor), else to `body`.
  **Two routes home, on purpose.** The `close` event is a queued task and a
  hidden document throttles it (the Browser pane left the window inside a
  closed dialog for over 50ms); a `MutationObserver` on the `open` attribute
  reports in a microtask, which nothing throttles. `calcHome()` asks which
  dialogs are `.open` at the moment it runs rather than assuming the one that
  closed was on top.
- **IT DOES NOT CLOSE ON A CLICK OFF IT — the one deliberate exception to the
  family's backdrop rule.** A tape you are adding figures to is not a thing to
  dismiss by mis-clicking, and staying up while you read is the whole point.
  Closed by its ✕, the header button, or Escape with the focus inside it —
  which then goes back into the open dialog if there is one (the header is
  inert under a modal and refuses the focus). The two backdrop tests enumerate
  `<dialog id=` out of the markup and never see it, which is right.
  `closeOnBackdropClick`'s `outside()` returns false for a target inside
  `#calcWin`: a child of the dialog dragged outside the dialog's box is not a
  press on the backdrop, or adding a figure would close the editor under it.
- **Every rule is id-scoped**, because inside a dialog the window would
  otherwise inherit `dialog p` and `dialog h3`; the markup uses `<span>` and
  `<output>` rather than `<p>`/`<h3>` as the belt to that. No shadow (pack rule
  14): `--border-strong` on `--bg-card`. **`user-select: none` on the whole
  window is load-bearing** — a press on Add Selected must not collapse the
  highlight it is about to read. The expression box and the result line opt
  back in.
- **The position is two custom properties in LAYOUT pixels** (`--calc-x`,
  `--calc-y`, plus a `.placed` class) read ONLY by the floating rule. A rect and
  a pointer are screen pixels and the zoom multiplies a fixed `left`, so both
  are divided by `zoomScale` once on the way in (pinGridHeader's lesson);
  `applyZoom` and `resize` re-clamp. **The phone sheet names `#calcWin.placed`
  explicitly** — found in the pane: `.placed` is (1,1,0) against the media
  rule's (1,0,0), so a phone that had once been a laptop window kept the window
  where the mouse left it, 349px in on a 375px screen.
- **Dock reuses `--tabs-top`** (the header's measured height ÷ zoom, which
  `measurePinTops()` already keeps fresh) and pads `.wrap` by `--calc-w` —
  never `body`, or the header shrinks with it. Docking re-runs `pinnedShift =
  -1; pinGridHeader()` because the grid's pinned header measured a wider
  wrap. The HEAD script sets `data-calc="dock"` before first paint from
  `fin-calc`, LAST in its `try` so a corrupt value cannot cost the theme, zoom
  and pin — and its variable is `dock`, not `calc`: a `var` in the head script
  is a window global, and the main script's `let calc` would be a SyntaxError
  against it. Only an OPEN and docked window pads the page.
- **Pick is VISIBLY on or off** (asked for the day it shipped: *"add some kind
  of indicator for when pick is on/off"* — it had `aria-pressed` and a crosshair
  cursor alone, which is nothing to a reader who has not moved the mouse). Two
  marks, both from the `setPick` switch: the button fills with the year strip's
  chosen pairing (`--accent` on `--accent-bg`, the pack's contrast-checked pair
  the Year/Month switch already uses for "this one is on"), and a `#calcPickNote`
  band under the title bar says in words what a click will now do — a
  `role="status"` live region, so it is heard as well as seen. The test reads
  the COMPUTED fill and the band's rectangle, never the attribute.
- **The readouts are RADIOS, and the chosen one is what Copy and → Field act
  on** (asked for the same day: *"add a way to choose which to copy instead of
  always the total"* — the first cut used the result if there was one, else the
  total, and nothing on screen said which). Total, Average, Count and Result
  are whole-width `role="radio"` buttons in a `#calcStats` radiogroup, the
  chosen one in the Pick pairing; `setUse(key)` moves the choice, the arrow
  keys walk it, working something out chooses Result, Clear goes back to Total.
  `calcUse` is not persisted — a choice about this moment. Count copies as a
  bare integer (`calcUseText`), never through `fmtMoney`. The Result row is
  above the box with the other three, so the four are one group.
- **Add Selected reads the CELLS a highlight touches, not its text** (a
  screenshot from Charles within the hour: a drag begun halfway through
  "-$117.44" put **$44.00** on the tape, the sign gone with the partial token,
  and eight lines all labelled "Selected on the page"). `selectedFigures(sel)`
  walks every figure element the range intersects — `range.intersectsNode`,
  so a cell touched by one character gives its WHOLE figure through
  `figureAt`, with its own label — and `numbersIn` over the text is the
  fallback for a highlight that crosses no figure element. The button refuses
  its own `mousedown` so the press cannot collapse the highlight it is about
  to read (the toast in that screenshot was a second press finding it gone).
- **Every figure cell of the grid is pickable, the derived rows included**
  (Charles, the same day: *"i can't add some prefilled fields such as total and
  interests & dividends"*). `CALC_FIGURE_SEL` names `table.grid td`, not
  `td.cell`: Interest & Dividends, the section and owner subtotals and the
  Total row are plain `<td>`s in `tr.derived` / `tr.subtotal` / `tr.total`, and
  the first cut refused exactly the figures a reader most wants to add up. The
  constant is shared by `figureAt`, `selectedFigures` and the crosshair rule,
  so the three cannot disagree about what a figure is.
- **A tape entry has a KIND — money, pct or num — read off the figure's own
  text** (two screenshots the same day: a 24.5% savings rate on the tape as
  $24.50, 19.071 shares as $19.07). `figureAt` reads a trailing % as a
  percentage, a currency symbol or the accounting brackets as money, and a
  bare number as a plain number kept to six places; `calcRound` and `fmtKind`
  are the one rounding and the one spelling per kind; `tapeKind()` is what the
  readouts, the result, Copy and → Field use — the entries' kind when they
  all agree, plain numbers for a tape that mixes dollars and shares (neither,
  and lies about nothing), money for an empty tape. `coerceCalc` keeps the
  kind, and an unknown one is money. Only money is ever rounded to cents.
  **A year or a date is not a figure** (2026-09-15 review): before the
  bare-number branch `figureAt` refuses a date (`2026-07-01`, `7/1`) and a
  bare integer 1900–2100 — `numbersIn`'s two rules — unless the column heading
  names a quantity (shares, units, count), since `h.shares` renders without a
  thousands comma and 2000 shares is a real holding.
- **The row just added FLASHES, and it is a tint, not a glow** (asked for as
  "a show glow … so it draws the eye's attention", 2026-09-13). A glow is a
  box-shadow and the pack forbids one anywhere (rule 14), so `li.calc-new`
  runs `calc-flash`, `--accent-bg` fading to transparent over 1.2s; the pack's
  reduced-motion rule cuts it to .01ms. `addToTape` sets `calcNewAt` and
  `renderTape` spends it on ONE render, so a delete or a reload flashes
  nothing. The test reads `animationName` off the computed style.
- **Pick survives a refresh** (Charles, 2026-09-13: *"refresh turns the picker
  off"*). It shipped as "a mode, not a setting" and not persisted; he uses it
  as a setting. `calc.pick` rides in `fin-calc`, `setPick` saves, and
  `openCalc` restores it — only while the window is open, since Pick with the
  window shut would take figures nobody could see land.
- **A tape row is a button that puts its figure in the box** (Charles,
  2026-09-13: *"if i click on one of the items, add it's value to the
  calculations field"*). `.calc-use` wraps the label and the figure — a real
  button beside the row's ✕, never a `role="button"` on the `<li>`, which would
  nest one control in another — and `useInBox` inserts the figure AT THE
  CARET AND NOTHING ELSE, then focuses the box with the cursor after it. The
  first cut joined it with ` + ` when the text before the caret ended in a
  figure; Charles: *"nope, don't add a plus, just add the value to the formula
  i'm building wherever the cursor is."* Type the operator, press the row.
  **It goes in wearing its kind** — `calcToken`: `$10239`, `-$500`, `9.43%`,
  `210` — asked for an hour later with a screenshot of exactly that typed by
  hand; the parser strips `$` and reads `%` as the postfix percent, so
  `$10239*7.8%` is 798.642, the figure on his screen. Labels also strip `[aria-hidden]` and
  `[role="img"]` now: the hand-priced ✎ was landing in "VI5TC ✎ · Shares".
- **A result goes STRAIGHT on the tape** (Charles, 2026-09-13: *"automatically
  add results to the tape and get rid of the extra button"*). The submit
  handler calls `addToTape(calcLast, expression, false, tapeKind())` on
  success — the kind is the tape's as it stood before the result joined it,
  money for an empty tape — and a refused expression adds nothing. The ↓ To
  Tape button is gone with `#calcAddResBtn`; the Result readout stays, because
  it is also the radio that makes the result what Copy and → Field send.
- **Docked, the controls sit at the FOOT and never move** (Charles,
  2026-09-13: *"when docked, keep these items at the bottom of the page so
  they never move"*). `html[data-calc="dock"] #calcTape { flex: 1 1 auto }`
  — the tape takes the column's spare height and scrolls inside it, so the
  readouts, the box and the buttons are at the same place however long the
  tape is. This REVERSES the first cut's `flex: 0 1 auto`, which parked the
  controls directly under a short tape; he wants them anchored.
- **The window is as wide as its button row** (Charles, 2026-09-14, a
  screenshot of Clear and the i dot wrapped under the other three: *"i think
  there's room to make the minimum width allow these four to be
  side-by-side"*). `--calc-w` went from 300px to **372px**, measured: at 13px
  mouse type the four buttons and their gaps are 320.3px, the dot 27px, the
  window's padding and border 18px — 365.3px, plus a few spare. **A coarse
  pointer has its own figure, 416px** (`@media (pointer: coarse) { :root {
  --calc-w } }`), because `.btn.small` takes 16px type on touch and the same
  row is 410.8px — one px number cannot cover two type sizes (the
  `#syncBtn` lesson). That only bites on an iPad; a phone is the sheet at the
  screen's width. The docked page pads by the same token, so it gives up 72px
  more. The test reads the buttons' TOPS in a floating and a docked window;
  it cannot reach the coarse figure, since pointer media is not emulable.
- **Docked, a window centres in the room the dock leaves** (Charles, 2026-09-14,
  a screenshot of Preferences running under the calculator: *"center windows in
  the space instead of the whole page"*). Measured first: in a 1,585px window
  every dialog centred on the screen at 793px against a free space centred at
  607, and the 1,100px editors ran 130px under the calculator (356px at
  1,100px). A modal dialog is fixed with the UA's `inset-inline: 0` and auto
  margins, so `html[data-calc="dock"] dialog[open] { right: var(--calc-w) }`
  centres it in what is left, and **`--dlg-room`** (`100vw ÷ --zoom − --calc-w`)
  is the width the base `dialog` rule subtracts its 32px from — every
  per-window rule is a max-width, so each keeps its own size where it fits.
  `#helpDialog`'s own line is the family's shared help block, pinned verbatim
  in five apps, so its docked cap lives in the dock rule instead
  (`html[data-calc="dock"] #helpDialog[open]`), never in that line. Inside `@media (min-width: 701px)`: at 700px and under the calculator
  is a sheet and the sheet rules own the dialog. The calculator is a child of the
  open dialog but positions against the viewport, so it does not move. Tested by
  opening three windows the app's way in a docked 1,585px frame.
- **A tape label's WHEN is never cut** (Charles, 2026-09-13, twelve rows all
  reading "Long-term Savings · Jan…": *"how might we handle long field names
  … maybe a tooltip?"*). The part being cut was the distinguishing part, so a
  tooltip alone would have left the rows identical at a glance. `renderTape`
  splits the stored label at its LAST " · " into `.calc-name` (ellipsises,
  `min-width: 3ch`) and `.calc-when` (`flex: none`), and the row carries the
  whole label and its figure as `data-tip` — the app's own hover text, wired
  by `wireGridTip(F('calcTape'))`, since a native `title` never shows on a
  phone (the 2026-08-26 rule). Storage is unchanged: one string.
- **The move into a dialog carries the tape's scroll and the focus with it**
  (Charles, 2026-09-13: *"the tape does keep scrolling back to the top each
  time one of those is selected … that's a bug"*). `appendChild` of a live
  node is a reinsertion: the scroll box inside opens at the top and a CSS
  animation on it runs again. `calcRehome` reads `#calcTape.scrollTop`
  before the move and writes it back after, strips `.calc-new` first (the
  flash has played), and re-focuses whatever inside the window had the focus.
  The re-flash was the "re-highlights" in his report; the scroll reset was the
  bug.
- **A drag on the grid selects a BLOCK, not the browser's rows** (Charles,
  2026-09-13: *"i can select multiple data in a row but not multiple data in
  a column. it just starts highlighting entire rows"*). Text selection runs in
  document order; a grid wants a rectangle. `wireGridRange` refuses the
  pointerdown on a month cell — no native selection starts there, the label
  column keeps its own — and paints `td.selrange` over the rows and columns
  between the anchor and the pointer (`gridRangePaint`, by `sectionRowIndex`
  × `cellIndex`, section bands and the label column skipped). The click that
  ends a drag is swallowed by a capturing listener and by the Pick listener
  (`gridDragEndedAt`, 400ms — the `rowDragEndedAt` shape). Add Selected reads
  the block ahead of any text highlight; ⌘C copies it as TSV; Escape, a new
  press or a redraw clears it. The mark is the TILES' — `--accent-bg` under an
  inset `--accent` ring drawn round the OUTSIDE of the block, each cell
  drawing only the sides it sits on (`sel-t/b/l/r`, four custom properties
  composed into one `box-shadow`); Charles preferred it to the first cut's
  `--unit-active-bg`/`-txt` fill (*"i like that color better than the white
  you used for the grids"*). Declared at (0,4,3) after the row-hover rule it
  would otherwise lose to. Focus still lands on a pressed cell by hand, since a refused pointerdown
  moves none. **Every table in `#views`** gets it from `wireView`, not the grid
  alone (Charles: *"check the other views and tabs … such as columns in the
  vacations"*): the block lives in one `tbody` (`gridRange.body`), the first
  column of any table is its name and is never in a block (`c0 ≥ 1`, and a
  press there starts none), the fill selector is `#views tbody …` so it
  outranks any table's own hover. **`gridDragEndedAt` starts at −1e9, not 0**:
  at 0 the "swallow the drag's last click" window covered the first 400ms of
  every page, and six existing tests that click a cell at boot went red.
  Verified on the sample's trip lines as well as the grid.
  **Tiles and month lines are a RUN, not a rectangle** (Charles, the same
  hour: *"that looks nice. can you do the same for these other types of
  items?"*): `wireItemRange` on every `.goalgrid` and `.mrows`, the block
  being the group's `.goal`/`.mrow` children between the anchor and the
  pointer (`gridRange.items`, indices rather than row × column). They keep
  their own colours (a done goal's green, an estimate's italic) under an inset
  ring in `--accent` over `--accent-bg` — a ring is not a shadow. ⌘C writes
  items as `label\tfigure` lines. A press on a dot, a button or a link in a
  tile starts nothing.
- **A finger HOLDS, then TAPS** (Charles, 2026-09-14: *"you can't actually
  select multiple items at once on mobile"*). The drag is the mouse's: a finger
  that moves is scrolling, the browser cancels the pointer the moment it
  decides so, and no `touch-action` gives the drag to the block without taking
  the scroll from every table on the page. So on a touch (`pointerType !==
  'mouse'`, primary pointer only) **and only while Pick is on** — the first cut
  answered every long press, and Charles the same day: *"the press hold multi
  selector activates even when the picker isn't on and i can't find a way to
  turn it off since there's no escape key on mobile"*; with Pick off a long
  press is the phone's own, and `setPick(false)` clears a touch block, as does
  Add Selected once it has taken one — `beginHold` starts a 500ms timer (`HOLD_MS`)
  on the press; a move past 8px or a lift cancels it; when it fires the cell
  is a block of one (`gridRange.touch = true`) and a toast says to tap the
  other corner. The NEXT press on the block's own body records `rangeTapTo`,
  and the click that follows moves the far corner (`gridRange.b`), toasting
  the count; a click on any other part of a table clears the block and goes on
  to whatever it always did; a `pointercancel` (a scroll) settles no tap and
  clears nothing — the far corner of a long block is off the screen. Four
  traps: (1) the LIFT that ends a hold clicks the cell it began on, so
  `endHold` sets `gridDragEndedAt` when the hold had fired and the existing
  400ms window swallows it (and Pick); (2) Pick's capturing click yields while
  `rangeTapTo` is set, or it would take the tapped cell instead of extending;
  (3) the browser's OWN long press — iOS's selection handles and callout,
  Android's context menu — must lose: `.holding` on the table/root for the
  press puts `user-select: none` + `-webkit-touch-callout: none` under the
  finger, and `contextmenu` is refused while a hold is on; the class comes off
  at the lift so a figure can still be copied by hand any other time; (4) a
  stale `rangeTapTo` after a scroll would make Pick refuse its next click, so
  `pointercancel` clears it too. The harness drives it with synthetic touch
  `PointerEvent`s (hold 650ms, then tap); the iOS Simulator confirmed the real
  gesture on 2026-09-14.
- **On a phone: three rows of tape, and a window opens ABOVE the sheet**
  (Charles, 2026-09-14, from his phone with the calculator open). The 700px
  rule pins `#calcTape li` to a written height (`--calc-row-h: calc(1.5em +
  9px)` — line, 4px twice, 1px rule) and caps the tape at three of them;
  `renderTape` already scrolls to the foot, and the boot now scrolls once more
  after `openCalc`, because a tape rendered into a hidden window took no
  scroll and a restored tape opened at row one. `syncCalcSheet()` (a
  ResizeObserver on `#calcWin` + the resize listener, and called from
  open/closeCalc) writes `--calc-sheet-top` — the sheet's MEASURED top edge in
  layout px — and flags the root `data-calc-sheet`; the phone rule then
  anchors `dialog[open]` 16px from the top and STRETCHES it to the foot of the
  screen (`height: auto; max-height: none; margin-bottom: 0` against the UA's
  `inset-block: 0`, no vh — an iOS vh is the tall viewport), with
  `padding-bottom` of the sheet's height plus 28px so the content scrolls
  clear of the sheet lying over its lower edge, `scroll-padding-bottom` to
  match so a focus on open (Help's Got It) lands ABOVE the sheet rather than
  behind it, and edge to edge (`width: 100%; margin: 16px 0 0`, no side
  borders) because the family's 16px side margins clipped the sheet's first
  and last characters for the same WebKit reason. **It must not stop above the
  sheet: WebKit clips a fixed descendant of a scrolling dialog to the
  dialog's box.** The first cut capped `max-height` at the sheet's top edge
  and on Charles's iPhone the calculator vanished the moment any window
  opened (*"the calculator is disappearing when another window is opened"*);
  Chromium clips nothing and showed it to nobody — the iOS Simulator did. The
  selector is `html[data-calc-sheet] :is(dialog, #helpDialog)[open]`: the id
  inside `:is()` lifts the rule to (1,2,1) so its padding beats `#helpDialog
  { padding: 20px }` and `#dataDialog { padding: 18px }` without an
  !important; every dialog still matches through `dialog`. Off a phone or
  with the window closed both come off and a dialog centres as before. And the HEADER on a
  phone is League Night's shape (2026-09-08) at last: the controls sit in
  `.headctl` (declaring the family's 12px gap itself), which under 700px is
  one nowrap line with `overflow-x: auto`, the ring's 4px bought with a
  negative margin; the name is `.headbar`'s own child and stays put. Charles
  asked for this one directly, so it is no longer "only League Night has it".
  **A phone on its side gets the same two scrollers** (Charles, 2026-09-14, a
  landscape iPhone screenshot: the theme picker wrapped to a second line and the
  tabs to a second row). Landscape is 844–932px, so the width test never
  matched; measured in an emulated 844×390 touch screen the header was 139px
  and the tab row 96px, and after it they are 93px and 46px — the upright
  figures. That one block's query is now `(max-width: 700px), (pointer:
  coarse) and (max-height: 500px)`: a landscape iPad is 820px tall and a short
  desktop window has a fine pointer, and both were measured unchanged. It takes
  `#zoomSel { display: none }` with it (pinch does its job there too). ONLY that
  block — the calculator sheet, the pinned-bar rule and the rest of the phone
  layout are still width rules. `renderTabs`' nudge is not width-gated, so the
  chosen tab scrolls into view on its side too. The harness cannot emulate
  pointer media, so the phone-header test holds the query text itself.
  **Then the whole family went further the same day: the header's controls
  and the tab bar are ONE SCROLLING LINE AT EVERY WIDTH** (Charles: *"should we
  just make them both always single line side scrollers?"* — a 705px desktop
  window had the header on two lines and the tabs five rows deep with the
  calculator docked). Measured against the previous commit: 1600px, 1100px,
  150% zoom, an upright phone and a sideways phone are pixel-identical; at 705px
  the header went 131px → 89 and the tab row 258px → 42 (docked) or 96 → 42.
  The shape: `.headrow` (`flex: 0 1 auto`) holds `.headctl`, the scroller, and a
  `.rownav` of two `.ynav.snav` arrows. **The row stays BESIDE THE NAME and
  scrolls there** (a correction the same evening — the first cut was
  content-sized and wrapped the whole row under the name the moment it did not
  fit, which in a 1100px Sprint Predictability window left the name alone above
  seven controls; Charles: *"keep buttons beside the name"*): `flex: 1 1 0%`
  with `min-width: min(15rem, 100%)` and `justify-content: flex-end` on the row
  (the row never overflows — `.headctl` inside it shrinks — so the flex-end
  cannot strand a control out of reach). It wraps under the name only when the
  name leaves it under 15rem: an upright phone. So the phone's `.brand { flex: 1
  1 100% }` rule is gone and the phone gets its shape from the base rule; a
  sideways phone now has the controls beside the name on one line. The shared
  helper also brings a **keyboard-focused** control half past the edge WHOLE
  into the row (a `focusin` guarded by `:focus-visible`, measured against the
  padding edge) — the browser only scrolls a wholly hidden focus target. `.tabs` is the scroller in the base rule with
  the ring's 4px padding and a `-4px` margin; the phone block keeps only its
  `margin-bottom: 0` and `touch-action: pan-x pan-y`. **`wireScrollRow(row,
  nav)`** shows the arrows only while the row overflows (ResizeObserver +
  MutationObserver + scroll + resize — nothing calls it after boot), disables
  each at its end, and steps 80% of the row, instantly. **Arrows are for a mouse
  or trackpad only**: `@media (hover: none), (pointer: coarse) { .rownav {
  display: none !important } }` — the first cut showed them on phones, where
  `.ynav.snav`'s 40px touch floor grew the header 6px and slid every control.
  They are `tabindex="-1"` + `aria-hidden` (Tab and the arrow keys reach every
  control, and focus scrolls it into view). **A tab drag scrolls the bar**:
  `dragEdgeScroll` runs a rAF loop while the pointer is within 48px of an end
  or past it (4–24px a frame) and re-places the tab each step — verified with
  real mouse events at 705px (Budget held at the right edge rode to the end and
  saved). Print wraps `.headctl` instead of scrolling it. The phone tab-ring
  test's end-of-row tolerance went 3.9 → 3: `scrollWidth` is a whole pixel, so
  the clamp at an end lands up to a pixel short, and the narrower row moved it
  from 0.016px to 0.297px.
  **A focus scroll clears the sticky chrome, pinned or not** (Charles, the same
  evening: *"fix the sticky header shift+tab issue too"*, after Golf's agent found
  27 of 91 Shift+Tab stops hidden under its phone header). The clearance was
  `html[data-pin] #views :is(button, …) { scroll-margin-top: var(--pin-clear) }`
  — pinned only, #views only — while the HEADER is sticky always. It is now
  `html { scroll-padding-top: var(--pin-clear, 0px) }` (the margin rule removed;
  the two add together), and `applyPin` keeps `pinWatch` observing the header
  whether or not anything is pinned, so `--pin-clear` (header + stuck bars + 8)
  follows the header's depth. The test focuses a control above the window,
  unpinned and pinned, and checks it lands below `pinnedBottom()`.
- **…and a control that is itself stuck cancels the padding** (2026-09-15, found by Flow Metrics'
  review). The padding reserves the strip the header and the pinned bars are DRAWN in, so both
  engines judged a control there out of view and scrolled the page up on a real Tab — and it stayed
  stuck, so the next press did it again: Shift+Tab from mid-page onto the theme picker went 700 → 233
  → 0 at 1280 in Chromium, 700 → 530 → 360 in WebKit, pinned or not. `header *`,
  `html[data-pin] .tabrow *` and, above 700px only, `html[data-pin] .yearstrip *` take
  `scroll-margin-top: calc(0px - var(--pin-clear))`. The width scope matters: under the phone rule the
  year strip is static and scrolls away under the row, and it must keep the padding. A `focus()` does
  not reproduce the jump, so the suite pins the margins; the jump was measured with real key presses
  before and after. Flow Metrics (`e736d1e`) and Sprint Predictability carry the same rule.
  EXPECTED 1096 → 1097.
- **A DOCKED calculator in a window under 930px is a sheet too** (Charles,
  2026-09-14, a 932px window: *"when the calculator is open and docked and the
  window becomes any narrower than this, move the calculator to the bottom and
  limit the tape to three lines"*; 930 was read off that screenshot — the
  372px column left the plan about 560). `calcSheet()` is the ONE definition:
  `(max-width: 700px)`, or `calc.dock` and `CALC_DOCK_SHEET` (`(max-width:
  929.98px)`). A FLOATING calculator keeps floating at that width, and the
  ⧉ button stays (reading Float) — only a phone hides it. So the sheet's shape
  stopped being a width rule: `#calcWin`, `#calcBar`, the three-row `#calcTape`
  and its rows are keyed on **`html[data-calc-sheet]`**, which
  `syncCalcSheet()` now sets BEFORE it measures (the height is only the
  sheet's once the flag has shaped it); the dialog rule already keyed on it.
  **`syncDockAttr()`** keeps `data-calc="dock"` — the page pad, the docked
  window centring, `--dlg-room` — to a calculator that really is a column
  (open, docked, not a sheet), on every resize, re-measuring the pinned bars
  when it flips; `calc.dock` is never touched, so widening docks it again. The
  head script repeats the width, so a reload at 900px paints no pad. Measured
  against the previous commit: docked at 1600 and 940 unchanged, phones
  unchanged; docked at 929 and 800 a full-width sheet with three rows. The test
  loads 900px docked, presses Float, and narrows a 1000px frame live both ways.
  **The page makes room for any sheet** (Charles, a screenshot the same evening:
  *"when the calculator is at the bottom, it hides the bottom part of the
  screen"* — the Month page's notes and the footer could never be scrolled out
  from under it, on a phone either): `html[data-calc-sheet] body {
  padding-bottom: var(--calc-sheet-h) }` plus the same `scroll-padding-bottom`
  on the root, so a focus or jump scroll stops above the sheet; print zeroes the
  pad. The test scrolls a 900px docked sheet to the end and asserts the footer
  clears it.
- **Drag-selecting across the months scrolls the grid from its PINNED
  columns** (Charles, 2026-09-13: *"the scroller doesn't activate until the
  mouse is passed the first or last column"*). The browser autoscrolls a
  selection drag only once the pointer leaves the scroll box's BOX, and the
  label and year-total columns are sticky INSIDE `.gridwrap`. `wireGridSelectScroll`
  (beside `wireGridKeys`, wired for shared views too — selecting is reading)
  scrolls the wrap on a rAF loop while a held mouse button sits over `.lbl`
  or `.rowtot`, faster the deeper in (4–24px a frame), and extends the
  selection to `caretPositionFromPoint` under the pointer each frame, which is
  what the native autoscroll does. A press that BEGAN on a label is
  `wireRowDrag`'s and never scrolls; a finger is left to scroll. Tested in a
  760px frame where the twelve months genuinely overflow.
- **Pick is a CAPTURING click listener on the document**, so it runs before the
  grid's click, the month rows' and the delegated `data-edit` route; nothing
  else in the file captures a click except the month page's reveal line, which
  is excluded with every real control. A click that lands on no figure (a row
  label, a heading) falls through, so the page still works with Pick on. The
  month rows open on Enter/Space by their own keydown route and get the same
  treatment; the grid's Enter is `td.click()` and is caught. `figureAt(el)` is
  pure over the element: **nothing on this page carries a raw value** — every
  figure is `fmtMoney` text with `·` for zero — so it reads the text back
  through `parseMoney` and refuses anything with a letter in it after a
  currency-code prefix, a goal tile's `.of` span dropped so the SAVED figure is
  taken. Labels are capped at 60 and escaped at the sink (`renderTape`).
- **`calcEval` is a recursive-descent parser, never `eval`** — the CSP forbids
  it and a box evaluated as JavaScript would be an XSS hole on the shared
  origin; a test slices the function out and pins the absence. `%` is a
  POSTFIX percent (`200*5%` is 10) — a money calculator never wants a
  remainder; one-line change if that is ever wrong. The six names read the
  tape's stats and an empty tape REFUSES them rather than reading 0. **Spaces
  are separators, not stripped** — the first cut read `1 2` as 12. And the `×`
  substitution must not include a plain `x`: the first cut turned `max` into
  `ma*`. `numbersIn` skips a bare four-digit integer 1900–2100 with nothing
  money-like about it — a year off a column heading; `$2,026` is kept.
  **`#calcExpr` carries NO `inputmode`** (2026-09-19, found on the iPhone Duo
  simulator): it shipped `inputmode="decimal"`, and an iPhone's decimal pad is
  digits and a point — no operators, no brackets, no letters — so on a phone
  nothing but a bare number could be typed. The full keyboard's 123 layer has
  them. `autocorrect="off"` rides with it (the price key's reason: iOS would
  rewrite `total`/`max` mid-expression). The money boxes keep their decimal
  pad on purpose; the minus key it lacks was the open question this left, and
  it was answered on 2026-09-20 by a ± on the box rather than by another
  keyboard — see "The sign key" below.
- **→ Field keeps the focus where it was.** A `pointerdown` on the button is
  `preventDefault`ed so the box the reader is IN is still the active element
  when the button acts — the belt to the `focusin` tracker, which turned out
  to be the braces: a programmatic `focus()` in a window without system focus
  fires no `focusin` at all (the Browser pane), and the tracker alone read
  "click into a box first" over a focused box. The value goes in as a plain
  number and `input` then `change` are dispatched — everything a typed figure
  causes: `link()` on input, the row editor's commit on change, `asMoneyInput`
  on blur. A read-only box (a goal's target while months are set) is refused,
  which is right.
- **`fin-calc` is this device's** — the zoom's and the pin's argument. Not in
  state, so never synced, never in a backup, never in a share link; "Delete
  everything" clears it because the tape is figures off the plan. `saveCalc()`
  is a no-op inside a `data-fin-tests` frame (computed locally — `inTestHarness`
  is declared 1,700 lines below), and the frame tests that need a stored value
  seed it by hand and put back what they found.
- **Tests: 12 `t()` blocks** — five source-pinned, five pure, two frame-driven
  (`figureAt` over the sample's five figure shapes; Pick refusing to open the
  cell editor, `elementFromPoint` on → Field UNDER an open `#rowDialog`, the
  commit read through `finGet()`, Escape leaving the editor up; the dock pad,
  a reload with the dock on read off the head script, and a 375px sheet). All
  twelve proven red against `main`. The existing HELP pin gained a third call
  site, `data-help="(\w+)"`, for a dot written literally in static markup.

## The sign key: a minus the pad hasn't got (2026-09-20)

Charles, from an iPhone, with a screenshot of the split-month editor: **"I can't
add a negative number."** Every money box is `type=text` + `inputmode="decimal"`
(`asMoneyInput`), and iOS's Decimal Pad is ten digits, a point and delete. No
minus. `parseMoney` reads the accounting form `(40)` as −40, and the pad has no
brackets either. **So on a phone there was no way to record an expense** — whose
cells are stored NEGATIVE — in the lens that exists for fixing one row while
standing in a shop.

- **THE ALTERNATIVE WAS DROPPING `inputmode`, AND IT WAS WEIGHED AND TURNED
  DOWN.** That is what `#calcExpr` did the day before for its operators, and it
  is one line. But it costs an extra tap and much smaller keys on EVERY figure
  ever typed on a phone, where a key costs one tap only on the negative ones —
  so the key dominates. Charles picked it. (`numeric` and `tel` have no minus
  either; nothing an `inputmode` can reach both keeps the pad and carries one.)
- **`flipMoney(raw)` is the whole arithmetic, pure and pinned, and IT WORKS ON
  THE BOX'S TEXT rather than on the number in it.** That is the load-bearing
  choice: a box is flipped MID-ENTRY, so re-formatting would rewrite a half-typed
  figure under the reader — press ± after typing `4` and a number-first version
  hands back `-$4.00`, where the next keystroke makes `-$4.000`, which parses as
  −4 and loses the digit. Toggling the sign in front of whatever has been typed
  leaves every other character alone and lets the blur formatter dress it.
  - An EMPTY box takes a bare `-`, so the digits that follow are negative; a box
    holding only `-` gives it back. Neither is a figure (`parseMoney` reads both
    as null), which is what keeps a flip on an empty box from claiming anything.
  - **The accounting form is UNWRAPPED, not prefixed** — `(40)` → `40` — or
    `(40)` and `-(40)` would both read as −40 and the key would look dead.
  - **A minus may sit AFTER the currency symbol.** `fmtMoney` writes it first in
    every currency the app can be set to (checked across seven, all `en-US`), but
    a reader typing over a figure writes `$-40` as readily as `-$40` — and taking
    only a LEADING minus back would hand that box `-$-40`, which `parseMoney`
    reads as nothing and the blur formatter then empties. `LEADING_MINUS` allows
    a run of currency symbols and spaces in front of it: the class fixed, not
    the one sink.
- **`signKeysIn(root)` is the inserter, and a money box is found by SHAPE, not by
  a marker**: `input[type="text"][inputmode="decimal"]` is exactly the set
  `asMoneyInput` makes (a percent or number field is `type=number`), which is the
  same test `cellAddPartBtn` already uses to pick the amounts out of the boxes
  beside them. So nothing has to be marked and a box added later is covered by
  whichever call site draws it. Idempotent, because three of its four callers
  redraw a list that may already be half keyed.
  - **FOUR CALL SITES, each where money boxes are PUT ON SCREEN**: `buildFields`
    (the row editor, parts lists included), `renderPartsList` (a trip line's
    parts, rebuilt whole on every add, settle and delete), `setParts` (a split
    month's amounts) and `openCellEditor` (the three static boxes, and AFTER the
    branch has settled `data-money` on the Amount box).
  - **`buildFields` keys `host`, NEVER `wrap`** — the first cut keyed `wrap`,
    which in a SECTIONED window has walked on to the last section's own grid, so
    the Budget Row editor got a minus under its final heading and nowhere else.
    The call-site test is what caught it and is the guard against a fifth site
    being forgotten: every money box in the cell editor and the row editor must
    have a key beside it.
- **WHETHER A KEY SHOWS IS THE STYLESHEET'S BUSINESS, and that is what keeps the
  JS free of state to sync.** Touch only by CSS rather than by `matchMedia`, so
  `display: none` takes it out of the tab order and the accessibility tree with
  it — and the desktop dialog is what it always was. Measured against the build
  before it: every box, note and dialog on the Budget's cell editors is at the
  SAME PIXEL on a 1280x900 desktop, and on a phone too.
  - **`gap: 0 8px` on `#cellDialog .keyfield` — COLUMN gap only.** A row gap
    would add itself between the label's own bottom margin and the box, which
    moved every box in that dialog down the screen.
  - **`.btn.moneykey`, not `.moneykey`**, for the size: `.btn.small`'s own
    `min-height: var(--chrome-h)` out-specifies a bare class, and the key came up
    34px beside a 40px box.
  - **The key FOLLOWS ITS BOX and lets the container decide where that is** —
    beside it wherever there is a row to sit in, and under it in a flex COLUMN,
    which is the `.field-row` bargain. The cell editor's three boxes sit in plain
    block divs, which have no row to join; `keyfield` gives them one, on touch
    only, with the label held to a line of its own.
- **`:disabled` IS NAMED SEPARATELY FROM `:read-only`, AND THAT IS NOT BELT AND
  BRACES.** `:read-only` matches a disabled input, so one selector READS as
  though it covered both — and it does on a first paint. **But Chromium does not
  invalidate a SIBLING's style for `:read-only` when `disabled` moves**, only for
  `:disabled` itself, so splitting a month left a live-looking key over a box
  that had just been disabled. Measured in the browser, both ways: with
  `:read-only` alone the key computed `inline-flex` after `input.disabled = true`
  and `none` after `input.readOnly = true`. The live test forces the coarse
  declaration on by hand (pointer media cannot be emulated from script — the
  `#syncBtn` trick) and drives the disable/re-enable round trip, so it goes red
  on the version that reads correctly and behaves wrongly.
  Three states are quiet: a DISABLED box (the Amount while a month is split — the
  amounts have their own), a READ-ONLY one (a goal's target while it is tied to
  months of expenses) and `data-money="off"` (the paycheck COUNT, which is not
  money and cannot go negative).
- **THE PRESS MUST NOT TAKE THE FOCUS OUT OF THE BOX**, and the reason is
  specific: a `focus()` back into it would raise the keyboard again, and the
  delegated `SELECT_ON_FOCUS` listener selects a text box's contents on focus —
  so the next digit typed would REPLACE the sign just added. A `pointerdown`
  `preventDefault` holds the focus (the calculator's → Field guard), and the
  handler then focuses the box anyway and puts the caret at the END, which undoes
  the select-all if the guard did not hold.
- **It raises a real `input` event and NEVER a `change`.** `input` runs every
  handler already listening on that box — the split month's running total, the
  reconciliation note, a dialog's `link` — as a keystroke would. A `change` would
  commit in an auto-saving window on every press, and on an empty box seeded with
  a bare `-` that commit CLEARS the figure and the re-prime that follows wipes
  the `-` off the screen. Instead the handler calls `commitRow` itself, the
  `action` button's rule and for its reason (without it the next field finished
  re-primes the form and puts the old sign straight back) — but **only once the
  box holds a READABLE figure**, and only for a box inside `#rowDialog`.
- **Glyph-only and named in words.** `±` is `aria-hidden` like every decorative
  glyph here; the accessible name is `Flip the sign — <field>`, built by
  `moneyBoxName` from the box's `aria-label` or its label's TEXT NODES (a label
  may carry a help dot, and "Amount ⓘ" is not the name of a field). No `title`:
  it is a touch-only control, and a title never appears on a phone.
- **Seven tests** — two pure over `flipMoney`, one source pin on the guard
  selector, and FOUR live: every money box in both editors carries a key, the
  flip driven through the real dialog (value, running total, focus and caret),
  the disabled/read-only/count guard with the coarse declaration forced on, and
  the desktop promise that not one key is painted or in the layout on a fine
  pointer.
  All seven proven red against the build before them, and the guard one proven
  red a second time against this build with `input:disabled + .moneykey` taken
  back out. EXPECTED 1196 → 1203.

## A property that has been sold (2026-11-24)

Charles, with the editor open on a car: *"how do i 'sell' this without deleting
it or staying here forever?"* There was no answer — Delete or leave it counting.

- **`soldOn` (a day) and `soldFor` (a number, optional) on the property row.**
  `propSold(p, month)` is THE question, defined beside `securedTo`; `month`
  absent means now, and a future date is not sold yet. Do not re-derive it.
- **`netWorthParts` filters on it AT THE MONTH IT IS ASKED ABOUT**, so a settled
  month before the sale still counts the row. This is the first thing on a
  property with a month to it — "property has no month" is still true of a
  property that is OWNED, and that sentence above stands for those.
- **A debt secured on a sold property degrades to unsecured**, exactly the
  deleted-property rule (`propIds` is built from the held list). The figure
  moves from the Property tile to Owed; the total does not move. The debts card
  says "on X, sold" because nowhere else explains the move.
- **`soldFor` reaches NO total.** The proceeds are in an account balance.
- **`propertyCard` draws two tables off one stored list and every row keeps its
  STORED index** (`idxOf`) — the editor addresses a property by index, so a row
  numbered by its place in either table opens the wrong property. There is a
  test that clicks the sold row and reads the name.
- **The fold's open state is a page variable (`soldListOpen`), not plan state**:
  the card is redrawn on every save-as-you-go commit and a bare `<details>`
  snapped shut under the row being edited. `toggle` does not bubble — the
  listener is on `document` in the CAPTURE phase.
- **Boundary:** `soldOn` through `stampDay`; `soldFor` is tested with
  `parseFloat` BEFORE `num()`, because `num('junk')` is 0 and "sold for $0.00"
  is a claim nobody made; a price with no day is dropped. The editor refuses a
  price without a day out loud.
- **Excluded from the Close card's property line and from `markChecked`.**
- **SCHEMA 11 and `SHARE_PAYLOAD_V` 7, rewriting nothing** — an older build
  keeps the field (the boundary does not strip a property's unknown keys) but
  counts the car again, and would record a snapshot with it in.
- The sample has one (`hatchback`, sold last November) so the fold is in the demo.

## A debt paid from a budget row (2026-11-24)

Charles: *"can this be tied to a budget line so that it automatically draws
down the debt?"* — then, unprompted: *"a downpayment also shouldn't be included
though that would probably be on the same budget line so some kind of start date
would be needed?"* The answer to the second is that `asOf` already IS one.

- **`l.paidFrom` is a budget category id.** `paidFromWalk(l, pays)` is the walk
  and returns **null for an unlinked debt**, which then goes through `amortize`
  untouched — every debt before today computes exactly what it did.
- **THE WALK STARTS THE MONTH AFTER `asOf`** — the typed payment's own rule, and
  the whole of the down-payment answer. Do not add a start-date field.
- **Where the plan says nothing (`pays` → undefined: a summary year, a month
  past every grid, a row that year lacks) the TYPED payment carries on.** None
  typed, or one under the interest, and the walk stops `open`: payoff unknown,
  balance standing at the last month reached — never zero, never invented.
- **A row month is believed even at 0** (balance grows by the interest). A
  positive cell — a refund — pays nothing and adds nothing.
- **`pays` is PASSED, never fetched inside the maths.** `rowPays(st, all)` reads
  computeAll's cells and turns the expense sign ONCE; `planPays(st)` builds it
  only when some debt is linked, off `C` for the plan on screen and off a fresh
  `computeAll` for any other `st`. `liabilityAt` / `payoffMonth` take it as a
  third / second argument — **a new call site that forgets it silently reads
  the typed payment**, so grep both names when adding one. Today: netWorthParts,
  propertyCard, liabilitiesCard.
- **Still one way.** The budget feeds the debt; nothing here reaches the budget.
- **Boundary:** `ref(l, 'paidFrom')` slugs it like every reference, then
  coerceShape keeps only an `ID_OK` string. It is NOT checked against the rows —
  a row can live in one year and not another, and a dangling name degrades to
  the typed payment on its own.
- **The dropdown is the expense rows of the grid years FROM the month after
  `asOf` ONWARD, A to Z, one entry per id (`paidFromRows`).** Not every year:
  Charles's older years were imported sheet by sheet, so the same bill is a
  different row in each, and "all years" gave him sixty-odd entries with
  Electric three times — none of which the walk could ever read. Same-named
  rows that do both qualify carry the years they run. The linked row is always
  offered wherever it lives. And never "the newest grid": It was, for an afternoon, and
  Charles's Tesla row was missing: the row has `until` December 2032, a stopped
  row is left out of the next year, and his plan runs to 2035. A loan's row is
  by nature one that ENDS, so the newest year is the one place it will not be.
- **The editor refuses a link with no `asOf`** — there is nowhere to count from.
- **SCHEMA 12 and `SHARE_PAYLOAD_V` 8**, rewriting nothing.
- **The sample's estate-car loan is linked to a `Car payment` row** whose $340
  was carved out of Everything else month for month — no sample total moved.

## Looking a property's value up (2026-09-17)

Charles: *"are there any free house and/or car value lookups that we can add to
money map?"* The answer, checked rather than assumed, is **no** — and the feature
is what is left when you accept that, arrived at through two wrong guesses he
caught the same afternoon.

- **THERE IS NO FREE VALUATION API THIS PAGE CAN USE, and the reasons are worth
  keeping so nobody re-researches them.** Zillow retired its public API in
  September 2021; the replacement (Bridge Interactive) is gated behind MLS
  affiliation and **does not expose the Zestimate at all**, so even an approved
  partner cannot get the number. Redfin publishes none. Edmunds closed its in
  2018. KBB, Black Book and J.D. Power are partner agreements. RentCast, Auto.dev
  and Vincario have free tiers and every one wants a **bearer token** — which a
  single-file page on a public origin cannot hold, the rule that keeps
  `PRICE_KEY` out of state and out of this repo. NHTSA's vPIC is free and unkeyed
  and returns **specs, not values**: it can say what a car IS, never what it is
  worth.
- **So the feature is a link OUT and a figure back.** No request, no credential,
  nothing in the CSP, and the value on the row stays one the reader **stated** —
  which is what keeps `netWorthParts`' estimate rule true. The Property tile
  deliberately wears no estimate mark because *"no month makes an estimate of
  them, and marking them would say the reader had guessed at figures they
  typed"*; an automated value would have inverted that sentence exactly.
- **THE APP CANNOT LINK TO A PARTICULAR PROPERTY, AND MUST NOT TRY. It tried
  twice and was wrong twice, both reported by Charles against his own house:**
  - **Redfin** was given `?address=`. The estimator opened with an **empty box**.
    Read off the page afterwards: every search form on that site — the
    estimator's, the header's, the footer's — is `method="post"` with an input
    called `searchInputBox`, and a POST form cannot be prefilled from a query
    string. Re-tested with the site's own parameter name, which it ignores too.
    Its real deep link is `?propertyId=<an id of its own>`.
  - **Zillow** was given `/homes/<hyphen-slug>_rb/`, its SEARCH url, in the hope
    it would redirect to the house. It did not. Its real deep link is
    `/homedetails/<slug>/<a zpid>/`.
  - **Both are internal ids and neither can be derived from an address.** The
    lesson is not "find the right pattern" — there isn't one — it is that
    **both sites answer a wrong parameter with a page that looks perfectly
    normal**, which is how each guess shipped. Do not re-add a parameter to
    `PROPERTY_LOOKUPS` without LOADING the result and checking the box.
- **`PROPERTY_LOOKUPS` is therefore LANDING PAGES ONLY**, and `url()` takes
  nothing. It sits beside `PROPERTY_KINDS`, with a test that the two name the
  same kinds and another that no entry carries a query string or anything the
  reader typed. `other` lists nothing.
- **THE READER SAVES THE LINK INSTEAD** (`PROP_LINK_KEY`, `fin-proplink`), which
  is Charles's own choice between three options once the ids were understood. A
  saved link is exact by construction, needs no guess at a URL shape, and works
  for any site — a car's Blue Book page as readily as a house. **It leads**, with
  the tool pages still behind it: the saved one is the press you came for, the
  landing pages are how you go and find a link in the first place.
  - **THE SCHEME CHECK IS THE LOAD-BEARING LINE, not the length cap.** This
    string is written into an `href`, and `javascript:` in one is script running
    on an origin five apps share. `safePropLink` allows **http and https and
    nothing else**, parsed with `new URL` rather than a regex, because deciding
    what a scheme is with a regex is how that check gets got round. A stored
    address from the previous design is not a URL and is dropped by the same
    line.
  - **The button is named by the link's own HOSTNAME** (`propLinkLabel`,
    `www.` dropped), never by anything typed: a label the reader wrote could say
    Zillow over a link to anywhere at all.
  - **`fin-propaddr` is removed on load**, beside its own constant — the
    `fin-avkey` pattern. The field is gone, so the data should not sit on a
    shared origin waiting for it.
- **IT IS NOT ON THE ROW, and `coerceShape` is why that had to be deliberate.**
  It does not strip unknown keys off a property, so a field put there would ride
  into Firestore, every backup and every share link with nothing refusing it. The
  property `save` already rebuilt its row from an explicit literal, so the guard
  is structural rather than a check — and there is a test that the literal never
  grows the key, and another that pastes a link through the real dialog and then
  greps the whole state for it.
- **It is a `password` FIELD, and that is what makes local-only cost nothing.**
  Charles asked for it directly: *"treat the address field like a password,
  similar to the twelve data key, so it can be saved to icloud keychain."*
  Everything that type needs already existed.
  - **`account` MUST BE PER PROPERTY.** A keychain entry is keyed by origin plus
    username, so one shared username means the second property's link
    **overwrites the first's**. Built from the **id**, not the name, because a
    rename must not orphan what the manager already holds.
  - **Offered only on a property that EXISTS** — the `until` rule in the budget
    row, for a sharper reason: the entry is filed under the id, and a property
    being created has not got one. Offered on EVERY kind, unlike the address it
    replaced — nothing about a saved URL is particular to a house.
  - **The save prompt does fire in an auto-saving window.** `rowSaveBtn` is
    `type="submit"` and is only RELABELLED to "Done", so pressing it still runs
    `rowForm.onsubmit`, which is the event a manager watches.
  - **The keychain entry is filed against the SHARED ORIGIN**, so it is offered
    on Sprint Velocity and Flow Metrics too. That is the exposure the Twelve Data
    key already accepts and autofill needs a deliberate press — but a URL naming
    where somebody lives is more personal than a read-only quota-limited key, so
    it is recorded as a decision taken knowingly rather than one inherited.
- **KEYS ARE VALIDATED AGAINST `ID_OK`, NEVER RE-SLUGGED.** The instinct is to
  run them through `slugJs` so they follow a repaired id. But `mintIds` leaves a
  property id that passes `ID_OK` **completely alone** and only mints one that
  fails it — and `ID_OK` admits capitals and underscores where `slugJs` does not.
  `Home` slugs to `home` and `My_House` to `my-house`, so re-slugging would have
  silently detached the link from every property whose id carries either. A
  reminted id (only ever a malformed one) orphans its link, which is the safe
  direction. Pinned by a test that reads `Home` and `My_House` back unchanged.
- **`opens` is a sibling of `action` in `buildFields`, not a use of it, and the
  difference is the ELEMENT.** `action` is a `<button>` because it works on the
  form; a control that NAVIGATES has to be an `<a>`, or it is a button lying
  about what it does to everything reading the page by role. `rel="noreferrer"`
  as well as `noopener`. The links are built by `setOpensLinks` from the
  section's own `link`, never in `buildFields`, because how many there are
  depends on the kind and on whether a link is saved.
- **`fin-proplink` is in the delete-all list AND named in what that dialog
  says.** "Every holding and table in this browser is gone" cannot leave a URL
  naming where somebody lives on a shared origin.
- **Two traps the suite hit, both worth knowing:**
  - **`</script>` inside a JS string ends the HTML script element**, whatever the
    JavaScript thinks it is inside. A `data:text/html,<script>…` payload in the
    scheme-refusal test killed the entire suite — 0 rows, "Loading app…", one
    `SyntaxError`. The payload is an `<img onerror>` now; the SCHEME is what is
    on trial, not the tag. This is the source trap this file already warns about,
    met from a new direction.
  - **The harness frame shares localhost's localStorage**, so a browser used to
    try this by hand already has a value saved against that property. The first
    version of the typing test compared the links against what the box OPENED
    holding and went red for a reason that had nothing to do with the code. It
    sets the box and reads the links instead.

## Fixes From the 2026-09-15 Review

A full review of everything since the 2026-09-07 audit (the calculator, trip
parts and notes, the engine's new figures, the one-line chrome), by four
auditors driving the app headless, each finding re-read in source before it
was accepted. Charles asked for every finding fixed. Same routine: one commit
per finding, its test written first and proven red against the pre-fix page
(the whole `git archive HEAD`, with the new `tests.html` over it, on a second
port), README and this file in the commit. The tests are the group "Fixes
from the 2026-09-15 review" at the foot of `tests.html`.

- **Pick and Add Selected took years and dates as figures.** See the KIND
  bullet under The Calculator: `figureAt` now refuses them, as `numbersIn`
  always did, keeping a share count its column names.
- **The waiting line never settled a period in this month.** When the oldest
  unpaid period was the current, not-yet-entered month, `openCellEditor`
  preset "my estimate" (`future`), and `outstandingDues` counts only `actual`
  as paid — the bill was recorded, "1 period still unpaid" stayed, and every
  press reopened the same cell. A future month whose `dueOn` deadline is
  before today now opens as `actual`, over a stored `manual` estimate too;
  a stored `auto` or `actual` keeps its kind. The rule is in the editor, not
  the line, so a press on any bill gone past its date behaves the same way.
- **→ Field said "sent" into a box nobody could see.** `fieldTarget` checked
  connected, writable and outside `#calcWin`, never shown: a cell's Amount in
  a closed editor, or a field a `showIf` had hidden, took the figure and
  toasted "sent to Amount" while nothing was stored. It now also needs
  `getClientRects().length` — no box on the page, no target.
- **The pace check dated a goal off the wrong grid.** With a live grid past
  December AND the next year built, `goalPace`'s walk (and `goalChartPoints`)
  read the overlapping months from the older grid's projection tail first —
  `yearOfMonth` reads them from their own year everywhere else. Both now skip a
  month `ownedElsewhere(computed, keys, key, m)` says a walked year holds. Only
  an import or restore makes a grid over 12 months, so it had never shown on a
  plan the app built itself.
- **A floating calculator ran off short windows.** `top` was `tabs-top + 16px`
  and `max-height` `100vh − 32px`, so at 1280x450 or a phone on its side
  (812x375, which floats by design) the button row ended below the screen, and
  `clampCalc` does nothing for a window that was never dragged. The cap now
  starts at the window's own top — `tabs-top + 16px`, or `--calc-y` under
  `.placed` — with a 120px floor, and `#calcWin` is `overflow-y: auto` so a
  Tab onto a button the height could not fit scrolls it into view. The dock
  (`max-height: none`) and the sheet (its own `60vh`) outrank both rules.
- **On a phone the strip squeezed the chosen chip out of sight.** Once the
  strip became one line (`252cebb`) the rail took what was left: 50px against
  a 73px year chip at 320px, and 0px with "This year"/"This month" showing —
  at 375px on touch too (13px of the month), with the page scrolling sideways.
  At `max-width: 430px` the switch segments, chips, nav and arrows take tighter
  padding and the way back shows its `.now-short` "Now" (both spans are in the
  markup; `display: none` keeps the hidden one out of the name). Under 360px
  `#yearNow`/`#monthNow` hide — switch + two 40px arrows + one chip is the
  whole line. Budget at 360px touch, wandered off: about 82px of rail for a
  75px month chip. The test injects the coarse-pointer arrow rule, which a
  frame cannot emulate.
- **Find missed a giving-fund holding's note.** `searchPlan` walked
  `side.portfolios` and `side.retirementAccounts`; `side.daf` — the third
  holdings table, with the same note and dot since `4a5d29f` — was in neither.
  It opens the Giving tab.
- **A split line whose parts cancelled hid their figures.** `tripCard`'s
  `hasPaid`/`hasCredits`/`hasDue` asked only the lines' own sums, so parts of
  +$100 and −$100 summed to nothing, the column went and both part rows drew
  blank. `anyFig(k)` asks the parts as well — the merchant column already did.
- **"↩ Back to one line" dropped every part's merchant and note unasked.** The
  toggle predates part notes, and one press committed the loss (⌘Z restored
  it). It now `confirm()`s when there is more than one part or any part has a
  note or merchant; a split of one that only repeats its line goes quietly.
- **The calculator's ✕ dropped the focus inside an editor.** It focused
  `#calcBtn`, inert under a modal, so the focus fell to `<body>`; Escape already
  sent it into the dialog. Both call `calcFocusHome()` now.
- **Pick ignored Enter on a table row.** Its keydown route matched `.mrow`
  only, so a Tab-focused `tr.editrow` opened its editor with Pick on. A focused
  row in `#views`/`#chartMaxi` now puts every `figureAt` of `cells.slice(1)` on
  the tape (the name column out, as a drag leaves it).
- **At 320px four tabs scrolled sideways.** `.cards2`'s `minmax(340px, 1fr)`
  column was wider than a 320px screen's 288px of content (Goals, Investments,
  Retirement, Compensation), which had quietly undone the 2026-09-05 "no
  horizontal scroll at 320px" pass. The floor is `min(100%, 340px)` — the order the tile-row test reads.
- **A year average of a tiny negative read "-$0.00/mo".** `round2` returns
  -0 and `fmtMoney(-0)` keeps the sign; `avgTipLine` passes `|| 0`. Left alone
  on purpose: `round2`'s half-cent tie-break for negatives, which the engine's
  match against the spreadsheet rests on.
- **Find listed a split of one twice.** A lone part repeating its line is not
  drawn on the card, but `searchPlan` walked it; it now applies the card's own
  test (`lone.label/merchant/note` differing from the line) before the parts.
- **The share window's notes box undersold itself.** It read "notes on months,
  rows, goals and trips" while `stripNotes` has also governed holding notes and
  part notes since they shipped; the words now name both.
- **privacy.html did not list merchant names.** "What Money Map Stores"
  now says who each trip line and its parts was paid to.
- **Absurd figures drew as "$∞".** `calcEval` refused only non-finite values,
  and the handler's six-place rounding overflows past ~1e302; it now refuses
  |value| ≥ 1e15. `tripPart`'s `fig` and `coerceShape`'s new `tripFig` drop a
  trip figure of |v| ≥ 1e12 to 0 (a trillion-dollar holiday line is a crafted
  file, not a plan). `num` itself is untouched — it serves fields that are not
  money.
- **Left as it is, deliberately: a merchant in the sample plan.** The review
  noted the demo never shows the Merchant column. But `sampleState` leaves
  merchants out on purpose, and the suite pins it from both sides: the
  split-line test drives the current year's card and asserts no Merchant
  column before it types one, and it asserts the other card does not gain one.
  A merchant on either card breaks one of those claims, so this stays a
  question for Charles — the sample-data rule against the demo's own lesson
  that a column of nothing is left out.

## Fixes From the 2026-09-17 Review

A review of the whole app on the evening of 2026-09-17, after the month-end
closes, the shared price bar, the property link and the pay schedule landed:
four auditors (new features, the engine's figures, the data boundaries, the
UI driven headless), each finding re-read in source before it was accepted.
Charles asked for every bug fixed. Same routine as the 2026-09-15 review: one
commit per finding, its test written first and proven red against `main`'s
`index.html` (served with the new `tests.html` over it), README and this file
in the commit. The tests are the group "Fixes from the 2026-09-17 review" at
the foot of `tests.html`.

- **A transfer estimate into a closed account debited the hub and credited
  nothing.** The balance step only credits accounts RUNNING that month (begun,
  not past `until`), but the hub side of a transfer — and the money-in side of
  a pass-through — had no such check, so once the far account closed the
  rule's estimate kept coming off the hub every month and landed nowhere. The
  sweep step already refused both ends. `targetRunning(st, yr, cat, m, hubId)`
  now sits beside `paysIn` at estimate time: for a transfer or pass-through row
  whose target is closed or has not yet begun, the estimate is `missing`. A
  TYPED figure is untouched — it wins above that line, as everywhere. A target
  the plan no longer has keeps the old behaviour (an ordinary hub row).
- **A pinned year's Paychecks row was recounted from today's schedule.**
  `resolvePaychecks` consulted the schedule for every grid year, and
  `clearScheduleMatches` deleted typed counts in pinned years too — so setting
  the schedule retired a frozen 2026's typed counts, and moving the anchor a
  week later rewrote its Paychecks row beside income cells stated with the old
  count. Three changes: `gridToPinned` stamps the RESOLVED count into
  `paychecks` for every month the year shows (source `'pinned'`, tip "Frozen
  with the year") and puts the typed map into `pinnedFrom.paychecks`, which
  `pinnedToLive` restores (falling back to the year's own map for a year frozen
  before the stamp existed); `computeYearWith` hands a pinned year no schedule;
  `clearScheduleMatches` skips `model === 'pinned'`. `coerceShape` guards
  `pinnedFrom.paychecks` like the year's own map.
- **`avglastyear` could not see estimates inside its own grid.** The rule
  reads last year's months from the prior grid's COMPUTED cells, autos
  included, but from this grid's STORED cells when the grid is long enough to
  hold last year itself — and an auto never lives in `yr.cells`. So the
  2026-09-17 estimate fallback worked across a grid boundary and not inside a
  long grid: an import-shaped 24-month 2030 left the row blank for all of 2031
  while a separate 2031 year filled in. Both branches read resolved cells now
  (`ctx.resolved` in-grid — last year's months are all behind `m`, so they are
  already there).
- **The waiting line took the engine's estimate for a recorded figure.**
  `outstandingDues` read `recent` — the stand-in for a period with nothing
  recorded — from the back of the month list with no kind check and no date
  filter, so with February missing and April holding an `auto`, "what it last
  came to" was next month's projection; and an unpaid current month holding an
  `auto` was summed with `estimated: false`, the line's plain figure a guess.
  `recent` now skips `auto` cells, and an `auto` in the sum sets `estimated`.
- **A figure that rounded to nothing printed "-$0.00".** `round2` returns -0
  for a tiny negative (its tie-break is pinned and stays), and three sinks
  showed it: the money box on blur (`parseMoney`), the grid tooltip
  (`cellTip`) and any `auto` estimate the engine minted from cents that cancel
  (an `avg` of ±$0.01, a dividend on a slightly negative balance). All three
  fold it with `|| 0` — the 2026-09-15 `avgTipLine` fix, applied where the
  reviewers found the rest of it.
- **`parseBrackets` refused a real IRS schedule at its first line.** "Not over
  $11,600 … 10%" matched the floor-word test (`\bover\b`), so a one-number line
  became the open band and the whole table was refused as running past its top
  band — with a message pointing at the wrong mistake. The `not over` phrase
  is stripped before the floor words are looked for; "Over $100,525" alone is
  still the top band.
- **Rolling over a grid that stopped before December opened every account at
  $0.** `rolloverYear` seeded from `balances[id|YYYY-12]`; a six-month imported
  grid has no December, so `seeds` was empty and `priorOf` fell to 0. It reads
  the source grid's last month of its own now — December for every grid the
  app builds. Import-shape only (`startFresh` and the rollover build Jan–Dec),
  like `monthlySpend`'s `/ 12`, which is pinned as the design and was left.
- **Closes were fetched for the giving fund, which Net Worth never prices.**
  `closesWanted` walked `allTickers()` — every list, `side.daf` included — while
  `netWorthParts` prices portfolios and retirement accounts only. It spent the
  allowance (and the 8-a-minute window) on figures no tile draws, and
  `closeFoot`'s `pending` counted them, so a tile could read "looking up…" for
  a ticker it would never use. `worthTickers(st)` is the list now, over the
  state handed in rather than the global, so the function is pure over its
  arguments and the suite can build the plan it tests.
- **A "no close" was remembered for ever, and synced.** Any determinate no (a
  404, a 200 with `values: []`) became `{ noClose: true }` in `state.closes`,
  which `coerceCloses` keeps and `closesWanted` never re-asked — one hiccup and
  that month was priced at today's price on every device permanently, the foot
  reading "at today's prices" with no hint of a failed lookup. The quote side
  had always retried after `NO_QUOTE_TTL_MS` (a day); `closesWanted` now treats
  a `noClose` older than that as absent (an optional `now` keeps it pure).
- **A close fetched by a run that lost the token was thrown away.**
  `refreshMonthCloses` returned before saving `found` when `refreshPrices` had
  started meanwhile, but `onAnswer` had already put those tickers in
  `closeAutoTried` — fetched, discarded, not asked again that page load.
  `saveCloses(found)` runs on that exit too; only the render and cool-off
  belong to the current run.
- **Left as it is, deliberately: a year KEY is kept verbatim.** The boundary
  reviewer noted `coerceShape` never shape-checks `Object.keys(d.years)`, so a
  backup's `years.abcd` survives as a nonsense year. Two tests pin the keeping
  on purpose ("kept verbatim as a key"; a key of `(` still gathers notes) —
  every render of the key is escaped and that is the recorded safety. Not
  changed.
- **A quote could be a negative price.** `classifyQuote` accepted any finite
  `close` where `classifyClose` required `> 0`; a supplier answer of `"-5"`
  valued a holding at minus $42,250. The classifier now requires a positive
  price; `coerceQuotes` refuses a negative one and keeps a stored 0, which a
  test pins as a real statement.
- **Saving a cell dropped the keyboard focus to `<body>`.** `cellForm.onsubmit`
  ran `save(); render(); refocusGridCell()` BEFORE `method="dialog"` closed the
  window, so the page was still inert, `td.focus()` was refused, and the
  browser's own focus return aimed at a cell the render had destroyed. Revert
  and Clear closed first and were fine; Save now does the same
  (`cellDialog.close()` first — the form's own close is then a no-op).
- **"Looking up Aug 2026's closes…" for ever.** A quiet quote refresh that
  failed (a 500, a rejected key) leaves `priceCoolOffUntil` set, and
  `refreshMonthCloses` returned into it with nothing tried and nothing
  scheduled — `closesWanted` still wanted the tickers, `closeFoot` read that
  as pending, and nothing was ever going to ask. `retryClosesAfterCoolOff()`
  (one re-armed timer; renders only while the settled view is up) is armed on
  that exit as well as on the throttled one. A rejected key then resolves the
  way it always did inside a close run: tried, "at today's prices".
- **The Paychecks dialog contradicted its own cell.** Its context sentence
  was "Estimated from Jan 25 — …" for every untyped month, while the cell's
  hover read `PAYCHECK_SOURCE_TIP` — "From your pay schedule" or "assumed".
  The dialog reads `C[y].paycheckSource[m]` now and has a sentence for each.
- **The Share window scrolled sideways at 320px.** `select#shareYears`'s
  intrinsic width (its longest option) is wider than the fieldset's content box,
  and the UA's `min-inline-size: min-content` on `fieldset` let it push the
  panel out. `fieldset, .formpanel { min-inline-size: 0 }` plus `#shareYears
  { max-width: 100% }` — the rule Sprint Velocity took on 2026-09-15.
- **A value page link that was not a web link vanished silently.**
  `safePropLink` returns `''` for anything but an http(s) URL — a bare
  `www.zillow.com/…` included, which a test pins on purpose — and `setPropLink`
  deleted the saved link on `''` while `reprimeRow` refilled the box empty; no
  toast. `setPropLink` now returns the row editor's own refusal sentence for a
  non-empty paste it cannot take ("isn't a web link — it needs to start with
  https://") and leaves the saved link alone; the property `save` returns it
  and the box shows what is still saved. An empty box still clears it. The
  allow-list itself is unchanged.
- **Done on a saves-as-you-go editor dropped the focus once every box had
  committed.** The `close` handler returned at `!rowMoved(ctx)`, and the only
  caller of `refocusEditRow` was `commitRow(ctx, true)` — reached only when the
  last box was still uncommitted. After a `change` had committed, the render
  had rebuilt the row the window opened from, so the browser's own return
  landed on `<body>`. `commitRow` marks `ctx.committed` (not `banked` — the
  harness stubs `save()`, and a commit redraws the row whether or not an undo
  step was spent) and that exit hands the focus back; a window opened only to
  read still leaves the native return alone.

- **Clearing the payday date silently switched the schedule off.** The
  Preferences save had a sentence for a cadence chosen without a date, but
  none for the date being emptied afterwards — `payScheduleOf` went null and
  every untyped Paychecks cell fell back to last year with no word. A third
  branch says "Payday date cleared — …". Unticking *Paychecks vary by month*
  stays silent: that hides the row on purpose.

## Two Open Copies No Longer Overwrite Each Other (2026-09-18)

Ported from Sprint Predictability, which fixed it the same day. **`save()` writes
the WHOLE in-memory plan, nearly every press saves (a tab click — `ui` lives in
`state`), and nothing listened for the other window.** With the app open twice
— two tabs, or Chrome's installed window plus a tab — the copy that had not been
reloaded wrote its stale plan over the other's work on its next press: add a
goal in B, click a tab in A, reload B, goal gone, no word from either.
Reproduced headless before anything was changed (two pages, one Playwright
context). **Signed in it was worse, and the reason is worth keeping:** `localTs()`
reads `fin-updated` out of the SHARED storage, so when another device's change
arrives, the first window to get the snapshot adopts it and stamps the key — and
the second window's `r.updatedAt > localTs()` is then false, so it never adopts.
It sat stale until its next press pushed the old plan to the cloud under a newer
timestamp, over the phone's work too.

**This was not a paste job.** Sprint Predictability compares BYTES
(`getItem() !== storedRaw`); it has no sync and no second writer. Here three
things rewrite `fin-state` without changing the plan, and a byte comparison
would call each of them another copy's newer work — re-drawing the window under
the reader, or worse, refusing their next save and discarding a real edit to
protect nothing:

1. the other window switching tab/year/month or folding a box (`ui`);
2. a price lookup that learned only cache entries (`quotes`, `closes`);
3. `finAdopt` in the other window writing back the plan THIS window pushed —
   other key order, other `ui`, defaults merged in.

### The pieces (all beside `save()`, all function declarations)

- **`let storedRaw`** — the `fin-state` string this copy last READ (`load()`) or
  WROTE. In memory only: **nothing new is stored**, no schema change, nothing in
  the share payload, CSP and privacy policy untouched.
- **`planKeyOf(raw)`** — what PLAN a stored string holds, as one comparable
  string, or `null` for "no plan there" (absent, not JSON, not an object,
  anything that throws on the way). The road is boot's:
  `migrate(coerceShape(safeParse(raw)))` → `planFrom()` (the blankState merge,
  now ONE function that `load()` uses too, so the guard can never disagree with
  boot about what a copy boots into) → **`coreOf()`**, which is already the one
  definition of "the plan minus `ui`, `quotes`, `closes`" → keys SORTED. A newer
  schema is read BEFORE `coerceShape` can strip it and returns `'newer:N'`,
  which equals nothing.
- **`otherCopyIn(there, mine)`** — pure, pinned. Same bytes → no (nothing
  parsed; the path every ordinary save takes). `planKeyOf(there) === null` → no.
  Otherwise the two keys are compared. This window's key is memoised on
  `otherCopyIn.memo`, since `mine` only moves when this window reads or writes.
- **`adoptOtherCopy(lostChange)`** — the one adoption, two callers.
- **`claimStorage()`** — `storedRaw = readStored()`, for the two deliberate
  whole-plan replacements.

### The choices, and why

- **Both sides are compared FROM STRINGS, never from this window's live `state`,
  and with sorted keys. Measured, not supposed:** the state *Load Sample Data*
  holds in memory (`migrate(coerceShape(sampleState()))`, no merge) and the state
  a reload makes of what it stored differ — `settings` comes back in
  `blankState()`'s key order with a default filled in. `coreOf(state)` against
  `coreOf(parsed storage)` called those two plans, 16 characters apart, so the
  first tab press in a second window would have been "another copy's work". Going
  through the same function from both strings needs only that the boundary is
  deterministic and idempotent on its own output, which it is (checked on the
  sample; a test pins the as-loaded/as-rebooted pair). This is also why the guard
  does NOT reuse `undoCore` for the comparison, tempting as it is.
- **Key ORDER is therefore not a change.** Nothing in the app reads meaning from
  insertion order across a reload (years and cells are keyed and sorted on
  read). If that ever stops being true, `planKeyOf` is the place that must know.
- **Absent or unreadable storage is NOT adopted — the write goes ahead.** Sprint
  Predictability adopts whatever `load()` makes of it, i.e. a blank board. Here
  that is the one outcome that loses everything: storage cleared under an open
  window (site data, a private window) holds no other copy's work to protect,
  and this window may hold the only copy of the plan left.
- **The other window's Delete-all IS adopted** (it writes a `newPlanState()`, a
  readable plan that differs) without asking. The sync listener asks other
  DEVICES before they follow; two windows of one browser share the storage that
  was just emptied, so a reload would show the same thing.
- **This window keeps its own `ui`** through an adoption (`next.ui = mine`) —
  taking the other's would throw the reader onto the other window's tab, year and
  month. Every `ui` reader already clamps a year/month the plan no longer holds.
  The cost, accepted: `ui.tabOrder` and `ui.collapsed` are per-window while two
  are open, and the last window to save decides what a reload sees.
- **What was lost is ASKED, not assumed:** `save()` passes
  `coreOf(state) !== undoCore`. The commonest press in a stale window is a tab,
  which changes only `ui`, which this window keeps — so it loses nothing and gets
  the "Updated — …" line. "Your last change here was not saved — make it again"
  is kept for a press that changed a figure. (A quiet price refresh whose save is
  refused is also "nothing lost": the cache it learned goes, and is re-fetched.)
- **The lost-change toast HOLDS every other toast for the rest of the task**
  (`writeRefused`, 2026-09-23 — the Flow Metrics / Sprint Velocity flag). There
  is one toast, and most callers raise their own right after `save()`
  ("Deleted", "Put back the way it was", "2026 imported") — which would replace
  it in the same breath with a claim that is no longer true. Until 2026-09-23 it
  was raised TWICE instead, now and on a `setTimeout(0)`: the final text was
  right, but the false line had already been written into the `aria-live`
  toast and announced. The flag is set by `adoptOtherCopy(true)` only, lifted in
  a MICROTASK (a timer is throttled in a background tab), and cleared first by
  the adoption's own toast so the warning is never the one held back. Declared
  beside `storedRaw`, above `let state = load()`. A test that drives two
  refusals must `await` between them — in the app every press is its own task.
- **The undo ring starts over on adoption**, `finAdopt`'s rule for `finAdopt`'s
  reason: every snapshot predates the other copy's work, so one ⌘Z would write
  the old plan over it under a newer timestamp — this same bug, by hand.
  `undoSnapshot`/`undoCore` are reset through `coreOf()` (the 2026-09-01 lesson).
- **The guard sits ABOVE the undo bookkeeping in `save()`**, so a save that did
  not happen banks nothing, and returns `false` — `commitRow`'s "banked no step".
- **The marker is read BACK after the write, whether or not it took** — a
  browser that accepts a write and keeps nothing must not later look like another
  window having emptied it; after a refused (quota) write, what is there is still
  the last thing this copy saw.
- **Every writer of `fin-state` keeps the marker true** (there are three
  `setItem(STORAGE_KEY` sites and no `removeItem`; a test counts them):
  `save()`; `finAdopt`'s normal branch (`storedRaw = readStored()` after its
  write — or the next press would "adopt" this window's own write and lose
  itself); and `finAdopt`'s newer-build branch, which **deliberately does NOT**
  move it — that page has halted holding an older plan and must never write.
- **Restore and Delete-all call `claimStorage()` first.** Both replace the whole
  plan behind a confirm that says so; adopting the other copy instead would
  answer "delete everything" with "here is your plan back" under a toast saying
  it was deleted. *Load Sample Data* and *Start Fresh* do NOT claim: a stale
  welcome screen must not flatten a plan made in the other window.
- **The newer-build halt is boot's, because the reader is boot's:**
  `adoptOtherCopy` calls `load()`, so an other-window copy from a newer build
  halts exactly as at boot. **`haltForNewerData` now also sets `viewOnly`** (it
  only set `window.finViewOnly`, which `save()` does not read). At boot the throw
  stops everything; mid-session it ends ONE handler, and the next press came
  back through `save()`, found the newer plan again and drew a second card.
  Dialogs are closed BEFORE `load()` for a second reason: a modal is in the top
  layer, above the halt card.
  **A caller that wraps `save()` in its own try must hand the halt back**
  (2026-09-23, from Flow Metrics `5312018`). Here `save()` has no try of its own
  — but the grid CSV import saves inside its FileReader's try, and that catch took
  the halt's throw for a broken file: "That file could not be read as a CSV", in
  the top-layer toast OVER the halt card. It now rethrows when `viewOnly` is set.
  Found by walking the AST for every call to `save()` or to a function that
  (transitively) calls it, inside a `try` block: three hits — the CSV import;
  Restore, which `claimStorage()`s first so never adopts; and `openSharedView`'s
  `render()`, under `viewOnly`, where `save()` is a no-op. Re-run that walk
  (acorn + acorn-walk, not grep) before adding a `save()` inside a try.
- **A caller that goes on to CLAIM success checks the adoption itself** — the
  `state !== planWas` test `commitRow` already made, because `save()` returning
  `false` also means "banked no undo step". The CSV import does it too
  (2026-09-23): a refused import returns before `render()`, its toast and closing
  Back Up, so the same file can be imported again onto the plan now showing.
  Nothing in this app empties a paste box after a save (there are none; the file
  pickers' `value = ''` loses nothing). EXPECTED 1231 → 1238 (the floor had been
  left 4 under the real count; exact again).

### The idle half

`if (window.top === window.self) addEventListener('storage', …)`: only
`e.key === STORAGE_KEY` (or `null`, which is `clear()`); not `viewOnly`; **not
while a `dialog[open]` exists** (an open editor is a draft — `save()` settles it
on the next write); only when `otherCopyIn()` says the PLAN differs — and when it
does not, the marker still moves to the bytes just read, so this window's next
save stays on the byte-for-byte path. **Top-level only** because the suite's
frames share this origin's storage with tests that plant fixtures in it (the
rule the service-worker block keeps). **Never `save()` and never `cloudPush()`
from the listener or from `adoptOtherCopy`** — Golf Handicap's recorded rule: the
writing copy already pushed, the event fires only in OTHER windows, so nothing
loops unless a write is answered with a write. A test strips the comments out of
both bodies and fails on either call.

### An adoption while a window is open (only `save()` can cause one)

**The row editor's context is ended (`rowCtx = null`) and then EVERY dialog is
closed, before anything is rendered** — except `syncChoiceDialog`.

- Leaving the row editor open is not safe in any form: it finds its record by
  POSITION (`ds.idx`), so over the adopted plan its next commit writes this form
  into whatever row now sits at that index — the hazard Delete and the move
  buttons already clear `rowCtx` for, and `reprimeRow` already ends the window
  for. Re-priming the boxes from the adopted plan has the same identity problem.
- `rowCtx = null` comes BEFORE `close()` because `close` arrives as a queued
  task whose handler commits the context it finds (`if (rowDialog.open) return;`
  guards the opposite race). With none, the late task does nothing — the test
  dispatches that `close` by hand and reads storage byte for byte.
- `commitRow` stops after `save()` if `state` is no longer the object it was
  (`if (state !== planWas) return;`): everything below it would re-prime from, or
  toast about, a row of a plan that is gone. `const planWas` sits ABOVE
  `const wasUndoing` because a source pin requires
  `if (ctx.banked) undoing = true;` and `const banked = save();` to be adjacent.
- The cell editor already closes itself before `save()` (2026-09-17) and its own
  `refocusGridCell()` then lands on the same coordinates of the adopted plan.
- **Focus** (the 2026-09-17 rule — close first, then hand back): after the
  render, `refocusEditRow(ctx)` (a focus, never a write), else the selected tab,
  else `<main>`. The native return aims at a node `render()` destroyed.
- **`syncChoiceDialog` is left alone**: it is a promise `startSync()` awaits and
  closing it unanswered would leave sync never starting. Being modal, only a
  timer's save (a quiet price refresh) could adopt under it; both of its answers
  are still right afterwards.
- What the reader sees, from the two-page run: the editor closes, the page shows
  the other window's plan, focus is on the row the editor came from, Undo is
  gone, and the toast says the change was not saved. Making it again works.

### Tests, and what cannot be one

Group **"Two open copies of the app"**, five tests, each red on the unfixed app.
They boot their OWN frames with the REAL `save()` (every other frame stubs it;
a function declaration's global cannot be deleted to get it back) and play
window B by writing `fin-state` from the test page. **`tcSnapshot()`/`tcPutBack()`
save and restore every key on the origin**, not just the two `save()` writes.
The same-plan test would be GREEN on the old app if it only drove `save()` (the
old app always wrote), so its red is the pure `otherCopyIn()` half. The listener
is pinned as SOURCE — it cannot run in a frame by design — and was proven with
two real pages: `mm-scripts/twotabs.mjs`, `editor.mjs`, `uionly.mjs` in the
session scratchpad (server-free Playwright, fresh context, everything off-origin
aborted). Before: A's tab press took stored goals 5 → 4. After: idle A shows 5
and toasts "Updated", the tab press writes nothing over it, B's tab presses
cause 0 re-renders in A.

### Known, and left

- A same-plan write from this window replaces the OTHER window's `quotes` /
  `closes` with its own. Both are caches; the cost is a re-fetch, the tolerance
  undo already records.
- `finAdopt` itself still adopted under an open row editor without closing it
  (the `ds.idx` hazard above, from another DEVICE's change) and its mid-session
  halt can sit under an open modal. Not touched in that commit — the first is
  fixed in *Sync Adoption Follow-Ups* below, where the window step became one
  function (`endStaleWindows()`) and the list of WHICH windows close replaced
  "every dialog".
- Sprint Predictability's note names Flow Metrics and Golf Handicap as saving the
  same way. Not looked at from here.

## Sync Adoption Follow-Ups (2026-09-18)

Three things the two-copies work noticed and left, each its own commit, each
demonstrated headless before it was changed where that was possible.

### 1. A change from another device closes the windows filled from the old plan

**The fault, driven through the real `finAdopt` in a fresh page:** editor open
on goal 0 (the emergency fund); the phone deletes that goal; the listener adopts;
the editor stays up showing the old row; the next box finished in it writes the
WHOLE form into position 0 — and "Roof replacement" became a second emergency
fund, target and all, in memory and in storage, with a toast that said only
"Synced from another device". The row editor finds its record by POSITION
(`ds.idx`); `adoptOtherCopy` already ended it for that reason, `finAdopt` did not.

- **One function, two callers: `endStaleWindows()`** — look at the draft, end
  `rowCtx`, close the listed windows, return `{ ctx, closed, said }` — and
  **`settleWindowsAfterAdopt(ended)`** once the adopted plan is drawn (bring the
  windows that stayed up to date, then land the focus). Both adoptions call
  both. `rowCtx = null` stays BEFORE `close()` (the queued `close` task).
- **Which windows close is decided per window, by what it holds** — a Help
  window shutting because the phone synced would be a fault of its own:

  | Window | On an adoption | Why |
  |---|---|---|
  | `rowDialog` (every row editor, Preferences too) | closed | positional record → wrong-row write; re-priming has the same identity problem |
  | `cellDialog` | closed | keyed by id+month, but Save writes what the boxes HOLD: opened on $120, the phone makes it $150, Save with nothing typed puts $120 back; a deleted year throws |
  | `clearDialog` | closed | quotes how many years/goals will be deleted, counted from the old plan — a destructive confirm must not be agreed on a stale count |
  | `compareDialog` | closed | writes nothing, but it is a table headed "This Plan" and this plan just changed; the file is gone so it cannot be redrawn |
  | `helpDialog` | left | static words (stacked on a row editor, the editor still closes beneath it) |
  | `searchDialog` | left, `renderSearchResults()` re-run | the query is the reader's; only the hits were the old plan's |
  | `shareDialog` | left, `refreshShareLink()` re-run | the box held a finished link to the OLD figures and Copy would have handed it out |
  | `dataDialog` | left | buttons only; each reads the plan when pressed |
  | `syncChoiceDialog` | left, always | a promise `startSync()` awaits |

  **A new `<dialog>` needs a row here and a line in `endStaleWindows()`.** The
  default for an unlisted one is to stay open, so the rule for listing is:
  anything whose boxes or figures came out of the plan closes unless it can be
  redrawn. The list lives INSIDE the function, not in a top-level const (the
  boot-time dead zone).
- **`adoptOtherCopy` no longer closes every other window before `load()`.** It
  did, for the newer-build card's sake (a modal is above it); item 2 moved that
  duty into the halt itself, so Help and Find survive an ordinary adoption from
  another tab exactly as they do one from another device.
- **What the reader is told is exactly what is true, so the draft is read BEFORE
  anything closes.** A row editor saves each box as it is finished, so usually
  nothing is pending: `rowMoved(ctx)` is how the one box still under the cursor
  (or a whole new, unsaved row) is known about. Sentences, all prefixed "The
  window you had open was closed, because the plan under it changed.":
  auto editor, nothing pending → "Nothing in it was waiting to be saved.";
  auto editor, pending → "What you were still typing in it was not saved — make
  that change again."; a row being added → "The row you were adding was not
  saved — add it again."; the cell editor, where nothing is committed before
  Save and no baseline exists → "Anything typed in it and not yet saved was not
  kept." (conditional on purpose); Delete-all / Compare → the prefix alone. A
  `rowMoved` that throws counts as pending — unreadable is not "nothing typed".
- **NOT claimed, deliberately: that a committed box is IN the adopted plan.**
  "Waiting to be saved" is about this browser. Sync is whole-plan, last writer
  wins: a box committed here a second before the phone's newer write arrived was
  saved, and then replaced along with everything else. That is sync's existing
  rule for every edit, not this window's, and the sentence does not pretend
  otherwise.
- **`finAdopt` RETURNS the sentence; it does not toast.** Every caller in the
  sync module raised its own toast straight after, and there is one toast. The
  module's four adoptions now go through **`adoptFrom(data, ts, news)`**, which
  joins the two; a test counts ONE `window.finAdopt(` in the module.
  `adoptOtherCopy` appends the same sentence to its "Updated — …" line, and NOT
  to the lost-change line: the refused press is usually that window's own
  commit, which has just set `ctx.opened`, so its draft reads "nothing waiting"
  — true, and beside the point.
- Tests (group "A synced change under an open window", two, both red before):
  the real `finAdopt` in an own frame, storage put back by `tcPutBack`. The
  first replays the fault and then finishes the box and fires the late `close`
  by hand; the second walks Find / Help / the cell editor and pins the module's
  one road. `clearDialog`, `compareDialog` and `shareDialog` are covered by the
  list and by reading only.

### 2. The newer-build halt clears the top layer itself

**The fault, driven headless:** row editor open, `finAdopt` handed a plan one
schema ahead → the halt threw as designed, and `elementFromPoint` at the middle
of the screen answered `rowDialog`; the card's Reload button was not reachable
by a press and focus sat in an `<input>` of the editor. A modal `<dialog>` is in
the browser's TOP LAYER, above every z-index, so `z-index: 99999` was never in
the running. The app had stopped and the reader was looking at a live-seeming
window whose every press did nothing. `adoptOtherCopy` dodged it by closing
every dialog before `load()`; `finAdopt` did not, and the next caller would have
had to remember.

- **`haltForNewerData` does it itself**: `const up = querySelectorAll('dialog[open]')`;
  if any, `rowCtx = null`, close EVERY one, focus Reload. `syncChoiceDialog`
  included — a halted page must not go on to sync, and its unanswered promise is
  exactly that. `adoptOtherCopy`'s own close-everything loop is gone (a test
  fails if a `.close()` comes back into it).
- **Closing, not "put the card in the top layer".** A popover or a second modal
  would sit above the open window, but a modal makes everything outside itself
  INERT, a popover included — the card's Reload button would be on top and dead.
  The open windows have to go either way, and once they have, the fixed card is
  on top with no new mechanism and no change to what boot draws.
- **`if (up.length)` is load-bearing — the boot-time dead zone.** At boot the
  halt runs inside `let state = load()`, and `rowCtx` is a `let` far below that
  does not exist yet: touching it there throws a ReferenceError INSTEAD of the
  halt, with no card. No dialog can be open at boot, so the branch never runs
  then. The test boots a frame on a newer plan and asserts the card is drawn and
  the rest of the script never ran.
- `rowCtx = null` before `close()` for the usual reason (the queued `close` task
  commits the context it finds). `save()` is a no-op by then, but that commit
  would still rewrite a row in memory and re-render under the card.
- **The toast goes too**, by the DOM alone (`matches(':popover-open')` →
  `hidePopover()`, in a try): it is the page's only other top-layer element, and
  `toast()`'s own bookkeeping (`toastRaised`) is a `let` the halt cannot reach at
  boot. After a halt `toastRaised` may be stale; nothing toasts on a halted page.
- Focus goes to Reload only when a window was closed — closing a modal hands
  focus back to a control that is now behind the card. Boot is left as it was.
- Test (one, red before): both roads — `finAdopt` under a row editor, `save()` →
  `adoptOtherCopy` under Help (a window `endStaleWindows()` leaves) — assert no
  `dialog[open]` and that `elementFromPoint` at the Reload button IS the button;
  then the boot case; then the two source pins. **The boot case needs a trick,
  and it is a trap for the next test like it:** the halt THROWS at the top of
  the app's script by design, and CI (`tests.yml`) fails the run on ANY uncaught
  page error, a frame's included — the first cut of this test was green in the
  page and would have been red in CI. That one frame cancels its window's
  `error` event for the halt's own message; the listener is added to the
  frame's first (about:blank) window straight after `appendChild`, which
  Chromium reuses for a same-origin load (probed: 1 pageerror without, 0 with).
  **Not tested:** the toast
  (the suite's 1×1-and-offscreen frames do raise popovers, but a toast above the
  card is cosmetic and was read, not driven).

### 3. A halted window cannot push

**The fault is real, and it WAS driven end to end — against a fake Firestore.**
`mm-scripts/haltpush.mjs` (session scratchpad) answers Google's three module URLs
and the sign-in client from Playwright's router with stubs: a signed-in user, a
`setDoc` that only records what it was asked to write, an `onSnapshot` whose
callback the script can fire. No real network, no credentials, everything else
off-origin aborted. Before the fix: an edit (debounce running) → a snapshot one
schema ahead → the page halts → 1.2s later **`setDoc` is called with the halted
page's schema-9 plan and `updatedAt` equal to the NEWER build's timestamp** —
because `finAdopt` writes `fin-updated` before it halts and `pushNow` stamps
`localTs()`. `cloudPush`, `pagehide` and `cloudFlush` on the halted page sent
three more, and the listener was still open. The newer device itself does not
adopt it (equal timestamp), but a third device would — the older plan at the
newest date, over the newer build's work. After: 0 pushes, not listening.

- **`pushNow()` is the ONE sender** (the debounce, `cloudFlush`, the
  hide/unload flush, `startSync`, the listener's "keep this device" branch all
  end there; there is one `Fs.setDoc(` in the module) and it now opens with
  `if (!user || window.finViewOnly) return;` — **read at SEND time**, the line
  before the write. `window.finViewOnly` is the classic script's mirror; the
  module cannot see `viewOnly`.
- **`window.cloudHalt`** (module) cancels `pushTimer` and `relistenTimer` and
  unsubscribes. The gate is what makes a halted page INCAPABLE of sending; the
  hook is what makes it quiet — no armed timer firing into a refusal, no
  snapshots each drawing the card again. `listen()` refuses under `finViewOnly`
  too, for the `startSync` that was mid-`await` when the halt came. No sign-out:
  the reader reloads into the current build and carries on.
- **`haltForNewerData` calls the hook in a `try`, `typeof`-guarded.** At boot the
  module has not run (modules are deferred), so there is nothing to call and
  nothing pending, and the module then declines to start under `finViewOnly`. A
  hook that throws must never replace the halt's own throw.
- **Proven by test** (one, red before): LIVE in a frame — the halt calls
  `cloudHalt` exactly once, a throwing hook does not stop the halt, and nothing
  on the halted page asks for `cloudPush` again. As SOURCE — one `setDoc`, the
  send-time check immediately before it, the three cancellations, the `listen()`
  guard, the guarded call in the halt.
- **Proven only by the fake-Firestore run and by reading:** that the armed timer
  really does not send, that the flush roads do not, that the listener closes.
  The module never starts in a test frame (`data-fin-tests`) and the suite cannot
  intercept Google's URLs, so none of that can live in `tests.html`. **Nothing
  here was run against the real Firestore.**

### 4. A halted window adopts nothing

Found by the agent that did the three above and closed by the supervisor the same evening, because
it was the last road by which a halted window could cost the NEWER plan. `cloudHalt()` stops the
module, but a `startSync()` that was mid-`await` when the halt came still calls `finAdopt` with
whatever it fetched. If that plan is not newer, `finAdopt` went on to write it to `fin-state` —
over the newer plan it had stored VERBATIM a moment earlier so the fresh build could migrate from
it. `finAdopt` now returns `''` under `viewOnly`, placed BELOW the newer-schema block on purpose: a
plan newer still is stored and halts again, as before (item 3's test relies on that second halt).
A shared view never reaches `finAdopt` — the module does not start under `finViewOnly` — so the
guard only ever means "halted". Proven by test: halt, hand over an older plan, storage byte for
byte what it was, nothing taken into memory, no throw. EXPECTED 1173 → 1174.

## Fixes From the 2026-09-24 Accessibility Audit

The third accessibility pass (the 2026-09-05 harness, re-run over everything that had landed
since: axe in four themes at 1440 and 390, the keyboard walk, a real-keys activation of every
non-destructive control, target sizes, forced colours). One fix per commit, each with a test
that went red against the build before it, in the group "Fixes from the 2026-09-24
accessibility audit" at the foot of `tests.html`.

- **The strip's arrows were 23.1px wide on a phone with a mouse (WCAG 2.5.8).** The
  `max-width: 430px` rule from `81b5d2b` trims `.ynav.snav` to `padding: 6px 8px` so the chosen
  chip shows whole, and 8px round a single ‹ came to 23.1×30.7 — two targets abutting, so the
  spacing exception could not rescue either. `.ynav.snav` now carries `min-width: 24px` in its
  BASE rule (the 12px padding clears it at every wider width, and the coarse-pointer 40px floor
  after it still wins on touch), and "This year"/"This month" `min-height: 24px` (it measured
  23.6 at `--fs-xs`). px, not em, deliberately: 24 CSS px is the criterion's own unit and no
  media query changes these controls' type — the em-floor rule is for a label that changes size.
  The rail loses under a pixel an arrow; the "chosen chip shows whole" test still passes at 320,
  360 and 375, mouse and touch. Test: every visible `.ynav` in the strip, both lenses, at 320,
  375, 430 and 1280.
- **A press that redrew its own button dropped the focus to `<body>` (WCAG 2.4.3).** Twenty
  controls, every one a real-keys Enter that landed on `<body>` before and on something real
  after: the strips' ‹ › / chips / "This year" / "This month" (the old comment in
  `wireYearStrip` saying "the arrow is still there after the redraw" was wrong — the strip is
  drawn whole, and `yearKeyMove` covered only the arrow KEYS), Mark entered / Re-open on the grid
  card and the month page, ⊕ Build, the empty-rows line, the close checklist's "Open it",
  "Re-open YYYY as a Year", "Record Today's Figures", the row editor's Move up/down, a split
  line's ✓ Paid and Remove, and the tape's ✕. **One pair of helpers beside `refocusEditRow`,
  not a dozen hand-backs:** `keepFocus(run, ...fallbacks)` runs the press and, only if the
  focus is LOST (on `<body>`, detached, `disabled`, or not laid out), lands it on the same
  control drawn again — `focusKey` finds it by id, else first class + data keys (`data-tip`
  excluded, it is hover text), else `aria-label` — then on the fallbacks in order.
  `moveFocus(run, ...targets)` is for a press that TAKES you somewhere: it skips the
  same-control step, because "Build 2028" standing where "Build 2027" was is not where the
  reader went. `CHOSEN_YEAR` / `CHOSEN_MONTH` (the checked chip) are the navigation landing —
  the same place a rail arrow-key move already hands focus to, so no heading needed a
  `tabIndex`. Neither helper acts if the press did not start from a focused control, and a
  script focus after a mouse press does not ring (Chromium's own rule; measured). The two
  special keys: the empty-rows line flips its own `data-reveal`, so it is found again by its
  POSITION among the lines; and `moveRow` refocuses after `rowDialog.close()` (the dialog's
  own return aims at the dead row) with `bidx`, else `idx`, stepped by `dir` — id-keyed rows
  keep their id. Row DELETE was left as it was: the row is gone and "the next row" is a
  judgement per section, not a fix. Test: one walk pressing all of them in a 1280×900 frame.
- **An overflowing `.tablewrap` with nothing focusable in it could not be scrolled from the
  keyboard (WCAG 2.1.1, axe `scrollable-region-focusable`).** Retirement's first Traditional vs
  Roth table, "…at Retirement", "Where the IRAs Land", "Year by Year in Retirement"; Tax's
  "What 2026 Owes", "What the Pot Has to Pay" and "Years You've Stored" — at 390 and 320 (none
  overflow at 1440 with the sample). `wireScrollBoxes()` runs at the end of `render()`, after
  `wireBoxes` (the name is read off the folded heading's `.box-title`), and gives each such box
  `tabindex=0`, `role=region` and an `aria-label` from the nearest heading above it in its card
  (`scrollBoxName` drops ✎ Edit and the info dot). **Only while it overflows and only if it has no
  focusable descendant** — a stop on a table that fits does nothing, and one on a box whose rows
  take Tab is a second way to the same place. Overflow moves with the width, so one module-level
  `ResizeObserver` watches every wrap (disconnected and re-armed per render): a resized window,
  a folded card opened (0 → real width) and the docked calculator all re-mark. `data-scrollbox`
  marks what it added, so it only ever removes its own attributes. The ring is
  `.tablewrap[data-scrollbox]:focus-visible`, `outline-offset: -2px` — inside the edge, since the
  box is as wide as its card; measured 5.18–14.45:1 against the card and the table in all four
  themes. Real keys: Tab from the tab reaches the region, ArrowRight scrolls it 40px; axe's rule
  clean at 390/320/1440. Test: Retirement and Tax at 320 (≥5 marked) and 1280 (none), every
  unmarked box either fits or has its own stops, plus the ring read off the cascade.
- **The month chips' names did not start with their words (WCAG 2.5.3, noted by the audit
  though not counted).** "Jan 26" was `aria-label="January 2026"`, so "click Jan 26" reached
  nothing. `monthPickerHtml` now names a chip `Jan 26 (January 2026)`, `…, still to come)` for
  a month ahead and `— this month` for now; the `title` keeps the long form. The year chips
  already passed ("2026 — this year"; "Previous years — …" starts with "Prev" at ≤430px too).
  Test: every chip in both strips at 1280 and 375, name starts with `innerText`.

Checked and needing nothing: **every selected state that is drawn only as a fill already says
so in ARIA**, which is what the theme pack's forced-colours rule (arriving separately) hooks on —
the view tabs (`aria-selected`), the Year/Month switch, the year and month chips, the Net Worth
"settled / this month" pair and the calculator's four readouts (`role=radio` +
`aria-checked`), and the calculator's Pick (`aria-pressed`); each was driven in forced-colours
mode and read back flipping with the press. No app-level forced-colours CSS was added. Left
alone, outside what the audit counted: the grid's block selection (`td.selrange`) is a fill
plus an inset box-shadow, both of which forced colours removes — it is a range of cells, not a
control, and there is no ARIA attribute for "inside a drag-selection" on a `td`; and axe's
EXPERIMENTAL `label-content-name-mismatch` rule (not in the WCAG tag set the audit runs) flags
the Month page's rows, whose names are the row's own words re-ordered into a sentence.
- **The newer-build halt card is modal** (2.1.1/2.4.3/4.1.3 — found when Sprint Predictability's
  identical card was fixed; Money Map already closed open dialogs since 2026-09-18, so this is the
  rest). `haltForNewerData()` marks the card `role=alertdialog aria-modal`, labelled by its heading
  and described by the format sentence; `attach()` makes every other body child `inert` and focuses
  Reload on EVERY road (it was focused only when a dialog had been open); and `window.finHalted`
  makes `toast()` refuse, since a popover is top layer over the card. A WINDOW flag, not a `let` —
  the `rowCtx` TDZ trap below. Test: "the newer-build halt card is modal…" (finAdopt road, no window
  open; `<script>` children are skipped in the inert check). SV and FM carry the same fix.
- **Theme pack rule 19 (forced colours) is taken** — `theme.css` copied from the pack. No app-level
  `forced-colors` block; the pack's `check_consumers.py` flags one that restyles selected states.

## Fixes From the 2026-11-12 Review

Five read-only reviewers over the 34 commits since 2026-09-24 (engine figures, security
boundaries, accessibility, docs against code, and one USING the app end to end), then the
fixes below. Each has a test proven red on the build before it. **Axe was clean in all four
themes; security found no XSS, no pollution and no key leak** — every finding was a wrong
figure, a dead page, or a doc that had fallen behind.

### Figures

- **A share link without the Compensation tab showed a plan with no bonus.**
  `freezePaycheckBonuses` returned early on `data.side.comp`, which is ALWAYS there — the
  payload's `side` starts as a blank state's, and `{}` is truthy. The old test passed a
  payload with no `side` at all. It now works each row out twice (sender's engine, payload
  alone) and freezes where they differ, which also covers a year window that trims away the
  year the salary is carried from. **A presence check on a branch a blank state always has is
  no check** — compare the figure.
- **Each Roth IRA repeats its OWN latest year** (`rothBasisAt`). Summed across accounts first,
  the account typed furthest stood for the household and typing one account's next year moved
  the goal LATER. An untyped year BETWEEN two typed ones on one account still counts nothing
  (pinned before and kept).
- **A year-window link keeps a Roth IRA's contributions while a carried goal counts them**
  (`trimShareYearMaps`). The basis is a running sum of every typed year, so trimming it to the
  window changed the goal. Left open: a Household-only link carries goals but no retirement
  accounts, so a child's goal counting the child's Roth IRA would read short there.
- **A year ahead keeps its own stop month** unless the save moved the field
  (`EDITORS.category.save`: `own`, `untilMoved`). A stop typed from 2027 is on 2027's row only;
  an unrelated save from 2026 deleted it and left the row missing from 2028.
- **The fold warning names every row that OPENS next year from this one** (`rulesNeedingYear`):
  `carry`, `grow`, `quarterly` and `avg` with nothing stored in next year's first month, as well
  as the two look-back rules. Folding still blanks them — the warning is what was missing. The
  deeper fix (compute the folded year's kept grid as `prior`) is NOT done; raise it if Charles
  wants a fold to change nothing ahead.
- **A blank past month is not a month that happened** (`monthNetPoints` marks `blank`,
  `monthNetSummary` leaves them out of the count and the average). A plan begun in October
  divided two months by eleven.
- **The without-bonus line is drawn only where it differs** (`noBonusLine`, one function for
  the chart, its key and its aria label). The sample drew the second line on top of the first.
- **A capped goal's "includes $X of Roth IRA contributions" never exceeds the goal's own
  figure.**
- **A bar click defers its render** (`setTimeout 0` in the Left Over chart's `onClick`): the
  render destroyed the chart while Chart.js was still dispatching the click — an uncaught
  TypeError on every bar pressed since 2026-08-24.
- **The sample's net-worth snapshots add up**, in scale with the live card.

### The boundary

- **A crafted or damaged backup was written over the plan, THEN refused, and the next load
  threw at boot.** Three changes: `coerceShape` holds `cat.rule` to `ruleNames()` (a hoisted
  function with a literal list — `RULES` is a `const` below `load()`, the TDZ trap; a test holds
  the two to each other), `section` to its three values, `perCheck`/`every`/`goal.target` to
  numbers, `goal.targetDate` and a donation's `date` to strings; the engine's own dispatch
  falls back to `none`; and Restore runs `computeAll` on the new plan BEFORE assigning `state`
  or saving.
- **An id that is a name on every object is moved off it** (`cleanId` → `reservedId`):
  `constructor`, `toString`, `__proto__`… passed `ID_OK` and made `outs[id].push` a call on
  Object's own. Never pollution; a dead render. Suffixed `-id`, so it is an ordinary moved id.
- NOT done, recorded: unknown keys are still kept on every object; free-text fields
  (`name`, `note`, `label`…) are not forced to strings; `finAdopt` has no trial compute (the
  boundary fixes above are what protect it). No XSS came from any of them in ~500–950 driven
  clicks per field.

### Accessibility

Axe cannot see any of these; all five came from real key presses and measured boxes.

- **A keyboard-focused grid cell is brought clear of both pinned columns** (2.4.11).
  `padGridScroll()` sets `scroll-padding` on `.gridwrap` from the MEASURED label and total
  columns (the total only while it is pinned), and a `focusin` listener calls
  `revealGridCell()` — scroll-padding alone was not enough, because Chrome scrolls nothing for
  a cell that is partly visible. Pointer focus is skipped (`gridFocusByPointer`) so the grid
  never slides out from under a click. Zoom-corrected: rect = screen px, scrollLeft = layout
  px — the seam again.
- **The Budget row editor hands focus back to the row** after Done, Esc, Move or Add, in both
  lenses (2.4.3). `refocusEditRow` matched a `th.lbl` with no tabindex, so `.focus()` did
  nothing; it falls back to the row's cell (made the roving one) or its Month-page line.
  `commitRow` finds a new row's id by diffing the year's ids either side of the save
  (`ctx.added`), and `rowForm.onsubmit` closes the dialog BEFORE the hand-back for a category.
  Row Delete still lands on `<body>` — the 2026-09-24 judgement, unchanged.
- **Info dots in the label column are whole at phone widths** (1.4.10). The ellipsis moved to
  an inner `.lbltext`; the dot sits outside the clipped box (`lblDot`, `.lblrow`). **The phone
  label column grew from 116px to about 129px** so the section headings are not cut short
  (`.grid tr.sechead th.lbl { max-width: none }` at ≤700px) — delete that one rule to get
  116px back with truncated headings. Test trap: `scrollIntoView` on the dot scrolls the
  clipping `th` and makes the broken build pass.
- **The chosen Year / Month segment wears the chosen year chip's ring** (1.4.11):
  `inset 0 0 0 1px var(--border-control)`. No new colour; an inset ring is not a shadow.
- **A bonus percentage outside its range is refused by name** (3.3.1) and the box keeps what
  it held. Percent fields may now declare `min`/`max`/`minOpen`; `rangeRefusals()` runs in
  `commitRow` on the "isn't a number" pattern. Every `p.field-readout` is `role="status"`.

### Left for Charles to decide

- **A goal already full on Roth money still claims its whole target from the shared account**,
  starving the goal behind it (`goalDraw`'s `want = ahead.target`), and every goal ticking the
  box counts the whole basis. The commit that added the feature says thresholds measure
  accounts only, so this may be the intent.
- **A new bill with a due date reads as "late" for every earlier scheduled month** of the year
  (`outstandingDues`). A floor at the row's first figure was written and backed out: "with
  nothing ever recorded the count is 2" is pinned on purpose.
- **Row names ellipsise at ≤700px** (1.4.12 under text-spacing overrides) — wrapping them is a
  layout trade.
- A future bonus month saved as its prefilled split survives "without bonuses"; the demo never
  shows the bonus moving a date until a year is built ahead.
- The public tests.html names the birth year the fixture rule exists to keep out.

### Sync (ported from Golf Handicap the same day)

Wine Cellar's review of 2026-11-12 found these in the family's shared sync code. Fixed in Golf
Handicap first; the engine and `runSyncSim` here are its, verbatim.

- **A parked snapshot is never replayed stale.** `makeCloudSync` parks a copy heard while a
  push or the which-copy question is in flight (`held`) and looks at it afterwards in `drain()`.
  Two paths never reached `drain()` and left it parked: a push that THREW (offline), and a push
  that found the cloud moved and adopted the copy the transaction read. The next push that
  worked then replayed the parked copy — by then older than this device's own write — and a
  device with nothing unsent adopts what it hears, so the screen went back to an older copy
  until the next snapshot put it right. Now: the failure path runs `drain()` before rethrowing
  (the copy is judged against the base the failure left untouched, and whatever that look does
  reports itself — the error thrown is still the push's); the moved path drops `held`; and
  `snapshot()` / `start()` drop it whenever they look at a fresher copy directly. Sim
  scenarios 11, 11b and 12 (`failParked`, `failHeard`, `movedParked`), each red first.
- **Sync starts by itself after an offline launch.** A signed-in device that opened with no
  signal failed the boot load (`import()` and `loadGis()` reject), hid `#syncBtn`, and nothing
  asked again: `catchUp` returned on `!Fs`, and `ensureInit` handed every later caller the same
  rejected promise, so even a press could not load Google's code until a reload. Now
  `ensureInit` forgets a failed load (it fails before `initializeApp`, so a retry cannot make a
  second Firebase app), and `catchUp` — on `online` and on the page becoming visible — calls
  it when Firebase never loaded, under exactly the boot branch's conditions (`shouldBootSync()`,
  not the harness, not a shared view), then un-hides the button. The suite pins the shape as
  text (Firebase never loads there); the behaviour was driven once by hand in headless
  Chromium and WebKit with Google's hosts blocked and then released: button hidden after the
  offline boot, back after `online`. Both engines re-fetch a dynamic `import()` that failed.
- **The Back Up window at 320px was measured and left alone.** Wine Cellar's overflowed
  (WCAG 1.4.10) because one label, "Download Opened Bottles (CSV)", is 281px in a 250px row.
  Here the widest is "Download Backup (JSON)" at 233px, mouse and touch; the dialog's
  `scrollWidth` equals its `clientWidth` (286). No rule added. A NEW label longer than about
  28 characters needs Wine Cellar's `#dataDialog .datarow button { max-width: 100%;
  white-space: normal; }`.

## The Late Echo (2026-11-19)

Charles: "when switching tabs, i keep getting synced from cloud. even doing nothing, i got the
message" — with the laptop's copy closed, on the phone alone.

- **The listener runs BEHIND the transactions.** A transaction's write does not pass through the
  listener's local cache, so `onSnapshot` hears this device's own write some time after the
  commit returns. Two saves close together (two tab presses on a slow connection; the quiet
  price refresh and the month-end closes a launch sets off) both commit — base is now the
  second — and THEN the first one's echo is delivered. It is not the base, nothing is unsent,
  and `syncPlan` says `adopt`: the screen went back one save with "Synced from another device",
  and again when the second echo arrived. One device is enough; a single save never shows it,
  which is why the laptop looked clean when it was watched.
- **The fix is `past` / `wasBase` in `makeCloudSync`**: every tag `setBase` replaces is
  remembered (64, in memory, this sitting), and `snapshot()` drops a copy whose tag this device
  once held as its base — direct or parked, both go through `snapshot()`. Not "ignore a lower
  rev": a page on the old code writes with no `rev`, which reads as 0 and must still be heard.
  The copy a TRANSACTION read (`moved`) and the one `start()` reads are never filtered — those
  are the cloud as it is.
- Sim scenarios 13 and 13b (`lateEcho`, `lateEchoParked`), red first: 13 also proves another
  device's real write is still taken afterwards, once.
- **Found here, so it started here** — then ported to Golf Handicap, Wine Cellar and PAPTrack
  web the same day. The engine text is still one text; a change to it belongs in all four.
