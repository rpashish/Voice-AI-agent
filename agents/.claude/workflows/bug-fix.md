# Workflow: Bug Fix

For a defect found in an already-`COMPLETED` feature (post-release), as distinct from a within-cycle gate failure (which uses the Failure and Retry Flow inside `feature-development.md`, not this workflow).

## Steps

1. Bug is filed against the original `FEAT-XXX` (never a bare, feature-less bug report — traceability requires the link back to the original requirement chain, or, if the bug reveals a requirement gap, back through Product Agent first).
2. Orchestrator creates a new `execution_id` under the same `feature_id`, state → `ANALYZING`.
3. **Product Agent** confirms this is genuinely a defect against existing acceptance criteria (behavior doesn't match what was specified) versus a new/changed requirement (which would instead need a new or amended `FEAT-XXX` entry in `02-feature-decomposition.md` — a human/product decision, not something Product Agent decides unilaterally).
4. **Debug Agent** invoked directly (skipping straight past Architecture Agent's fresh conformance check only if the fix is confirmed to require no architecture change — Debug Agent explicitly checks and states this): reproduces, root-causes, identifies affected files, recommends the smallest correct fix, notes regression risk.
5. Fix routed to the owning implementation agent(s).
6. Full retest: `UNIT_TESTING → INTEGRATION_TESTING → AI_EVALUATION (if applicable) → CODE_REVIEW → SECURITY_REVIEW` — the complete gate sequence, same rigor as original development, never a lighter "it's just a bug fix" pass.
7. `.ai-sdlc/tests/registry.md` gets a new test case specifically reproducing the original bug's trigger condition (a regression test), in addition to whatever existing test cases are re-run.
8. **Git/PR Agent** — branch `fix/FEAT-XXX-short-description`, same commit/PR conventions as `git-pr` skill, referencing both the original feature and the specific defect.
9. On completion, `.ai-sdlc/traceability/FEAT-XXX.md` is updated (not replaced) with the fix's own trace, so the feature's history shows both the original implementation and the fix, not just the latest state.

## What This Workflow Does Not Cover

A defect that reveals a genuine architecture or security gap (not just an implementation bug) escalates to `WAITING_FOR_HUMAN` via the normal architecture-change/security-exception triggers in `policies/architecture.md` — this workflow handles implementation-level defects only.
