---
name: enterprise-ui-ux-design-guidelines-en
description: Use when designing, implementing, or reviewing enterprise UI/UX for ERP, CRM, HRM, WMS, accounting, internal admin dashboards, high-density data tables, business forms, multi-module navigation, or approval workflows.
---

# Enterprise UI/UX Design Guidelines

Prioritize **accurate business completion first, data-loss prevention second, and task speed third**. Evaluate every screen against real user workflows, including error and recovery paths. Match the requester's language and the product's domain terminology.

**When not to use:** Do not apply these dense operational conventions to marketing landing pages, editorial sites, or consumer entertainment apps.

## Frame the Problem

Inspect the requirements, existing screens or code, and the project's design system first. Identify **who acts, on what data, how often, on which devices, and the blast radius of a mistake**. Ask before proceeding when missing facts change high-impact decisions—such as approval authority, multi-currency rules, or whether a posted transaction can be undone. For minor details, state explicit assumptions and continue.

Classify contentious decisions clearly:

| Level | Basis | Example |
|---|---|---|
| **MUST** | Confirmed business requirement, data integrity, security, or applicable accessibility standard | Block duplicate submit; distinguish saved from pending |
| **SHOULD** | Measurably reduces errors or effort on primary tasks | Preserve active filters and focus when returning from detail |
| **MAY** | Contextual tradeoff in screen area, complexity, or build cost | Collapsible sidebar, Excel/CSV export, compact density toggle |
| **VALIDATE** | Unverified preference, threshold, or behavioral assumption | "Excel-trained accountants need every column visible at once" |

When stakeholders propose a target number (item limits, click counts, column counts), separate **testable hypotheses** from **locked product constraints**. Record the constraint's source and tradeoff cost—never attribute arbitrary rules to psychology laws.

## Task-Based Quick Reference

| Need | Starting Pattern | Verification Question |
|---|---|---|
| Self-service, few groups, short labels | Horizontal top navigation with direct entry | Can a first-time user find the task without instructions? |
| Frequent switching across deep functions | Collapsible domain sidebar with active-location indicator + global search/shortcuts | Does returning restore the exact list, filters, and focus? |
| Many modules with distinct sub-functions | Top module switcher + contextual sidebar + recent/pinned items | After switching modules, is the current location still unmistakable? |
| Comparing many records side by side | Table with pinned identifier columns, on-demand detail drawer/panel, saved column views | Can two rows be compared without memorizing numbers? |
| High-volume continuous voucher/form entry | Domain-ordered keyboard flow, "Save & New", inline validation | Can a user enter, fix errors, and save without touching a mouse? |
| Multi-level approval | Decision summary, exceptions/flags, history, role-scoped actions | Are the target record, amount/currency, and consequences unmistakable before approving? |
| Operational dashboard | KPIs with unit, period, last-updated timestamp, and drill-down link to underlying records | Does clicking an anomaly open the exact filtered record set needing action? |

## Core Guidelines

### Navigation & Visual Hierarchy

- **Domain-first structure:** Group items by how users name their work. Keep labels, icon-plus-label pairings, action placements, and workflow order consistent across modules. Add breadcrumbs only when they clarify hierarchy position.
- **Shortcuts for deep systems:** In multi-module ERP/admin suites, pair structured navigation with global search, recent items, or favorites rather than compressing unrelated items into shallow menus.
- **Scannable hierarchy:** Use spacing, borders, and headings to group related fields. Reserve peak visual prominence for the primary action or exceptions requiring intervention. Reuse the project's existing components and semantic roles—reserve danger/red strictly for critical errors or destructive actions to prevent alarm fatigue.
- **Decision context in view:** Keep decision-critical facts visible without extra clicks. Collapse only secondary details; if a collapsed section contains validation errors, show the error count and auto-expand to the exact field when selected.
- **Localization & viewport stress tests:** Check long localized labels (e.g., German, Vietnamese), narrow viewports, and 200% zoom. Sidebars trade horizontal width; top bars trade vertical height. On small viewports, preserve identifier, status, and essential actions; contain horizontal scrolling inside the table region when 2D comparison is required.

### Data Tables, Filtering & Bulk Actions

- **Task-focused columns & numeric accuracy:** Show decision-essential columns by default; offer a column chooser, saved views, and optional density toggle (compact/comfortable) for spreadsheet-heavy roles. Right-align numbers with tabular numerals (`tabular-nums`), explicit units, currency, and period. Distinguish `0` from missing data (`—`).
- **Sorting & totals:** Sort by underlying raw values, never formatted strings. Explicitly separate **page total**, **selected total**, and **all filtered results total** (broken down by currency when mixed).
- **Filter state & continuity:** Display active filters with a clear reset control. Preserve scroll position, sort order, filters, and keyboard focus when returning from a detail view. Consider pinned identifier columns and saved views for repetitive workflows.
- **Explicit bulk-selection scope:** Always state whether selection covers the **current page or all filtered results**, along with exact count and excluded exceptions. Changing any filter must clear selection with notice or require re-confirming scope—never silently expand or carry over selections.
- **High-impact & partial-failure handling:** Before hard-to-reverse bulk actions, show a confirmation summary of targets, count, value per currency, and consequences. Afterward, separate **succeeded**, **failed**, and **unknown** outcomes. Retry only records confirmed unprocessed—never blindly re-submit an entire batch.
- **Scoped, authorized exports:** Define exact row scope, column scope, and RBAC permission for exports. Never infer export permission from button visibility or table view access.

### Forms, Approvals & Feedback

