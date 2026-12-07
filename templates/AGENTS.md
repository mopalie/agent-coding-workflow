# Repository Agent Guidelines

## Core Principles

- **Verify before claiming.** Cite exact file paths, line ranges, and actual test/build commands run. Never report unverified behavior as complete.
- **Minimal scoped diffs.** Change only what is required for the approved slice. Do not add unrequested compatibility shims, feature flags, or throwaway docs.
- **Hard approval gate before coding.** For non-trivial changes, complete read-only discovery and present an implementation plan (files to touch, invariants, verification plan) before modifying business code.

## High-Risk Actions Requiring Explicit Owner Approval

Never perform the following without explicit approval from the repository owner:

- Deleting production/user data, stopping live services, or incurring paid spend.
- Sending external communications (public comments, posts, external PR replies, emails).
- Rotating secrets/keys or modifying access permissions / security boundaries.
- Git commits, pushes, tags, merges, or production deployments.

## Code Quality & Anti-Entropy Ratchet

When a human corrects a mistake or a code review blocks a change:

1. Prevent the same class of bug in the same fix:
   - Prefer a **mechanical check** (static type, lint rule, guard test).
   - Otherwise redesign the **interface/data structure** so the mistake is unrepresentable.
   - Only fall back to a prose rule if neither is feasible.
2. When adding a new strict check to a legacy repo, record existing debt as a ratchet: **legacy count may only decrease, and zero new violations are permitted**.
3. Remove obsolete prose rules once mechanical checks fully enforce them.

## Review Gate

- Code review runs in a **fresh, read-only context** isolated from the implementer.
- Findings are strictly two-tier:
  - **Blocker (must fix):** concrete reproduction path causing wrong calculations/billing, data loss, privilege escalation, unintended external sends, or broken releases.
  - **Suggestion (non-blocking):** style preferences, speculative edge cases, or optional micro-optimizations.
- **Max 2 review rounds.** If blockers remain after Round 2, stop iterating and present the trade-offs to the owner.
