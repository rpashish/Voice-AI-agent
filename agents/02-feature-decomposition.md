# 02 — Feature Decomposition
## AI-Enabled Text and Voice Agent Platform

**Status:** DRAFT — awaiting approval
**Phase:** 2 of 10 (Feature Decomposition)
**Based on:** Approved `01-product-requirements.md`

---

## Epic Selection Rationale

Of the 20 candidate epics listed in the working brief, the following **18** are used because the approved PRD has requirements mapping to each. **Customer Management** and **Platform Operations** are not created as standalone epics: customer/business data is explicitly out of platform ownership (PRD Constraints), so "customer management" is folded into Authentication (identity) and Business Integration (tenant's own systems); "platform operations" beyond tenant onboarding/monitoring has no dedicated FRs yet and is folded into Administration for now — flagged as an open item below.

| Epic ID | Epic Name |
|---|---|
| EPIC-001 | Tenant Management |
| EPIC-002 | AI Agent Core |
| EPIC-003 | Conversation Management |
| EPIC-004 | Text Conversation |
| EPIC-005 | Voice Conversation |
| EPIC-006 | Memory |
| EPIC-007 | RAG |
| EPIC-008 | Knowledge Management |
| EPIC-009 | Tool Calling |
| EPIC-010 | Business Integration |
| EPIC-011 | Authentication |
| EPIC-012 | Authorization |
| EPIC-013 | Human Handoff |
| EPIC-014 | Guardrails |
| EPIC-015 | Analytics |
| EPIC-016 | Administration |
| EPIC-017 | Audit |
| EPIC-018 | Observability |

---

## EPIC-001: Tenant Management

### CAP-001: Tenant Lifecycle
**FEAT-001 — Tenant Onboarding**
- *Description:* Create and initialize a new tenant with baseline configuration.
- *Business value:* Enables the platform to sell/onboard new enterprise customers without engineering effort per tenant.
- *User story:* As a platform administrator, I want to onboard a new tenant so that its agent, knowledge, and tools can be configured independently.
- *Acceptance criteria:* New tenant gets a unique tenant ID; default (empty) config created; no access to other tenants' data at any point, including during onboarding.
- *Dependencies:* None (foundational).
- *Priority:* Must Have — *Phase:* MVP
- *Technical considerations:* Tenant ID must be propagated through every downstream data write and retrieval (DB, RAG, cache, logs).

**FEAT-002 — Tenant Configuration Management**
- *Description:* Store and version tenant-level configuration (enabled tools, knowledge sources, policies, branding).
- *Business value:* Lets each tenant behave differently without code changes (FR-033).
- *User story:* As a tenant administrator, I want to configure my tenant's agent behavior so that it reflects my business without needing platform engineering.
- *Acceptance criteria:* Config changes take effect without redeploy; config is versioned/auditable; invalid config is rejected with clear errors.
- *Dependencies:* FEAT-001.
- *Priority:* Must Have — *Phase:* MVP (basic/API-driven), full self-service UI Should Have
- *Technical considerations:* Config schema must be shared across text/voice/agent core — single source of truth.

### CAP-002: Tenant Isolation
**FEAT-003 — Data Isolation Enforcement**
- *Description:* Enforce tenant_id scoping on every read/write across all data stores.
- *Business value:* Prevents the single most severe trust failure identified in the PRD risk register (cross-tenant leakage).
- *User story:* As a platform administrator, I want tenant data to be structurally impossible to cross-access so that a bug in one tenant's config can never expose another tenant's data.
- *Acceptance criteria:* Every query includes tenant scoping; automated tests verify cross-tenant access attempts are rejected.
- *Dependencies:* FEAT-001.
- *Priority:* Must Have — *Phase:* MVP
- *Technical considerations:* Applies to Postgres rows, vector DB namespaces/collections, Redis key prefixes, and log/analytics partitioning — detailed in Phase 5/8.

**FEAT-004 — Tenant-Scoped RAG/Tool/Config Isolation**
- *Description:* Ensure RAG retrieval, enabled tools, and agent configuration are resolved strictly within the requesting tenant's scope at runtime.
- *Business value:* Directly satisfies FR-035 and MT-003.
- *User story:* As an end customer, I want my questions answered only from my provider's knowledge so that I never see another company's information.
- *Acceptance criteria:* Retrieval calls are namespaced by tenant; tool registry lookups are filtered by tenant; no fallback to a "global" knowledge/tool set.
- *Dependencies:* FEAT-003, FEAT-025 (Knowledge Ingestion), FEAT-027 (Tool Invocation).
- *Priority:* Must Have — *Phase:* MVP
- *Technical considerations:* Namespace/partition strategy is an architecture decision (Phase 4).

---

## EPIC-002: AI Agent Core

### CAP-003: Orchestration
**FEAT-005 — Turn-Level Decisioning**
- *Description:* Per conversational turn, decide whether to answer directly, retrieve via RAG, call a tool, ask a clarifying question, or escalate.
- *Business value:* Core differentiator vs. static chatbot/IVR flows (FR-005).
- *User story:* As an end customer, I want the agent to figure out the right way to help me so that I don't have to navigate a menu.
- *Acceptance criteria:* Decision logic is observable/loggable per turn; every path (answer/RAG/tool/clarify/escalate) is testable independently.
- *Dependencies:* None (foundational to agent).
- *Priority:* Must Have — *Phase:* MVP
- *Technical considerations:* This is the central orchestrator component detailed in Phase 4 (Agent Architecture).

**FEAT-006 — Shared Agent Runtime (Text + Voice)**
- *Description:* A single orchestration/runtime instance serving both channel adapters, per Principle 1.
- *Business value:* Eliminates duplicated agent logic; the platform's core value proposition.
- *User story:* As a platform administrator, I want one agent implementation so that behavior is consistent and maintenance cost is halved.
- *Acceptance criteria:* Text and voice adapters call the same orchestration interface; no channel-specific business logic exists outside the channel adapters themselves.
- *Dependencies:* FEAT-005, FEAT-012 (Text Adapter), FEAT-015/016 (Voice Adapter).
- *Priority:* Must Have — *Phase:* MVP
- *Technical considerations:* Enforced architecturally — validated explicitly in the Phase 4 consistency check.

### CAP-004: Prompt & Model Management
**FEAT-007 — Prompt Versioning**
- *Description:* Store, version, and roll back agent prompts/policy centrally (AI-003, AI-014).
- *Business value:* Enables safe iteration on agent behavior without redeploying code.
- *User story:* As a platform administrator, I want to version prompts so that a bad change can be rolled back quickly.
- *Acceptance criteria:* Every prompt change is versioned with an identifiable author/timestamp; rollback restores prior behavior.
- *Dependencies:* FEAT-002.
- *Priority:* Should Have — *Phase:* MVP (basic versioning), advanced tooling Phase 2
- *Technical considerations:* Ties into Prompt/Prompt Version entities (Phase 5).

**FEAT-008 — Model Selection & Fallback**
- *Description:* Support multiple LLMs with a defined fallback path on failure (AI-013).
- *Business value:* Reduces single-vendor dependency risk (identified in PRD Risks).
- *User story:* As a platform administrator, I want automatic model fallback so that an LLM outage doesn't take down the whole platform.
- *Acceptance criteria:* On primary model failure/timeout, a defined fallback model is invoked and the event is logged.
- *Dependencies:* FEAT-005.
- *Priority:* Should Have — *Phase:* MVP (basic fallback), maturity in Phase 2
- *Technical considerations:* Fallback model behavior parity is a real risk — flagged for Architecture phase.

---

## EPIC-003: Conversation Management

### CAP-005: Session & History
**FEAT-009 — Conversation Session State**
- *Description:* Track active conversation state — intent, collected entities, pending actions — for the duration of a session (FR-001, FR-016).
- *Business value:* Enables multi-turn coherence within a single interaction.
- *User story:* As an end customer, I want the agent to remember what I said two turns ago so that I don't repeat myself.
- *Acceptance criteria:* State persists across turns within a session; state is cleared/archived at session end per retention policy.
- *Dependencies:* FEAT-001.
- *Priority:* Must Have — *Phase:* MVP
- *Technical considerations:* Likely Redis-backed for low-latency access; detailed in Phase 5.

**FEAT-010 — Conversation History Persistence**
- *Description:* Persist full conversation transcripts subject to tenant retention policy (FR-002).
- *Business value:* Required for audit, handoff context, and analytics.
- *User story:* As a supervisor, I want to review past conversations so that I can assess quality and troubleshoot issues.
- *Acceptance criteria:* Transcripts are retrievable by conversation ID; retention period is enforced and configurable per tenant.
- *Dependencies:* FEAT-009.
- *Priority:* Must Have — *Phase:* MVP
- *Technical considerations:* Postgres system-of-record; large transcripts may reference object storage for voice audio (Phase 5).

### CAP-006: Cross-Channel Continuity
**FEAT-011 — Channel Switch Context Continuity**
- *Description:* Retain relevant conversation context when an authenticated customer switches from text to voice or vice versa (FR-003, Journey 6).
- *Business value:* A key differentiator called out explicitly in the PRD vision — directly solves the "repeat yourself" problem.
- *User story:* As an end customer, I want to continue on the phone what I started in chat so that I don't have to start over.
- *Acceptance criteria:* Given the same authenticated identity, prior intent/entities are available to the new channel session; behavior is explicitly tested for both directions (text→voice, voice→text).
- *Dependencies:* FEAT-009, FEAT-010, FEAT-021 (Session Memory), FEAT-031 (Authentication).
- *Priority:* Should Have — *Phase:* MVP if feasible within time-box, else Phase 2 (flagged for MVP-scope decision in Phase 3)
- *Technical considerations:* Requires a stable customer identity resolution across channels — depends on Authentication design.

---

## EPIC-004: Text Conversation

### CAP-007: Text Channel Adapter
**FEAT-012 — Text Request/Response Handling**
- *Description:* Accept text input and return agent responses over the text channel (FR-007).
- *Business value:* Baseline channel required for MVP.
- *User story:* As an end customer, I want to type my question and get a reply so that I can self-serve via chat.
- *Acceptance criteria:* Request/response round-trip works for representative intents (knowledge, tool, escalation).
- *Dependencies:* FEAT-006.
- *Priority:* Must Have — *Phase:* MVP
- *Technical considerations:* Channel adapter translates transport-specific payloads into the shared agent runtime's internal message format.

**FEAT-013 — Streaming Text Responses**
- *Description:* Stream agent output token-by-token or chunk-by-chunk to the text channel (FR-007).
- *Business value:* Improves perceived responsiveness.
- *User story:* As an end customer, I want to see the response appear as it's generated so that the interaction feels responsive.
- *Acceptance criteria:* Streaming works end-to-end without breaking downstream tool-call handling (i.e., no partial tool-call text is shown as if final).
- *Dependencies:* FEAT-012.
- *Priority:* Should Have — *Phase:* MVP
- *Technical considerations:* Needs care where a turn resolves to a tool call rather than direct text — streaming must not leak intermediate reasoning.

**FEAT-014 — Rich Response Elements**
- *Description:* Support structured response elements (links, key/value data) where the surface allows (FR-008).
- *Business value:* Improves usability for status/data-style answers (e.g., order status).
- *User story:* As an end customer, I want to see structured info like plan details clearly formatted so that it's easy to read.
- *Acceptance criteria:* Structured payloads render correctly on at least one reference text surface.
- *Dependencies:* FEAT-012.
- *Priority:* Could Have — *Phase:* Phase 2
- *Technical considerations:* Requires a defined rich-content schema shared with the API design phase.

---

## EPIC-005: Voice Conversation

### CAP-008: Voice Channel Adapter
**FEAT-015 — Streaming Speech-to-Text**
- *Description:* Convert customer speech to text in near real time (FR-009, VR-001, VR-003).
- *Business value:* Foundational to any voice experience.
- *User story:* As an end customer, I want the system to understand me as I speak so that the call feels natural.
- *Acceptance criteria:* Partial and final transcripts are available to the agent runtime; latency meets the target set in Phase 4.
- *Dependencies:* FEAT-006.
- *Priority:* Must Have — *Phase:* MVP
- *Technical considerations:* STT provider is an architecture decision (Phase 4/16).

**FEAT-016 — Streaming Text-to-Speech**
- *Description:* Convert agent text responses to speech in near real time (FR-009, VR-002, VR-003).
- *Business value:* Foundational to any voice experience.
- *User story:* As an end customer, I want to hear a natural-sounding response so that the call feels like a real conversation.
- *Acceptance criteria:* Audio begins playing before the full response is generated, where the model/provider supports streaming synthesis.
- *Dependencies:* FEAT-006.
- *Priority:* Must Have — *Phase:* MVP
- *Technical considerations:* TTS provider is an architecture decision (Phase 4/16).

**FEAT-017 — Barge-in & Interruption Handling**
- *Description:* Allow the customer to interrupt agent speech and have the system respond to the interruption (FR-010, VR-005, VR-006).
- *Business value:* Table-stakes for a voice experience to feel natural rather than IVR-like.
- *User story:* As an end customer, I want to interrupt the agent if I already know the answer so that I don't have to wait through a full prompt.
- *Acceptance criteria:* Agent speech stops promptly on detected barge-in; the interrupting utterance is captured and processed as the next turn.
- *Dependencies:* FEAT-015, FEAT-016.
- *Priority:* Must Have — *Phase:* MVP
- *Technical considerations:* Requires tight coordination between VAD, STT, and TTS playback control — detailed in Phase 4 Voice Architecture.

**FEAT-018 — Silence Detection**
- *Description:* Detect prolonged silence and respond appropriately — re-prompt, timeout, or escalate (FR-011, VR-007).
- *Business value:* Prevents dead air, a major driver of voice-channel abandonment.
- *User story:* As an end customer, I want the system to check in if I go quiet so that the call doesn't just hang.
- *Acceptance criteria:* Configurable silence threshold triggers a defined re-prompt/timeout policy.
- *Dependencies:* FEAT-015.
- *Priority:* Must Have — *Phase:* MVP
- *Technical considerations:* Threshold tuning is tenant-configurable (ties to FEAT-002).

**FEAT-019 — Voice Call Transfer & Termination**
- *Description:* Support transferring an active call to a human agent and graceful call termination (FR-012, VR-008, VR-009).
- *Business value:* Required for the Human Handoff journey to function on voice.
- *User story:* As an end customer, I want to be transferred to a human without the call dropping so that I don't have to call back.
- *Acceptance criteria:* Transfer preserves the call and hands off context per EPIC-013; termination is clean on both agent- and customer-initiated ends.
- *Dependencies:* FEAT-015, FEAT-016, FEAT-036 (Context Transfer Package).
- *Priority:* Must Have — *Phase:* MVP
- *Technical considerations:* Depends on the chosen telephony/voice provider's transfer capabilities (Phase 4/6).

**FEAT-020 — Voice Session Management**
- *Description:* Manage voice-provider session state distinct from conversation state (FR-011/012, VR-010).
- *Business value:* Keeps telephony/provider concerns decoupled from core conversation logic.
- *User story:* As a platform administrator, I want voice session issues isolated from conversation logic so that a telephony hiccup doesn't corrupt conversation state.
- *Acceptance criteria:* Voice session lifecycle events (start/end/error) are tracked independently and linked to the conversation ID.
- *Dependencies:* FEAT-009.
- *Priority:* Must Have — *Phase:* MVP
- *Technical considerations:* Voice Session as a distinct entity — detailed in Phase 5 (Database Design).

---

## EPIC-006: Memory

### CAP-009: Session Memory
**FEAT-021 — Short-Term Session Memory**
- *Description:* Track intent, entities, and pending actions within an active session (FR-016).
- *Business value:* Same as FEAT-009 — coherent multi-turn interaction. (Overlaps with Conversation Management; kept distinct here as the "memory" capability consumed by the agent runtime, vs. FEAT-009 which is the conversation/session record itself.)
- *User story:* As an end customer, I don't want to repeat my account number three times in one chat.
- *Acceptance criteria:* Same session-scoped facts are available to every subsequent tool/RAG call in that session.
- *Dependencies:* FEAT-009.
- *Priority:* Must Have — *Phase:* MVP
- *Technical considerations:* Architecture phase must clarify the boundary between FEAT-009 (session record) and this feature (memory consumed by the LLM context) to avoid duplication — flagged as an open item below.

### CAP-010: Persistent Memory
**FEAT-022 — Customer-Level Persistent Memory**
- *Description:* Retain relevant facts about a customer across sessions, subject to tenant policy and consent (FR-017).
- *Business value:* Enables more personalized, efficient future interactions.
- *User story:* As a returning customer, I want the agent to remember my plan preferences so that I don't have to re-explain my situation every time.
- *Acceptance criteria:* Persistent memory is only written/read with tenant policy enabled; customer can request deletion.
- *Dependencies:* FEAT-021, FEAT-031 (Authentication).
- *Priority:* Should Have — *Phase:* Phase 2
- *Technical considerations:* Privacy/consent handling is significant — ties into Security Architecture (Phase 8).

---

## EPIC-007: RAG

### CAP-011: Retrieval
**FEAT-023 — RAG Query & Retrieval**
- *Description:* Retrieve relevant knowledge chunks for a customer query from tenant-scoped vector storage (FR-013).
- *Business value:* Enables accurate knowledge answers without stuffing prompts with documentation (Principle 5).
- *User story:* As an end customer, I want accurate answers to policy/plan questions so that I don't get made-up information.
- *Acceptance criteria:* Retrieval returns tenant-scoped, relevant chunks within the latency budget set in Phase 4.
- *Dependencies:* FEAT-004, FEAT-025 (Knowledge Ingestion).
- *Priority:* Must Have — *Phase:* MVP
- *Technical considerations:* Vector DB choice and chunking strategy — Phase 4/5.

**FEAT-024 — Grounded Answer Generation**
- *Description:* Generate answers grounded in retrieved content rather than unsupported generation (FR-015, AI-010).
- *Business value:* Directly reduces hallucination risk flagged in PRD Risks.
- *User story:* As an end customer, I want to trust that answers come from my provider's actual documentation.
- *Acceptance criteria:* Answers to knowledge questions are traceable to specific retrieved chunks in logs, even if not shown to the customer verbatim.
- *Dependencies:* FEAT-023.
- *Priority:* Must Have — *Phase:* MVP
- *Technical considerations:* Grounding/citation mechanism to be defined in Phase 4.

---

## EPIC-008: Knowledge Management

### CAP-012: Knowledge Ingestion
**FEAT-025 — Document Ingestion & Update**
- *Description:* Ingest and update tenant knowledge documents into the RAG pipeline (FR-014).
- *Business value:* Keeps knowledge answers current without engineering involvement per update.
- *User story:* As a tenant administrator, I want to upload/update my knowledge documents so that the agent's answers stay accurate.
- *Acceptance criteria:* New/updated documents are processed, chunked, embedded, and available for retrieval within a defined SLA; old versions are superseded correctly.
- *Dependencies:* FEAT-002.
- *Priority:* Must Have — *Phase:* MVP
- *Technical considerations:* Ingestion pipeline (chunk/embed/store) detailed in Phase 4 RAG Architecture.

**FEAT-026 — Knowledge Source Configuration**
- *Description:* Tenant admin capability to manage which knowledge sources are active.
- *Business value:* Gives tenant admins self-service control (FR-028).
- *User story:* As a tenant administrator, I want to enable/disable specific knowledge sources so that I control what the agent can reference.
- *Acceptance criteria:* Disabling a source removes it from retrieval scope without deleting underlying data (unless explicitly deleted).
- *Dependencies:* FEAT-025.
- *Priority:* Should Have — *Phase:* MVP (basic), Phase 2 (full UI)
- *Technical considerations:* Ties to FEAT-002 config model.

---

## EPIC-009: Tool Calling

### CAP-013: Tool Execution
**FEAT-027 — Tool Invocation Framework**
- *Description:* Governed mechanism by which the agent selects and executes tools rather than generating business actions as free text (FR-018, Principle 3).
- *Business value:* Core safety/reliability mechanism of the entire platform.
- *User story:* As a platform administrator, I want all business actions to go through controlled tools so that the LLM can never directly mutate business data.
- *Acceptance criteria:* Every business-affecting action in a conversation is traceable to a specific tool invocation; no code path allows the LLM to call a business API directly.
- *Dependencies:* FEAT-005.
- *Priority:* Must Have — *Phase:* MVP
- *Technical considerations:* Central to Phase 4 Tool Architecture; likely the single most safety-critical component in the system.

**FEAT-028 — Tool Execution Logging**
- *Description:* Log every tool invocation with inputs, outputs, and outcome (FR-020).
- *Business value:* Required for audit and debugging.
- *User story:* As a supervisor, I want to see exactly what the agent did on the customer's behalf so that I can verify correctness after the fact.
- *Acceptance criteria:* Every tool call has a corresponding, queryable log entry linked to the conversation.
- *Dependencies:* FEAT-027, FEAT-045 (Audit Logging).
- *Priority:* Must Have — *Phase:* MVP
- *Technical considerations:* Feeds the Tool Execution entity in Phase 5.

---

## EPIC-010: Business Integration

### CAP-014: Business API Connectivity
**FEAT-029 — Tenant Business API Connection Configuration**
- *Description:* Configure per-tenant connections (endpoints, credentials) to the tenant's own business systems (FR-019, MT-006).
- *Business value:* Enables the platform to integrate without owning tenant business systems (PRD Constraint).
- *User story:* As a tenant administrator, I want to connect my own billing/OSS system so that the agent can check real data.
- *Acceptance criteria:* Credentials are stored securely (never in plaintext, never logged); connection health is testable/verifiable.
- *Dependencies:* FEAT-002.
- *Priority:* Must Have — *Phase:* MVP
- *Technical considerations:* Secrets management is a Security Architecture concern (Phase 8).

**FEAT-030 — MVP Business Tools (Reference: Telecom)**
- *Description:* Implement the minimum set of business tools required for MVP (at least 3, per PRD MVP requirement), using telecom as the reference domain.
- *Business value:* Demonstrates real, end-to-end business value, not just Q&A.
- *User story:* As an end customer, I want to actually check my SIM/order/billing status through the agent, not just be told to call someone.
- *Acceptance criteria:* Each tool has a defined contract, is invoked correctly by the orchestrator, and returns data consistent with the (mocked or real) business API.
- *Dependencies:* FEAT-027, FEAT-029.
- *Priority:* Must Have — *Phase:* MVP
- *Technical considerations:* Specific tools to be finalized in Phase 3 (MVP Definition) — likely candidates: SIM activation status, order status, billing information (all read-only, lower-risk for MVP; sensitive write actions like SIM swap require FEAT-033/034 and may be Phase 2).

---

## EPIC-011: Authentication

### CAP-015: Customer Authentication
**FEAT-031 — Channel-Appropriate Authentication**
- *Description:* Authenticate the customer before sensitive operations/data exposure, using a method appropriate to the channel (FR-021, FR-022).
- *Business value:* Foundational trust/security requirement.
- *User story:* As an end customer, I want to be verified before anyone can see or change my account so that my data stays safe.
- *Acceptance criteria:* Sensitive tools/data are inaccessible until authentication succeeds; failure paths are handled gracefully (retry, escalate).
- *Dependencies:* None (foundational, alongside Authorization).
- *Priority:* Must Have — *Phase:* MVP
- *Technical considerations:* Method (OTP, KBV, verified caller ID) is an architecture/security decision (Phase 4/8) — flagged as PRD Open Question 4.

**FEAT-032 — Authentication State Tracking**
- *Description:* Track and propagate authentication status through the session so it can be checked before every sensitive action.
- *Business value:* Prevents re-authentication friction while still enforcing security.
- *User story:* As an end customer, I don't want to verify myself twice in the same conversation.
- *Acceptance criteria:* Authentication state is available to the orchestrator and expires per a defined policy (e.g., session timeout).
- *Dependencies:* FEAT-031, FEAT-009.
- *Priority:* Must Have — *Phase:* MVP
- *Technical considerations:* Expiry/re-auth policy — Security Architecture (Phase 8).

---

## EPIC-012: Authorization

### CAP-016: Sensitive Action Control
**FEAT-033 — Sensitive Action Authorization Check**
- *Description:* Enforce authorization checks before executing sensitive tools such as SIM cancellation or account changes (FR-023, Principle 4).
- *Business value:* Prevents unauthorized or accidental irreversible actions.
- *User story:* As an end customer, I want extra protection around actions that can't be undone.
- *Acceptance criteria:* Sensitive tools are explicitly flagged in the tool registry and blocked unless authorization passes.
- *Dependencies:* FEAT-027, FEAT-031.
- *Priority:* Must Have — *Phase:* MVP
- *Technical considerations:* Tool registry needs a sensitivity classification — Phase 4/5.

**FEAT-034 — Explicit Confirmation Flow**
- *Description:* Require explicit customer confirmation before executing sensitive/irreversible actions (FR-024).
- *Business value:* Reduces risk of unintended transactions from ambiguous natural-language requests.
- *User story:* As an end customer, I want to confirm before something irreversible happens so that a misunderstanding doesn't cost me.
- *Acceptance criteria:* Sensitive tool execution is preceded by a distinct confirmation turn; execution does not proceed on ambiguous or absent confirmation.
- *Dependencies:* FEAT-033.
- *Priority:* Must Have — *Phase:* MVP
- *Technical considerations:* Confirmation UX differs meaningfully between text (button/typed "yes") and voice (spoken confirmation) — flagged for Phase 4.

---

## EPIC-013: Human Handoff

### CAP-017: Escalation
**FEAT-035 — Escalation Trigger Evaluation**
- *Description:* Evaluate defined conditions (low confidence, explicit request, policy-restricted topic, repeated failure) to decide when to escalate (FR-025).
- *Business value:* Ensures the agent knows its limits — critical for trust (Principle 6).
- *User story:* As an end customer, I want to be handed to a human when the AI can't help, without having to demand it repeatedly.
- *Acceptance criteria:* Each trigger type is independently testable; escalation decision is logged with the triggering reason.
- *Dependencies:* FEAT-005.
- *Priority:* Must Have — *Phase:* MVP
- *Technical considerations:* Confidence-signal mechanism (AI-009) feeds this — Phase 4.

**FEAT-036 — Context Transfer Package**
- *Description:* Assemble transcript/summary, intent, collected data, and escalation reason for the receiving human agent (FR-026).
- *Business value:* Directly solves the "repeat yourself" problem — a core product differentiator.
- *User story:* As a customer service agent, I want full context on an escalated conversation so that I don't have to ask the customer to start over.
- *Acceptance criteria:* Package is generated automatically at escalation time and delivered to the target system/console.
- *Dependencies:* FEAT-010, FEAT-021, FEAT-035.
- *Priority:* Must Have — *Phase:* MVP
- *Technical considerations:* Delivery mechanism depends on Phase 3/4 decision on human-agent system integration vs. built-in queue (see PRD Open Question 2 / Approval Decision 3).

**FEAT-037 — Handoff Session Continuity**
- *Description:* Allow the customer to resume the same channel session with a human without reconnecting from scratch (FR-027).
- *Business value:* Reduces friction and abandonment at the moment of escalation.
- *User story:* As an end customer, I don't want to hang up and call back, or start a new chat, just to reach a human.
- *Acceptance criteria:* Same conversation/call session persists through the handoff; the customer experiences a warm transfer, not a disconnect.
- *Dependencies:* FEAT-019 (Voice Transfer), FEAT-036.
- *Priority:* Must Have — *Phase:* MVP
- *Technical considerations:* Voice warm transfer depends on the telephony provider's capabilities (Phase 6).

---

## EPIC-014: Guardrails

### CAP-018: AI Safety Controls
**FEAT-038 — Input/Output Guardrails**
- *Description:* Apply policy compliance, sensitive-topic handling, and PII-handling checks to agent input and output (AI-008).
- *Business value:* Reduces risk of the agent saying or doing something it shouldn't.
- *User story:* As a tenant administrator, I want confidence that the agent won't go off-policy so that I can trust it in front of my customers.
- *Acceptance criteria:* Defined policy violations are detectable and blocked/redirected before reaching the customer or a tool.
- *Dependencies:* FEAT-005.
- *Priority:* Must Have — *Phase:* MVP
- *Technical considerations:* Guardrail layer position (pre/post LLM) — Phase 4.

**FEAT-039 — Prompt Injection Protection**
- *Description:* Protect against prompt injection, particularly via RAG content or tool outputs (AI-011).
- *Business value:* Prevents malicious content from hijacking agent behavior — a real risk given RAG ingests external/tenant documents.
- *User story:* As a platform administrator, I want the agent to resist instructions hidden in documents or API responses so that it can't be manipulated by untrusted content.
- *Acceptance criteria:* Known injection patterns in retrieved/tool content do not alter agent behavior in test scenarios.
- *Dependencies:* FEAT-023, FEAT-027, FEAT-038.
- *Priority:* Must Have — *Phase:* MVP
- *Technical considerations:* Detailed threat modeling in Phase 8 (Security Architecture — AI Security).

---

## EPIC-015: Analytics

### CAP-019: Reporting
**FEAT-040 — Core Conversation Metrics**
- *Description:* Report conversation volume, resolution rate, escalation rate, AHT, and tool success rate per tenant (FR-030).
- *Business value:* Lets tenants and the platform measure the core business objectives from the PRD.
- *User story:* As a supervisor, I want to see resolution and escalation rates so that I can judge how well the AI is performing.
- *Acceptance criteria:* Metrics are queryable per tenant, per time range, and update within a defined freshness SLA.
- *Dependencies:* FEAT-010, FEAT-028, FEAT-035.
- *Priority:* Must Have — *Phase:* MVP (basic), richer dashboards Phase 2
- *Technical considerations:* Analytics data model — Phase 5.

**FEAT-041 — Voice-Specific Metrics**
- *Description:* Report call duration and transfer rate (FR-031).
- *Business value:* Voice-specific operational visibility.
- *User story:* As a supervisor, I want voice-specific metrics so that I can tell if calls are taking too long or transferring too often.
- *Acceptance criteria:* Metrics are derived from Voice Session records and are tenant-scoped.
- *Dependencies:* FEAT-020, FEAT-040.
- *Priority:* Must Have — *Phase:* MVP
- *Technical considerations:* Shares data model with FEAT-040.

**FEAT-042 — Tenant-Scoped Analytics Access**
- *Description:* Ensure each tenant sees only its own analytics (MT-009).
- *Business value:* Enforces the same isolation principle as data itself.
- *User story:* As a tenant administrator, I want to see only my own metrics, not aggregate platform data.
- *Acceptance criteria:* Analytics API/UI enforces tenant scoping identical to data-layer scoping (FEAT-003).
- *Dependencies:* FEAT-003, FEAT-040.
- *Priority:* Must Have — *Phase:* MVP
- *Technical considerations:* Platform-level aggregate reporting (across tenants) is a separate, platform-admin-only capability under FEAT-044.

---

## EPIC-016: Administration

### CAP-020: Tenant Admin Console/API
**FEAT-043 — Tenant Configuration Management UI/API**
- *Description:* Interface (API in MVP, UI in Phase 2) for tenant admins to manage knowledge, tools, policies, branding (FR-028).
- *Business value:* Enables the self-service model central to the product vision.
- *User story:* As a tenant administrator, I want a single place to manage my tenant's setup.
- *Acceptance criteria:* All FEAT-002/026/029 configuration is reachable through this interface.
- *Dependencies:* FEAT-002, FEAT-026, FEAT-029.
- *Priority:* Must Have (API) — *Phase:* MVP; Should Have (UI) — *Phase:* Phase 2
- *Technical considerations:* API-first design lets a UI be layered on later without rework.

### CAP-021: Platform Admin
**FEAT-044 — Tenant Onboarding & Monitoring (Platform Admin)**
- *Description:* Platform-admin capability to onboard tenants and monitor platform-wide health (FR-029).
- *Business value:* Enables the platform operator to run multiple tenants operationally.
- *User story:* As a platform administrator, I want to onboard tenants and see platform-wide health so that I can operate the service reliably.
- *Acceptance criteria:* Platform admin can create tenants (FEAT-001) and view cross-tenant operational (not business) metrics.
- *Dependencies:* FEAT-001, FEAT-046 (Observability).
- *Priority:* Must Have — *Phase:* MVP (basic/CLI or API), full console Phase 2
- *Technical considerations:* Must not expose tenant business data across tenants — only operational/platform metrics.

---

## EPIC-017: Audit

### CAP-022: Audit Trail
**FEAT-045 — Immutable Audit Logging**
- *Description:* Maintain an immutable audit trail of sensitive actions, authentication events, authorization decisions, and tool executions (FR-032).
- *Business value:* Required for trust, compliance, and incident investigation.
- *User story:* As a platform administrator, I want an immutable record of every sensitive action so that we can always answer "what happened and why."
- *Acceptance criteria:* Audit records cannot be modified or deleted through normal application paths; every sensitive action produces a corresponding record.
- *Dependencies:* FEAT-028, FEAT-033, FEAT-034.
- *Priority:* Must Have — *Phase:* MVP
- *Technical considerations:* Audit Event entity and retention — Phase 5; append-only storage pattern — Phase 4/8.

---

## EPIC-018: Observability

### CAP-023: Monitoring
**FEAT-046 — Technical, Business, and AI Metrics/Logs**
- *Description:* Expose technical (latency, errors), business (from EPIC-015), and AI-specific (confidence, escalation reasons, tool success) telemetry from MVP onward (NFR-010, Principle 9).
- *Business value:* Enables the platform to detect and diagnose issues before they significantly harm the customer experience.
- *User story:* As a platform administrator, I want unified observability across technical, business, and AI dimensions so that I can operate the platform with confidence.
- *Acceptance criteria:* Dashboards/alerts exist for at least: error rates, latency (per channel), escalation rate, and tool failure rate.
- *Dependencies:* FEAT-005, FEAT-027, FEAT-035.
- *Priority:* Must Have — *Phase:* MVP
- *Technical considerations:* Detailed in `11-observability.md` (later phase) — this feature establishes the requirement, not the tooling choice.

---

## Requirement → Feature Traceability

| Requirement | Feature(s) |
|---|---|
| FR-001, FR-002, FR-003 | FEAT-009, FEAT-010, FEAT-011 |
| FR-004, FR-005, FR-006 | FEAT-005, FEAT-006, FEAT-021 |
| FR-007, FR-008 | FEAT-012, FEAT-013, FEAT-014 |
| FR-009 – FR-012 | FEAT-015 – FEAT-020 |
| FR-013, FR-014, FR-015 | FEAT-023, FEAT-024, FEAT-025 |
| FR-016, FR-017 | FEAT-021, FEAT-022 |
| FR-018, FR-019, FR-020 | FEAT-027, FEAT-028, FEAT-029 |
| FR-021, FR-022 | FEAT-031, FEAT-032 |
| FR-023, FR-024 | FEAT-033, FEAT-034 |
| FR-025, FR-026, FR-027 | FEAT-035, FEAT-036, FEAT-037 |
| FR-028, FR-029 | FEAT-043, FEAT-044 |
| FR-030, FR-031 | FEAT-040, FEAT-041 |
| FR-032 | FEAT-045 |
| FR-033 | FEAT-002 |
| FR-034, FR-035 | FEAT-003, FEAT-004, FEAT-042 |
| AI-001 – AI-015 | FEAT-005, FEAT-007, FEAT-008, FEAT-023, FEAT-024, FEAT-027, FEAT-038, FEAT-039 |
| VR-001 – VR-012 | FEAT-015 – FEAT-020 |
| MT-001 – MT-009 | FEAT-001 – FEAT-004, FEAT-026, FEAT-029, FEAT-042, FEAT-043 |
| NFR-010 | FEAT-046 |

**Missing features:** None identified — every FR/AI/VR/MT requirement traces to at least one feature.

**Duplicate/overlapping features:** FEAT-009 (Conversation Session State) and FEAT-021 (Short-Term Session Memory) overlap conceptually — both cover "what the agent knows right now in this session." They are kept as two features here (one as the system-of-record session entity, one as the memory interface the agent consumes) but this boundary should be validated — and likely simplified into one — during Phase 4 (System Architecture).

**Features without requirements:** None — every feature above was derived from an existing FR/AI/VR/MT/NFR ID.

**Requirements without features:** None currently open, pending your approval below on the two flagged items (Platform Operations scope, FEAT-009/021 boundary).

---

## Approval Section

### FEATURE DECOMPOSITION DECISIONS REQUIRING YOUR APPROVAL

1. **Epic scope confirmation:** Confirm the 18 epics above (out of 20 candidates) are correct, and that folding "Customer Management" and "Platform Operations" into other epics is acceptable — or should either become its own epic?
2. **FEAT-009 / FEAT-021 overlap:** Confirm it's acceptable to carry this duplication into Phase 3/4 for resolution there, rather than forcing a merge now.
3. **Channel-switch continuity priority (FEAT-011):** This is currently Should Have with a note that it might be pulled into MVP. Confirm Should Have (Phase 2) is correct, or pull it into MVP now.
4. **MVP business tools (FEAT-030):** Confirm the proposed read-only telecom candidates (SIM activation status, order status, billing information) as reasonable MVP tool examples, with sensitive write actions (e.g., SIM swap) deferred past MVP — final tool list to be locked in Phase 3.
5. **Admin UI vs. API-only for MVP (FEAT-002, FEAT-043):** Confirm that MVP ships admin capability as API/config-driven only, with a full self-service UI deferred to Phase 2.

---

**This concludes Phase 2. Please review, request changes, or approve to proceed to Phase 3: MVP Definition.**
