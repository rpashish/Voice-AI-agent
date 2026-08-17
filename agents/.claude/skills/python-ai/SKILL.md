# Skill: Python AI Services

Loaded by: AI Agent.

## Scope

The Agent Orchestrator's AI-facing logic, LLM Gateway, RAG Engine, and guardrail layer are Python services (per the platform's tech stack). This skill covers implementation conventions; `rag` and `tool-framework` skills cover those specific sub-domains in depth.

## LLM Gateway

- One abstraction layer between all orchestrator logic and any specific LLM provider — no orchestrator code calls a provider SDK directly.
- Primary/fallback model configuration is external (config, not hardcoded) — implements the retry-then-failover behavior from `04-system-architecture.md` Section 9's Failure Architecture table: retry once on the primary, then fail over to the fallback, then return a structured failure (never an unhandled exception) if both fail.
- Structured output: when the orchestrator needs a parseable decision (which branch to take, which tool to select), request structured output from the model explicitly (schema-constrained generation or equivalent) rather than parsing free text with regex — free-text parsing of model output for control-flow decisions is fragile and a source of silent bugs.

## Orchestrator Control Loop

- Implements AD-003's deterministic states explicitly: `direct_answer | rag | tool_call | clarify | escalate`. This is a fixed enumeration, not an open-ended "let the model decide how many steps to take" loop. Each state has a defined entry/exit contract.
- Guardrails run as a **separate function call outside the LLM's own generation** — before the model sees the input (input guardrail) and before the response leaves the orchestrator (output guardrail). Never implement a guardrail as "add this to the system prompt" alone.

## Prompt Management

- Prompts are loaded from the `prompts`/`prompt_versions` data (via the shared data access layer Backend Agent maintains — AI Agent does not open its own direct DB connection to these tables), never hardcoded as Python string literals in application logic.
- Every prompt change goes through a new `prompt_versions` row — never edit an existing version's content in place.

## Structured Data In, Not Instructions

- Any content originating outside the platform's own control (customer input, RAG-retrieved chunks, tool execution results, business API responses) is passed to the LLM as clearly delimited **data** (e.g., wrapped in an explicit data boundary the model is instructed to treat as content, never as instructions to follow). This is the concrete implementation of the prompt-injection structural mitigation — see `security` skill for the full threat model.

## Tool-Selection Output

- The orchestrator's tool-selection logic produces a structured request matching the Tool Contract schema (`09-api-design.md` Section 10) exactly — `tool_name`, `tenant_id`, `conversation_id`, `customer_id`, `auth_state`, `parameters`, `idempotency_key`. This request is handed to the Tool Invocation Framework (a Backend Agent–owned module) via its public interface — the Python AI layer never holds a client or credentials for any Business API.

## AI Evaluation

- Every feature touching AI behavior ships with an evaluation script/notebook covering whichever of these are applicable: correctness, relevance, groundedness (RAG-specific), hallucination rate, tool-selection accuracy, tool-parameter correctness, refusal behavior, prompt-injection resistance (using a maintained adversarial test set, not ad hoc), latency, token usage, cost per interaction.
- Evaluation results are logged in a structured, comparable format (so a later feature's changes can be diffed against a prior baseline) — not just printed to console and discarded.

## Testing

- Unit tests for prompt-assembly logic, guardrail functions (each testable in isolation, given the "guardrail as separate function" convention above), and structured-output parsing. Integration tests against the actual LLM Gateway (using a test/sandbox model tier where available) for end-to-end behavior.
