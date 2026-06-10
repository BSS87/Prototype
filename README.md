# Staircase Solution — Version Log

Automation diagnostic tool for Clarity Consulting.
Each iteration is a standalone HTML file. The scoring engine (`<script>` block) is never modified.

---

## v1 — `staircase_barebones.html`
**Status:** Original working file

- Fully functional scoring engine and navigation
- Minimal, unstyled UI — barebones layout
- All inline `onclick` attributes in static HTML
- CSS not component-scoped; global styles throughout
- No separation between engine logic and UI layer

---

## v2 — `staircase_v2.html`
**Status:** Modular UI redesign

### Architecture changes
- Engine `<script>` block copied verbatim — zero modifications
- Added a separate UI script block after the engine for event handling
- All inline `onclick` removed from static HTML; replaced with `data-action` / `data-panel` / `data-screen` attributes
- Click events routed via a single delegated listener (`document.addEventListener('click', ...)`)

### CSS
- Full reorganisation into component sections: Navbar, Questionnaire, Scroller (engine-built), Dashboard, Dev Tools
- Every class the engine reads annotated with why it's fixed (e.g. `.nav-btn`, `.ranked`, `.score-display`)
- New presentational class names use component prefix (`.navbar-brand`, `.questionnaire-hero-title`, `.dashboard-locked-icon`, `.devtools-heading`, etc.)
- No global styles that affect other components

