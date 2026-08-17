# Skill: Testing

Loaded by: Test Agent (primary), all implementation agents (for writing tests alongside code).

## Scope

Two tiers of tests exist in this SDLC, and they are not the same thing:
1. **Implementation-agent tests** — written by Frontend/Backend/AI/Database Agents alongside their code, covering their own understanding of correctness.
2. **Test Agent verification** — independent, does not trust tier 1, checks coverage against actual acceptance criteria and writes additional tests where gaps exist.

Never conflate the two. A feature with only tier-1 tests has not been independently verified.

## Test-Case Registry (the formal artifact the source blueprint identified as missing)

`.ai-sdlc/tests/registry.md` — every test case gets an ID: `TC-FEATXXX-NNN` (feature ID, then a 3-digit sequential number starting at 001). Registry row format:

| Field | Meaning |
|---|---|
| Test Case ID | `TC-FEATXXX-NNN`, never reused, never renumbered |
| Feature | `FEAT-XXX` |
| Requirement | the FR-/AI-/VR-/MT- ID this test ultimately verifies |
| Acceptance Criterion | the specific criterion text (or reference) this test targets |
| Type | `unit \| integration \| e2e \| ai_eval \| security \| db \| redis` |
| Description | one line, what's actually being checked |
| Last Result | `pass \| fail \| not_run` |
| Evidence | path to log/trace/screenshot proving the result |

**A test case is registered before its first result is recorded.** Superseded tests (e.g., an acceptance criterion changed) are marked `deprecated` in a status column, never deleted — the registry is append-only history, same principle as the state JSON's `history` array.

## Requirement → Test Coverage Tracing

For every acceptance criterion in `.ai-sdlc/features/FEAT-XXX.md`, there must be at least one registry row referencing it. A criterion with zero test cases is a Test Agent finding (`MAJOR` at minimum — `BLOCKER` if the criterion concerns a sensitive action or tenant isolation), not a silent gap.

## Test Types and When They Apply

- **Unit** — every feature, all languages involved (React/Jest, NestJS/Jest, Python/pytest).
- **Integration** — every feature with a backend or AI component, against a real (test-instance) database with RLS active.
- **E2E** — features spanning a full user journey (e.g., a new tool added to an existing conversational flow).
- **AI evaluation** — every feature the AI Agent touched; independently re-run, not just re-read from the AI Agent's self-report.
- **Security tests** — every feature (isolation, auth bypass attempts) — coordinated with, but not a replacement for, the separate Security Agent review.
- **DB tests** — every feature with schema impact (RLS, migration up/down, constraints).
- **Redis tests** — every feature touching session state (tenant-key prefixing, TTL behavior).

## Sensitive-Action and Multi-Tenant Test Requirements (always, no exceptions)

Any feature touching a sensitive tool: unauthenticated-denied, unconfirmed-denied, confirmed-succeeds, idempotency-dedup, audit-row-created — all five, every time.
Any feature touching tenant data: explicit cross-tenant-access-fails test, at the specific layer(s) this feature touches.

## Evidence

Every recorded result references concrete evidence (log output path, trace ID, or screenshot) — "trust me, it passed" is not an acceptable registry entry.
