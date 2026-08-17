# Skill: Tool Invocation Framework

Loaded by: Backend Agent, AI Agent, Architecture Agent (validation), Security Agent (audit).

## Scope

Implements `04-system-architecture.md` Section 7 and `09-api-design.md` Section 10 — the platform's single most safety-critical mechanism. **This skill exists because this boundary must be implemented identically every time a feature touches it; no feature gets to reinvent tool execution.**

## The One Path

```
Orchestrator (AI Agent output) → Tool Contract request → Tool Invocation Framework (Backend Agent–owned)
    → sensitivity check → authentication check → authorization check → confirmation check
    → idempotency check → audit write → Business API Adapter call → result → Orchestrator
```

**No other path is permitted.** Not from the Orchestrator, not from the AI Agent, not from the Frontend. Every business action, regardless of which feature introduces it, goes through exactly this sequence, implemented once in the Tool Invocation Framework module, called by everything else.

## Tool Contract Schema (canonical, from `09-api-design.md` Section 10)

Request: `tool_name`, `tenant_id`, `conversation_id`, `customer_id`, `auth_state`, `parameters`, `idempotency_key`.
Response: `status` (`success | denied | failure`), `result`, `denial_reason` (`not_authenticated | confirmation_required | confirmation_declined`), `execution_id`.

## Sensitivity Classification

- Every tool has a `tools.is_sensitive` boolean, set at tool-configuration time (Backend Agent, via the Tools API), never inferred at execution time.
- A previously-sensitive tool cannot be reclassified non-sensitive if it has prior authorized executions, without an explicit override (per `09-api-design.md` Section 8's de-sensitization guard) — this prevents accidentally weakening a tool's safety posture through a routine config edit.

## Authorization + Confirmation Gate

- Non-sensitive tools: authentication check only, then execute.
- Sensitive tools: authentication check, then authorization check, then — if not yet confirmed — return `denied, confirmation_required` with a `confirmation_prompt` the orchestrator must surface to the customer close to verbatim (not paraphrased into something weaker). Only a subsequent request with `parameters.confirmed: true` proceeds to execution.
- **The framework enforces this, not the orchestrator's prompt design.** A well-behaved prompt is not the control; the code path is the control. If the AI Agent's prompt somehow "convinces" the model to claim confirmation was given, the framework must independently verify the confirmation actually occurred as a separate protocol step, not trust the model's assertion embedded in generated text.

## Idempotency

- Every tool execution request carries an `idempotency_key`; a duplicate key within the defined window (24 hours, per `09-api-design.md` Section 1) returns the original result rather than re-executing — critical for sensitive write actions where a network retry must never double-submit (e.g., creating two support tickets from one customer intent).

## Audit

- Every execution — success, denial, or failure — writes a `tool_executions` row and, for sensitive actions, an `audit_events` row, via the INSERT-only path (`postgresql` skill). No conditional "only log if successful."

## Never Claim Success Without Confirmation

- The orchestrator only reports a business action as successful when the Business API's response actually confirmed it. Never optimistic reporting based on the request having been sent.

## Testing

- Every feature adding or touching a tool gets explicit tests for: unauthenticated denial, unconfirmed-sensitive denial (with correct `confirmation_required` response), confirmed success, idempotency-key dedup, audit row creation on every one of the above paths, and — critically — an adversarial test attempting to reach the Business API Adapter through any code path that skips this framework.
