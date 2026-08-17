# Workflow: Test and Review

The independent-verification sequence, extracted as its own reference since it's invoked identically whether reached from feature development or bug-fix.

## Sequence

```
IMPLEMENTING complete
    ↓
Test Agent: UNIT_TESTING
    - independently inspect acceptance criteria vs. implementation
    - check/extend implementation-agent tests
    - register test cases in .ai-sdlc/tests/registry.md (skill: testing)
    - run tests, record pass/fail + evidence
    ↓ (pass)
Test Agent: INTEGRATION_TESTING
    - integration/E2E tests against real (test) infra, RLS active
    ↓ (pass)
Test Agent: AI_EVALUATION (skip if AI Agent not invoked)
    - independently re-run AI Agent's self-reported evaluation
    - do not accept self-report at face value
    ↓ (pass)
Code Review Agent: CODE_REVIEW
    - review order per skills/code-review/SKILL.md
    - findings: BLOCKER / CRITICAL / MAJOR / MINOR / SUGGESTION
    ↓ (zero open BLOCKER/CRITICAL)
Security Agent: SECURITY_REVIEW
    - review checklist per skills/security/SKILL.md
    - three always-BLOCKER categories checked explicitly:
      cross-tenant access, secret exposure, tool-framework bypass
    ↓ (zero open BLOCKER; CRITICAL requires human sign-off)
READY_FOR_GIT
```

## On Any Failure

Route to `Debug Agent` per `agents/debug-agent.md` and `agents/orchestrator.md`'s Failure Handling section — this workflow does not define its own separate retry logic, it defers to the Orchestrator's single canonical retry mechanism (3-cycle limit, full reset to `UNIT_TESTING` on every fix).

## Independence Reminder

Every agent in this sequence is read-only with respect to production code (Test Agent writes test code only). This is deliberate and is the single design property that makes this whole workflow meaningful — an agent that could both find and fix its own findings would not be providing an independent check, regardless of how good its intentions were.
