# CLAUDE.md — AI-Enabled Text and Voice Agent Platform

## Source of Truth

The following documents are authoritative and **override this file, any skill, any policy, or any agent's own judgment** wherever they conflict:

`01-product-requirements.md`, `02-feature-decomposition.md`, `03-mvp-scope.md`, `04-system-architecture.md`, `06-database-design.md`, `08-deployment-architecture.md`, `09-api-design.md`, `10-security-architecture.md`, `13-implementation-roadmap.md`, `19-requirement-traceability.md`.

If you (any agent) find yourself about to implement something not in these documents, stop and check: is this an MVP exclusion, an unresolved assumption, or an invented capability? If any of those, do not proceed — raise it per `policies/architecture.md`.

## Product Purpose

A single AI agent platform serving customer service across **text and voice channels** from one shared orchestration/memory/RAG/tool/guardrail core — not two separately built bots. Telecom is the MVP reference domain; the platform itself is domain-independent.

## Technology Stack (MVP, fixed — do not substitute)

- Frontend: React
- Backend: Node.js / NestJS
- AI services: Python
- Database: PostgreSQL (+ `pgvector` for MVP vector search — colocated, not a separate vector DB, per architecture decision DD-002)
- Cache/session: Redis
- Voice: STT/TTS + telephony/voice provider integration
- Cloud: GCP
- Deployment: serverless containers (Cloud Run) — **not Kubernetes**, per architecture decision DD-001

## Architecture (do not redesign)

```
Customer → Text/Voice Channel → Shared Agent Runtime → Agent Orchestrator
    → RAG / Guardrails / Tool Framework → LLM → Governed Business Tools → Tenant Business APIs
```

Two deployable units only: **Core Application** (modular monolith) and **Voice Channel Adapter** (separate service, real-time media only). Both call the *same* Agent Orchestrator — this is the platform's central architectural claim (Principle 1) and must never be violated by a feature that adds channel-specific business logic outside the two adapters.

The **Tool Invocation Framework is the sole path to any business action.** No agent — not the Orchestrator, not the AI Agent, not the Frontend — may call a business API directly. See `policies/architecture.md` and `skills/tool-framework/SKILL.md`.

## MVP Scope — Important Exclusions

Do **not** implement, even if a feature request seems to call for it: channel-switch context continuity, rich text response elements, customer-level persistent memory, full self-service admin/knowledge/platform-admin UI (API-only for MVP), any channel beyond text/voice, a no-code flow builder, outbound campaigns, native mobile SDK. Full list: `03-mvp-scope.md` Section 6.

## Feature-Driven Development

The feature (`FEAT-XXX` from `02-feature-decomposition.md`) is the unit of work. Every feature moves through the Orchestrator's state machine (`agents/orchestrator.md`) from `PENDING` to `COMPLETED`. **No feature is complete because code was generated** — it's complete when Test, Code Review, and Security Review have independently passed and full traceability is recorded.

## Agent Architecture

12 agents, controlled by one Orchestrator. Full detail: `agents/orchestrator.md` and the per-agent files in `agents/`. Summary: Product (requirements) → Architecture (validates mapping) → Frontend/Backend/AI/Database (implementation, invoked selectively per feature impact) → Test/Code Review/Security (independent gates) → Debug (on failure) → Git/PR (final gate). No agent calls another agent directly; all context flows through the Orchestrator's handoff contract.

## Skills and Policies

**Skills** (`skills/`) hold reusable technical how-to (React patterns, NestJS conventions, RAG grounding, etc.) — loaded by the agents that need them, never duplicated inline in an agent file. **Policies** (`policies/`) hold non-negotiable rules with no technical how-to — violating one is a gate failure, not a style suggestion. See `00-AGENT-ARCHITECTURE-OVERVIEW.md` Sections 10–11 for the full mapping.

## Tenant Isolation (non-negotiable)

Every feature touching data must be verified tenant-isolated at every layer: API claim check, application context, PostgreSQL RLS, Redis key prefix, vector namespace, object storage path. Cross-tenant access of any kind is a **BLOCKER** finding, always. See `policies/multi-tenancy.md`.

## AI Security (non-negotiable)

The LLM can suggest; only the Tool Invocation Framework can act. Prompt injection, jailbreak, RAG poisoning, and tool abuse are all treated as first-class threats, not edge cases. See `policies/ai-security.md`.

## Testing

Independent verification only — the Test Agent does not trust the implementing agent's tests. Every test gets a `TC-FEATXXX-NNN` ID in `.ai-sdlc/tests/registry.md`. See `policies/testing.md` and `skills/testing/SKILL.md`.

## Git Rules

No commit before all required gates pass. No secrets in any commit. No force push without explicit human authorization. No unrelated changes bundled into a feature's commit. See `policies/git.md`.

## Human Approval Gates

Some decisions are never made autonomously by an agent. Full trigger list in `policies/architecture.md` Section "Human Approval Triggers." Two specific items are **currently open** and must stay open until a human resolves them:

- **AI-009 confidence signal mechanism** — `PENDING_DESIGN`, see `agents/ai-agent.md`.
- **Formal test-case registry** — being built now, during implementation, per `policies/testing.md`.

Do not silently resolve either. Do not silently resolve any item the source documents mark as an assumption, proposed, pending, deferred, or open — carry the label forward.