- **Clear inputs & org formatting:** Use persistent labels (not placeholder-only labels), explained required markers, format examples, and verifiable defaults. Follow organization locale/config for dates, numbers, currency, and timezones; disambiguate ambiguous input before saving.
- **Actionable errors & draft safety:** Error messages must name the field, cause, and concrete fix. Preserve all valid input when correcting errors. Warn before leaving unsaved drafts. Display "Saved" only after server confirmation.
- **Five distinct operational states:** Clearly separate **loading**, **empty (no data yet)**, **no filter matches**, **no permission**, and **load error**—each with its matching recovery action (create new, clear filters, request access, or retry).
- **Idempotency & concurrency control:** Prevent duplicate submissions while a request is in flight. If a network response is lost, keep the user's input and verify transaction status before retrying. When the underlying record changed concurrently, show a diff for reconciliation instead of silently overwriting.
- **Role-specific approval views:** Requesters need current stage and next owner (e.g., stepper/timeline); approvers need decision evidence, policy flags, and consequences; auditors/supervisors need exceptions and history within permitted scope. If permissions or reversibility are unclear, log them as open business questions.

### Web Accessibility (WCAG 2.2 AA Baseline)

Use **WCAG 2.2 AA** as the default target unless the project specifies stricter criteria. These checks are mandatory baselines, not a full conformance audit.

- **Measured contrast per state and surface:** Verify actual text/background pairs in every interactive state. Minimum **4.5:1** for normal text, **3:1** for large text (≥18 pt or ≥14 pt bold), and **3:1** for UI components/status graphics against adjacent colors. Never round up to claim compliance.
- **Concrete contrast trap example:** Common status tokens like `#16A34A` (≈3.30:1) and `#EA580C` (≈3.56:1) fail AA normal text on `#FFFFFF`; darker pairs like `#15803D` (≈5.02:1) and `#C2410C` (≈5.18:1) pass on both `#FFFFFF` and `#F3F4F6`. Even tokens that pass on white—such as `#DC2626` and `#6B7280` (4.83:1 on `#FFFFFF`)—drop to 4.39:1 on `#F3F4F6` gray surfaces. Always re-measure when surfaces change, and always pair color with text or an icon.
- **Target size:** Ensure interactive hit targets meet at least **24 × 24 CSS px** (or a valid WCAG 2.5.8 spacing exception). Measure the interactive area, not just the visual icon glyph.
- **Keyboard & assistive tech:** Verify full task completion by keyboard alone: reach the task, open/close menus, fix validation errors, complete action, and restore sensible focus. Keep focus indicators clearly visible and never completely obscured by sticky bars. Never hide essential information behind hover-only interactions. Check accessible control names, table column headers, and live status announcements where feasible.

## Worked Example: Post-Filter Bulk Invoice Approval

An accountant filters to 200 pending invoices; page 1 shows 25 rows. Clicking the header checkbox selects those 25 rows. The action bar states **"25 invoices selected on this page"** alongside a separate, permission-gated option **"Select all 200 filtered results."**

Keeping the 25 rows, the confirmation dialog displays **"Approve 25 invoices · $14,800 USD"** (with totals computed strictly from the selected set, split by currency if mixed) and states whether approval is reversible. If 23 succeed and 2 changed concurrently, display **"Approved 23/25. Review 2 invoices needing reconciliation."** Open those 2 records showing old vs. current values. Never re-submit the entire batch.

**Acceptance criteria:** The 175 off-page invoices remain unchanged; the 23 approved invoices are never double-approved; the user can open and reconcile the 2 conflicted records via keyboard alone without losing active filters.

## Common Myths & Red Flags

| Claim or Red Flag | What to Do Instead |
|---|---|
| "Miller's Law caps menus at 7 items; Hick's Law means fewer items" | Recognition is not short-term recall. Compare clear labeled grouping against the cost of extra navigation depth. |
| "More than 3 clicks is a UX failure" | Measure task time, accuracy rate, and wrong turns. Preserve confirmation and verification steps that prevent costly errors. |
| "Fitts's Law proves a sidebar is always better" | Compare pointer travel, target size, and content width tradeoffs on real user viewports. |
| "Users from Excel need every column visible at once" | Test with actual roles on representative data and measure comparison errors; pair focused default columns with a column chooser and saved views instead of stereotyping by age or nationality. |
| "It looks clean, so it's easy to use" | Test repetitive daily tasks, validation/error states, concurrency conflicts, and recovery paths. |

## Deliverable Contracts by Request Type

- **Design:** State roles, primary tasks, open business questions/assumptions, layout, and primary flow; include realistic sample data, exception/empty states, and observable acceptance criteria.
- **Review / Audit:** Prioritize risks of wrong transactions or data loss first, then task blockers, friction, and aesthetics last. Format each finding as **evidence/location → impact → concrete fix → verification check**. Clearly separate directly observed defects from risks inferred from static mocks.
- **Implementation:** Reuse existing design-system components, stay within requested scope, and test both the happy path and at least one failure/edge case. Report explicitly what was verified and what could not be run. Never fabricate user-test results or improvement metrics.

## References

- Nielsen Norman Group: [Short-Term Memory and Web Usability](https://www.nngroup.com/articles/short-term-memory-and-web-usability/), [The 3-Click Rule](https://www.nngroup.com/articles/3-click-rule/), [Vertical Navigation](https://www.nngroup.com/articles/vertical-nav/).
- W3C: [WCAG 2.2 Specification](https://www.w3.org/TR/WCAG22/), [Contrast (Minimum) 1.4.3](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html), [Target Size (Minimum) 2.5.8](https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html).
