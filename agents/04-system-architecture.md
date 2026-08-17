# 04 — System and AI Architecture
## AI-Enabled Text and Voice Agent Platform

**Status:** DRAFT — awaiting approval
**Phase:** 4 of 10 (System & AI Architecture)
**Based on:** Approved `01-product-requirements.md`, `02-feature-decomposition.md`, `03-mvp-scope.md`

---

## Assumptions Carried Forward (unresolved from Phase 3 — proceeding with defaults)

Since these were still open when you said "proceed," this phase assumes:

- **A-1 Human handoff destination:** MVP builds a **minimal platform-provided escalation queue** (not an integration with a pre-existing tenant human-agent system). Reason for this default: it's the option fully within the platform's own control, so it can be fully specified in this document; integrating with an unspecified external system cannot be architected without knowing its API. **If a real tenant system exists, tell me and Section 8 (Human Handoff Architecture) gets revised.**
- **A-2 MVP tool backend:** The 3 MVP business tools call a **simulated/mocked telecom backend** built for this project (a simple internal service with realistic but fake data), not a real operator's production system. **If a real design partner/backend exists, tell me and Sections 7, 9, and later Phase 6 deployment change.**

Both are marked `[ASSUMPTION]` everywhere they materially affect a decision below, and both appear again in the Approval Section.

---

## 1. Logical Architecture

Eight layers, per the working brief:

```mermaid
flowchart TB
    subgraph Client["Client Layer"]
        C1[Web/App Chat Widget]
        C2[Phone / SIP Endpoint]
    end

    subgraph Channel["Channel Layer"]
        CH1[Text Channel Adapter]
        CH2[Voice Channel Adapter]
    end

    subgraph Application["Application Layer"]
        AP1[Conversation Service]
        AP2[Session/Memory Service]
        AP3[Escalation Service]
        AP4[Admin & Config Service]
        AP5[Analytics Service]
    end

    subgraph AI["AI Layer"]
        AI1[Agent Orchestrator]
        AI2[Guardrails]
        AI3[RAG Engine]
        AI4[Tool Invocation Framework]
        AI5[LLM Gateway - primary/fallback]
    end

    subgraph Integration["Integration Layer"]
        IN1[Business API Adapters]
        IN2[STT/TTS Provider Adapter]
        IN3[Voice/Telephony Provider Adapter]
    end

    subgraph Data["Data Layer"]
        D1[(PostgreSQL)]
        D2[(Redis)]
        D3[(Vector DB)]
        D4[(Object Storage)]
    end

    subgraph Infra["Infrastructure Layer"]
        IF1[Secrets Management]
        IF2[Observability Stack]
        IF3[CI/CD]
    end

    subgraph External["External Systems"]
        EX1[Tenant Business APIs]
        EX2[LLM Provider]
        EX3[STT/TTS Provider]
        EX4[Voice/Telephony Provider]
        EX5["Human Agent Queue (MVP: built-in)"]
    end

    C1 --> CH1
    C2 --> CH2
    CH1 --> AP1
    CH2 --> AP1
    CH2 --> IN2
    CH2 --> IN3
    AP1 --> AI1
    AP1 --> AP2
    AI1 --> AI2
    AI1 --> AI3
    AI1 --> AI4
    AI1 --> AI5
    AI3 --> D3
    AI4 --> IN1
    AP2 --> D2
    AP1 --> D1
    AP3 --> EX5
    IN1 --> EX1
    IN2 --> EX3
    IN3 --> EX4
    AI5 --> EX2
    AP5 --> D1
```

**Key point (Principle 1 enforced structurally):** both channel adapters (`CH1`, `CH2`) call the **same** `Conversation Service` → `Agent Orchestrator` path. No business logic lives inside either channel adapter — they only translate transport format in/out.

---

## 2. Runtime Architecture

A typical turn:

