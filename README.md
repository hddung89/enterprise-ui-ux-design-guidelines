# Enterprise UI/UX Design Guidelines — Agent Skill

**English** | [Tiếng Việt](README.vi.md)

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Agent Skills Spec](https://img.shields.io/badge/Agent%20Skills-Spec%20Compliant-15803D.svg)](https://agentskills.io/specification)
[![WCAG 2.2 AA](https://img.shields.io/badge/Accessibility-WCAG%202.2%20AA-1D4ED8.svg)](https://www.w3.org/TR/WCAG22/)

An evidence-based Agent Skill for designing, reviewing, and implementing operational enterprise interfaces—built around one core priority: **accurate business completion first, data-loss prevention second, and task speed third**.

Works with **Claude Code**, **Antigravity**, **Codex**, **Gemini CLI**, **Cursor**, and any runtime supporting the [Agent Skills Specification](https://agentskills.io/specification).

## Why This Skill? (Without vs. With Skill)

Generic AI agents routinely design clean-looking mockups that break under real ERP, accounting, or WMS operations. Here is what changed in our side-by-side review test on an **Expense Reimbursement Approval** spec ([full A/B comparison →](examples/expense-approval-review-comparison.md)):

| Real Enterprise Failure Mode | Baseline Agent (No Skill) | With This Skill |
|---|---|---|
| **Filter-change bulk selection** | Missed | Clears selection with notice or re-confirms scope (*page* vs. *all filtered*) |
| **Partial-failure bulk approval** | Missed | Separates **succeeded / failed / unknown**; retries only confirmed-unprocessed rows |
| **Lost network response** | Suggests retrying after failure | Retains input and **verifies transaction status before retrying** |
| **Multi-currency & 3 totals** | Single "total payout" | Separates **page**, **selected**, and **filtered** totals, split by currency |
| **WCAG 2.2 AA on gray `#F3F4F6`** | Checks white surface well, skips interaction gates | Catches `#16A34A` (2.99:1), `#EA580C` (3.23:1), and `#DC2626`/`#6B7280` (4.39:1) failing on `#F3F4F6`, plus ≥24×24 px hit targets & keyboard completion |
| **Stakeholder myths & stereotypes** | Treats specs as fixed assertions | Classifies **`MUST / SHOULD / MAY / VALIDATE`**, debunks Miller's 7±2 & 3-Click myths, surfaces blocking business questions first |

> See also the Vietnamese WMS dispatch review walkthrough in [`examples/wms-dispatch-review-vi.md`](examples/wms-dispatch-review-vi.md).

## Quick Install

Install **one** language version into your agent's skills directory (avoid loading both simultaneously to save context tokens).

### Option 1: One-line install with `npx skills`

```bash
# Install interactively (pick English or Vietnamese)
npx skills add hddung89/enterprise-ui-ux-design-guidelines
```

### Option 2: Workspace-level (shared with your team)

```bash
# English version
mkdir -p .agents/skills
cp -r enterprise-ui-ux-design-guidelines-en .agents/skills/

# OR Vietnamese version
mkdir -p .agents/skills
cp -r enterprise-ui-ux-design-guidelines .agents/skills/
```

### Option 3: User-level (global across projects)

- **Antigravity / Codex / Gemini CLI (cross-runtime):** copy the chosen folder into `~/.agents/skills/` (or `~/.gemini/config/skills/` for Antigravity).
- **Claude Code:** copy the chosen folder into `~/.claude/skills/`.

## Available Versions

| Directory | Language | Skill Name | Description |
|---|---|---|---|
| [`enterprise-ui-ux-design-guidelines/`](enterprise-ui-ux-design-guidelines/SKILL.md) | Vietnamese | `enterprise-ui-ux-design-guidelines` | Full Vietnamese version (with bilingual EN/VI discovery triggers) |
| [`enterprise-ui-ux-design-guidelines-en/`](enterprise-ui-ux-design-guidelines-en/SKILL.md) | English | `enterprise-ui-ux-design-guidelines-en` | Full English version with full structural and rule parity |

> Both versions share identical structure and coverage (102 lines each).

## When to Use

Trigger this skill whenever an AI coding or design agent works on:

- **Internal business software:** ERP, CRM, HRM, WMS, accounting, procurement, and admin portals
- **High-density data views:** multi-column tables, filtering, saved views, pagination, exports, and bulk actions
- **Transactional workflows:** multi-step forms, continuous voucher entry, multi-level approval chains, exception reconciliation, and operational dashboards
- **Enterprise UX audits & implementation:** checking data integrity, concurrency safety, RBAC boundaries, and WCAG 2.2 AA accessibility

**When not to use:** Marketing landing pages, brand storytelling microsites, editorial publications, or consumer entertainment apps.

## What the Skill Covers

1. **Problem Framing & Decision Tiers (`MUST / SHOULD / MAY / VALIDATE`):** Forces clarification of high-impact business rules (approval authority, reversibility, multi-currency) before proposing UI, and separates locked constraints from unverified stakeholder assumptions.
2. **Task-Based Navigation & Layout Reference:** Matches starting patterns (top bar, collapsible sidebar, hybrid module switcher, global search/shortcuts, detail drawer, continuous keyboard entry) to actual user roles and frequencies.
3. **Data Table & Bulk-Action Safety:** Enforces explicit selection scope (*current page* vs. *all filtered results*), filter-change selection resets, raw-value sorting, right-aligned `tabular-nums`, `0` vs. missing data (`—`), per-currency totals, partial-failure reconciliation, and RBAC-scoped exports.
4. **Forms, Approvals & Concurrency Resilience:** Covers persistent labels, org locale formatting, five distinct operational states (*loading*, *empty*, *no filter matches*, *no permission*, *load error*), idempotent submit protection, lost-response status verification, and conflict diffing instead of silent overwrites.
5. **WCAG 2.2 AA Accessibility Baseline:** Enforces measured contrast ratios across every surface and state (4.5:1 normal text, 3:1 large text & UI components, never rounding up), ≥24 × 24 CSS px hit targets, keyboard-only completion, and non-obscured focus.
6. **Myth-Busting & Red Flags:** Counters common enterprise UX misconceptions (Miller's 7±2 menu cap, the 3-Click Rule, absolute sidebar dogma, and demographic stereotypes) with measurable verification methods.
7. **Deliverable Contracts:** Defines structured output formats for **Design**, **Review / Audit** (`evidence → impact → fix → verification`), and **Implementation** requests.

## Example Prompts

- **Design:** *"Design the Purchase Order Approval queue for our accounting ERP (25 rows/page, multi-currency, bulk approve, exception flags)."*
- **Review / Audit:** *"Review this Expense Reimbursement Approval spec for data-integrity risks, bulk-action flaws, and WCAG 2.2 AA issues."*
- **Implementation:** *"Implement the filtered invoice table with page-scoped bulk selection, partial-failure reconciliation banner, and keyboard-accessible detail drawer."*

## References & License

- Nielsen Norman Group — [Short-Term Memory and Web Usability](https://www.nngroup.com/articles/short-term-memory-and-web-usability/), [The 3-Click Rule](https://www.nngroup.com/articles/3-click-rule/), [Vertical Navigation](https://www.nngroup.com/articles/vertical-nav/)
- W3C — [WCAG 2.2 Specification](https://www.w3.org/TR/WCAG22/), [Contrast (Minimum) 1.4.3](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html), [Target Size (Minimum) 2.5.8](https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html)
- Agent Skills — [Open Specification](https://agentskills.io/specification)

Licensed under the [MIT License](LICENSE). Contributions, issues, and real-world enterprise UX edge cases are welcome!
