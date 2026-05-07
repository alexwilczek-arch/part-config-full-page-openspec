> **Boundary with `019-manufacturing-options-form`:** Tasks here cover the **page shell and the embed contract** between the page and the form package (`@marketplace/requirements-manufacturing-options-editor`, PR `xometry/marketplace-web-frontends#497`). Form-internal work (option presentation, search behavior, Hatchworks confidence/timeout, recommendation ranks, geometry icons, error boundary, missing-menu state, `readyForSubmission` payload, staff-only question rendering, "Manual quote required" tag on options, multi-select rows, free-text debounce, requirements upgrade messages, per-field analytics emission) is owned by that change and is **not duplicated here**. See the **Capability boundary** section in `design.md`.

## 1. Foundations & alignment

- [ ] 1.1 Reflect resolved O1 (REC replaced) in `.cursorrules` Frozen Contract #2 and in proposal/design — **done in this change folder; verify in any subsequent edits**
- [ ] 1.2 Reflect resolved O2 (form/store dirty bridge per D5) in `.cursorrules` Frozen Contracts #6 and #7 and in proposal/design — **done; verify in any subsequent edits**
- [ ] 1.3 Reflect resolved O3, O4, O5, O6 in `.cursorrules` and design — **done; verify in any subsequent edits**
- [ ] 1.4 **Resolve open question O7 (host-app capability overlap with the form package's spec).** Pick: defer to v3 / ask v3 to remove host-app requirements / co-own. Update both specs accordingly.
- [ ] 1.5 **Resolve open question O8 (analytics path).** Pick: trust form's direct Segment emission / consume form's host callback and forward / hybrid. Update D13 and Section 9 below.
- [ ] 1.6 Confirm Figma node IDs (`7252-36122`, `7251-66792`, `7253-53391`, `7253-53392`, `2711-43666`, `6784-68296`, `4988-78895`) match the latest design file
- [ ] 1.7 Confirm Ant Design + design-system tokens are wired into the target app
- [ ] 1.8 Coordinate with the `019-manufacturing-options-form` team on the **Explore All Materials** visual redesign (Figma `4988-78895`): visual presentation only, behavior unchanged, CNC as a Phase 1 starting point. Confirm the form spec's rich-mode View All adopts this Figma frame for the CNC menu.

## 2. Page shell + routing

- [ ] 2.1 Create the 3-column / 2-column / 1-column responsive layout container per Prompt 1, with a **single global page scroll** (no nested scroll containers in the rails or form), a **fixed header** pinned to the viewport top, and **`position: sticky` left and right rails** on desktop and tablet that respect the header offset and use standard sticky behavior for tall content (scroll naturally until bottom edge reaches viewport bottom, then pin)
- [ ] 2.2 Wire the route `/quoting/quote/:quoteId/:orderedPartId` and pass through all deep-link query params (`autoConfigId`, `initialTab`, `assemblyPartModalStep`, `defaultOrg`, `partIdToCopy`) unchanged
- [ ] 2.3 Implement scroll-to-hash via `useScrollToLoadedElement` and add `data-scrollable-id` attributes on every major section
- [ ] 2.4 Implement the dirty-checked Proceed CTA (combines the form's `dirty` signal with `partConfigurationsAreEqual` against the page snapshot per D5; opens `UnsavedChangesModal` when dirty, else `navigateAway`)
- [ ] 2.5 Implement Cancel with the same dirty / `UnsavedChangesModal` flow
- [ ] 2.6 Implement `quoteOrdered` read-only behavior (CTA disabled, form embed receives a read-only flag, `onPartChange` no-op)
- [ ] 2.7 Wire `PermissionRequired` access gate
- [ ] 2.8 Build the **Process selection control** above the form (read-only in place, no expand/collapse) and the **Change Process modal** that lists applicable processes only; on selection, swap the menu document supplied to the form embed so the form resets per its own rules
- [ ] 2.9 Render **host toasts for unanchored upgrade messages** received via `onUnanchoredUpgradeMessages(messages, level)` from the form embed; group by severity level; capture and invoke the returned `clearAction` so subsequent batches replace prior toasts
- [ ] 2.10 Build the **Analyze modal** (D19): page-level surface that opens from the Left Rail Analyze button; contains the 3D viewer in analysis mode, Manual Quote reasons (display-only mirror of Buy Box D2 data), and DFM checks (display-only mirror of Left Rail data); desktop layout per Figma `2939-5237` (does not cover full page); mobile layout per Figma `3211-14199` (full-screen); standard marketplace dismiss patterns
- [ ] 2.11 Implement the **page-shell loading state** (D20): render placeholder/skeleton chrome per Figma "Customer View — Loading" variant in `7253:53392` while the menu, initial requirements, tier data, and CAD context resolve; transition to the interactive form (or the form's missing-menu state) on resolve; surface a fetch error per D18 on failure

## 3. Buy Box (desktop)

- [ ] 3.1 Implement the AUTO_QUOTE / MANUAL_QUOTE state derivation in a single hook/selector
- [ ] 3.2 Render AUTO_QUOTE: header tier + arrives-by, default tier "Cheapest", main price, percentage-off badge, "As Configured" summary, quantity stepper, Volume Discounts link, Proceed CTA, Cancel link
- [ ] 3.3 Implement quantity stepper with 300ms debounce + `CanceledRequestError` cancellation against `quotePart`
- [ ] 3.4 Implement the Volume Discount **modal on desktop** (replacing the inline expanded table) with dynamic threshold hiding, click-to-select-quantity (closes the modal on selection), and standard marketplace modal dismiss patterns (scrim, escape, close icon)
- [ ] 3.5 Implement the Volume Discount **side drawer on mobile** that layers over the Buy Box bottom sheet without dismissing it; same selection and dismiss semantics as the desktop modal; dismissing the drawer returns focus to the bottom sheet
- [ ] 3.6 Render Additional Lead Times rows for non-selected shipping tiers
- [ ] 3.7 Add the Trust Builder / ad-content slot below the Buy Box
- [ ] 3.8 Render MANUAL_QUOTE: messaging + **all active reasons with explanations, expanded by default** (per D2; intentional change from current production which exposes only the first reason); user MAY collapse the list manually; CTA "Proceed to Quote Summary"; remove the legacy search component beneath the MQ UI
- [ ] 3.9 Verify large-value layout (Big Quote) renders without overflow
- [ ] 3.10 Verify Buy Box sticky behavior on desktop and tablet: AUTO_QUOTE pins below the fixed header when shorter than viewport; MANUAL_QUOTE with all reasons expanded scrolls naturally and then pins at its container's bottom (standard `position: sticky` per D17); no internal scrollbar inside the Buy Box

## 4. Configuration form embed (page side only)

> Owned by **`019-manufacturing-options-form`** (form internals) and **delegated** here: option presentation (cards, multi-select rows, radios, etc.), inline search rules, "Select an option" copy, geometry warnings, Hatchworks confidence and 2s-timeout behavior, recommendation ranks, "View All" / "Show all" modal modes (rich vs. standard), missing-menu and error-boundary fallbacks, `readyForSubmission` payload shape, staff-only question rendering and yellow/Staff-only chrome, Manual Quote tag on options, free-text debounce, free-text minimum-length validation, mouse-wheel auto-blur on number inputs, per-question help popovers, requirements upgrade flow. **Do not implement these here.**

- [ ] 4.1 Build the page-side **embed slot** in the center column that mounts `@marketplace/requirements-manufacturing-options-editor` and passes the existing host-side props through (menu document, viewer context, initial requirements, CAD context, etc.)
- [ ] 4.2 Implement the **dirty bridge** per D5: subscribe to the form's `dirty` and `readyForSubmission` (with validity payload of missing fields) signals; combine with the page-level `partConfigurationsAreEqual` snapshot comparator to compute the page's overall dirty state used by Proceed and Cancel
- [ ] 4.3 Implement the page-level **`quoteOrdered` read-only override** so that when `quoteOrdered === true` the embed receives a read-only flag and `onPartChange` is a no-op regardless of the form's internal state (already partially covered by 2.6)
- [ ] 4.4 (Covered by 2.8) On Process change, swap the menu document supplied to the embed so the form re-initializes per its own "Replace menu and reset state" rule
- [ ] 4.5 Forward host-side inputs the form needs into the embed: CAD geometry properties, supplemental-drawings flag, current model type, viewer context (staff vs. customer), `showStaffFeatures` toggle state, **`locked` boolean** (true during the save sequence), and any host-supplied search adapter for remote/AI search
- [ ] 4.6 Surface the form's parent-error notifications at the page level — for material-search timeout (form aborts and notifies host per its own spec), the page shows a non-blocking message indicating the form may be considered filled out as-is; selections are preserved; the page does **not** flip the Buy Box to MANUAL_QUOTE on this signal
- [ ] 4.7 Wire **`onAttachDrawings(files)`** callback from the form embed to the existing host `addDrawings` handler so files attached via `attachmentRequired` items reach the same place ellipsis "Attach Files" puts them
- [ ] 4.8 Wire **`onReviseCad()`** callback from the form embed to the existing host Revise CAD handler so the per-item `modelCompatibility` "Revise CAD" control drives the same flow as the ellipsis menu's "Revise CAD"
- [ ] 4.9 (Covered by 2.9) Render **`onUnanchoredUpgradeMessages(messages, level)`** as host toasts grouped by severity with batch-replace via returned `clearAction`
- [ ] 4.10 During the save sequence (between user confirmation in `UnsavedChangesModal` and `navigateAway` completion), set `locked={true}` on the form embed; clear `locked` on save success or failure (without losing form selection state)

## 5. Left Rail

- [ ] 5.1 Render the existing 3D viewer + part filename + dimensions (W/H/D/Cubic) per Figma
- [ ] 5.2 Implement DFM checklist: collapsed default, summary line, expandable detail, auto-expand on Critical
- [ ] 5.3 Implement the **Analyze button** in the Left Rail (gated on DFM data being available, per the original gating); clicking opens the **Analyze modal** owned by the page-shell capability per D19. The Left Rail itself does **not** swap content when Analyze opens — it stays in its default view behind the modal.
- [ ] 5.4 Build the Files / Manage Files section at the bottom of the rail (count, list with truncation, Upload + Attach Files actions)
- [ ] 5.5 Implement inline file rename (renames the file, not the configuration name)
- [ ] 5.6 Confirm blocked extensions and file size limits remain unchanged
- [ ] 5.7 **Restore desktop drag-and-drop file upload** as a page-wide drop overlay (regression parity with old production); activate only when `dataTransfer.types` contains `Files` so other drag interactions are not blocked
- [ ] 5.8 Implement DnD preflight validation: while dragging, run the same rules as click-upload (blocked extensions, size limits, ITAR/access flags); show a red rejection state on the overlay (visual highlight + tooltip naming the failed rule) for invalid files before drop
- [ ] 5.9 On drop, route accepted files through the existing upload handler so action semantics (attach vs. revise CAD) match the old production behavior — document the resolved semantics in the Left Rail capability spec
- [ ] 5.10 Verify mobile remains **Browse Files only** (no DnD) and the page-wide overlay is not registered on mobile breakpoints
- [ ] 5.11 Verify Left Rail sticky behavior on desktop and tablet: rail pins below the fixed header when shorter than viewport; tall content (e.g., DFM expanded with many rows) scrolls naturally and then pins at its container's bottom (standard `position: sticky` per D17); no internal scrollbar inside the rail

## 6. Header + Parts in Quote + ellipsis

- [ ] 6.1 Render the breadcrumb (`Dashboard / Quote {quoteId} / [part file name]`) with the part-name segment as the Parts in Quote trigger
- [ ] 6.2 Render the metadata row (Part ID, Customer, Quoted On, Revision, Last Revised) and the staff badge gated by `showStaffFeatures`
- [ ] 6.3 Build the Parts in Quote dropdown using `useQuoteSummaryAppApi(quoteId)`; highlight the active part; include "Add More Parts to Quote"
- [ ] 6.4 Wire the dirty-check + `UnsavedChangesModal` before switching parts; clicking the active part closes only
- [ ] 6.5 Build the ellipsis menu with Revise CAD, Upload Drawings (`addDrawings`), Attach Files, Remove Part — using the existing handlers exactly
- [ ] 6.6 Remove the Configure / Analyze tab structure
- [ ] 6.7 Remove the top-level Upload Drawings button from the header

## 7. Mobile

- [ ] 7.1 Implement standard Xometry mobile navigation (hamburger, drawer, scrim, ≥48 pt rows, auth-aware)
- [ ] 7.2 Build the sticky bottom price bar that updates via the same debounced `quotePart` flow
- [ ] 7.3 Implement the bottom-sheet expanded Buy Box (swipe up / tap to expand, swipe down to dismiss)
- [ ] 7.4 Implement the touch-optimized quantity stepper
- [ ] 7.5 (Form-owned — do not implement here) Long inline-search results on mobile: presentation strategy (full-screen overlay, etc.) is owned by `019-manufacturing-options-form` because search is form-internal
- [ ] 7.6 Configure DFM section to default collapsed on mobile
- [ ] 7.7 Build the mobile compact header (Back + filename + ellipsis); Back matches Cancel behavior
- [ ] 7.8 Confirm drag-and-drop file upload is disabled on mobile (Browse Files only)

## 8. Staff features & edge flows (regression parity)

> Page-side staff parity only. **Staff-only question/option rendering inside the form** (yellow background, "Staff only" tag, omission for customer viewers, auto-enable from initial requirements) is owned by `019-manufacturing-options-form` and is **not** in this list.

- [ ] 8.1 Verify all **page-side** `showStaffFeatures` gated UI renders identically to today (header staff badge, "Show staff-only selections" toggle in header)
- [ ] 8.2 Verify the staff-only requirements modal still fires before `updatePart` in the save flow
- [ ] 8.3 Verify the "Show staff-only selections" toggle in the header drives the embed's viewer context (the form responds to viewer-context change per its own "Recompute on viewer or model-type change" requirement; the page does not render staff-only items itself)
- [ ] 8.4 Verify ITAR modal still fires during save and access flags are respected
- [ ] 8.5 Verify `assemblyPartModalStep` query param still auto-opens the assembly modal when applicable and the new header does not block it
- [ ] 8.5a Restyle the assembly modal chrome (Figma node `6784-68296`) to match the new shell — typography, spacing, button styling, scrim, dismissal — without changing the modal's logic or save behavior
- [ ] 8.6 **Research item:** the form package's spec does not mention 2D thickness handling. Confirm whether 2D thickness lives in the form package, the page, or somewhere else; document the answer here and either delete this task or expand it into concrete verification steps
- [ ] 8.7 Verify `useConfigQuery`, `autoConfigId` (with `partIdToCopy` and the `custom` normalization), `defaultOrg`, and `accountDefaultsForREC`-equivalent inputs are passed through to the form embed unchanged
- [ ] 8.8 Verify `useQuoteSummaryAppApi(quoteId)` powers both the form's compatible configurations and the new Parts in Quote dropdown

## 9. Analytics

> Pending O8 resolution: the form package emits per-field analytics events directly through `@marketplace/analytics`. The decision below determines whether 9.4 is a **listen-and-forward** task or a **trust-direct-emission** task.

- [ ] 9.1 Map every semantic event in the analytics spec to its platform event-name string
- [ ] 9.2 Instrument Section 1 (Experiment Viewed, Page Performance, Device Context)
- [ ] 9.3 Instrument Section 2 (Quantity Adjusted, Volume Discount Engagement, Proceed to Quote Summary Clicked)
- [ ] 9.4 **Decision pending O8.** Either: (a) trust the form's direct Segment emission for Section 3 events (Accordion Toggle, Configuration Option Selected, In-line Search Engagement, Discrepancy Triggered) and add nothing on the page side; or (b) consume the form's optional host analytics callback and forward through the page's existing analytics path. Update this task once O8 resolves.
- [ ] 9.5 Instrument Section 4 (Part Visualization Interaction, File Management Action, DFM Section Interaction, **Analyze Modal Opened** — renamed from `Analyze View Opened` per D19)
- [ ] 9.6 Instrument Section 5 — unified **`Buy Box State Changed`** event (per D13) covering page-load entry + every AUTO_QUOTE ↔ MANUAL_QUOTE transition; payload includes `to_state`, `from_state` (omitted on page load), `source` (`page_load` or `config_change`), `mq_reasons` (when `to_state = MANUAL_QUOTE`), `previous_state_duration_ms` (when `source = config_change`), and `configuration_change_caused_mq` (when both apply). This **supersedes** the original speckit's separate `Manual Quote Required` and `MQ to AQ Transition` events. **Keep** `MQ Reason Viewed` as a distinct event (fires when the user expands the MQ reasons list).
- [ ] 9.7 Instrument Section 6 (Parts in Quote Opened, Part Switched)
- [ ] 9.8 Instrument Section 7 (Staff-Only Selection Toggled, Configuration Rename, Error State Encountered)
- [ ] 9.9 Finalize Section 8 error taxonomy with the analytics team

## 10. Validation & cutover

- [ ] 10.1 Run `openspec validate --strict` and resolve any reported issues
- [ ] 10.2 Add the redesign behind a feature flag for staged rollout
- [ ] 10.3 Side-by-side QA against current production for each capability
- [ ] 10.4 Stakeholder sign-off per success criteria SC-001 through SC-004
- [ ] 10.5 Archive this change with `openspec archive` once shipped, promoting capabilities into `openspec/specs/`
