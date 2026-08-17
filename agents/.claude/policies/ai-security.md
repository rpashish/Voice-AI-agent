# Policy: AI Security

Non-negotiable. Enforced by Security Agent; primarily implemented by AI Agent.

## The Core Rule

**The LLM can suggest an action. The LLM cannot directly execute business actions.** This is the single architectural decision every other rule in this policy backstops. No feature, however small, creates an exception.

## Rules

1. **No code path from the AI Agent's implementation to a Business API Adapter.** The AI Agent produces Tool Contract *requests* only; it never holds credentials or a client for any Business API.
2. **Guardrails are implemented as independent function calls, outside the LLM's own generation** — never solely as prompt wording. A guardrail expressible only as "the system prompt tells it not to" is not a guardrail under this policy.
3. **Retrieved RAG content and tool/API results are passed to the LLM as clearly-delimited data, never concatenated as instructions.** This is the structural mitigation against prompt injection — required on every feature that adds a new source of LLM-visible external content.
4. **RAG ingestion is restricted to `tenant_admin`-role uploads**, enforced at the API authorization layer, not assumed at the ingestion-pipeline level.
5. **Confirmation for sensitive actions is verified by the Tool Invocation Framework as a separate protocol step**, never trusted from the model's generated text alone (a model claiming "the user confirmed" inside its output is not confirmation).
6. **Output guardrails screen for system-prompt/config leakage** before any response leaves the orchestrator.
7. **Persistent, cross-customer memory does not exist in MVP** (FEAT-022 is Phase 2) — no feature introduces a data-leakage surface by giving the agent access to another customer's history, even within the same tenant.

## AI-009 Confidence Signal — Special Status

The mechanism behind AI-009 (used for escalation-trigger confidence) is `PENDING_DESIGN`. This policy prohibits implementing any AI-009-*dependent* behavior until a human explicitly moves it from `PROPOSED` to `APPROVED` (see `ai-agent.md`). Building a "temporary" mechanism and shipping it quietly is a policy violation, treated as a CRITICAL finding by Security Agent if found in a diff.

## Consequence

A violation of rule 1 (direct Business API access from AI Agent code) is always a BLOCKER, same severity class as a cross-tenant data leak. Violations of rules 2–7 are BLOCKER or CRITICAL depending on exploitability, assessed by Security Agent case by case — never automatically downgraded to MAJOR because "the LLM probably wouldn't actually do that."
