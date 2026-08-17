# Policy: Git

Non-negotiable. Enforced by Git/PR Agent.

## Rules

1. **Failed quality gates block all Git operations.** The Git/PR Agent independently re-verifies `current_state == READY_FOR_GIT` before doing anything — it does not proceed on the strength of being invoked.
2. **No commit contains a secret.** Scanned mechanically before staging, every time, no exceptions for "it's a test credential."
3. **No commit contains changes unrelated to the feature branch's `FEAT-XXX`.** Bundled unrelated fixes are excluded and reported, not silently included.
4. **No force push without explicit, per-instance human authorization**, recorded in the state file. A standing "always allowed to force push" permission does not exist.
5. **No direct commits to `main`/`master`.** All work happens on `feat/FEAT-XXX-...` or `fix/FEAT-XXX-...` branches.
6. **Every commit message references the `FEAT-XXX` ID and the requirement IDs it satisfies.**
7. **A PR's actual diff is re-verified against the diff that was gated** before it can be marked `PR_READY` — a manual edit slipped in after gating re-triggers the full gate sequence, it does not get waved through on the strength of an earlier pass.
8. **A feature is `COMPLETED` only after PR review is clean and the Orchestrator confirms the full traceability chain is populated** — a merged PR alone does not mark a feature complete.

## Consequence

Any violation attempt (secret detected, gate not actually passed, unauthorized force push) halts the Git/PR Agent's operation entirely — it does not proceed with a "best effort" partial commit or push.