1. Customer input arrives at a channel adapter (text message, or a chunk of streamed voice audio already converted to a partial/final transcript).
2. The channel adapter normalizes the input into a shared internal message format and calls the **Conversation Service**.
3. The Conversation Service loads session state (Redis) and conversation history (Postgres, as needed) and invokes the **Agent Orchestrator**.
4. The orchestrator runs input guardrails, then decides the turn's path: direct answer, RAG retrieval, tool call, clarification, or escalation.
5. If RAG: the RAG Engine queries the tenant-scoped vector DB, returns grounded context, and the LLM Gateway generates a grounded response.
6. If tool call: the Tool Invocation Framework checks authorization, executes against the Business API Adapter (real or, under `[ASSUMPTION A-2]`, the simulated backend), logs the execution, and returns the result to the orchestrator for response generation.
7. If escalation: the Escalation Service assembles the context package and hands off to the Human Agent Queue (`[ASSUMPTION A-1]`: built-in for MVP).
8. Output guardrails run on the generated response before it's returned to the channel adapter.
9. The channel adapter renders it (text stream, or hands text to TTS for voice) and the turn is persisted.

This same sequence runs identically whether the entry point was text or voice — only steps 1 and 9 (adapter-specific I/O) differ.

---

## 3. AI Agent Architecture

```mermaid
flowchart LR
    IN[Input: normalized message] --> GR1[Guardrails: input]
    GR1 --> CTX[Context Assembly<br/>session memory + relevant history]
    CTX --> ORCH{Orchestrator<br/>turn decision}
    ORCH -->|direct answer| LLM[LLM Gateway]
    ORCH -->|knowledge| RAG[RAG Engine]
    ORCH -->|action| TOOLS[Tool Invocation]
    ORCH -->|unclear| CLARIFY[Clarification prompt]
    ORCH -->|cannot proceed| ESC[Escalation Service]
    RAG --> LLM
    TOOLS --> LLM
    LLM --> GR2[Guardrails: output]
    GR2 --> OUT[Output: normalized response]
    CTX -.reads/writes.-> MEM[(Session Memory - Redis)]
    LLM -.logged for.-> EVAL[Evaluation / Eval Store]
```

- **Orchestrator:** the single decision-making component described in FEAT-005/006. Implemented as a deterministic control loop around LLM calls (not a fully autonomous multi-step agent loop for MVP) — see Architecture Decision AD-003 below for why.
- **Context:** assembled per turn from session memory (Redis, FEAT-021) plus, where relevant, recent conversation history (Postgres, FEAT-009/010). **Resolves the FEAT-009/FEAT-021 overlap flagged in Phase 2:** FEAT-009 is the durable, queryable session/conversation *record*; FEAT-021 is the *runtime memory interface* the orchestrator reads/writes each turn, backed by the same Redis-cached state but exposed through a narrower API. They remain two features because they serve two different consumers (analytics/audit vs. the orchestrator loop), but they share one underlying store — no duplicate persistence.
- **Memory:** session-scoped only in MVP (FEAT-022 persistent memory is Phase 2, per Phase 3).
- **RAG:** see Section 6.
- **Tools:** see Section 7.
- **Guardrails:** input guardrails run before context assembly reaches the LLM (block/redirect policy violations, PII in unexpected places); output guardrails run before any response leaves the orchestrator (block unsafe/off-policy content, prevent leaking tool/RAG internals).
- **LLM Gateway:** a thin abstraction over the primary/fallback models (FEAT-008) so the orchestrator never calls a model provider directly.
- **Evaluation:** MVP logs orchestrator decisions and LLM outputs to an eval store for later offline review (AI-015); no automated online evaluation gate in MVP.
- **Human escalation:** triggered by the orchestrator itself (low confidence, explicit request, guardrail-flagged topic, repeated failure), not bolted on as an afterthought — it's a first-class branch of the turn decision.

---

## 4. Text Architecture

Text is the simpler channel: the Text Channel Adapter receives a message over HTTP (request/response) or a persistent connection (for streaming), normalizes it, and calls the Conversation Service synchronously per turn. Streaming responses (FEAT-013) are implemented as server-sent events or a WebSocket stream from the Conversation Service back through the adapter — the adapter does not buffer the full response before forwarding.

No new architectural components are required beyond what's shown in Section 1 — text is the "default path" the shared runtime is designed around.

---

## 5. Voice Architecture

Voice requires more machinery because it must stream in both directions with low latency and support interruption.

