## Why

The Part Configuration page (`/quoting/quote/:quoteId/:orderedPartId`) is the primary instant-quote configuration surface. Today it suffers from low-engagement primitives (legacy `<select>` controls, removed Configure/Analyze tabs at 0.6% click rate, a header search at <1% engagement), no clear handoff between automatic and manual quote states, and a "Incomplete Configuration" UX that backend smart-defaulting now obviates. This change redesigns the page as a UI **shell** for **BX 2.0** without altering the data contracts the page already produces.

The redesign **embeds** the new `@marketplace/requirements-manufacturing-options-editor` package (PR `xometry/marketplace-web-frontends#497`) as the configuration form. The legacy REC CDN bundle is being retired. The page's existing store, save flow, navigation, and repricing endpoints remain **frozen contracts** (see `.cursorrules`). The new value is in layout, presentation, navigation, the Process selection control above the form, and analytics.

## What Changes

- **3-column desktop / 2-column tablet / single-column mobile** layout with a sticky bottom Buy Box on mobile.
- **Single global page scroll** with a **fixed header** pinned to the viewport top. On desktop and tablet, the **left and right rails use CSS `position: sticky`** so they remain visible while the center form scrolls. No nested scroll containers anywhere on the page.
- **Buy Box** rendered as an explicit two-state machine (`AUTO_QUOTE` / `MANUAL_QUOTE`) with percentage-savings discounts, a **volume-discount modal** on desktop (and a **side drawer** on mobile that layers over the Buy Box bottom sheet), replacing the inline expanded table from current production. Includes Additional Lead Times preview.
- **Process selection** sits **above** the configuration form (visually appears to be part of the same menu but is **not** a question inside the form's accordion). Read-only in place; clicking opens a **Change Process modal** that lists applicable processes only. Selecting a process triggers the host to load a new menu document and pass it to the form, which then resets per its own rules. No expand/collapse on this control.
- **Configuration form** is the embedded `@marketplace/requirements-manufacturing-options-editor` package. The page provides menu, viewer context, CAD context, initial requirements, and a `locked` boolean for save flows; receives `onChange`, `dirty`, `readyForSubmission` + validity, error, model-compatibility, and unanchored upgrade messages; wires `onAttachDrawings`, `onReviseCad` callbacks. Form internals (option presentation, search, View All, geometry warnings, staff-only treatment, error boundary, missing-menu, normalized-material 85% / 2.0s rules, Manual Quote tag on options, etc.) are owned by `019-manufacturing-options-form`.
- **Left Rail** owns part viewer, DFM checklist, an **Analyze button** (gated on DFM data availability) that opens an **Analyze modal** (page-level surface — desktop Figma `2939-5237`, mobile Figma `3211-14199`; not a rail content swap; replaces the removed Analyze tab), and a Files / Manage Files section at the bottom (header attach is removed). Restores **desktop drag-and-drop file upload** (page-wide drop overlay with preflight validation) — present in old production, missing from the new architecture; mobile DnD remains deferred.
- **Header** gets a new "Parts in Quote" dropdown (data from `useQuoteSummaryAppApi(quoteId)`), an ellipsis menu (Revise CAD / Upload Drawings / Attach Files / Remove Part), and removed Configure / Analyze tabs.
- **Mobile** uses standard Xometry mobile navigation, a sticky bottom price bar that expands into a bottom sheet, and a full-screen overlay for long search lists (form-owned).
- **Staff** behavior, ITAR, `quoteOrdered` read-only mode, 2D thickness handling, and deep-link query params remain at parity with production.
- **Assembly flow** (Figma node `6784-68296`) gets a **minor presentation refresh** so its modal chrome matches the new shell (typography, spacing, button styling, dismissal patterns); underlying logic — `assemblyPartModalStep` query-param trigger, multi-body handling, save sequence — is unchanged.
- **Analytics** instruments an A/B conversion test across global, Buy Box, page-shell, MQ friction, Parts in Quote, file management, and staff/error events. Per-field configuration-form events are emitted by the form package directly through `@marketplace/analytics` — see Open Question O8 for the page's role.

## Capabilities

### New Capabilities

- `part-configuration-page-shell`: Outer page frame, route + deep-link params, scroll-to-hash, **Proceed to Quote Summary** CTA + Cancel link (no separate Save button — save flow is invoked through Proceed via `UnsavedChangesModal`), `quoteOrdered` read-only behavior, **Process selection control + Change Process modal**, **Analyze modal** (triggered from the Left Rail), access gate, host toasts for unanchored upgrade messages from the form.
- `part-configuration-buy-box`: Right-rail Buy Box with `AUTO_QUOTE` / `MANUAL_QUOTE` enum, debounced `quotePart` repricing, volume discounts (modal on desktop, side drawer on mobile), Additional Lead Times, and trust-content slot. Mobile sticky bar lives here.
- `part-configuration-requirements-form`: **Page-side embed contract** for the `@marketplace/requirements-manufacturing-options-editor` package. Defines the embed slot location in the center column, prop forwarding (menu, viewer context, CAD context, initial requirements, `locked`), the bridge from form signals (`dirty`, `readyForSubmission`, error, model-compatibility, unanchored upgrade messages) into the store and page-level dirty roll-up, and host callback wiring (`onAttachDrawings` → existing `addDrawings`; `onReviseCad` → existing Revise CAD handler). Form internals are explicitly delegated to `019-manufacturing-options-form`.
- `part-configuration-left-rail`: Part viewer, DFM checklist (with Critical auto-expand), **Analyze button** that opens the page-level Analyze modal, Files / Manage Files section, inline file rename, and desktop page-wide DnD upload overlay.
- `part-configuration-header`: Breadcrumb, part metadata + staff badge, Parts in Quote dropdown, ellipsis menu, and mobile compact header.
- `part-configuration-analytics`: A/B and product analytics events for the redesign (page-side surfaces only — see O8 for the form-side relationship).

### Modified Capabilities

None — there are no existing OpenSpec capabilities for this page; the Phase 1 scope ADDS new capabilities only. Behavior parity with the current production page is enforced through the `## Out of Scope` and frozen-contract sections of each spec rather than through `MODIFIED` deltas.

There is, however, a **capability overlap** with `019-manufacturing-options-form`'s host-app requirements (Configure Part page in `buyer-experience`, accordion region, internal menu editor, requirements-service HTTP client, regression tests). See Open Question O7.

## Impact

**Code surfaces touched (Phase 1):**

- Page shell route, layout, Proceed/Cancel handlers — wrappers only; existing `savePart`, `navigateAway`, `getQuoteSummaryPageUrl` unchanged.
- Buy Box component(s) — new presentation, same `quotePart` integration with 300ms debounce + `CanceledRequestError` cancellation.
- Process selection control + Change Process modal — new page-shell components.
- Configuration form embed slot — mounts `@marketplace/requirements-manufacturing-options-editor`, passes existing host-side inputs, bridges form signals into the store, wires `onAttachDrawings` / `onReviseCad` to existing handlers, renders unanchored upgrade messages as host toasts.
- Left Rail viewer + DFM + files — new layout; existing 3D viewer reused; desktop drag-and-drop file upload restored as a page-wide drop overlay with preflight validation feedback.
- Header + ellipsis menu + Parts in Quote dropdown — new components; existing handlers (Revise CAD, `addDrawings`, etc.) unchanged.
- Mobile responsive layouts and sticky drawer.
- Analytics instrumentation across page-side surfaces.

**Frozen / unchanged (do not modify):**

- `PartConfiguration` payload + `toQuotePartRequestArgs`
- `quotePart` API and its debounce/cancellation pattern
- `savePart` save sequence (ITAR → staff modal → `updatePart` → drawings → navigate)
- `navigateAway` / `getQuoteSummaryPageUrl` rules
- `partConfigurationsAreEqual` dirty detection (page-level snapshot only — form's selection-level dirty is bridged in)
- `useModifyPartStore` as the page-level state source

**Out of scope (Phase 2 or deferred):**

- Incomplete Configuration state (replaced by backend smart defaulting)
- Price and lead time deltas
- Compare configurations
- Auto-save / re-set configuration
- Inline cheaper/faster suggestions
- Enhanced Explore Materials modal **behavior** changes (Phase 2). The **visual** redesign for **CNC** (Figma `4988:78895`) is **in Phase 1** and is **delegated** to `019-manufacturing-options-form` (rich-mode View All) — behavior matches the existing modal. **Designs for other processes** (e.g., 3DP, IM) exist in Figma at `4429:78577`, `6446:44519`, `6448:73355`, `6010:63552` and ship **post-Phase-1** under the same delegated capability.
- Drag-and-drop file upload on mobile
- Version History
- DFM flow enhancements
- "Big Quote" (6-figure) Buy Box variation — only ensure layout handles large values
- "Start New Quote" affordance in the header (a hidden frame exists in Figma at `4077:64024`; it relates to Quote Summary / dashboard flow, not this page)

**Open architectural questions** (tracked in `design.md`):

1. ~~REC: wrap vs. replace~~ — **Resolved (replace).** The page embeds the new `@marketplace/requirements-manufacturing-options-editor` package; legacy REC retires.
2. ~~Form state / dirty / readiness ownership~~ — **Resolved.** Form owns selection state and emits `dirty` + `readyForSubmission`; page bridges into the store-level dirty roll-up.
3. ~~Card UI vocabulary~~ — **Resolved.** Cards with menu-defined `displayCount`. Search appears when `displayCount < total`. The hardcoded "Subprocess/Tech/Material/Finish + ≤4 hide" rule is dropped.
4. ~~Three "out of scope" reversals~~ — **Resolved.**
   - Process expanded default: moot — Process is **outside** the form's accordion (page-shell control with no expand/collapse), so the form's all-collapsed first-load rule does not apply.
   - "Manual Quote tag on individual card options": removed from out-of-scope — the form mandates this tag on every surface where the option appears.
   - Enhanced Explore Materials modal: visual redesign in Phase 1 (delegated to form spec); behavior changes remain Phase 2.
5. ~~Geometry / discrepancy detection ownership~~ — **Resolved.** The form re-evaluates geometry-dependent option states from a CAD context (geometry summary, supplemental-drawings flag, model type) supplied by the page.
6. ~~Material-search 2-second timeout outcome~~ — **Resolved.** The form aborts the request, emits an error to the host, and tells the user the form may be considered filled out as-is. Selections preserved. (No "flip to MANUAL_QUOTE" — the original speckit's outcome is overridden.)
7. **Open — Host-app capability overlap.** `019-manufacturing-options-form` includes host-app requirements for `buyer-experience` (Configure Part page, accordion region, staff-only presentation for internal tooling, internal menu editor route, requirements-service HTTP client, menu-mapping regression tests) that overlap with this change's `part-configuration-page-shell` and `part-configuration-requirements-form` capabilities. Resolution should pick one of: defer to v3 for those host-app pieces (narrowing our spec); ask v3 to remove host-app requirements; or co-own with cross-references.
8. **Open — Analytics path.** The form package emits per-field analytics events through `@marketplace/analytics` (Segment) and exposes an optional host callback. The page can either consume that callback and forward through its existing analytics path (with double-emit risk) or trust the form's direct emission and only instrument page-only events (Buy Box, Parts in Quote, etc.). Decision needed before Section 9 instrumentation.
