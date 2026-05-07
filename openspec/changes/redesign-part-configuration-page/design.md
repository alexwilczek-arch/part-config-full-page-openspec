## Context

The Part Configuration page is a complex, store-driven React surface with a long-lived production behavior contract. The redesign introduces a new visual / interaction shell while strictly preserving the data contract, repricing engine, save sequence, navigation rules, and dirty-detection mechanism.

This design document is a Phase 1 anchor. It commits architectural decisions for the page shell and integrates the **`@marketplace/requirements-manufacturing-options-editor`** package (PR `xometry/marketplace-web-frontends#497`, change id `requirements-manufacturing-options-editor`) — referred to throughout as "the form package" — as the configuration form. Most of the original O1–O6 open questions are now resolved by the form package's spec; two new questions (O7, O8) replace them.

## Goals / Non-Goals

**Goals:**

- Replace the legacy layout and Configure/Analyze tab structure with a 3-column desktop / mobile-first responsive shell.
- Make the Buy Box state model **explicit** (`AUTO_QUOTE` / `MANUAL_QUOTE` enum) with a single source of truth for transitions.
- Move file management out of the header and into a dedicated bottom-of-rail Files section.
- Add a Parts in Quote dropdown and an ellipsis-driven action menu without changing the existing handlers.
- **Embed** the form package and bridge its signals into the page-level store and dirty roll-up.
- Add a Process selection control above the form (read-only in place; opens a Change Process modal).
- Instrument the redesign for an A/B conversion test.

**Non-Goals (Phase 1):**

- Building Phase 2 features: deltas, compare, auto-save, version history, DFM enhancements, **and behavior changes to Explore All Materials**. (The **visual** redesign of Explore All Materials at Figma `4988-78895` IS in Phase 1, scoped to CNC as a starting point, and is delegated to the form spec — see Capability boundary below.)
- Improving the 3D viewer or DFM flow logic.
- Mobile drag-and-drop file upload.
- A separate "Big Quote" Buy Box variation — only ensure layout resilience at large numbers.
- Tooled Quote / Injection Molding routes.
- Re-implementing menu walking, option presentation, search, validation, or output serialization — those live in the form package.

## Capability boundary with `019-manufacturing-options-form`

This change is the **page redesign**. The Engineering team's `019-manufacturing-options-form` (now in PR #497, code id `requirements-manufacturing-options-editor`) is the **form package**. Both ship UI; they own different layers.

| Layer | Owner | Examples |
|---|---|---|
| Page shell, layout, route, Proceed/Cancel, dirty roll-up, navigation, store integration | This change | 3-column grid, mobile sticky drawer, `UnsavedChangesModal`, `quotePart` debounce, `quoteOrdered` read-only, Parts in Quote dropdown, ellipsis menu, header, page-side analytics |
| **Process selection control + Change Process modal** | This change | Page-shell control above the form; not a form question; no expand/collapse; loads a new menu document on selection |
| Embed contract that connects the page to the form package | This change | Props in (menu, viewer context, CAD context, initial requirements, `locked`); signals out (`onChange`, `dirty`, `readyForSubmission` + validity, error, model-compatibility, unanchored upgrade messages); host callbacks (`onAttachDrawings`, `onReviseCad`); page-level read-only override on `quoteOrdered` |
| Form internals: option presentation, search, View All, geometry icons, recommendation ranks, error boundary, missing-menu state, normalized-material rules, Manual Quote tag on options, multi-select rows, free-text debounce, upgrade messages, per-field analytics, lockable form, etc. | `019-manufacturing-options-form` | All 40 requirements in the form package's spec |

Where the form package also specifies host-app requirements (Configure Part page, accordion region, internal menu editor route, `lib/requirements-service`, regression tests for menu mapping), there is **capability overlap** with this change. See Open Question **O7** below.

