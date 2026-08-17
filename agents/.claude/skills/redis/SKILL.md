# Skill: Redis

Loaded by: Backend Agent (primary), AI Agent (session-memory reads).

## Scope

Redis holds **transient session state only** — per AD-004, it is never the source of truth for anything durable. If you find yourself wanting Redis to be authoritative for something that must survive a restart or be queryable historically, that data belongs in PostgreSQL instead.

## Key Conventions

- All keys are tenant-prefixed: `session:{tenant_id}:{conversation_id}`, `auth:{tenant_id}:{customer_id}`, etc. **A bare, unprefixed key is a tenant-isolation bug, treated with the same severity as a missing RLS policy.**
- Keys carry a TTL matching the session-inactivity timeout (tenant-configurable via `agent_configurations.policy_settings`, per `06-database-design.md`) — no key is written without an expiry, since Redis holding durable-forever data is itself a design smell here.

## What Lives in Redis

- Session-level intent, collected entities, pending actions (FEAT-021 short-term memory).
- Authentication state for the current session (post-verification, pre-expiry).
- Voice real-time control flags (e.g., "TTS currently playing," barge-in signal state) — kept separate from the general session-state key by design, since voice control state has a different write frequency and lifecycle than conversational memory (Phase 4 Section 5 rationale for Voice Session Management being distinct from Conversation Session State).

## Reconstruction on Cache Miss

- Per the Failure Architecture (`04-system-architecture.md` Section 9), a Redis outage is a degraded mode, not a hard failure: the orchestrator can reconstruct minimal context from PostgreSQL conversation history at higher latency. Any code reading session state should have an explicit fallback path to the durable record, not assume Redis is always available.

## Testing

- Tests confirm keys are correctly tenant-prefixed and that a query/read using tenant A's context can never retrieve tenant B's session key, even by guessing a plausible key name.
- TTL behavior is tested (key actually expires, code correctly handles a miss).
