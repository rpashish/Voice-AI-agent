# Workflow: Feature Development

The executable checklist form of `agents/orchestrator.md`'s lifecycle. Run this for every `FEAT-XXX`.

## Steps

1. Orchestrator checks dependency graph → `DEPENDENCY_READY` (or halts at `DEPENDENCY_BLOCKED`/flags a cycle as `HUMAN_APPROVAL_REQUIRED`).
2. State → `ANALYZING`. **Product Agent** reads requirement, acceptance criteria, dependencies, MVP scope. Writes `.ai-sdlc/features/FEAT-XXX.md`. Halts to `WAITING_FOR_HUMAN` if ambiguous or out of scope.
3. State → `PLANNED`. **Architecture Agent** reads architecture, database, API, security, deployment mappings. Confirms conformance. Determines `required_agents`. Writes `.ai-sdlc/architecture/FEAT-XXX.md`. Halts to `WAITING_FOR_HUMAN` if a deviation is genuinely needed.
4. State → `ARCHITECTURE_READY` → `IMPLEMENTING`. Orchestrator invokes only the agents named in `required_agents`, in dependency order (e.g., Database Agent before Backend Agent if a new entity is needed; Architecture Agent's mapping determines this order per feature, not a fixed global order):
   - **Frontend Agent** (if UI impact)
   - **Backend Agent** (if API/service impact)
   - **AI Agent** (if orchestrator/RAG/guardrail/tool-selection impact)
   - **Database Agent** (if schema impact — explicitly confirms `false` if not, never silently skipped)
5. State → `UNIT_TESTING`. **Test Agent** independently verifies unit test coverage against acceptance criteria, registers test cases, writes additional tests where needed, runs them.
6. State → `INTEGRATION_TESTING`. **Test Agent** runs integration/E2E tests as applicable.
7. State → `AI_EVALUATION` (or `SKIPPED: not_applicable` if AI Agent wasn't invoked). **Test Agent** independently re-runs AI evaluation, doesn't trust AI Agent's self-report alone.
8. State → `CODE_REVIEW`. **Code Review Agent** independently reviews the full diff, read-only. Zero open BLOCKER/CRITICAL required to proceed.
9. State → `SECURITY_REVIEW`. **Security Agent** independently reviews the full diff, read-only, against `policies/security.md` and `policies/ai-security.md`. Zero open BLOCKER required to proceed; CRITICAL requires explicit human sign-off.
10. If any gate (5–9) failed: state → `CHANGES_REQUIRED`/`BLOCKED`. **Debug Agent** diagnoses and routes the fix to the owning implementation agent. Fix applied. State resets to `UNIT_TESTING` — full retest, not partial. Repeat up to 3 times; 4th failure → `WAITING_FOR_HUMAN`.
11. State → `READY_FOR_GIT`. **Git/PR Agent** independently re-confirms this state, scans for secrets, validates diff scope, commits, pushes to feature branch.
12. State → `COMMITTED` → `PUSHED` → `PR_READY`. **Git/PR Agent** opens PR with full traceability summary, re-verifies PR diff matches gated diff.
13. State → `PR_REVIEW`. Clean review (or findings routed through Debug Agent and steps 10–13 repeat).
14. Orchestrator confirms `.ai-sdlc/traceability/FEAT-XXX.md` has every link populated. State → `COMPLETED`.

## Notes

- Steps 4's sub-agents run in whatever order Architecture Agent's mapping specifies for this feature — not a fixed global order across all features.
- Every state transition is appended to the feature's `history` array — never overwritten.
- A feature marked `SKIPPED` for AI_EVALUATION still shows that explicitly in traceability — "not applicable" is a recorded fact, not an absence.