```mermaid
flowchart LR
    CALLER((Caller)) <-->|audio| TELCO[Voice/Telephony Provider]
    TELCO <-->|media stream| VCA[Voice Channel Adapter]
    VCA --> VAD[Voice Activity Detection]
    VAD --> STT[Streaming STT]
    STT -->|partial + final transcripts| CS[Conversation Service]
    CS --> ORCH[Agent Orchestrator]
    ORCH -->|response text, incremental| TTS[Streaming TTS]
    TTS -->|audio| VCA
    VAD -.barge-in signal.-> TTSCTL[Playback Controller]
    TTSCTL -.stop/interrupt.-> TTS
```

- **Streaming throughout:** STT emits partial transcripts as the customer speaks; TTS begins synthesizing audio as soon as the orchestrator has enough response text to speak, rather than waiting for the full response (VR-003).
- **Barge-in (VR-005/FEAT-017):** VAD continuously monitors the inbound audio stream even while TTS is playing. On detected speech during playback, the Playback Controller immediately halts TTS output and the new utterance is routed to STT as the next turn's input. This is the single trickiest real-time coordination point in the platform and is the primary reason Voice Session Management (FEAT-020) is a distinct component from Conversation Session State — voice-specific real-time control state (is TTS currently playing? has barge-in fired?) does not belong in the same store as durable conversation history.
- **Silence detection (VR-007/FEAT-018):** implemented in the Voice Channel Adapter using a configurable timeout on the VAD signal; on timeout, a re-prompt turn is injected, then escalation if repeated.
- **Call transfer/termination (VR-008/009/FEAT-019):** the Voice Channel Adapter calls the Voice/Telephony Provider's transfer API, coordinated with the Escalation Service (Section 8) so the human queue receives the context package before or as the call arrives.
- **Latency target:** end-to-end (customer stops speaking → agent starts speaking) should target roughly sub-1.5s for a natural feel; this is a target to validate against the chosen STT/TTS/LLM providers during MVP build, not a contractual NFR yet (ties to open PRD Questions 3/6 on formal SLAs).

---

## 6. RAG Architecture

```mermaid
flowchart LR
    DOC[Tenant Document] --> ING[Ingestion Pipeline]
    ING --> CHUNK[Chunking]
    CHUNK --> EMBED[Embedding]
    EMBED --> VSTORE[(Vector DB<br/>tenant-namespaced)]
    QUERY[Customer Query] --> QEMBED[Query Embedding]
    QEMBED --> RETRIEVE[Retrieval<br/>tenant-scoped]
    VSTORE --> RETRIEVE
    RETRIEVE --> CONTEXT[Grounded Context]
    CONTEXT --> AGENT[Agent / LLM]
```

- **Ingestion (FEAT-025):** tenant admin uploads a document via the Admin API; the pipeline extracts text, chunks it, generates embeddings, and writes to the vector DB under a **tenant-specific namespace/collection** — never a shared global index (directly enforces FEAT-004/MT-003).
- **Retrieval:** at query time, the customer's query is embedded and matched only within that tenant's namespace. Retrieved chunks are passed to the orchestrator as grounded context, not injected as raw, unbounded text — a maximum context budget is enforced.
- **Grounding (FEAT-024):** the LLM is prompted to answer using only the retrieved context for knowledge questions, and the system logs which chunks were used for each answer (supports both AI-010 hallucination mitigation and later auditability of "why did it say that").
- **Update handling:** re-ingesting a document supersedes the prior version's chunks (old chunks are retired, not left to coexist ambiguously).

---

## 7. Tool Architecture

```mermaid
flowchart LR
    AGENT[Agent Orchestrator] --> SELECT[Tool Selection]
    SELECT --> REGISTRY[Tenant Tool Registry]
    REGISTRY --> SENSCHECK{Sensitive?}
    SENSCHECK -->|no| EXEC[Tool Execution]
    SENSCHECK -->|yes| AUTHZ[Authorization Check]
    AUTHZ -->|pass| CONFIRM[Explicit Confirmation]
    CONFIRM -->|confirmed| EXEC
    AUTHZ -->|fail| DENY[Deny + explain]
    CONFIRM -->|declined/timeout| DENY
    EXEC --> BAPI["Business API<br/>(MVP: simulated backend, ASSUMPTION A-2)"]
    BAPI --> RESULT[Result]
    RESULT --> LOG[Tool Execution Log / Audit]
    RESULT --> AGENT
    DENY --> AGENT
```

