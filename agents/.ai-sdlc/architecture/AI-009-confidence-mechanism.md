# AI-009 Confidence Signal Mechanism — Status Tracking

This is a standing, cross-feature document (not per-`FEAT-XXX`), since multiple features (most directly FEAT-035, escalation trigger evaluation) depend on this mechanism existing.

## Status: `PENDING_DESIGN`

| State | Value | Notes |
|---|---|---|
| `PROPOSED` | LLM self-reported confidence + heuristic signals (repeated clarification loops, guardrail near-misses) | Carried forward from the source blueprint's Final Product Blueprint. **Not implemented. Not approved.** |
| `APPROVED` | — | Awaiting explicit human decision. |
| `IMPLEMENTED` | — | Cannot begin until `APPROVED`. |

## What Is Blocked

Any feature-level work that depends on a concrete confidence value (e.g., tuning an escalation threshold against a real signal) is blocked. Features that don't depend on the signal's concrete value (e.g., the escalation *trigger evaluation framework itself*, which can be built to accept a confidence input without yet having a real source for it) may proceed, with the dependency explicitly noted.

## History

- Source blueprint Phase 4 (`04-system-architecture.md`): requirement AI-009 named, mechanism explicitly deferred ("to be defined in Architecture phase").
- Source blueprint Phase 10 (`19-requirement-traceability.md`, Issue C): flagged as never actually resolved — a genuine loose end, not a deliberate Phase-2 deferral.
- Final Product Blueprint: proposed a mechanism as a default, carried forward without individual human confirmation.
- This AI-SDLC package: formally reclassifies the proposal as `PROPOSED`, not `APPROVED`, per your explicit instruction not to let assumptions become facts silently.

## Decision Needed

A human must explicitly approve (or replace) the proposed mechanism before any AI-009-dependent implementation work begins. Record the decision here, in this file, when made — do not scatter the decision across individual feature files.