When a behavior is described only on the page side (e.g., the original speckit's "Did You Mean" copy or the "≤4 options hide search" rule), it should move to the form spec or be retired — not duplicated here.

## Decisions

### D1. Layout primitives

- Use **Ant Design** components and the design-system tokens defined in the Figma file for spacing, typography, and color.
- Desktop is a fixed 3-column grid (left rail, center form, right Buy Box). Tablet collapses to 2 columns; mobile stacks single-column with the Buy Box surfaced as a sticky bottom bar that expands into a bottom sheet.
- Section ordering on mobile: Header → **Process selection** → Configuration Form → Left Rail content. The Buy Box is always reachable via the sticky bar.

### D2. Buy Box as an explicit two-state machine

- Render exactly one of `AUTO_QUOTE` or `MANUAL_QUOTE`. Derive the state in a single hook/selector that reads `useModifyPartStore` (`shouldRfq`, `hasValidRequirements`, and any tier-presence flag); every other Buy Box subcomponent is a pure function of the resulting enum.
- The CTA label is **"Proceed to Quote Summary"** in both states. The CTA is **disabled only** when `quoteOrdered === true`. There are no other disabled cases.
- Discount badges show **percentage** savings (not dollars). This is an intentional change from the current implementation.
- Volume discounts open in a **modal on desktop** and a **side drawer on mobile** (not an inline expanded table — this is a change from current production). The modal/drawer updates without page refresh as quantity changes and hides rows below the current quantity.
- On mobile, when the Buy Box bottom sheet is already expanded, the side drawer opens **layered over** the bottom sheet (the bottom sheet is not dismissed). Dismissing the drawer returns the user to the still-expanded bottom sheet.

**MANUAL_QUOTE display rules:**

- **All MQ reasons are exposed.** When the Buy Box renders MANUAL_QUOTE, every active manual-quote reason is shown in a list with its explanation. This is an **intentional change from current production**, which exposes only the first reason.
- **Default state: expanded.** All reasons are visible immediately on entry to MANUAL_QUOTE (page load or transition). The user MAY collapse the list if they want; collapse is user-initiated and does not happen automatically.
- Visual treatment (badges, list styling, divider, expand/collapse affordance) is per Figma Buy Box frame `7253-53391` — not duplicated here.
- The `Buy Box State Changed` analytics event (D13) captures the active `mq_reasons` array at entry **regardless of the UI's expanded/collapsed state**, so analytics doesn't depend on user interaction with the panel. `MQ Reason Viewed` (a separate event in D13) tracks user collapse/expand interaction.

### D3. Repricing remains on `quotePart` with the existing pattern

- 300ms debounce on quantity changes and on configuration changes that trigger repricing.
- Cancel in-flight prior requests on each new call. `CanceledRequestError` is expected and must be swallowed.
- Latest-wins semantics: the most recently issued request defines what is rendered.
- **Note (added during v3 reconciliation):** the form package itself debounces its whole-document `onChange` callback. The page's `quotePart` debounce stacks on top of that. The combined latency budget is form-debounce + 300ms + network. Mitigation: confirm during integration whether the form's debounce window is short enough that the stacked total stays within the perceived-instant repricing budget; otherwise reduce the page-side debounce.

**Pricing pending UI:**

- While a `quotePart` request is in flight (after debounce), the Buy Box shows a **pricing pending state** per Figma (Buy Box frame `7253-53391`) — visual treatment (skeleton, spinner, opacity, etc.) is Figma's authority and is not duplicated here.
- **No flash on cancel.** Latest-wins still applies: when a newer request completes, the UI reflects that response. Cancelled prior requests (`CanceledRequestError`) MUST NOT flash error states, corrupt the displayed price/tiers, or revert to stale values.
- **Interactive controls during pending** (quantity stepper, tier selection) — match Figma + production parity; verify during integration.
- This is **additive** to the frozen debounce / cancel / latest-wins contract — no frozen-contract changes.

### D4. No Save button — Proceed to Quote Summary invokes save

- The new UI **does not surface a separate "Save" button**. The only primary action is **"Proceed to Quote Summary"**, and Cancel is rendered as a link beneath it (per Buy Box layout).
- "Proceed to Quote Summary" first runs the dirty check (`partConfigurationsAreEqual` against the load snapshot). If unsaved → `UnsavedChangesModal` (Figma `5240:122851`, "Are you sure?"). If clean → `navigateAway` (which routes to `location.state.returnTo` if present, else `getQuoteSummaryPageUrl`).
- When the user confirms save in `UnsavedChangesModal`, the page invokes the existing `savePart` sequence — **unchanged**: ITAR modal → staff-only requirements modal → `updatePart` + drawing uploads → `navigateAway`.
- Cancel uses the same dirty/`UnsavedChangesModal` flow as Proceed but does not invoke `savePart` unless the user explicitly chooses to save from the modal.
- **During the save sequence** (between confirm-save in `UnsavedChangesModal` and `navigateAway` completion), the page sets `locked={true}` on the form embed so the user cannot edit selections mid-save without losing them. The form preserves selection state through the lock and unlocks on save failure or completion.
- Implication: the underlying `savePart` flow (a frozen contract per `.cursorrules` #4) is **always** entered through `UnsavedChangesModal` in the new UI; there is no UI surface that calls `savePart` directly.

### D5. Dirty state is a bridge, not a single comparator

The form package emits its own `dirty` signal against an internal baseline of selections (form-internal `partConfigurationsAreEqual`-equivalent). The page bridges that signal into the page-level dirty roll-up. The page's roll-up is the source of truth used by the Proceed CTA and the Cancel link's `UnsavedChangesModal` decision.

- **Form dirty:** authoritative for in-form selection changes (option choices, free-text values, multi-select rows, etc.).
- **Page dirty:** computed by `partConfigurationsAreEqual` against the page's load snapshot of `PartConfiguration`. Authoritative for everything outside the form: drawings attached, tier selection, ITAR toggles, etc.
- **Roll-up rule:** the page is dirty if the form is dirty **or** the page-level snapshot comparator reports a change. Both sources feed in; neither is hidden.
- The page does **not** maintain a parallel selection-level comparator alongside the form's. It consumes the form's `dirty` signal and combines it with its own non-form-state comparator.

### D6. Process selection lives outside the form

The Process selection control sits **above** the form package's accordion. It is **not** a form question:

- It does **not** have expand/collapse behavior.
- It is **read-only in place**. Clicking it opens a **Change Process modal** that lists applicable processes only.
- Selecting a process triggers the host (this page) to load a new menu document and pass it to the form package, which then resets per its own "Replace menu and reset state" rule.
- The form package's "all questions and sections start collapsed on first load" rule does not apply to Process selection because Process is not inside the accordion.

This resolves the original O4(a) tension: there is no "Process expanded default vs. all-collapsed first paint" conflict because Process is no longer a form question.

### D7. Geometry / discrepancy detection lives in the form package

The form package re-evaluates geometry-dependent option states (per-option warning icons, unavailable options, drawing-required warnings, model-compatibility error section) from a CAD context the page supplies. The page's responsibility is to **provide that context**:

- Geometry summary or processed properties from the CAD pipeline.
- Boolean indicating whether supplemental drawings are attached.
- Current model type identifier (when needed for model-compatibility comparisons).

The page does **not** pre-compute discrepancy flags or pass a single boolean through to the form. The form's per-option warnings, unavailable states, and the menu-wide model-compatibility error section are all derived from the menu rules combined with this CAD context.

The page **does** still listen for the form's emitted `model-compatibility` status so it can disable any host-rendered submission controls outside the embed (Proceed CTA, etc.) while incompatibility is signalled.

### D8. Header lifecycle changes

- Configure / Analyze tabs are **removed**. The Analyze entry point moves to the **Left Rail** (button), and clicking it opens the **Analyze modal** (page-level surface — see D19). Both still gated on DFM data being available.
- Upload Drawings is **removed from the header**. It moves to the ellipsis menu and the new Files section.
- A "Parts in Quote" dropdown opens from the part-name segment of the breadcrumb. Data comes from `useQuoteSummaryAppApi(quoteId)` (the same hook that already feeds the form package's compatible configurations). Switching parts runs the dirty check + `UnsavedChangesModal`.

### D9. Modular menu order

- Category order is driven by the menu document supplied to the form package. The page does not maintain a category-key array; the menu schema's depth-first walk order is authoritative. Any future "staff-configurable order" feature is a menu-schema concern, not a page-shell concern.

### D10. Trust / ad slot

- A static Trust Builder / ad component slot lives below the Buy Box. Phase 1 ships static content; the slot itself is reusable for future variants without redesigning the Buy Box.

### D11. Mobile navigation

- The desktop sticky global nav is replaced by the standard Xometry mobile homepage navigation: hamburger trigger (≥44×44 pt), drawer with scrim, ≥48 pt rows, active highlight, scroll position preserved on dismiss, and authenticated vs. unauthenticated variants.
- **Authenticated nav items** per Figma `4938:10240` (in order): **Dashboard**, **Quotes**, **Orders**, **Parts Library**, **Tool Library**, **Account Settings**, **Logout**. Engineers should follow the Figma order; product MAY add or hide items per platform standards (the menu is not unique to this page).

### D12. Form internals delegated to the form package

This change does **not** restate form-internal rules. Single-select cards with `displayCount` overflow, recommended ranks and emphasis, the Show all / View All modal (rich vs. standard mode), Hatchworks normalized-material 85% rule, the 2.0s material-search abort, geometry warning icons, missing-menu state, error boundary, the "Manual quote required" tag on options, multi-select repeated rows, free-text 3-character debounce, free-text minimum-length validation, mouse-wheel auto-blur on number inputs, per-question help popovers, supported menu item kinds, menu-level tags in conditional evaluation, requirements upgrade messages, and per-field analytics emission are **owned by the form package**.

The page redesign owns only the **embed contract** (what the page hands the form, what events the page listens for) and any **page-level overrides** that the form must respect — currently:

- `quoteOrdered === true` forces the form into read-only mode regardless of internal state (see D2 and the page-shell capability spec).
- During the save sequence, the page sets `locked={true}` on the form (see D4).
- The page's dirty roll-up combines the form's `dirty` with its own page-level comparator (see D5).
- The CTA's location (right-rail desktop / sticky bottom mobile) and label ("Proceed to Quote Summary") are page-shell concerns.

### D13. Analytics

- Reuse existing analytics primitives (`namedPageView`, Statsig events, etc.) for **page-side** events: Buy Box, Parts in Quote, Left Rail file actions, MQ friction, Proceed CTA, Cancel, Process change, page-shell errors.
- Per-field configuration-form analytics events are emitted by the form package directly through `@marketplace/analytics` (Segment). The page's role here is **open** — see O8.
- Map every semantic event in this change's analytics capability spec to an exact platform event-name string before instrumentation begins.
- Stub `Error State Encountered` with `Error Type` until the analytics team finalizes taxonomy.

**Buy Box state tracking (canonical pattern):**

A single **`Buy Box State Changed`** event tracks every entry into AUTO_QUOTE and MANUAL_QUOTE — page load and in-session transitions both. This supersedes the original speckit's separate `Manual Quote Required` and `MQ to AQ Transition` events, which are deprecated. `MQ Reason Viewed` (user expanding the MQ reasons list) stays as a distinct event.

**Event payload:**

| Property | Always present? | Description |
|---|---|---|
| `to_state` | Yes | `AUTO_QUOTE` or `MANUAL_QUOTE` (post-transition) |
| `from_state` | No | `AUTO_QUOTE` or `MANUAL_QUOTE` (pre-transition); **omitted on page load** |
| `source` | Yes | `page_load` or `config_change` |
| `mq_reasons` | When `to_state = MANUAL_QUOTE` | Array of MQ reason identifiers active at entry; lets analytics see active reasons without requiring the user to expand the panel |
| `previous_state_duration_ms` | When `source = config_change` | How long the previous state was held before this transition; omitted on page load |
| `configuration_change_caused_mq` | When `source = config_change` AND `to_state = MANUAL_QUOTE` | Identifier(s) of the configuration change that caused MQ entry — preserves the original speckit's diagnostic property |

**Why broaden:** the original speckit's `Manual Quote Required` event fired only on AUTO → MANUAL transitions, which would undercount exposures (parts that arrive on the page already in MANUAL_QUOTE were missed). `Buy Box State Changed` with `source = page_load` captures those.

### D14. Desktop drag-and-drop file upload (regression parity)

- **Scope:** Desktop only. Mobile remains deferred per `.cursorrules` out-of-scope.
- **Drop zone:** A **page-wide drop overlay** captures dragenter on the page and shows a single, full-page drop target (not per-section). This avoids the user hunting for the small Files section at the bottom of the Left Rail.
- **Action semantics:** Match the existing production behavior — what "drop a file" does (attach vs. revise CAD vs. chooser) is whatever the old DnD did. Document the resolved semantics in the Left Rail capability spec.
- **Preflight validation:** While dragging, validate against the same rules as click-upload (blocked extensions, file size limits, ITAR/access flags). If a dragged file is invalid, the drop overlay shows a **red rejection state** (visual highlight + tooltip naming the failed rule) so the user sees the rejection before releasing. On drop, accepted files run through the existing upload handler; rejected files surface the existing error UI.
- **Why it's here:** The old production page supports desktop DnD. The redesigned new architecture does not yet. This decision treats the gap as a **regression** to fix in Phase 1, not a new feature.

### D15. Assembly flow: minor presentation refresh only

- **Scope:** The assembly modal (Figma node `6784-68296`) is restyled to match the new shell — typography, spacing, button styling, scrim, dismissal patterns — so it doesn't visually break against the redesigned page. **Logic is unchanged.**
- **Trigger unchanged:** The `assemblyPartModalStep` URL param continues to auto-open the modal when assembly components exist and the process is not 3D printing.
- **Header non-interference:** The new header (Prompt 5 surface) must not block, clip, or steal focus from the assembly modal.
- **Capability assignment is TBD:** The modal is page-level chrome triggered by a URL param. It will live in the **page-shell capability spec** unless delta-spec writing reveals it should be split out. We do **not** create a separate `part-configuration-assembly-flow` capability for Phase 1.

### D17. Single global scroll with sticky rails (desktop + tablet)

The page uses a **single global scroll**. The header is **fixed** (pinned to the viewport top). The center form scrolls naturally with the page. The left and right rails use **CSS `position: sticky`** with a top offset that respects the fixed header so they pin **below** the header (not under it). There are **no nested scroll containers** anywhere — neither rail nor the form has its own scrollbar.

**Tall-content behavior (standard `position: sticky`):**

- When a rail's content fits within the viewport (minus header height): the rail pins to the top of the visible area as soon as the user scrolls past it.
- When a rail's content is **taller** than the viewport (e.g., MANUAL_QUOTE Buy Box with a long expanded reasons list, or a Left Rail with many DFM rows): the rail scrolls naturally with the page until its **bottom edge** reaches the viewport bottom, then pins so the user can scroll the rest of the page while still seeing the rail's bottom.
- This is standard CSS sticky behavior; no internal scroll inside the rail, no clipping, no JS scroll management.

**Scope:**

- **Desktop and tablet** (multi-column layouts) — both rails are sticky.
- **Mobile** — single-column layout; sticky-rail rules don't apply. The Buy Box sticky bottom bar (D1) is the only sticky element on mobile.

**Modal interaction:**

- When a modal opens (Volume Discount, Change Process, View All, `UnsavedChangesModal`, Assembly modal), the rails' sticky behavior follows standard marketplace modal patterns — body scroll lock or scroll-behind is per the modal primitive, not specified here.

### D16. Host callbacks from the form package

Three host callbacks the form invokes that the page must wire:

- **`onAttachDrawings(files)`:** invoked when the user attaches drawings via an `attachmentRequired` menu item. The page wires this to the existing `addDrawings` host handler (the same function the ellipsis menu and Files section call).
- **`onReviseCad()`:** invoked when the user activates "Revise CAD" on a `modelCompatibility` menu item. The page wires this to the existing Revise CAD host handler (the same function the ellipsis menu calls).
- **`onUnanchoredUpgradeMessages(messages, level)`:** invoked when a requirements-document upgrade emits messages whose `displayContextId` doesn't match a currently-rendered item. The page renders these as toasts grouped by severity level and returns a `clearAction` so subsequent batches replace prior toasts rather than stacking.

These are **page-shell** responsibilities even though the trigger originates in the form. They appear in the `part-configuration-page-shell` capability spec.

### D19. Analyze modal

The Analyze experience is a **page-level modal**, not a Left Rail content swap. This is a change from earlier framings that placed Analyze inside the rail. The modal has its own Figma frames: desktop `2939-5237`, mobile `3211-14199`.

- **Trigger:** the **Analyze button** in the Left Rail (gated on DFM data being available — same gating as the original speckit; unchanged).
- **Surface type:** modal, **not** a swap of the Left Rail's content. The Left Rail behind the modal stays in its default view.
- **Content:** 3D viewer in analysis/inspection mode, **Manual Quote reasons**, and **DFM checks**. Visual treatment per Figma; not duplicated here.
- **Desktop layout:** does **not** cover the full page (per Figma `2939-5237`). The page underneath is partially visible.
- **Mobile layout:** **full-screen** overlay (per Figma `3211-14199`).
- **Close behavior:** standard marketplace modal dismiss patterns (scrim click, Escape, close button); mobile may also use back-gesture per platform conventions.
- **Capability assignment:** lives in `part-configuration-page-shell` as a page-level modal, consistent with the Change Process modal (D6) and the Assembly modal (D15). The Left Rail owns the **trigger button** only.

**Content duplication with Buy Box and Left Rail:**

- The Analyze modal's MQ reasons mirror the **same underlying data** the Buy Box renders in its MANUAL_QUOTE state (D2). They are display-only references — not separate state. The user's expand/collapse interaction in one surface does not have to drive the other; treat them as independent presentations of the same source.
- The Analyze modal's DFM checks similarly mirror the Left Rail's DFM checklist (D8 / Section 5 in `tasks.md`). Same source data, independent presentation.
- The `Buy Box State Changed` analytics event (D13) and `MQ Reason Viewed` event still fire for Buy Box interactions only. The modal gets its own `Analyze Modal Opened` event; whether MQ-reason interactions inside the modal emit additional events is integration-verified per Figma + production parity.

### D20. Page-shell loading state

The page-shell renders a **loading state** while initial menu, requirements, tier, and CAD-context data are being fetched. This is **distinct** from the form package's missing-menu state (its FR-035), which applies after the page has handed the form a null/absent menu.

- **Trigger:** initial page mount, before the menu document, initial requirements, Buy Box tiers, and CAD context all resolve.
- **Visual:** per Figma "Customer View — Loading" variant inside Configuration Form Desktop (`7253:53392`); not duplicated here. The Buy Box, Process selection, Left Rail, and Header MAY each render their own placeholder/skeleton states per Figma during this period.
- **Transition out:**
  - All required data resolves → page transitions to the interactive form (or the form's missing-menu state if the menu is null/absent).
  - Initial fetch fails → surfaces an error per D18 (page-side error states) and matches production parity for retry behavior.
- **Out of scope of this state:** repricing-pending UI (D3, in-flight `quotePart` after the page is interactive), the form's missing-menu state, and form-internal upgrade flows.

### D18. Page-side error states

For error categories the form package owns (its own render boundary, missing-menu state, material-search timeout, upgrade messages), see D7, D12, and D16. The page-side error categories below cover failures the page itself triggers or routes. Visual treatment matches Figma + production parity; this section records only behavioral expectations.

**`quotePart` failure (network error, 5xx, malformed response — distinct from cancellation per D3):**

- The Buy Box surfaces an error state per Figma; the previously displayed price/tiers MUST NOT silently revert to a stale value or appear normal.
- The Proceed to Quote Summary CTA stays governed by D2 — `quoteOrdered` is still the only disable case. A failed `quotePart` does not by itself disable the CTA.
- User-triggered retry happens implicitly when the user changes any input that triggers a new `quotePart` call. Auto-retry behavior matches production parity (no auto-retry unless production currently retries) — verify during integration.

**`savePart` / `updatePart` failure (mid-save sequence):**

- The user remains on the page (no `navigateAway`).
- The form's `locked` flag (D4) clears so the user can edit and retry; selection state is preserved.
- The user sees an error message per Figma + production parity (toast, modal, or inline — match existing).
- `UnsavedChangesModal` does not auto-reopen; the user re-initiates Proceed or Cancel manually.
- Partial failures (e.g., drawings uploaded but `updatePart` failed) follow the existing `savePart` sequence's recovery rules — frozen contract per `.cursorrules` #4. Do not re-implement recovery in the page-shell.

**Page-level React error boundary:**

- The page shell wraps everything outside the form embed in a marketplace-standard React error boundary, so a render error in the header, Buy Box, Left Rail, Process selection, or any page-shell modal shows a fallback UI rather than blanking the host route.
- This is **separate from** the form package's own boundary (FR-035 in v3): the form's boundary catches errors **inside** the form subtree; the page-shell boundary catches everything else.
- Fallback UI follows marketplace error patterns; the boundary surfaces an error to the host's error-reporting layer per existing conventions.

## Risks / Trade-offs

- **Two-team coordination.** This change and `019-manufacturing-options-form` ship in parallel. The embed contract (props, signals, callbacks) is the seam; both teams must agree on its shape before delta-spec writing finalizes. Drift here causes integration churn at the worst possible time.
- **Stacked debounces.** The form's whole-output debounce + the page's 300ms `quotePart` debounce mean repricing can lag perceptibly if either window is generous. See D3 for mitigation.
- **Card UI ↔ menu options mismatch.** The "top N cards + View All" approach assumes the menu supplies recommendation ranks for the relevant questions. If a process menu doesn't, View All becomes the only browsing path and the cards become a static slice. Form-package concern, but the page should know.
- **Parts in Quote dirty switch.** Switching parts mid-edit through the dropdown introduces a new entry point for `UnsavedChangesModal`. Copy and behavior must match Cancel exactly to avoid two near-identical modals.
- **Mobile sticky bar + browser chrome.** iOS Safari address-bar shifting can collide with the sticky bar; needs visual QA at multiple device sizes.
- **DnD overlay vs. other drag interactions.** A page-wide drop overlay can interfere with intra-page drag interactions (e.g., the 3D viewer, accordion reordering if added later, browser text drag). Mitigation: only activate the overlay when the dragged item carries `Files` in `dataTransfer.types`, and confirm in QA against current production drag interactions.
- **Big Quote layout.** Allowing the same Buy Box to render 6-figure totals without a separate state means typography and grid constraints must be tested at the high end.
- **Capability overlap with `buyer-experience` host-app requirements in the form package's spec.** If those overlap requirements drift independently from this change's, the same surface is specified twice. See O7.

## Open Questions

### O1. ~~REC: wrap or replace?~~

**Resolved 2026-05-07:** The form package PR `xometry/marketplace-web-frontends#497` replaces REC. Legacy REC retires; this change embeds `@marketplace/requirements-manufacturing-options-editor`. `.cursorrules` Frozen Contract #2 updated.

### O2. ~~State / dirty / submission-readiness ownership~~

**Resolved 2026-05-07:** Form owns selection state and emits `dirty` + `readyForSubmission` + validity payload. Page bridges via D5. Frozen Contracts #6 and #7 in `.cursorrules` updated to describe the bridge and the form/store split.

### O3. ~~Card UI ↔ form vocabulary~~

**Resolved 2026-05-07:** Cards with menu-defined `displayCount`. Search appears when `displayCount < total`. The original speckit's "hardcoded for Subprocess/Tech/Material/Finish + ≤4 hide" rule is dropped. Owned in the form spec.

### O4. ~~Three "out of scope" reversals~~

**Resolved 2026-05-07:**

- **Process expanded default:** moot — Process is **outside** the form's accordion (page-shell control with no expand/collapse), so the form's all-collapsed first-load rule does not apply (D6).
- **Manual Quote tag on individual card options:** removed from `.cursorrules` out-of-scope. The form mandates this tag on every surface where the option appears.
- **Enhanced Explore Materials modal:** visual redesign in Phase 1 (delegated to form spec); behavior changes remain Phase 2.

### O5. ~~Geometry / discrepancy detection ownership~~

**Resolved 2026-05-07:** The form re-evaluates geometry-dependent option states from a CAD context the page provides (geometry summary, supplemental-drawings flag, model type). D7 rewritten.

### O6. ~~Material-search 2-second timeout outcome~~

**Resolved 2026-05-07:** The form aborts the request, emits an error to the host, and tells the user the form may be considered filled out as-is. Selections preserved. The original speckit's "flip to MANUAL_QUOTE" outcome is overridden.

### O7. Host-app capability overlap with the form package's spec

The form package's PR #497 spec includes six host-app requirements that touch surfaces this change also specifies:

| Form-package requirement | This change's overlap |
|---|---|
| Configure Part page in `buyer-experience` (route `quoting/quote/[quoteId]/[partId]`, `PartConfigurationPanel`, `ConfigurePartHeader`) | `part-configuration-page-shell` (route, layout, header) |
| Menu-accurate accordion region (`ConfigurationAccordion` consuming package exports) | `part-configuration-requirements-form` (embed slot) |
| Staff-only presentation for internal tooling (`StaffOnlyBadge`, `staffViewActive`, `isStaffView`) | `part-configuration-header` (staff badge) |
| Internal menu editor route (`(utils)/internal/test-menu-editor`) | None (out of our scope) |
| `lib/requirements-service` HTTP client module | None (host wiring) |
| Menu-mapping regression tests (`mapMenuToAttributes`, `menuOptionIdLabels`, `buildLiveRequirements`, `buildLegacyRequirementsDocument`) | None (test infra) |

Resolution must pick one of:

- **Defer to v3** for the overlap surfaces — narrow this change's `part-configuration-page-shell` and `part-configuration-requirements-form` to "everything not in v3."
- **Ask v3 to remove** host-app requirements — keep the form package's spec package-scoped; this change owns all page-side requirements.
- **Co-own** with explicit cross-references in both specs (drift risk).

This is a coordination question, not a behavior question. Until resolved, the page-shell and form-embed delta specs cannot be finalized without potentially restating what the form package already specifies.

### O9. "Save your configuration" copy in Buy Box Figma vs. D4 (no Save button)

The Buy Box Figma frame (`7253:53391`) contains text nodes referencing a Save action:

- `"Save your configuration to select a lead time. Production speed, shipping, and tariffs may increase cost."`
- `"Save your configuration and select a lead time to see alternative pricing options."`
- `"Save your configuration to select a lead time. Shipping and tariffs might increase cost."`

D4 explicitly removed the Save button — the only primary action is "Proceed to Quote Summary" (which routes through `UnsavedChangesModal` to invoke the existing `savePart` flow). One Figma alternate already reads `"Proceed to Quote Summary to select production speed."`, suggesting the Save-copy variants are stale.

Two interpretations:

- **Designer copy is stale.** Update Figma to use `"Proceed to Quote Summary…"` everywhere; D4 stays.
- **The design implies a separate Save action.** D4 is wrong and the page needs a Save trigger somewhere (button or link). The "lead time" coupling in the copy suggests this might be specifically about lead-time selection, but the spec doesn't currently describe such a flow.

Resolution required with design + product. Until resolved, engineers building the Buy Box should follow D4 and use "Proceed to Quote Summary" copy.

### O8. Page's role in form-emitted analytics events

The form package emits per-field analytics events directly through `@marketplace/analytics` (Segment) for every user input action on a menu item, including selecting/deselecting options, toggling checkboxes, choosing radios, changing numeric inputs, editing free-text (debounced), opening help popovers, opening "Show all" / "View All" modals, and triggering attachment or "Revise CAD" actions. The form package also exposes an optional host analytics callback.

Two paths:

- **Trust the form's direct Segment emission.** Page-side instrumentation only covers page-only events (Buy Box, Parts in Quote, Left Rail files, MQ friction, Proceed/Cancel, Process change, page-shell errors). Cleanest; no risk of double-emit.
- **Consume the form's host callback and forward** through the page's existing analytics path. Allows the page to enrich form events with page-level context before forwarding, but risks double-emit if the form continues to also emit through `@marketplace/analytics` in parallel.

Resolution required before Section 9 instrumentation work begins.
