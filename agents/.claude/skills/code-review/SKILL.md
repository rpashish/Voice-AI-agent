# Skill: Code Review

Loaded by: Code Review Agent.

## Scope

How to conduct the independent review defined in `review-agent.md`. This skill is the rubric; that file is the role definition.

## Review Order (check in this sequence — earlier checks often make later ones moot)

1. **Architecture conformance first.** If the diff doesn't match `.ai-sdlc/architecture/FEAT-XXX.md`, stop and flag before doing a line-by-line correctness pass — a conformance failure usually invalidates a lot of downstream detail review anyway.
2. **Correctness against acceptance criteria.** Re-read `.ai-sdlc/features/FEAT-XXX.md`'s acceptance criteria and check the diff actually satisfies each, not just that the code looks plausible.
3. **Tool Invocation Framework path integrity** (if applicable) — trace any business-action code path by hand; don't assume it's fine because the file is named sensibly.
4. **Error handling** against the Failure Architecture table (`04-system-architecture.md` Section 9) — every relevant failure mode handled, not left to an unhandled exception or a generic 500.
5. **API contract match** against `09-api-design.md` — exact field names, types, error envelope shape, idempotency handling.
6. **Data access** — repository/ORM patterns used correctly, no raw bypass query, RLS-friendly (session tenant context set before query).
7. **Redis usage** — tenant-prefixed keys, sensible TTLs.
8. **Testing quality** — not just "tests exist," but do they cover edge cases, error paths, and (where applicable) sensitive-action/multi-tenant scenarios per `testing` skill's requirements.
9. **Observability** — structured logs present, no PII/secrets logged, `request_id` correlation intact.
10. **General code quality** — duplication, complexity, naming, maintainability. Lowest priority of the list, not because it doesn't matter, but because it's the least likely to be a BLOCKER/CRITICAL and shouldn't dominate review time at the expense of 1–9.

## Severity Discipline

Findings are severity-scored honestly — a reviewer should never soften a BLOCKER to MAJOR to "keep things moving." The gate exists precisely to stop things moving when they shouldn't. Equally, don't inflate MINOR findings to MAJOR to seem thorough — false urgency wastes the Debug Agent's routing cycles.

## What "Read-Only" Means in Practice

The Code Review Agent produces findings and, where useful, illustrative diff *suggestions* in its written output — but it never applies a change to the actual source tree. Every fix, however small, routes through Debug Agent → the owning implementation agent → retest, even a one-character typo fix. This isn't inefficiency for its own sake — it's what keeps the review genuinely independent (an agent that can both find and silently fix issues stops being a check on the implementer).