- **Tool selection:** the orchestrator selects a tool by name/intent match against the tenant's enabled tool registry (FEAT-002/029) — never by free-form code generation or arbitrary API calls.
- **Sensitivity classification:** each tool entry in the registry carries a `sensitive: true/false` flag (FEAT-033). MVP tools: SIM status check = not sensitive; order status check = not sensitive; create support ticket = **sensitive** (write action), routed through Authorization + Confirmation.
- **Authorization + confirmation:** for sensitive tools, the framework checks the caller's authentication state (Section 3/Authentication) and then requires an explicit confirmation turn before execution (FEAT-034) — this is the path the MVP "create support ticket" tool exists specifically to exercise end-to-end, per the Phase 3 decision.
- **Execution:** the actual call to the Business API Adapter, which under `[ASSUMPTION A-2]` targets the simulated backend for MVP but is built to the same contract a real backend would use — swapping in a real tenant backend later should require configuration, not a rewrite.
- **Logging:** every execution (successful, denied, or failed) is written to the Tool Execution Log, which feeds both Analytics (FEAT-028/040) and the immutable Audit Trail (FEAT-045).

---

## 8. Human Handoff Architecture `[ASSUMPTION A-1: built-in MVP queue]`

```mermaid
flowchart LR
    ORCH[Agent Orchestrator] -->|escalation trigger| ESCSVC[Escalation Service]
    ESCSVC --> PKG[Context Package Builder]
    PKG -->|transcript summary,<br/>intent, entities, reason| QUEUE[(Built-in Human Queue<br/>MVP)]
    QUEUE --> CONSOLE[Minimal Agent Console<br/>MVP]
    CHVOICE[Voice Channel Adapter] -.warm transfer.-> QUEUE
    CHTEXT[Text Channel Adapter] -.session continues.-> QUEUE
```

