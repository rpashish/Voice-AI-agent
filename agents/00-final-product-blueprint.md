# FINAL PRODUCT BLUEPRINT
## AI-Enabled Text and Voice Agent Platform

**Status:** FINAL — all 10 working phases complete
**Consolidated from:** `01-product-requirements.md` through `19-requirement-traceability.md`

**All previously-open assumptions are now locked as final, per your approvals through this process:**
- Human handoff: built-in MVP queue (`A-1`)
- MVP tool backend: simulated telecom backend (`A-2`)
- Cloud provider: **GCP**
- AI-009 confidence signal: LLM self-reported confidence + heuristic signals (repeated clarification loops, guardrail near-misses) — resolves Phase 10 Issue C
- Test-case registry: deferred to sprint-level planning, not a blueprint artifact — resolves Phase 10 Issue B
- Retention defaults (90 days transcripts / 2-year audit minimum), DR targets (RPO ≤15min/RTO ≤4hr), API deprecation window (6 months): all confirmed as stated
- RM-3/RM-4 sequencing: sequential, per the written roadmap

*(If any of these are actually wrong, they're cheap to correct now and expensive once implementation starts — see each source phase document for the full reasoning behind each.)*

---

## Product

A single AI agent platform serving customer service interactions across **text and voice channels**, built on one shared orchestration, memory, RAG, tool, and guardrail layer — not two separately-maintained bots. Telecom is the reference domain for MVP validation; the platform architecture is domain-independent by design.

## Target Users

End Customer (self-service via chat or phone) · Customer Service Agent (receives escalations with full context) · Supervisor (oversees quality/metrics) · Tenant Administrator (configures the agent for their business) · Platform Administrator (operates the platform across tenants).

## Business Problem

*(Framed as hypotheses per the PRD, not asserted universally)* Enterprises often run separate, inconsistent chatbot and IVR/voicebot stacks — duplicated integrations, inconsistent answers between channels, no shared memory across a channel switch, and limited automation of repetitive, low-complexity requests. This platform collapses that duplication into one governed agent.

## Product Vision

The default conversational front door for enterprise customer service, regardless of channel or industry vertical — configured, not rebuilt, per tenant.

## MVP

5 of 6 PRD journeys (all but cross-channel continuity): Text Conversation, Voice Conversation, Business Transaction (via 3 tools — SIM status check, order status check, confirmation-gated support-ticket creation), Knowledge Question, Human Escalation. One reference tenant live, a second used purely to prove isolation. Full MVP scope, exclusions, and acceptance criteria: `03-mvp-scope.md`.

## Core Features

46 features across 18 epics (Tenant Management, AI Agent Core, Conversation Management, Text/Voice Conversation, Memory, RAG, Knowledge Management, Tool Calling, Business Integration, Authentication, Authorization, Human Handoff, Guardrails, Analytics, Administration, Audit, Observability) — 40 in MVP, 6 explicitly deferred to Phase 2 (channel-switch continuity, rich text elements, persistent memory, and the self-service UI layers of admin/knowledge/platform-admin config). Full detail and MVP triage: `02-feature-decomposition.md`, `03-mvp-scope.md`.

## AI Architecture

A deterministic-control-loop orchestrator (AD-003) — not an open-ended autonomous agent — decides per turn among: direct answer, RAG retrieval, tool call, clarification, or escalation. Business operations execute *only* through a governed Tool Invocation Framework with mandatory authorization and confirmation for sensitive actions; the LLM can request but never directly execute a business action. RAG grounds knowledge answers in tenant-namespaced retrieved content, with every answer traceable to its source chunks. Guardrails run independently of the LLM's own instruction-following, so prompt injection or jailbreak attempts can't bypass the tool-execution safety boundary even if they succeed against the model itself. Full detail: `04-system-architecture.md`.

## Voice Architecture

Streaming STT/TTS throughout, with real-time barge-in (the highest-risk engineering item in the whole roadmap — flagged explicitly in `13-implementation-roadmap.md`), silence detection with graceful re-prompt/escalation, and warm call transfer to human handoff that preserves the call rather than dropping it. The Voice Channel Adapter runs as its own deployable service (AD-002) specifically because real-time audio has a different scaling profile than request/response traffic. Full detail: `04-system-architecture.md` Section 5.

## System Architecture

Modular monolith for MVP (AD-001) — 8 logical layers (Client, Channel, Application, AI, Integration, Data, Infrastructure, External Systems), 2 deployable units (Core Application + Voice Adapter), with module boundaries aligned to the feature epics so future extraction to services is possible without a rewrite. Full detail: `04-system-architecture.md`.

## Database Architecture

PostgreSQL as system of record (16 entities, tenant-scoped via denormalized `tenant_id` + Row-Level Security), Redis for transient session state only, `pgvector` colocated in Postgres for MVP-scale vector search (explicitly a temporary simplification, not permanent), Object Storage for raw documents and (optional, off-by-default) voice recordings. Two candidate entities (Consent, Agent Session) were deliberately excluded with documented reasoning. Full detail: `06-database-design.md`.

## Deployment Architecture

Serverless containers (Cloud Run) over Kubernetes for MVP and initial production — justified by workload scale (2 deployable units), not dogma; Kubernetes is named as a specific future trigger, not ruled out permanently. GCP throughout. Full detail: `08-deployment-architecture.md`.

## API Architecture

REST for configuration/CRUD, WebSocket for real-time conversational and voice streams. Cursor pagination, URI versioning (`/v1`, 6-month deprecation window), per-tenant rate limiting, and mandatory idempotency keys on any action with a real-world side effect — most importantly, on sensitive tool confirmations. The internal Tool Contract (Orchestrator ↔ Tool Invocation Framework) is the single most safety-critical interface in the system: it's where authorization and confirmation are actually enforced, structurally, not just in prompt wording. Full detail: `09-api-design.md`.

## Security Architecture

Defense-in-depth tenant isolation (API-layer claim checks + PostgreSQL RLS as two independent enforcement layers), GCP Identity Platform/Workload Identity for staff and service auth, Secret Manager for all credentials, and a dedicated AI-security threat table covering prompt injection, jailbreak, RAG poisoning, data leakage, tool abuse, and model manipulation — each backstopped by the same architectural decision: the agent can suggest, only the governed Tool Framework can act. Cross-tenant access masked via `404`. Verified caller ID treated as a hint only, never sufficient for sensitive voice actions. Full detail: `10-security-architecture.md`.

## Observability

Basic-but-complete for MVP (FEAT-046): OpenTelemetry instrumentation across both deployable services, technical/business/AI-specific metrics, dashboards for the PRD's named analytics (resolution rate, escalation rate, AHT, tool success rate, voice duration/transfer rate), all tenant-scoped. Full build-out lands in RM-8 of the roadmap.

## Implementation Roadmap

9 engineering phases (RM-1 Foundation → RM-9 Production Readiness), critical-path-sequenced with security and observability instrumentation built in from RM-1 rather than bolted on at the end. **RM-5 (Voice) is the single highest-risk, highest-effort phase** and depends on long-lead external procurement (STT/TTS and telephony providers) that should start immediately, in parallel with RM-1, not when RM-5 begins. Full detail: `13-implementation-roadmap.md`.

## Major Risks

1. **Voice barge-in engineering risk** — the hardest real-time coordination problem in the platform (RM-5).
2. **AI reliability/hallucination risk** — mitigated by grounded RAG and the deterministic tool-gating design, but never fully eliminated.
3. **Tenant isolation failure** — the single most severe possible trust breach; mitigated by defense-in-depth (RLS + application-layer + namespace isolation) but requires ongoing adversarial testing (RM-7), not a one-time proof.
4. **Third-party dependency risk** — LLM, STT/TTS, and telephony providers are all external dependencies with their own failure modes (Phase 4 Section 9 Failure Architecture defines graceful degradation for each).
5. **Long-lead procurement risk to timeline** — voice provider selection is the biggest single lever on overall schedule.
6. **Human handoff assumption risk** — the built-in MVP queue (`A-1`) was never validated against a real tenant's actual human-agent system; if one exists, this is the most likely single item to require rework.

## Major Architectural Decisions

The full decision log spans `04-system-architecture.md` (AD-001–007), `08-deployment-architecture.md` (DD-001–004), and this document's locked assumptions above. The three with the highest leverage on everything else:
- **AD-003:** deterministic control-loop orchestrator, not an open-ended autonomous agent — trades flexibility for auditability and governability.
- **Tool Invocation Framework as the sole path to business action** — the architectural decision every AI-security and transaction-security control ultimately backstops.
- **Modular monolith + one split-out Voice service** — deliberately minimal deployment topology, with a named, specific path to further service extraction rather than a vague "we'll microservice it later."

## Open Items

Everything in Phase 10's Final Consolidated Open Decisions table has now been locked per the defaults stated at the top of this document. The two items most worth a second look before RM-1 actually starts, since they were never explicitly confirmed by you, only carried forward by default:
1. **Is GCP actually the right cloud provider** for your organization's existing commitments?
2. **Does a real tenant human-agent system exist** that should replace the built-in MVP queue assumption?

Both are cheap to correct now (they're default assumptions, not sunk work) and increasingly expensive to correct the further into the roadmap you go.

---

**All 19 conceptual documents from the working brief's structure that were needed to fully specify the MVP have been produced** (`01, 02, 03, 04, 06, 08, 09, 10, 13, 19` — the numbering follows the brief's full 19-document list; documents not separately produced, such as `05-agent-architecture.md` and `07-data-flow.md`, had their content folded into `04-system-architecture.md` since the working sequence's 10 phases didn't require them as separate artifacts — flagged here for completeness, not hidden). This concludes the blueprint.