### HTML
- `<nav>` / `<main>` semantic elements
- Questionnaire intro redesigned: eyebrow label, bullet list as a bordered card
- Question screens: `.q-counter`, `.questionnaire-question-title`, `.questionnaire-question-hint` classes
- Dashboard locked state: clean centred layout with hidden icon
- Dev Tools panel: organised into `.dt-section` cards
- `#tracker-score` and `#tracker-band` hidden elements added (engine's `updateTrackerScore()` was writing to missing IDs)
- 36 engine-required IDs verified present by automated check

---

## v3 — `staircase_v3.html`
**Status:** Dashboard — Staircase score visual

### What changed
- **Dashboard readiness score replaced with an SVG staircase visual**
  - 14 steps, ascending left to right
  - Steps 1 → `implementedSteps` coloured red (`#ef4444`)
  - Steps beyond current score coloured light gray (`#e8e8e8`)
  - Step number printed on each tread
  - Black stick figure (head, torso, arms, legs) stands on the current step
  - Score label below: `"Score X.X / 100 · Step N of 14"`
- Engine's numeric `.score-display` card is hidden; band card made full-width
- Staircase updates live when tracker checkboxes are toggled

### How it's implemented (UI layer only — engine untouched)
- `buildStaircaseSVG(currentStep)` — pure function, returns SVG string
- `renderStaircaseVisual()` — inserts card on first call, updates SVG in-place on subsequent calls
- `populateDashboard` monkey-patched: calls original then `renderStaircaseVisual()`
- `updateDashboardScore` monkey-patched: calls original then `renderStaircaseVisual()`

### SVG geometry (verified)
| Step | Score | Head clears top? | Feet inside stairs? |
|------|-------|-----------------|---------------------|
| 1    | 7.1   | ✓               | ✓                   |
| 2    | 14.3  | ✓               | ✓                   |
| 7    | 50.0  | ✓               | ✓                   |
| 14   | 100.0 | ✓               | ✓                   |

---

## v4 — `staircase_v4.html`
**Status:** Dashboard — Consolidated score card

### What changed
- **Staircase card now contains three things in one box:**
  1. The 14-step SVG staircase (from v3)
  2. The maturity band name (e.g. *Manual*) — no heading
  3. The band description text — no heading
- The engine's separate "Maturity Band" card is hidden (entire score+band grid removed)
- The engine's standalone "What this means" card is hidden
- Result: the top of the dashboard is one clean card instead of four stacked boxes

### How it's implemented
- `renderStaircaseVisual()` extended: on first render, reads `.band-display` text and the `<p>` inside the "What this means" block; appends both as `.staircase-band-name` and `.staircase-band-desc` inside the staircase card
- On tracker-toggle re-renders, `.staircase-band-name` is synced from the engine's (hidden) `.band-display`
- Grid container hidden via `div[style*="grid-template-columns"]` selector
- "What this means" block found by label text match and hidden

### Files rebuilt
v3 and v4 were reconstructed from v2 via Python after a Write-tool truncation corrupted both files.

---

## v5 — `staircase_v5.html`
**Status:** Dashboard — Band progression + overhead scaling chart

### What changed
- **Band progression line added** below the band name inside the staircase card
  - Shows "Manual → Developing → Operational → Scalable"
  - Current band is bold and dark (`#111`); other stages are light gray (`#ccc`)
  - Syncs on tracker-toggle re-renders alongside the band name
- **Admin Overhead at Scale chart** injected as a new card directly below the staircase card
  - SVG line chart with 4 data points: n, 2n, 3n, 4n clients (n = answers.q2x)
  - Y-axis: total monthly admin hours (computed from engine's overhead formula)
  - Area fill (light red) + line + data point labels; first point (current) filled red
  - X-axis shows multiplier ("n", "2n", "3n", "4n") and actual client count below
  - Explanatory text beneath chart: current overhead, 4× projection, per-client cost
  - Chart rendered once on `populateDashboard`; not re-rendered on tracker toggle (overhead is questionnaire-dependent, not tracker-dependent)

### How it's implemented
- `buildBandProgression(currentBand)` — builds the progression HTML with active/inactive spans
- `buildOverheadChartSVG(n, q1)` — pure SVG builder; auto-scales y-axis based on 4n projection
- `renderOverheadChart()` — creates card, inserts after `#staircase-visual`; removes existing on retake
- `renderStaircaseVisual()` extended: first-render includes `.staircase-band-stages` div; subsequent renders sync it via `buildBandProgression()`
- `populateDashboard` monkey-patch now calls `renderStaircaseVisual()` then `renderOverheadChart()`

---

## v6 — `staircase_v6.html`
**Status:** Dashboard — Medal cards, detail modal, chart reword

### What changed
- **Engine's "Estimated Monthly Admin Overhead" card hidden** — replaced by the Time Saving Potential chart below
- **Overhead chart retitled** to "Time Saving Potential"; explanation reworded to frame hours as recoverable admin time rather than burden
- **Top 3 Automation Opportunities** redesigned:
  - Full detail cards replaced with compact medal rows (🥇🥈🥉 + name + "Click for details")
  - Clicking a card opens a modal with What / Why it matters / First step sections
  - Modal closes on ✕ button, clicking the backdrop, or pressing Escape

### How it's implemented
- `openOppModal(cluster, index, whyText)` — builds and appends a `<div class="opp-modal-backdrop">` to `<body>`; backdrop-click, close button, and Escape key all remove it
- `renderOpportunityMedals()` — finds engine's `.result-block` elements with "Opportunity N" labels, inserts medal container before them, hides originals; IIFE closures capture loop vars for click handlers
- Engine's overhead card found by label text match in `renderOverheadChart()` and hidden
- `populateDashboard` monkey-patch now calls: `renderStaircaseVisual()` → `renderOverheadChart()` → `renderOpportunityMedals()`

---

## v7 — `staircase_v7.html`
**Status:** Tracker nav panel + cluster scores moved to Dev Tools

### What changed
- **"All cluster scores" removed from dashboard** — hidden in UI layer; rebuilt as a clean table inside Dev Tools under "Cluster Rankings"
- **"Progress Tracker" section hidden from dashboard** — the h2, hint paragraph, and task checkboxes are hidden; `#dash-tracker-tasks` stays in the DOM for the engine
- **New "Tracker" nav button** — locked until questionnaire complete; sits after Dashboard in the navbar
- **New Tracker panel** — 3×2 grid of all 6 automation pathways, ordered by AOS rank (same order as scoring engine produces)
  - 🥇🥈🥉 badge on top-3 cards; rank number on 4–6
  - Short description on each card
  - "Recommended" pill on top-3
- **Clickable cards → sub-page** — each card opens a full-panel sub-page with the cluster name, rank label, and back button; content to be detailed in next version
- **Back button** — top-right of sub-page header row; returns to grid; scrolls to top

### How it's implemented
- `unlockTracker()` — removes locked class, wires onclick, shows `#tracker-content`
- `renderTrackerGrid()` — builds 3×2 grid from `window._lastScored`; uses `data-action="tracker-open"` with `data-cluster-idx`
- `openTrackerSubpage(idx)` — dynamically populates `#tracker-subpage-view` from `_lastScored[idx]`; hides grid
- `closeTrackerSubpage()` — restores grid, hides subpage
- `hideDashboardSections()` — finds h2s by text, hides cluster/tracker sections
- `renderDevToolsClusterScores()` — populates `#dt-cluster-tbody` in `#dt-cluster-section` from `_lastScored`
- Event delegation: `tracker-open` → `openTrackerSubpage`; `tracker-back` → `closeTrackerSubpage`
- `populateDashboard` monkey-patch now calls all 7 post-engine functions in order

---

## v8 — `staircase_v8.html`
**Status:** Tracker — Implementation task lists + score integration

### What changed
- **10 checkable implementation tasks per cluster subpage** — derived from the technical manual's process points; each task is a concrete action (tool setup, Zapier trigger, test step)
- **Progress bar** at the top of each subpage fills as tasks are checked off (red fill, percentage label)
- **Score tie-in** — completing all 10 tasks in a cluster counts as that cluster implemented and increments the global staircase score by 1 step:
  - Top-3 ranked clusters route through the engine's `toggleTask()` for safe sync
  - Clusters ranked 4–6 directly modify `implementedSteps` then call `updateDashboardScore()` + `renderStaircaseVisual()`
  - Double-increment is prevented via a `clusterScored` guard object
- **Grid cards updated** — completed clusters show a green "✓ Complete" badge instead of "Recommended"; card background tints green
- **Back navigation refreshes grid** — `closeTrackerSubpage()` now calls `renderTrackerGrid()` so completion badges appear immediately on return

### Task content (10 tasks per cluster)
- **ClickUp**: workspace setup → project template → Zapier trigger → end-to-end test
- **PandaDoc**: proposal template → dynamic fields → approval workflow → Zapier flows → e2e test
- **Xero + Stripe**: Stripe products → Xero link → invoice automation → reconciliation → e2e test
- **Slack**: channels setup → ClickUp/PandaDoc integrations → alert automations → e2e test
- **HubSpot**: CRM pipeline → lead capture → sequences → PandaDoc link → reporting → e2e test
- **Typeform + Calendly**: intake form → Zapier flows → Calendly setup → reminder sequences → e2e test

### How it's implemented
- `CLUSTER_TASKS` — object keyed by cluster ID, each value an array of 10 task strings
- `clusterTaskState` — mirrors `CLUSTER_TASKS` shape with boolean per task (initialised all false)
- `clusterScored` — tracks which clusters have already incremented the score (prevents double-count)
- `toggleClusterTask(clusterId, taskIdx, checked)` — updates state, DOM class, progress bar, and triggers score sync when completion status flips
- `updateTaskProgress(clusterId)` — updates `#task-progress-fill` width and `#task-progress-label` text
- `syncClusterScore(clusterId, isNowComplete)` — routes through `toggleTask(rank, ...)` for top-3, or direct `implementedSteps ±1` for ranks 4–6
- `change` event delegation: `data-change-action="cluster-task-toggle"` on each checkbox input
- `renderTrackerGrid()` extended to read `clusterTaskState` and render completion badge/style per card
- `openTrackerSubpage(idx)` fully replaced: renders progress bar + full task list from state

---

## v9 — `staircase_v9.html`
**Status:** Tracker — Process-point scoring + linked task auto-check + toast notification

### What changed
- **Staircase tied to individual process points, not cluster completion** — each of the 14 process points from the manual is a discrete step. Checking the milestone task that implements a process point advances the staircase by 1. Unchecking reverses it.
- **Task structure redesigned** — each task is now `{ text, pp, link }`. `pp` marks which process point (e.g. `'3.1'`) a task implements. `link` points to the corresponding task in the other cluster for shared process points.
- **Shared process points (1.3, 2.5, 4.1)** — these appear in two clusters each. Both sides must be checked for the step to count. Since auto-check fires when either side is checked, the step advances immediately.
- **Auto-check propagation** — checking a milestone task that has a `link` automatically checks the corresponding task in the linked cluster and updates its progress bar.
- **Toast notification** — slides in from top-right: "Completing this also progressed you in [Cluster]!" Two buttons: **Take me there** (navigates to that cluster's subpage) and **✕** (dismiss). Auto-dismisses after 8 seconds.
- **Subpage progress line** — now shows two lines: task count and staircase steps unlocked for that cluster.
- **Grid cards** — show a fractional "X / Y steps" badge as tasks are partially completed; switches to green "✓ Complete" when all milestone tasks are done.

### Process point → cluster mapping (tracker attribution)
| Process point | Primary cluster | Shared with |
|---|---|---|
| 1.1 Lead capture | HubSpot | — |
| 1.2 Proposal template | PandaDoc | — |
| 1.3 Open tracking + follow-up | PandaDoc | HubSpot |
| 2.1 Contract auto-send | PandaDoc | — |
| 2.2 Deposit invoice | Xero+Stripe | — |
| 2.3 Onboarding email + booking | Xero+Stripe | — |
| 2.4 Intake questionnaire | Base (already done) | — |
| 2.5 Project auto-created | ClickUp | Typeform+Calendly |
| 3.1 Task tracking + assignments | ClickUp | — |
| 3.2 Internal comms by project | Slack | — |
| 3.3 Founder review dashboard | ClickUp | — |
| 4.1 Final invoice on close | ClickUp | Xero+Stripe |
| 4.2 Overdue reminders | Xero+Stripe | — |
| 4.3 Post-project follow-up | HubSpot | — |

### How it's implemented
- `CLUSTER_TASKS` — object arrays where each task is `{ text, pp, link }`
- `processPointState` — tracks completion of each of the 14 PPs; `'2.4'` initialised `true`
- `isPPComplete(pp)` — scans all clusters for tasks tagged with that PP; returns true only if all are checked
- `toggleClusterTask(cid, idx, checked)` — updates state, propagates to `link` cluster, recalculates PP state, adjusts `implementedSteps`, calls `updateDashboardScore()` + `renderStaircaseVisual()`
- `showPPNotification(name, cid)` / `hidePPNotification()` / `gotoPPCluster()` — toast lifecycle; "Take me there" triggers `navBtn.click()` + `openTrackerSubpage(rank)`
- `updateTaskProgress(cid)` — updates both `#task-progress-label` (task count) and `#task-progress-pp` (steps unlocked)
- `renderTrackerGrid()` — grid cards show partial `ppDone / ppTotal` badge; switches to complete badge when done
- Click delegation extended: `pp-notif-goto` → `gotoPPCluster()`; `pp-notif-dismiss` → `hidePPNotification()`

---

## Planned / upcoming

- Dashboard: maturity band badge styling
- Dashboard: overhead estimate card redesign
- Dashboard: progress tracker styling
- Questionnaire: progress bar (step X of 7 indicator)
- Mobile: responsive pass on all panels

---

## v11 — `staircase_v11.html`
**Status:** Q1 split, scroller range, Q3 rewording, live band descriptions, chart x-axis cleanup

### What changed
- **Q1 split into two screens** — 8 fields divided across two pages (Part 1 of 2 / Part 2 of 2); fields a–d on screen-q1, fields e–h on screen-q1b; screen-q2 Back button updated to point to screen-q1b
- **Scroller range extended** — SCROLLER_STEPS overridden in UI IIFE (0–100 in 5-minute steps, 21 values total); engine const unchanged
- **Q3 options reworded** — more professional phrasing; removes casual/brand-specific language ("founder's head", "WhatsApp groups") in favour of neutral descriptions
- **Band descriptions live-update** — `BAND_DESCS` lookup in UI IIFE provides correct description for each of the four bands (Manual, Developing, Operational, Scalable); `renderStaircaseVisual()` subsequent-render now syncs `.staircase-band-desc` when the band changes; Manual description updated from "almost everything done by hand" to reflect reality (disconnected tools, not purely manual)
- **Chart x-axis simplified** — removed n/2n/3n/4n labels; x-axis now shows actual client counts directly (the counts that were previously shown in smaller text below the multipliers)

### How it's implemented
- `splitQ1Scrollers()` — moves `.scroller-row` elements 4–7 from `#q1-scrollers` to `#q1b-scrollers` after buildScrollers runs; idempotent (checks row count before moving)
- `buildScrollers` monkey-patched to call `splitQ1Scrollers()` after original
- `go-to` click delegation extended: navigating to `screen-q1b` calls `splitQ1Scrollers()` as a safety guard
- `BAND_DESCS` object keyed by band name string; both first-render and subsequent-render paths in `renderStaircaseVisual()` use it
