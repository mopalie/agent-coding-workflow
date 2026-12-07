# agent-coding-workflow

English | [简体中文](README.zh-CN.md)

A practical, vendor-agnostic **gated multi-agent coding workflow** designed for real production repositories using coding agents such as **Grok Build**, **Codex**, **Claude Code**, and **Cursor**.

Instead of letting a single agent plan, edit, and rubber-stamp its own diff in an unbounded loop, this workflow enforces **read-only discovery before planning**, **explicit human approval before editing**, **physically isolated read-only review capped at 2 rounds**, and **mechanical guardrails over prose rules**.

## Workflow Overview

```mermaid
flowchart LR
  S1["1. Read-Only Recon<br/>(File:Line Evidence)"] --> S2["2-4. Scope & Design<br/>(Contracts + Invariants)"]
  S2 --> D{"High Risk?"}
  D -- "Yes" --> Dual["Dual-Perspective<br/>Independent Audit"]
  Dual --> S5["5. Implementation Plan<br/>(HARD APPROVAL GATE)"]
  D -- "No" --> S5
  S5 -- "Approved" --> S6["6. Scoped Implementation<br/>+ Automated Tests"]
  S6 --> Rev["Isolated Read-Only Review<br/>(Max 2 Rounds)"]
  Rev -- "Blocker Found (<=2)" --> S6
  Rev -- "Unresolved After R2" --> Esc["Escalate Trade-offs<br/>to Human Owner"]
  Rev -- "Pass" --> S7["7. Compact & Verify<br/>Real Usage Path"]
  S7 --> S10["Git / Release<br/>(Separate Explicit Approval)"]
```

## 1. Risk × Scope Routing Matrix

| Tier | Typical Scope | Execution Flow | Review Gate |
| :--- | :--- | :--- | :--- |
| **Small** | Localized change (<50 LOC), no schema/auth/billing impact | Compact 1-page plan → Approve → Implement → Compact | 1 round standard read-only review. Repeated/regressed bugs never qualify as "small". |
| **Standard (`auto`)** | Feature delivery, full-stack changes | Read-only repo recon → Design & plan → **Hard approval gate** → Scoped implementation → Isolated review → Verify | Up to 2 rounds of isolated read-only review. |
| **High-Risk** | Billing/payments, auth/permissions, external messaging, core data writes | Standard flow + **independent dual-perspective code audit** before approval | Deep isolated review + mandatory regression guard test for every blocked issue. |

## 2. Four Non-Negotiable Guardrails

1. **No business code edits before Stage 5 approval.** Exploration, architecture design, and planning are strictly read-only.
2. **Physical isolation between implementer and reviewer (max 2 rounds).** Reviewers run in a clean context with read-only permissions and verify claims against actual files and test outputs. If blockers remain after Round 2, stop looping and escalate structured trade-offs to the human owner.
3. **Separate explicit authorization for irreversible/external actions.** Git commits/pushes, production deploys, destructive data actions, key rotations, permission changes, and external messages always require explicit owner approval.
4. **Mechanical guardrails over prose rules (anti-entropy ratchet).**
   - Every bug caught in review or corrected by a human must be prevented from recurring in the same fix:
     1. **First choice:** mechanical check (types, linter, guard test).
     2. **Second choice:** refactor interfaces/types so invalid states are unrepresentable.
     3. **Last resort:** prose documentation rule.
   - When introducing a new strict check, record legacy violations as a shrinking ratchet—**zero new violations allowed**, existing debt may only decrease. Delete obsolete prose rules once mechanical checks fully enforce them.

## 3. Repository Contents

- [`templates/AGENTS.md`](templates/AGENTS.md) — Drop-in root instructions for any coding agent (Grok Build, Codex, Claude Code, Cursor).
- [`templates/CODING-SKILL.md`](templates/CODING-SKILL.md) — Complete stage-by-stage orchestration skill specification.
- [`templates/REVIEW-CHECKLIST.md`](templates/REVIEW-CHECKLIST.md) — Blocker vs. Suggestion severity rubric for isolated read-only reviewers.

## Quick Start

1. Copy [`templates/AGENTS.md`](templates/AGENTS.md) to the root of your repository and adapt the build/test commands.
2. Copy [`templates/CODING-SKILL.md`](templates/CODING-SKILL.md) into your agent skills directory (e.g. `.agents/skills/coding/SKILL.md` or `.claude/skills/coding/SKILL.md`).
3. Use [`templates/REVIEW-CHECKLIST.md`](templates/REVIEW-CHECKLIST.md) as the prompt rubric when spawning a fresh read-only review agent against your diff.

## License

MIT License. See [LICENSE](LICENSE).
