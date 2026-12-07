---
name: gated-coding-workflow
description: Execute multi-stage software development with read-only discovery, an explicit plan-approval gate, physically isolated code review (max 2 rounds), and separate Git/release authorization.
---

# Gated Multi-Agent Coding Workflow

## 1. Tier Routing

| Tier | Trigger | Stages | Review Policy |
| :--- | :--- | :--- | :--- |
| **Small** | <50 LOC localized fix, no schema/auth/billing risk | Compact plan -> Approval -> Implement -> Verify | 1 round isolated read-only review. Regressions or previously blocked error classes never qualify as Small. |
| **Standard** | New features, cross-module or full-stack work | Recon -> Design & Plan -> **Approval Gate** -> Implement -> Review -> Compact -> Draft Summary | Isolated read-only review, max 2 rounds. |
| **High-Risk** | Money/billing, auth/ACL, external sends, core writes | Standard + **Independent Dual-Perspective Audit** before approval | Deep isolated review + mandatory regression guard tests. |

## 2. Stage Definitions

1. **Stage 1 — Read-Only Recon:** Inspect the real repository to collect ground truth (`file:line` references, existing invariants, test commands). Never guess file structure or API contracts.
2. **Stages 2–4 — Scope, Contracts & Design:** Define explicit boundaries, data/API contracts, failure modes, and rollback paths. Resolve discrepancies using source code and real data.
3. **Stage 5 — Implementation Plan (Hard Gate):**
   - For high-risk tasks, run an independent read-only audit from raw requirements without biasing the auditor with the draft plan.
   - Present the unified plan: exact file whitelist, key trade-offs, acceptance criteria, and verification commands.
   - **STOP and wait for explicit human approval.** Passing an internal audit does not equal approval.
4. **Stage 6 — Scoped Implementation:**
   - Modify only files within the approved scope.
   - Run real builds, linters, and automated tests.
   - Keep unrelated workspace edits untouched.
5. **Independent Read-Only Review (Max 2 Rounds):**
   - Launch a fresh reviewer without implementer scratchpad bias.
   - Classify findings into **Blocker** vs. **Suggestion** using `REVIEW-CHECKLIST.md`.
   - Fix all blockers (with regression tests) and re-verify. If Round 2 still fails, stop and escalate to the owner.
6. **Stage 7 — Compact & Real-Path Verification:**
   - Clean dead code, ensure consistency across code/copy/tests/configs, and verify the real user path end-to-end.
7. **Stages 8–9 — Verification Report:**
   - Summarize verified changes, exact test outputs, and any unverified gaps transparently.
8. **Stage 10 — Git & Release (Separate Gate):**
   - Never auto-commit, auto-push, or auto-deploy. Request explicit authorization per action.

## 3. Parallelism Rules

- Read-only discovery can run in parallel across independent slices.
- Once Stage 5 freezes API contracts, backend and frontend workers may run in parallel in isolated worktrees.
- Never let two writers edit the same working tree simultaneously.
