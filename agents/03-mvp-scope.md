# 03 — MVP Scope
## AI-Enabled Text and Voice Agent Platform

**Status:** DRAFT — awaiting approval
**Phase:** 3 of 10 (MVP Definition)
**Based on:** Approved `01-product-requirements.md`, `02-feature-decomposition.md`

**Scope-control stance:** Per the working principles (MVP First, avoid over-engineering), this phase is deliberately aggressive about cutting anything not required to prove the core thesis: **one agent, two channels, real business value, safely governed.** Anything that doesn't serve that thesis is pushed to Phase 2 or Phase 3, even if it's a good idea.

---

## 1. MVP Capabilities

The MVP delivers exactly the 12 capabilities the PRD names as mandatory (PRD Section on MVP support), and nothing beyond them:

1. Text conversation
2. Voice conversation
3. AI agent (shared orchestration)
4. Conversation context (session-level)
5. RAG (knowledge Q&A)
6. Three business tools (telecom reference domain)
7. Authentication
8. Authorization (including sensitive-action confirmation)
9. Human escalation
10. Basic analytics
11. Basic observability
12. Multi-tenancy foundation

---

## 2. MVP Features (with in/out rationale)

Every feature from Phase 2 is listed. **In MVP** unless marked otherwise.

| Feature | In MVP? | Rationale |
|---|---|---|
| FEAT-001 Tenant Onboarding | **Yes** | Multi-tenancy is foundational per PRD; can't demonstrate the platform without at least creating a tenant. |
| FEAT-002 Tenant Configuration Mgmt | **Yes (API/config only)** | Needed to configure the one demo tenant; a UI is not needed to prove the concept. |
| FEAT-003 Data Isolation Enforcement | **Yes** | Non-negotiable — a security foundation, not a feature to defer. |
| FEAT-004 Tenant-Scoped RAG/Tool/Config Isolation | **Yes** | Same reasoning as FEAT-003; must exist before any RAG/tool code is written, not bolted on later. |
| FEAT-005 Turn-Level Decisioning | **Yes** | This *is* the product. |
| FEAT-006 Shared Agent Runtime (Text+Voice) | **Yes** | This *is* Principle 1 — the platform's core claim. |
| FEAT-007 Prompt Versioning | **Yes (basic — DB-backed versions, no rollback UI)** | Needed to iterate safely during MVP build itself; full tooling deferred. |
| FEAT-008 Model Selection & Fallback | **Yes (basic — one primary, one fallback, manual failover config)** | Reduces build-time risk of being blocked by a single provider outage; automated intelligent fallback deferred. |
| FEAT-009 Conversation Session State | **Yes** | Required for any multi-turn conversation at all. |
| FEAT-010 Conversation History Persistence | **Yes** | Required for handoff context and basic analytics. |
| FEAT-011 Channel Switch Context Continuity | **No — Phase 2** | Real, but not required to prove the core thesis; requires cross-channel identity resolution that adds meaningful build risk. Approved as Phase 2 in prior phase. |
| FEAT-012 Text Request/Response | **Yes** | Baseline channel. |
| FEAT-013 Streaming Text Responses | **Yes** | Low incremental cost, meaningfully improves perceived quality of the demo. |
| FEAT-014 Rich Response Elements | **No — Phase 2** | Plain text is sufficient to prove the agent/tool/RAG thesis. |
| FEAT-015 Streaming STT | **Yes** | Baseline for voice channel. |
| FEAT-016 Streaming TTS | **Yes** | Baseline for voice channel. |
| FEAT-017 Barge-in & Interruption Handling | **Yes** | Without this, voice feels like an IVR — undermines the core differentiation claim. |
| FEAT-018 Silence Detection | **Yes** | Prevents embarrassing dead-air failure mode in any live/demo call. |
| FEAT-019 Voice Call Transfer & Termination | **Yes** | Required for the Human Handoff journey to function on voice at all. |
| FEAT-020 Voice Session Management | **Yes** | Required scaffolding for FEAT-015/016/017/019 to work reliably. |
| FEAT-021 Short-Term Session Memory | **Yes** | Same reasoning as FEAT-009; effectively one build item together (see Phase 4 note below). |
| FEAT-022 Customer-Level Persistent Memory | **No — Phase 2** | Personalization value, not core-thesis value; adds consent/privacy scope MVP doesn't need. |
| FEAT-023 RAG Query & Retrieval | **Yes** | Core knowledge-answer capability. |
| FEAT-024 Grounded Answer Generation | **Yes** | Without grounding, RAG has no safety value over prompt-stuffing. |
| FEAT-025 Document Ingestion & Update | **Yes (basic — manual/batch ingestion, no live sync)** | Needed to populate the one demo tenant's knowledge base. |
| FEAT-026 Knowledge Source Configuration | **Yes (basic — enable/disable via config)** | Minimal control needed; full self-service UI deferred. |
| FEAT-027 Tool Invocation Framework | **Yes** | This is the platform's central safety mechanism (Principle 3) — cannot be deferred. |
| FEAT-028 Tool Execution Logging | **Yes** | Required for audit (FEAT-045) to have anything to log. |
| FEAT-029 Tenant Business API Connection Config | **Yes (basic — one tenant's connections, config-file/secret-store driven)** | Needed to connect the reference telecom tools. |
| FEAT-030 MVP Business Tools | **Yes — see assumption below** | Core proof of "business transaction" journey. |
| FEAT-031 Channel-Appropriate Authentication | **Yes** | Required before any sensitive data/tool exposure — non-negotiable. |
| FEAT-032 Authentication State Tracking | **Yes** | Required companion to FEAT-031. |
| FEAT-033 Sensitive Action Authorization Check | **Yes** | Required so at least one MVP tool can prove the authorization framework works. |
| FEAT-034 Explicit Confirmation Flow | **Yes** | Same reasoning as FEAT-033 — see assumption below on which MVP tool exercises it. |
| FEAT-035 Escalation Trigger Evaluation | **Yes** | Required for the Human Escalation journey — an explicit MVP-mandatory capability. |
| FEAT-036 Context Transfer Package | **Yes** | Without this, escalation is just "hang up and call again" — defeats the product's purpose. |
| FEAT-037 Handoff Session Continuity | **Yes** | Same reasoning as FEAT-036. |
| FEAT-038 Input/Output Guardrails | **Yes** | Baseline safety; cannot demo a governed agent without it. |
| FEAT-039 Prompt Injection Protection | **Yes (baseline controls only — full threat-model hardening in Phase 8/Phase 2)** | RAG ingests tenant documents from day one; leaving this fully unaddressed is an unacceptable MVP risk, not a nice-to-have. |
| FEAT-040 Core Conversation Metrics | **Yes (basic)** | Explicit MVP requirement ("basic analytics"). |
| FEAT-041 Voice-Specific Metrics | **Yes (basic)** | Same. |
| FEAT-042 Tenant-Scoped Analytics Access | **Yes** | Follows directly from FEAT-003/004 — isolation must apply to analytics too, or it's not really MVP-grade isolation. |
| FEAT-043 Tenant Config Mgmt UI/API | **Yes (API only, no UI)** | Sufficient to operate the MVP demo tenant. |
| FEAT-044 Tenant Onboarding & Monitoring (Platform Admin) | **Yes (basic — CLI/API/script, no console)** | Needed operationally even for a single-tenant MVP. |
| FEAT-045 Immutable Audit Logging | **Yes** | Explicit MVP requirement; also a compliance/trust foundation that's expensive to retrofit. |
| FEAT-046 Technical/Business/AI Observability | **Yes (basic — logs + core dashboards, no advanced alerting)** | Explicit MVP requirement ("basic observability"). |

### Assumption flagged for approval: MVP Business Tools (FEAT-030)

To satisfy "at least three business tools" **and** actually exercise the Authorization/Confirmation framework (FEAT-033/034) rather than leaving it theoretical, MVP tools are proposed as:

1. **SIM activation status check** — read-only, authenticated.
2. **Order status check** — read-only, authenticated.
3. **Create support ticket** — a low-risk *write* action, authenticated, flagged as sensitive, requiring explicit confirmation before execution.

This swaps the earlier "billing information" candidate for "create support ticket" specifically so the MVP proves the full authorization+confirmation path end-to-end, without taking on the risk of a higher-stakes write action like SIM swap. **This is a scope decision requiring your approval — see Section 10.**

---

## 3. MVP User Journeys

Of the 6 journeys defined in the PRD, **5 are in MVP**:

- Journey 1: Text Conversation — **In MVP**
- Journey 2: Voice Conversation — **In MVP**
- Journey 3: Business Transaction — **In MVP** (via the 3 MVP tools, including the confirmation-gated ticket creation)
- Journey 4: Knowledge Question — **In MVP**
- Journey 5: Human Escalation — **In MVP**
- Journey 6: Channel Switching — **Not in MVP** (depends on FEAT-011, deferred to Phase 2)

---

## 4. MVP APIs (high level only — full contracts in Phase 7)

- **Conversation API** — start/continue a text conversation; send/receive messages.
- **Voice Session API** — establish/manage a voice session (likely WebSocket/streaming); connects to the same underlying conversation as the Conversation API.
- **Auth API** — initiate/verify customer authentication.
- **Tool Execution (internal)** — not customer-facing; invoked by the agent orchestrator only.
- **Knowledge Ingestion API** — tenant admin uploads/updates documents.
- **Tenant Config API** — tenant admin manages tools, knowledge sources, policy.
- **Analytics API** — tenant-scoped metrics retrieval.
- **Escalation/Handoff API** — delivers the context transfer package to the receiving human-agent system.
- **Platform Admin API** — tenant onboarding, platform health.

*(Method-level detail, request/response shapes, and streaming/REST/WebSocket choices are deferred to Phase 7 per the working sequence.)*

---

## 5. MVP Dependencies

- A telephony/voice provider capable of streaming STT/TTS, barge-in support, and call transfer (external dependency — provider selection is a Phase 4/6 decision).
- At least one LLM provider (primary) and one fallback, reachable via API.
- A vector database for RAG (selection in Phase 4/5).
- The **reference telecom business APIs** for the 3 MVP tools — real or convincingly mocked; this must be resolved before Phase 4 architecture can be finalized (see Open Question 1 from the PRD — is there a real design partner or a simulated backend?).
- A destination for human-agent handoff (existing tenant system integration vs. a minimal built-in queue) — **this was flagged as PRD Open Question 2 / Approval Decision 3 and is still unresolved.** MVP cannot fully build FEAT-036/037 without this decision. **Flagged again here as a blocking dependency — see Section 10.**

---

## 6. MVP Exclusions

Everything not listed as "Yes" in Section 2, plus, explicitly, per PRD Non-Goals:

- No-code visual agent/flow builder
- Outbound campaign/marketing messaging
- Channels beyond text and voice
- Native mobile SDK
- Full compliance certification for any vertical
- Full tenant self-service UI (config is API/script-driven in MVP)
- Cross-channel context continuity (Journey 6)
- Customer-level persistent memory across sessions
- Rich structured response elements in text channel
- Advanced AI evaluation tooling
- Multiple tenants running simultaneously in production (MVP proves multi-tenant *architecture*, but the initial validation is expected to run with one real/reference tenant — running a second tenant to validate isolation is a test-time activity, not a production commitment)

---

## 7. Phase 2 (Post-MVP)

- Channel switch context continuity (FEAT-011)
- Customer-level persistent memory (FEAT-022)
- Full tenant self-service admin UI (FEAT-002, FEAT-026, FEAT-043 UI layer)
- Full platform admin console (FEAT-044 UI layer)
- Rich text response elements (FEAT-014)
- Additional/expanded business tools, including sensitive write actions beyond ticket creation (e.g., SIM swap) — now with the authorization framework already proven in MVP
- Deeper analytics (CSAT, RAG retrieval quality metrics)
- Mature model fallback and prompt versioning tooling
- Hardened prompt-injection defenses per full Phase 8 threat model

## 8. Phase 3 (Later)

- Additional channels (e.g., WhatsApp, email)
- No-code configuration/flow tooling for tenant admins
- Outbound messaging capability
- Native mobile SDK
- Formal compliance certification work for specific verticals (as needed by target tenants)
- Multi-domain expansion beyond telecom (banking, insurance, retail, etc.) as real tenants are onboarded

---

## 9. MVP Success Metrics

*(Directional, not numeric targets — actual numeric SLAs/targets require a baseline per PRD Open Questions 3/6, still unresolved.)*

- End-to-end completion of all 5 in-scope journeys (text, voice, transaction, knowledge, escalation) in a live or convincingly staged demo, on both channels using the same agent.
- At least one sensitive action (ticket creation) correctly gated by authentication → authorization → confirmation, with a corresponding audit record.
- Zero cross-tenant data leakage in isolation testing (even with a single production tenant, a second test tenant should be used specifically to validate FEAT-003/004).
- Successful human handoff on both text and voice with a non-empty, accurate context package received by the human side.
- Basic dashboards showing conversation volume, resolution rate, escalation rate, and tool success rate populated from real interactions.

---

## 10. MVP Acceptance Criteria

The MVP is considered complete when:

1. A customer can complete Journeys 1, 2, 3, 4, and 5 (not Journey 6) on a single reference tenant.
2. Text and voice both route through the same agent orchestration code path (FEAT-006) — verifiable by inspection, not just behaviorally.
3. All 3 MVP business tools function correctly, including the confirmation-gated ticket-creation tool.
4. Authentication is required and enforced before any sensitive tool or sensitive data is accessible.
5. Every tool execution and every sensitive action has a corresponding audit record.
6. Escalation delivers a context package to a defined receiving system (built-in minimal queue or integrated tenant system — pending Section 5 dependency resolution).
7. Tenant isolation is demonstrated with at least two tenants in a test environment, even though only one runs "live."
8. Basic analytics and observability dashboards are populated and queryable.

---

## Approval Section

### MVP DECISIONS REQUIRING YOUR APPROVAL

1. **MVP business tools (Section 2 assumption):** Approve swapping "billing information" for "create support ticket" as the third MVP tool, specifically to exercise the authorization/confirmation flow — or specify a different third tool.
2. **Human handoff destination (still open from Phase 1):** This is now a **blocking MVP dependency**, not just an open question. Decide: (a) integrate with an existing tenant human-agent system for MVP, or (b) build a minimal platform-provided queue/console for MVP. Architecture (Phase 4) cannot finalize the Human Handoff Architecture without this.
3. **Reference backend for MVP tools:** Confirm whether the 3 MVP business tools will call a **real** telecom backend (via a design partner) or a **mocked/simulated** backend built for this project. This materially affects Phase 4/5/6/7 scope.
4. **Two-tenant test requirement (Acceptance Criterion 7):** Confirm it's acceptable to stand up a second, non-production tenant purely to validate isolation, rather than deferring that proof to a later phase.
5. **Fallback model scope (FEAT-008):** Confirm "one primary, one fallback, manually configured" is sufficient rigor for MVP, with automated/intelligent fallback deferred to Phase 2.

---

**This concludes Phase 3. Please review, request changes, or approve to proceed to Phase 4: System and AI Architecture.**