- **MVP scope under A-1:** a minimal internal queue (Postgres-backed) and a bare-bones console (could even be a simple internal web view or API) that a human agent uses to see waiting escalations, pick one up, and see the context package. This is intentionally minimal — it exists to prove FEAT-035/036/037 work end-to-end, not to be a production agent-desktop product.
- **Text handoff:** the same chat session continues; messages after handoff are routed to/from the human agent instead of the orchestrator.
- **Voice handoff:** the Voice Channel Adapter performs a warm transfer via the telephony provider so the call is not dropped; the context package must be available to the receiving human agent before or at the moment the call connects.
- **If A-1 is wrong** (a real tenant system exists): this section is replaced with an integration architecture (webhook/API push to the tenant's system) — flagged again in Approval Section.

---

## 9. Failure Architecture

| Component | Failure Mode | Platform Behavior |
|---|---|---|
| LLM (primary) | Timeout / error / rate limit | LLM Gateway retries once, then fails over to fallback model (FEAT-008); if both fail, orchestrator returns a graceful "having trouble" message and offers escalation. |
| STT | Provider error / degraded accuracy | Voice adapter surfaces a "didn't catch that, could you repeat?" prompt rather than silently failing; repeated failure triggers escalation. |
| TTS | Provider error | Adapter falls back to a pre-recorded generic apology/hold message if available, then escalates; never leaves dead air. |
| RAG (vector DB) | Query timeout / unavailable | Orchestrator proceeds without retrieved context but explicitly avoids fabricating a knowledge answer — either answers only with high-confidence general info or asks to try again / escalate, never silently invents facts. |
| Tool / Business API | Timeout / error / partial failure | Tool Invocation Framework returns a structured failure to the orchestrator; orchestrator informs the customer honestly ("I couldn't check that right now") and offers retry or escalation — never claims success on an unconfirmed action. |
| PostgreSQL | Unavailable | Core conversation cannot proceed reliably (it's the system of record) — platform fails closed for new conversation writes, existing in-flight session state in Redis may allow a short grace period; alerts fire immediately (this is the most severe infra failure). |
| Redis | Unavailable | Session memory is lost/degraded; orchestrator can fall back to reconstructing minimal context from Postgres history at higher latency, or restart the session with an apology if that's not fast enough — a defined degraded mode, not a hard outage, since Redis holds transient state only. |
| Network (general) | Transient connectivity issues | Standard retry-with-backoff at each integration boundary; user-facing behavior degrades gracefully per the specific component above rather than a raw error. |
| Voice/Telephony provider | Call drop / connection failure | Voice session marked failed; if mid-conversation, the platform attempts to preserve conversation state so a customer reconnecting (new call) can potentially resume — full reconnection UX is a Phase 2 refinement; MVP guarantees state isn't corrupted, not that reconnection is seamless. |

**Cross-cutting principle:** the agent must never claim a sensitive action succeeded unless the Business API confirmed it. This is enforced structurally in the Tool Architecture (Section 7) — the orchestrator only reports success on a confirmed `RESULT`, never optimistically.

---

## 10. Architecture Alternatives

### Modular Monolith vs. Microservices

| | Modular Monolith | Microservices |
|---|---|---|
| Build speed for MVP | Faster — one deployable, shared types, simpler local dev | Slower — service boundaries, network contracts, more infra to stand up before feature 1 ships |
| Operational complexity | Low — one service to deploy/monitor/scale | High — many services, service discovery, distributed tracing required from day one |
| Matches MVP team/scope | Yes — single reference tenant, single domain, small team assumed | Over-engineered for current scope |
| Enterprise-scale evolution | Requires deliberate internal module boundaries to avoid becoming unmanageable later | Already scales per-service, but that benefit isn't needed yet |
| Risk given "MVP First" principle (PRD Principle 10) | Low | Directly conflicts with the stated principle |

**Recommendation: Modular Monolith for MVP.**

The application layer (Section 1) is built as one deployable service with **clean internal module boundaries** matching the epics from Phase 2 (Conversation, Agent Orchestrator, RAG, Tools, Escalation, Admin, Analytics, Audit) — each module owns its own data access and has a defined internal interface, but they run in one process/deployment for MVP. This directly satisfies PRD Principle 16 ("MVP avoids unnecessary microservices") while setting up Principle 17 ("clear enterprise evolution path"): modules with clean boundaries can be extracted into separate services later (most likely first candidates: the Voice pipeline, given its distinct real-time/streaming performance profile, and the Tool Execution framework, given it's the natural scaling and security boundary) without a full rewrite.

**Explicit exception:** the **Voice Channel Adapter's real-time media handling** may warrant being a separately deployable process even in MVP, purely for operational reasons (different scaling profile — streaming audio — than request/response text/admin traffic), not as a philosophical microservices commitment. This is flagged as Architecture Decision AD-002 below for your approval, since it's a deviation from "pure monolith."

---

## 11. Architecture Diagrams

The following diagrams are provided above and are also listed here per the working brief's naming convention for later reference:

- `system-architecture` → Section 1
- `voice-sequence` → Section 5
- `rag-flow` → Section 6
- `tool-flow` → Section 7
- `human-handoff` → Section 8

**`text-sequence`** (not yet shown — provided below for completeness):

```mermaid
sequenceDiagram
    participant U as Customer
    participant TCA as Text Channel Adapter
    participant CS as Conversation Service
    participant O as Orchestrator
    participant R as RAG Engine
    participant T as Tool Framework
    participant L as LLM Gateway

    U->>TCA: message
    TCA->>CS: normalized input
    CS->>O: process turn (session context)
    alt knowledge question
        O->>R: retrieve
        R-->>O: grounded context
        O->>L: generate grounded answer
    else business action
        O->>T: invoke tool
        T-->>O: result
        O->>L: generate response from result
    else general/direct
        O->>L: generate response
    end
    L-->>O: response text (streamed)
    O-->>CS: response (streamed)
    CS-->>TCA: response (streamed)
    TCA-->>U: response (streamed)
```

---

## 12. Architecture Decisions

| ID | Decision | Reason | Alternative Considered | Trade-off |
|---|---|---|---|---|
| AD-001 | Modular monolith for MVP application layer | Matches MVP-First principle; avoids premature distributed-systems complexity | Microservices from day one | Faster MVP delivery, but requires disciplined module boundaries to avoid a future "big ball of mud"; mitigated by epic-aligned module structure |
| AD-002 | Voice Channel Adapter deployed as a separate process/service even in MVP | Real-time streaming audio has a fundamentally different scaling/latency profile than request/response text and admin traffic | Keep voice inside the same monolith process | Slightly more MVP infra complexity, but avoids voice traffic spikes affecting text/admin reliability, and avoids a harder later extraction — **flagged for your approval as a deviation from "pure" monolith** |
| AD-003 | Orchestrator implemented as a deterministic control loop (fixed decision states: answer / RAG / tool / clarify / escalate) rather than an open-ended autonomous agent loop | Predictability and auditability are required (Principle 2, 4, 8); an open-ended agent loop makes tool-use and escalation harder to guarantee-test | Fully autonomous multi-step agent (agent decides its own loop length/tool sequence freely) | Less flexible for complex multi-step reasoning, but far more governable and testable — appropriate for a customer-service context handling sensitive actions |
| AD-004 | Session memory (Redis) and durable conversation record (Postgres) are separate stores with a defined sync point, not one merged store | Session memory needs low-latency read/write per turn; durable record needs transactional guarantees and long-term queryability | Single store for both | Slight complexity in keeping them consistent, but matches typical patterns for this exact separation of concerns and resolves the FEAT-009/021 overlap from Phase 2 |
| AD-005 | RAG uses tenant-namespaced collections in one vector DB instance rather than one vector DB per tenant | Simpler operations at MVP scale (one reference tenant, tested with a second for isolation); namespace-level isolation is a well-supported pattern in modern vector DBs | Fully separate vector DB instance per tenant | Slightly weaker physical isolation than separate instances, but namespace isolation is enforced in code (FEAT-004) and is the standard trade-off at this scale; revisit if a tenant requires hard physical isolation (e.g., regulatory) |
| AD-006 | Human handoff uses a minimal built-in queue for MVP `[ASSUMPTION A-1]` | No confirmed external tenant system to integrate with yet | Integrate with a named external human-agent platform | Simpler to build now, but will likely need real integration work later — **directly tied to the still-open Phase 3 decision; revisit immediately if a real system is identified** |
| AD-007 | MVP business tools call a simulated backend `[ASSUMPTION A-2]` | No confirmed real design-partner backend yet | Build against a real operator's system | Lower MVP build risk and no dependency on external system availability, but the simulated backend must be built to a realistic contract so swapping to real data later doesn't require re-architecture |

---

## Consistency Check Against Prior Phases

- All MVP features from Phase 3 (Section 2, "Yes" rows) have a corresponding architectural home in Sections 1–9 above. ✅
- The FEAT-009/FEAT-021 overlap flagged in Phase 2 is resolved here (AD-004) rather than left open. ✅
- FEAT-011 (channel switch continuity) correctly has **no** architecture in this document, consistent with its Phase 3 Phase-2 deferral. ✅
- The 3 MVP tools from Phase 3 (SIM status, order status, create ticket) are reflected in the Tool Architecture sensitivity classification (Section 7). ✅
- Multi-tenancy isolation (FEAT-003/004) is enforced structurally in both Data Layer design intent (Section 1) and RAG namespacing (Section 6, AD-005), not left as a "trust the app code" assumption. ✅

---

## Approval Section

### ARCHITECTURE DECISIONS REQUIRING YOUR APPROVAL

1. **`[ASSUMPTION A-1]` Human handoff = built-in MVP queue.** Confirm, or provide the real tenant system to integrate with instead (this changes Section 8 materially).
2. **`[ASSUMPTION A-2]` MVP tools = simulated backend.** Confirm, or provide a real backend to target (this changes Sections 7, 9, and later Phase 6).
3. **AD-002:** Approve deploying the Voice Channel Adapter as a separate process from the rest of the modular monolith in MVP (a deliberate, scoped exception to "pure monolith").
4. **AD-003:** Approve the deterministic-control-loop orchestrator design over an open-ended autonomous agent loop — this is a significant behavioral constraint on the AI Agent going forward.
5. **AD-005:** Approve shared vector DB instance with tenant namespacing (vs. one instance per tenant) for MVP.

---

**This concludes Phase 4. Please review, request changes, or approve to proceed to Phase 5: Database Design.**
