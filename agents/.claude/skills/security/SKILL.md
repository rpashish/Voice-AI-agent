# Skill: Security

Loaded by: Security Agent (primary), Backend Agent, AI Agent.

## Scope

Operationalizes `10-security-architecture.md`. This skill is guidance for *implementing* correctly; `policies/security.md` and `policies/ai-security.md` hold the non-negotiable rules with BLOCKER consequences.

## Authentication Implementation

- Customer auth: OTP via SMS/voice prompt (MVP) — implement rate limiting specifically on `/v1/auth/*`, tighter than general API rate limits, since this is the brute-force-prevention surface.
- Staff auth: GCP Identity Platform / Workforce Identity Federation — no locally-stored staff passwords in MVP unless a tenant genuinely has no IdP (Phase 2 fallback).
- Service-to-service: GCP Workload Identity — no static shared secrets between Core Application and Voice Adapter.

## Secrets

- All credentials live in Secret Manager, injected at container startup. Never in source, never in a committed `.env`, never in a log line, never in a `tool_executions.input_payload`/`output_payload` (redact before writing — implement redaction at the data-access boundary, not hope every caller remembers).

## AI-Specific Threats (implement, don't just document)

- **Prompt injection:** structural mitigation — data/instruction separation (see `python-ai` and `rag` skills). Test with a maintained adversarial document/input set, not a one-off manual check.
- **Jailbreak:** guardrails as independent function calls outside the LLM's own generation (see `python-ai` skill) — never solely prompt-wording.
- **RAG poisoning:** ingestion restricted to `tenant_admin` role, enforced at the API authorization layer.
- **Tool abuse:** the Tool Invocation Framework is the only path (see `tool-framework` skill) — verify the actual code path, don't assume compliance from a design doc.
- **Data leakage:** no cross-customer context within a tenant's concurrent conversations; no cross-tenant leakage (see `multi-tenancy` skill).
- **Model manipulation:** output guardrails specifically screen for system-prompt/config-leakage patterns.

## Voice-Specific Security

- Caller ID is a hint, never proof — sensitive actions on a voice channel still require the same OTP/verification flow as text, no shortcut for a "verified" caller ID.
- Session-scoped, single-use stream URLs prevent a second party attaching to an in-progress call.
- Handoff context travels over the authenticated Escalation API, never the voice/audio channel itself.

## Audit Immutability

- Enforced at the database grant level (INSERT-only application role on `audit_events`) — verify this grant is actually in place, don't assume the schema migration that created the table also set it correctly; check it explicitly as part of any migration touching this table.

## The Three Always-BLOCKER Categories (repeated deliberately — see `security-agent.md`)

Cross-tenant data access. Secret exposure. Unauthorized sensitive-action execution (any Tool Invocation Framework bypass). No context downgrades these.

## Review Checklist (what Security Agent actually checks, feature by feature)

Auth/authz correctness, tenant isolation at every layer, secret handling, rate limiting on sensitive endpoints, injection resistance (including prompt injection), guardrail independence from LLM generation, RAG ingestion authorization, tool-framework path integrity, audit completeness and immutability, voice-specific controls where applicable.
