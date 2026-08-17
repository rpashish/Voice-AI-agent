# 13 — Implementation Roadmap
## AI-Enabled Text and Voice Agent Platform

**Status:** DRAFT — awaiting approval
**Phase:** 9 of 10 (Implementation Roadmap)
**Based on:** Approved `01` through `10`

**Note on "Phase" naming:** this document's 9 engineering phases (Foundation → Production Readiness) are a different sequence from the 10-phase *working process* this whole blueprint has followed. To avoid confusion they're labeled **RM-1 through RM-9** below.

**Cross-cutting note on security:** Security work is **not confined to RM-7**. Baseline controls (RLS, TLS, Secret Manager, tenant-id scoping) are built into RM-1 onward — RM-7 is where they're *hardened, tested, and validated end-to-end*, not where they first appear. Each phase table below has a "Security work" row reflecting this.

---

## Critical Path, Parallelism, Dependencies

- **Critical path:** RM-1 → RM-2 → RM-3 → RM-4 → RM-5 → RM-6 → RM-9. RM-3 (RAG) and RM-4 (Tools) could theoretically run in parallel once RM-2 is done (they don't depend on each other), but both feed RM-6 (Human Handoff needs both a knowledge-capable and tool-capable agent to have realistic escalation triggers to test) and share the same small engineering team assumption implicit in "MVP First" — parallelizing them is a **team-size decision**, not an architectural one; flagged in Section on Parallel Work below.
- **RM-7 (Security Hardening) and RM-8 (Observability)** can start their instrumentation work early (observability hooks and baseline security controls belong in every phase, per the cross-cutting note above) but their *dedicated* phases are where they're completed and validated — placed near the end deliberately so there's a working system to harden and observe, not to imply security/observability were ignored earlier.
- **Parallel work:** QA test-case authoring can run one phase ahead of implementation throughout. Minimal admin-facing tooling (if any is built beyond raw API calls) can be built in parallel to RM-3 onward without blocking the critical path. DevOps/CI-CD setup (RM-1) continues running in the background, not as a one-time task.
- **External dependencies (flagged as blocking or long-lead where relevant):**
  - LLM provider account/API access — needed by RM-2, should be procured during RM-1.
  - STT/TTS provider selection and contract — needed by RM-5, **long-lead** (may involve vendor evaluation/contracting) — should start during RM-1/RM-2, not RM-5.
  - Telephony/voice provider (SIP/PSTN or WebRTC) — needed by RM-5, **long-lead** (carrier/provider onboarding, number provisioning can take weeks) — start procurement during RM-1.
  - GCP org/project/billing setup — needed by RM-1 itself, first thing.
  - Simulated backend for the 3 MVP tools (`[ASSUMPTION A-2]`) — an internal build, but it's a **prerequisite for RM-4** and should be built during RM-1/RM-2 idle capacity so it's ready when RM-4 starts, not built reactively.
- **Long-lead activities to kick off immediately regardless of roadmap sequence:** STT/TTS and telephony provider selection, GCP environment setup, any legal/compliance review process if a real tenant/design partner is later identified (Phase 3 Open Question, still unresolved as of this writing).

---

## RM-1: Foundation

- **Objective:** Stand up the platform's skeleton — tenancy, data layer, CI/CD, and baseline security — so every later phase has something real to build on.
- **Features:** FEAT-001, 002, 003, 004 (Tenant Management), Users API (added per Phase 7 approval), FEAT-009/010/021 scaffolding (conversation/session records exist, even before the orchestrator does anything intelligent with them), FEAT-031/032 (Authentication API scaffold).
- **Technical work:** Repo structure for the modular monolith (module boundaries per Phase 2 epics); Postgres schema migration tooling; Redis integration; base API framework with the error model/pagination/versioning conventions from Phase 7.
- **Frontend work:** None (MVP is API-first per Phase 3 decision).
- **Backend work:** Tenant/User/Customer/Conversation/Message tables and CRUD; Auth API (`/initiate`, `/verify`, `/staff-login`).
- **AI work:** None yet — this phase has no LLM calls.
- **Data work:** Full schema from Phase 5 created with RLS policies enabled from day one (not retrofitted).
- **QA work:** Test harness setup; tenant-isolation test suite scaffolded early (it will be exercised throughout every later phase, not just RM-9).
- **DevOps work:** GCP project setup, Secret Manager, Artifact Registry, GitHub Actions CI/CD pipeline (build/test/deploy to staging), Cloud Run environments (staging/prod).
- **Security work:** RLS policies live; TLS everywhere; Secret Manager wired in; no plaintext secrets anywhere from the first commit.
- **Dependencies:** GCP org/billing setup (external, first task).
- **Deliverables:** A deployable (but conversationally empty) multi-tenant skeleton — you can create a tenant, create a customer, authenticate, and open an empty conversation record.
- **Exit criteria:** Two test tenants provably isolated at the data layer (the Phase 3 Acceptance Criterion 7 test can run this early, at least at the data layer, even before the agent exists).
- **Risks:** Underestimating RLS/schema design effort here compounds into every later phase — this is the phase where rushing is most costly.
- **Effort: Large**

---

## RM-2: Text Agent

- **Objective:** A working, single-channel (text) conversational agent using the shared orchestration core — proves Principle 1's foundation even before voice exists.
- **Features:** FEAT-005, 006 (Orchestrator + shared runtime — built now, voice plugs into the *same* runtime in RM-5, not a rebuild), FEAT-007, 008 (Prompt versioning + basic model fallback), FEAT-012, 013 (Text adapter + streaming), FEAT-038 (baseline guardrails).
- **Technical work:** LLM Gateway abstraction (primary + fallback); Orchestrator control loop (AD-003's deterministic states, even though RAG/Tools/Escalation branches are stubbed until RM-3/4/6).
- **Frontend work:** None (a simple internal test harness/CLI for manual QA is acceptable, not a product UI).
- **Backend work:** Text Channel Adapter, streaming response plumbing (SSE or WebSocket per Phase 7).
- **AI work:** First LLM integration; prompt engineering for the orchestrator's direct-answer path; baseline guardrail rules.
- **Data work:** `prompts`/`prompt_versions` tables populated with the first real prompts.
- **QA work:** Conversational test suite for direct-answer turns; guardrail bypass attempts (early jailbreak testing, informal).
- **DevOps work:** Add LLM provider secret to Secret Manager; observability hooks added now (log every orchestrator decision) even though RM-8 is where dashboards get built.
- **Security work:** Input/output guardrails live (baseline, per Phase 8 Section 5); prompt-injection structural mitigation (data vs. instruction separation) built in from the start, not retrofitted.
- **Dependencies:** RM-1 complete; LLM provider access.
- **Deliverables:** A customer can have a real, multi-turn text conversation with the agent (no RAG, no tools, no escalation yet — just coherent conversation).
- **Exit criteria:** Orchestrator's decision logging shows correct routing even though most branches aren't implemented yet (i.e., the control loop *shape* is provably correct).
- **Risks:** Guardrail tuning is iterative and easy to under-scope — budget real time for it, not a checkbox afternoon.
- **Effort: Large**

---

## RM-3: RAG

- **Objective:** Knowledge Q&A journey (Journey 4) working end-to-end via text.
- **Features:** FEAT-023, 024 (RAG query/grounding), FEAT-025, 026 (ingestion, source config).
- **Technical work:** pgvector setup (Phase 6 DD-002) on the primary Postgres instance; chunking/embedding pipeline.
- **Frontend work:** None.
- **Backend work:** Knowledge Documents API (Phase 7 Section 7); async ingestion worker.
- **AI work:** Embedding model selection; grounding prompt design; retrieval relevance tuning.
- **Data work:** `knowledge_documents`, `knowledge_chunks` tables live; tenant-namespaced vector collections (AD-005).
- **QA work:** Retrieval relevance testing against a real (or realistic sample) knowledge corpus for the reference telecom domain.
- **DevOps work:** No new infra beyond RM-1's Postgres (pgvector is an extension, not a new service — this is the point of DD-002).
- **Security work:** RAG-poisoning baseline control (only `tenant_admin` role can ingest — enforced now, not deferred); grounded-answer traceability logging.
- **Dependencies:** RM-2 complete (needs a working orchestrator to route knowledge questions into).
- **Deliverables:** Knowledge questions about the reference telecom domain get accurate, grounded answers via text.
- **Exit criteria:** A defined set of representative knowledge questions all return correct, traceable-to-source answers; fabricated/hallucinated answers are demonstrably rare on that test set (specific quality bar TBD — flagged as an open item for Phase 12 NFRs, not fixed here).
- **Risks:** Retrieval quality is highly corpus-dependent — if the reference knowledge base is thin or messy, this phase's real bottleneck is content, not code.
- **Effort: Medium**

---

## RM-4: Tool Calling

- **Objective:** Business Transaction journey (Journey 3) working end-to-end, including the full authorization/confirmation path.
- **Features:** FEAT-027, 028 (Tool framework + logging), FEAT-029, 030 (Business API connection + the 3 MVP tools), FEAT-033, 034 (Authorization + Confirmation), FEAT-045 (Audit — first real audit events are generated here).
- **Technical work:** Tool Invocation Framework (Phase 4 Section 7 / Phase 7 Section 10's internal contract) — the platform's single most safety-critical component.
- **Frontend work:** None.
- **Backend work:** Tools API and API Integrations API (Phase 7 Section 8); the simulated backend (`[ASSUMPTION A-2]`, ideally already built during RM-1/2 idle time per the dependency note above) gets wired in for real.
- **AI work:** Tool-selection prompting/logic within the orchestrator; confirmation-prompt phrasing for the sensitive ticket-creation tool.
- **Data work:** `tools`, `tool_executions`, `api_integrations`, `audit_events` tables populated for real.
- **QA work:** Explicit adversarial testing — attempts to get the agent to execute the sensitive tool without confirmation, attempts to bypass authentication before a tool call. This phase's QA is as much security testing as functional testing.
- **DevOps work:** None new.
- **Security work:** Full sensitivity-classification + authorization + confirmation gate live and tested; audit immutability (INSERT-only grant) verified in staging.
- **Dependencies:** RM-2 complete; simulated backend ready.
- **Deliverables:** SIM status check, order status check, and confirmation-gated support-ticket creation all work correctly via text, with full audit trail.
- **Exit criteria:** Every MVP Acceptance Criterion from Phase 3 touching tools/authorization is demonstrably true (criteria 3, 4, 5 specifically).
- **Risks:** This is the phase most likely to reveal a design gap from earlier phases (e.g., an edge case in the confirmation flow) — per the working rule, any such gap gets surfaced explicitly and flagged back to you rather than silently patched.
- **Effort: Large**

---

## RM-5: Voice

- **Objective:** The same agent, now also reachable by phone — proves Principle 1 end-to-end.
- **Features:** FEAT-015–020 (full voice channel), voice portions of FEAT-006 (shared runtime — should require minimal orchestrator changes if RM-2 was built correctly).
- **Technical work:** Voice Channel Adapter as its own deployable service (AD-002); STT/TTS provider integration; VAD; barge-in coordination (the trickiest real-time engineering in the whole roadmap).
- **Frontend work:** None.
- **Backend work:** Voice Session API (Phase 7 Section 5); `voice_sessions` table live.
- **AI work:** Latency tuning across the STT→orchestrator→TTS path; may require prompt/response-length adjustments specifically for voice (shorter, more speech-friendly responses than text).
- **Data work:** Voice-specific fields on `conversations`/`voice_sessions`.
- **QA work:** Barge-in testing, silence-timeout testing, call-quality testing across representative network conditions.
- **DevOps work:** Deploy the Voice Adapter as its own Cloud Run service (per Phase 6); telephony provider integration/number provisioning (this is the long-lead item flagged above — should already be in progress).
- **Security work:** Voice-specific controls from Phase 8 Section 7 (session hijacking prevention, caller-ID-as-hint-only enforcement).
- **Dependencies:** RM-2/3/4 complete (voice reuses the same orchestrator, RAG, and tools — this phase is primarily channel plumbing, not re-building agent logic); STT/TTS and telephony provider contracts finalized.
- **Deliverables:** A customer can call in and have the same quality of conversation (including knowledge Q&A and tool use) as via text.
- **Exit criteria:** Barge-in works reliably in manual testing; no dead-air failure mode observed in silence-detection testing; latency is subjectively natural (formal SLA still pending per Phase 4/PRD open questions).
- **Risks:** **This is the single highest-risk phase in the roadmap.** Real-time audio coordination (barge-in specifically) is genuinely hard and is where timeline slippage is most likely — budget contingency here specifically, not evenly across all phases.
- **Effort: Very Large**

---

## RM-6: Human Handoff

- **Objective:** Human Escalation journey (Journey 5) working on both channels.
- **Features:** FEAT-035, 036, 037 (escalation trigger, context package, session continuity), FEAT-019 (voice transfer, built in RM-5 but exercised for real here).
- **Technical work:** Escalation Service; built-in MVP queue (`[ASSUMPTION A-1]`) and minimal console.
- **Frontend work:** The minimal agent console (Phase 4 Section 8) — the one piece of UI work in the MVP roadmap, deliberately bare-bones.
- **Backend work:** Escalation API (Phase 7 Section 9).
- **AI work:** Escalation trigger tuning (confidence thresholds, repeated-failure detection).
- **Data work:** `escalations` table live.
- **QA work:** End-to-end handoff testing on both channels — verify the context package is accurate and the human side genuinely doesn't need the customer to repeat themselves (this is the actual product-value test, not just a functional one).
- **DevOps work:** None new.
- **Security work:** Escalation API authorization (human_agent/supervisor roles); context package doesn't leak cross-tenant data (should already be structurally impossible per Section 1, but explicitly tested here).
- **Dependencies:** RM-4 (tool failures are one escalation trigger) and RM-5 (voice transfer) complete.
- **Deliverables:** Escalation works correctly and warmly on both text and voice, with accurate context transfer.
- **Exit criteria:** MVP Acceptance Criterion 6 (Phase 3) is demonstrably true.
- **Risks:** If `[ASSUMPTION A-1]` turns out to be wrong (a real tenant system exists), this phase's scope changes substantially — flagged again here as the last reasonable point to catch that before real engineering time is sunk into the built-in queue.
- **Effort: Medium**

---

## RM-7: Security Hardening

- **Objective:** Move from "secure by design" (true since RM-1) to "security validated under adversarial testing."
- **Features:** Cross-cutting — no new FEAT-IDs, this phase hardens FEAT-038/039 and everything in Phase 8.
- **Technical work:** Formal threat-model review against the Phase 8 document; penetration testing (internal or third-party) of the API layer and the AI-security surface specifically (prompt injection, tool abuse attempts).
- **Frontend work:** None.
- **Backend work:** Fix any findings from pen-testing.
- **AI work:** RAG-poisoning injection-pattern scanning (the Phase 8 item explicitly deferred past MVP baseline) gets built here if approved for this stage.
- **Data work:** Verify RLS policies against actual adversarial query attempts, not just unit tests.
- **QA work:** Dedicated adversarial test pass — this phase's primary activity.
- **DevOps work:** Secrets rotation policy implementation; IAM least-privilege review across all service accounts.
- **Security work:** The break-glass process for `platform_admin` cross-tenant access (Phase 8 Section 1, flagged as deferred to this phase) gets designed and implemented here.
- **Dependencies:** RM-1 through RM-6 functionally complete (you need a full system to meaningfully pen-test).
- **Deliverables:** A documented security review with findings addressed or explicitly risk-accepted (with your sign-off, not silently).
- **Exit criteria:** No open critical/high findings from the security review.
- **Risks:** Findings here can be significant enough to require re-opening earlier phases — this is expected and consistent with the working rule that later phases can expose earlier problems.
- **Effort: Medium**

---

## RM-8: Observability

- **Objective:** Full technical/business/AI observability (FEAT-046), building on the logging hooks planted since RM-2.
- **Features:** FEAT-046, plus full versions of FEAT-040/041/042 (Analytics — MVP's "basic" dashboards get completed here).
- **Technical work:** OpenTelemetry instrumentation completed across both deployable services; trace correlation across the full text/voice/tool/RAG path.
- **Frontend work:** Analytics dashboards (or a defined export/query API if no dashboard UI is in MVP scope — consistent with the API-first MVP stance).
- **Backend work:** Analytics query endpoints (Phase 7 groundwork).
- **AI work:** AI-specific metrics — escalation-reason breakdown, tool success rate, RAG retrieval quality proxy metrics.
- **Data work:** Aggregation queries/materialized views over `conversations`, `messages`, `tool_executions`, `escalations`.
- **QA work:** Verify dashboards reflect ground truth against known test scenarios.
- **DevOps work:** Alerting rules (error rate, latency, escalation rate spikes) wired to an on-call notification channel.
- **Security work:** Ensure observability data itself respects tenant isolation (Phase 8/Phase 7 traceability table already names this).
- **Dependencies:** RM-1 through RM-6 (needs real traffic/events to observe).
- **Deliverables:** Working dashboards/alerts for the metrics named in the PRD's Analytics section.
- **Exit criteria:** MVP Success Metrics (Phase 3 Section 9) are all measurable via the built dashboards.
- **Risks:** Low, mostly integration/plumbing risk rather than novel engineering.
- **Effort: Medium**

---

## RM-9: Production Readiness

- **Objective:** Confidence to run this for real, with a real (or realistically simulated) tenant.
- **Features:** None new — this phase validates everything.
- **Technical work:** Load testing at expected MVP scale; failure-injection testing against every row of the Phase 4 Section 9 Failure Architecture table (verify each documented behavior actually happens, not just that it's written down).
- **Frontend work:** None.
- **Backend work:** Fix any findings.
- **AI work:** Final prompt/guardrail review.
- **Data work:** Backup/restore drill (verify the Phase 6 DR targets are actually achievable, not just specified).
- **QA work:** Full regression pass across all 5 MVP journeys, on both channels.
- **DevOps work:** Multi-zone HA validation (Phase 6 Section 3); production environment cutover runbook.
- **Security work:** Final sign-off against the Phase 8 document.
- **Dependencies:** All prior RM phases complete.
- **Deliverables:** A go-live decision package — including the two-tenant isolation test (Phase 3 Acceptance Criterion 7) run for real, not just at RM-1's data-layer level.
- **Exit criteria:** All MVP Acceptance Criteria (Phase 3, Section 10) pass in a production-like environment.
- **Risks:** Anything deferred or risk-accepted in RM-7 should be explicitly re-reviewed here before go-live, not forgotten.
- **Effort: Medium**

---

## Approval Section

### ROADMAP DECISIONS REQUIRING YOUR APPROVAL

1. **RM-3/RM-4 parallelization:** confirm whether these run sequentially (as laid out, safer for a small team) or in parallel (faster, requires more engineers) — this is a staffing decision I can't make for you.
2. **Long-lead procurement:** confirm STT/TTS and telephony provider selection can start now, in parallel with RM-1, rather than waiting — this is the single biggest lever on overall timeline given "no calendar estimate" but VR-05's flagged Very Large effort.
3. **RM-7 RAG-poisoning scanning:** confirm this should actually be built in RM-7, or pushed further out given the Phase 8 risk-acceptance rationale (only tenant_admin-role uploads are trusted in MVP).
4. **Effort sizing:** these are Small/Medium/Large/Very Large per the working brief's instruction not to estimate calendar time — confirm this is sufficient for your planning purposes, or if translating to calendar estimates (which would require team size/velocity assumptions not yet provided) is wanted next.

---

**This concludes Phase 9. Please review, request changes, or approve to proceed to Phase 10: Requirement Traceability and Final Review.**
