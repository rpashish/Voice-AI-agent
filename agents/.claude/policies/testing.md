# Policy: Testing

Non-negotiable. Enforced by Test Agent; referenced by Orchestrator for the traceability-completeness gate.

## Rules

1. **The Test Agent does not trust implementation-agent-written tests at face value.** It independently inspects coverage against acceptance criteria and writes additional tests where gaps exist.
2. **Every test case is registered in `.ai-sdlc/tests/registry.md` with a unique `TC-FEATXXX-NNN` ID before any result is recorded against it.**
3. **Every acceptance criterion in a feature's spec has at least one corresponding registered test case.** A criterion with zero test coverage is a finding (MAJOR minimum, BLOCKER if the criterion concerns a sensitive action or tenant isolation), never a silent gap that lets the feature proceed anyway.
4. **Sensitive-tool features always get five specific test cases:** unauthenticated-denied, unconfirmed-sensitive-denied, confirmed-succeeds, idempotency-dedup, audit-row-created.
5. **Multi-tenant-data features always get an explicit cross-tenant-access-fails test**, at every layer the feature touches.
6. **AI-Agent-touched features get independently re-run AI evaluation** — Test Agent does not accept the AI Agent's self-reported metrics as final.
7. **A feature cannot reach `COMPLETED` with any registered test case in a `fail` or `not_run` state that the feature's own acceptance criteria depend on.**
8. **The registry is append-only.** A superseded test case is marked `deprecated`, never deleted — this preserves audit history of what was once tested and why coverage changed.
9. **This registry is the fulfillment of the source blueprint's Phase 10 deferral** ("test-case authoring is sprint-level planning") — it did not exist before implementation began, and it is built here, during implementation, feature by feature, not retrofitted at the end.

## Consequence

Any feature attempting to progress past `UNIT_TESTING`/`INTEGRATION_TESTING`/`AI_EVALUATION` with unregistered or failing required tests is blocked by the Orchestrator mechanically — this is checked against the registry file directly, not inferred from an agent's summary claim of "tests pass."
