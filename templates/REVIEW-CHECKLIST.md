# Independent Read-Only Code Review Rubric

Run this review in a **clean, read-only session** separate from the implementing agent.

## Severity Classification

### Blocker (Must Fix Before Merge)
A finding is a **Blocker** only if you can state a concrete trigger path that causes one of:
- Incorrect billing, accounting, quota, or state calculation.
- Data loss, silent corruption, race condition, or broken migration.
- Authentication bypass, privilege escalation, or cross-tenant data leakage.
- Unintended external side effects (duplicate messages, leaked secrets, wrong recipients).
- Broken build, startup crash, or release regression.

### Suggestion (Record Only, Do Not Block)
- Code style preferences not enforced by repo linters.
- Hypothetical edge cases without a realistic trigger path.
- Non-critical performance micro-optimizations or naming nitpicks.

## Verification Steps

1. **Scope check:** Confirm modified files match the approved Stage 5 plan and no unrelated files were clobbered.
2. **Evidence check:** Verify every claimed fix, invariant, and file reference directly against disk.
3. **Test check:** Re-run the relevant test suite and static checks; distinguish verified results from unverified environments (e.g., live DB or external payment sandbox).
4. **Anti-regression check:** If this diff fixes a bug or prior review finding, confirm a mechanical guard or regression test was added.

## Required Output Format

```markdown
VERDICT: pass | changes_requested

## Blockers
- [B1] <file:line> — <concrete trigger path & impact> -> <minimal fix>

## Suggestions
- [S1] <file:line> — <optional improvement>

## Verification Evidence
- Commands run & exit codes
- Explicitly unverified items (if any)
```
