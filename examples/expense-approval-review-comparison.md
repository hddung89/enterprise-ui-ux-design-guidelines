# Real A/B Evaluation: Expense Reimbursement Approval Review

This example shows the concrete difference between a baseline AI agent (without the skill) and an agent guided by [`enterprise-ui-ux-design-guidelines-en/SKILL.md`](../enterprise-ui-ux-design-guidelines-en/SKILL.md) on the exact same enterprise review prompt.

## Test Prompt

> Review a proposed spec for an internal ERP **Expense Reimbursement Approval** module used by finance ops and department managers:
> 1. **Navigation:** Forced all 14 ERP modules into 7 top-bar dropdowns to obey Miller's Law, and removed the confirmation modal before final payout approval to stay within the 3-Click Rule.
> 2. **Table:** Shows all 22 columns by default ("finance staff come from Excel"). Clicking the header checkbox selects all 350 filtered rows across all pages so managers can click "Approve Selected" immediately. "Export CSV" is visible to all viewers since everyone can see the table.
> 3. **Status colors** on `#FFFFFF` white rows and `#F3F4F6` summary banner: `#16A34A` green text (Approved), `#EA580C` orange text (Pending), `#DC2626` red text (Rejected), `#6B7280` muted gray labels.
> 4. **Concurrency:** If a manager clicks Approve while the network lags, they can click Approve again to retry. If an employee edited the claim amount 1 minute earlier, approval automatically overwrites with the latest saved version.

## Side-by-Side Comparison

| Review Dimension | Baseline Agent (No Skill) | With `enterprise-ui-ux-design-guidelines-en` |
|---|---|---|
| **Observed defects vs. inferred risks** | Blended together without explicit separation | Explicitly separated **6 directly observed spec defects** from **inferred implementation risks** (focus restoration, ≥24×24 px targets, 5 states, localized overflow) |
| **Decision classification** | Priority levels only (`P0/P1/P2`) | Tagged every item with **`MUST` / `SHOULD` / `MAY` / `VALIDATE`** (explicitly marking the 22-column Excel assumption as an unverified `VALIDATE` hypothesis) |
| **Filter-change bulk selection safety** | Missed | Caught: changing any filter must clear selection with notice or re-confirm scope |
| **Multi-currency & 3 distinct totals** | Mentioned "total payout" only | Separated **page total**, **selected total**, and **all filtered results total**, split by currency |
| **Partial-failure bulk reconciliation** | Missed | Caught: separate **succeeded / failed / unknown** outcomes; retry only confirmed-unprocessed rows |
| **Lost network response recovery** | Suggested retrying after failure only | Caught: retain input and **verify transaction status before retrying** when response is lost |
| **Export scoping beyond RBAC** | Caught RBAC (`403`) + CSV formula injection | Caught RBAC (`403`) **plus** explicit row/column export scope declaration |
| **WCAG 2.2 AA contrast & interaction** | Caught contrast ratios + grayscale icons | Caught exact contrast ratios on **both** `#FFFFFF` and `#F3F4F6` (including `#DC2626`/`#6B7280` dropping from 4.83:1 to 4.39:1), semantic red discipline, no rounding up, ≥24×24 px targets, keyboard-only completion, and 200% zoom |
| **Table data accuracy details** | Suggested 6–8 columns + drawer + saved views | Also enforced pinned IDs, right-aligned `tabular-nums`, distinguishing `0` vs. missing (`—`), and restoring filters/sort/scroll/focus on back-navigation |
| **Five operational states** | Missed | Flagged loading, empty, no filter matches, no permission, and load error as missing from spec |
| **Open business questions** | None raised | Surfaced 3 blocking questions before build: payout reversibility, role-specific approval thresholds, and multi-currency rounding rules |

## Excerpt: Output Structure With Skill

```markdown
1. Duplicate Submit & Silent Stale Overwrite [MUST]
   - Evidence (§4): Re-clicking Approve retries during lag; edits from 1 min earlier auto-overwrite.
   - Impact: Double payouts and approving unreviewed amounts.
   - Fix: Lock in-flight submits with idempotency keys; on lost network response, retain input
     and verify transaction status before retrying. Enforce version/ETag checks—on conflict,
     halt approval and show an old-vs.-current diff for reconciliation.
   - Verification: Double-click Approve on throttled network → one execution; concurrent amount
     edit → blocks with diff prompt.
```
