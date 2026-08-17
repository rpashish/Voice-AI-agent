# 19 — Requirement Traceability & Final Architecture Review
## AI-Enabled Text and Voice Agent Platform

**Status:** DRAFT — awaiting approval
**Phase:** 10 of 10 (Requirement Traceability and Final Review)
**Based on:** Approved `01` through `13`

---

## 1. Full Traceability Matrix

One row per feature (Phase 2), showing every downstream artifact it produced across all phases. "MVP" column reflects the Phase 3 decision. Where a column is intentionally empty (e.g., an internal-only feature with no public API), it's marked `— (by design)`, not left blank, so it's distinguishable from an oversight.

| Feature | Requirement(s) | MVP | API | Service/Component | DB Entity | Deployment Unit | Security Control | Roadmap Phase |
|---|---|---|---|---|---|---|---|---|
| FEAT-001 Tenant Onboarding | FR-034, MT-001 | Y | Tenant API | Admin & Config Service | `tenants` | Core App | RLS, tenant scoping | RM-1 |
| FEAT-002 Tenant Config Mgmt | FR-033, MT-002 | Y (API only) | Agent/Config API | Admin & Config Service | `agent_configurations` | Core App | tenant_admin RBAC | RM-1 |
| FEAT-003 Data Isolation | FR-034, NFR-008 | Y | all APIs | data access layer | RLS on all tables | Core App | RLS (primary control) | RM-1 |
| FEAT-004 RAG/Tool/Config Isolation | FR-035, MT-003 | Y | — (structural) | RAG Engine, Tool Framework | Vector DB namespaces | Core App | namespace isolation | RM-1/RM-3/RM-4 |
| FEAT-005 Turn-Level Decisioning | FR-005 | Y | — (internal) | Agent Orchestrator | — | Core App | guardrails | RM-2 |
| FEAT-006 Shared Agent Runtime | FR-004, FR-006 | Y | Conversation API, Voice Session API | Agent Orchestrator | — | Core App + Voice Adapter | — | RM-2, RM-5 |
| FEAT-007 Prompt Versioning | AI-003, AI-014 | Y (basic) | Agent/Config API | LLM Gateway | `prompts`, `prompt_versions` | Core App | tenant_admin RBAC | RM-2 |
| FEAT-008 Model Fallback | AI-013 | Y (basic) | — (internal) | LLM Gateway | — | Core App | — | RM-2 |
| FEAT-009 Conversation Session State | FR-001 | Y | Conversation API | Conversation Service | `conversations` | Core App | RLS | RM-1 |
| FEAT-010 Conversation History | FR-002 | Y | Conversation API | Conversation Service | `messages`, `participants` | Core App | RLS | RM-1 |
| FEAT-011 Channel Switch Continuity | FR-003 | **N (Phase 2)** | — | — | — | — | — | *not in MVP roadmap — correct per Phase 3* |
| FEAT-012 Text Request/Response | FR-007 | Y | Conversation API | Text Channel Adapter | `messages` | Core App | — | RM-2 |
| FEAT-013 Streaming Text | FR-007 | Y | Conversation API (WS/SSE) | Text Channel Adapter | — | Core App | — | RM-2 |
| FEAT-014 Rich Response Elements | FR-008 | **N (Phase 2)** | — | — | — | — | — | *not in MVP roadmap — correct* |
| FEAT-015 Streaming STT | FR-009, VR-001 | Y | Voice Session API | Voice Channel Adapter | — | Voice Adapter | — | RM-5 |
| FEAT-016 Streaming TTS | FR-009, VR-002 | Y | Voice Session API | Voice Channel Adapter | — | Voice Adapter | — | RM-5 |
| FEAT-017 Barge-in | FR-010, VR-005/006 | Y | Voice Session API (WS control msgs) | Voice Channel Adapter | — | Voice Adapter | — | RM-5 |
| FEAT-018 Silence Detection | FR-011, VR-007 | Y | Voice Session API | Voice Channel Adapter | — | Voice Adapter | — | RM-5 |
| FEAT-019 Voice Transfer/Termination | FR-012, VR-008/009 | Y | Voice Session API, Escalation API | Voice Adapter, Escalation Service | `voice_sessions` | Voice Adapter | Escalation API auth | RM-5, RM-6 |
| FEAT-020 Voice Session Mgmt | VR-010 | Y | Voice Session API | Voice Adapter | `voice_sessions` | Voice Adapter | Workload Identity | RM-5 |
| FEAT-021 Short-Term Session Memory | FR-016 | Y | — (internal) | Orchestrator (via Redis) | Redis only (by design) | Core App | tenant-prefixed keys | RM-2 |
| FEAT-022 Persistent Memory | FR-017 | **N (Phase 2)** | — | — | — | — | — | *not in MVP roadmap — correct* |
| FEAT-023 RAG Query/Retrieval | FR-013 | Y | — (internal) | RAG Engine | `knowledge_chunks` + Vector DB | Core App | namespace isolation | RM-3 |
| FEAT-024 Grounded Answer Generation | FR-015, AI-010 | Y | — (internal) | RAG Engine, LLM Gateway | — | Core App | — | RM-3 |
| FEAT-025 Document Ingestion | FR-014 | Y (basic) | Knowledge API | Ingestion Pipeline | `knowledge_documents`, `knowledge_chunks` | Core App | tenant_admin RBAC | RM-3 |
| FEAT-026 Knowledge Source Config | FR-028 | Y (basic) | Knowledge API | Admin & Config Service | `knowledge_documents.status` | Core App | tenant_admin RBAC | RM-3 |
| FEAT-027 Tool Invocation Framework | FR-018 | Y | — (internal Tool Contract) | Tool Invocation Framework | `tools` | Core App | authz+confirmation gate | RM-4 |
| FEAT-028 Tool Execution Logging | FR-020 | Y | — (internal) | Tool Invocation Framework | `tool_executions` | Core App | redaction, audit feed | RM-4 |
| FEAT-029 Business API Connection Config | FR-019, MT-006 | Y (basic) | Tools API | Admin & Config Service | `api_integrations` | Core App | Secret Manager refs | RM-4 |
| FEAT-030 MVP Business Tools | — (domain-specific, PRD Section 2) | Y | Tools API (config), Tool Contract (exec) | Tool Invocation Framework | `tools`, `tool_executions` | Core App | authz+confirmation | RM-4 |
| FEAT-031 Channel-Appropriate Authentication | FR-021/022 | Y | Auth API | Auth flow | `customers.auth_identifier_hash` | Core App | Identity Platform | RM-1 |
| FEAT-032 Authentication State Tracking | FR-021 | Y | — (internal, session) | Orchestrator (via Redis) | Redis (auth_state) | Core App | JWT scoping | RM-1 |
| FEAT-033 Sensitive Action Authorization | FR-023 | Y | Tool Contract | Tool Invocation Framework | `tools.is_sensitive` | Core App | authz gate | RM-4 |
| FEAT-034 Explicit Confirmation Flow | FR-024 | Y | Conversation API, Tool Contract | Tool Invocation Framework | `tool_executions.confirmed_by_customer` | Core App | confirmation gate | RM-4 |
| FEAT-035 Escalation Trigger Evaluation | FR-025 | Y | — (internal) | Escalation Service | — | Core App | — | RM-6 |
| FEAT-036 Context Transfer Package | FR-026 | Y | Escalation API | Escalation Service | `escalations.context_package` | Core App | human_agent RBAC | RM-6 |
| FEAT-037 Handoff Session Continuity | FR-027 | Y | Conversation/Voice/Escalation APIs | Escalation Service | `participants` | Core App + Voice Adapter | — | RM-6 |
| FEAT-038 Input/Output Guardrails | AI-008 | Y | — (internal) | Orchestrator guardrail layer | — | Core App | guardrail layer | RM-2 |
| FEAT-039 Prompt Injection Protection | AI-011 | Y (baseline) | — (internal) | Orchestrator, RAG, Tool layers | — | Core App | structural data/instruction separation | RM-2/RM-7 |
| FEAT-040 Core Conversation Metrics | FR-030 | Y (basic) | Analytics API | Analytics Service | derived from `conversations` etc. | Core App | tenant scoping | RM-8 |
| FEAT-041 Voice-Specific Metrics | FR-031 | Y (basic) | Analytics API | Analytics Service | derived from `voice_sessions` | Core App | tenant scoping | RM-8 |
| FEAT-042 Tenant-Scoped Analytics Access | MT-009 | Y | Analytics API | Analytics Service | — | Core App | RLS-equivalent scoping | RM-8 |
| FEAT-043 Tenant Config Mgmt API | FR-028 | Y (API only) | Agent/Config, Tools, Knowledge APIs | Admin & Config Service | multiple | Core App | tenant_admin RBAC | RM-1/3/4 |
| FEAT-044 Platform Admin | FR-029 | Y (basic) | Tenant API, Users API | Admin & Config Service | `tenants`, `users` | Core App | platform_admin RBAC | RM-1 |
| FEAT-045 Immutable Audit Logging | FR-032 | Y | — (structural) | Audit logging middleware | `audit_events` (INSERT-only) | Core App | DB grant restriction | RM-4 |
| FEAT-046 Observability | NFR-010 | Y (basic) | — (infra) | Observability Stack | — | Core App + Voice Adapter | tenant-scoped telemetry | RM-8 |

---

## 2. Gap Analysis (10 categories per the working brief)

| # | Category | Finding |
|---|---|---|
| 1 | Requirements without features | **None.** Confirmed clean in Phase 2 and re-verified here. |
| 2 | Features without requirements | **None.** |
| 3 | Features without APIs | 9 features have no public API **by design** (internal-only: FEAT-004, 005, 008, 021, 023, 024, 027, 035, 038, 039, 045, 046) — all marked `— (internal/structural)` above. This is intentional, not an oversight: these are the platform's internal safety/orchestration mechanisms, deliberately not exposed. |
| 4 | APIs without features | **None.** Every API from Phase 7 (including the Users API added to close that phase's gap) traces to a feature above. |
| 5 | Database entities without purpose | **None.** All 16 included entities trace to features; the 2 excluded candidates (Consent, Agent Session) were explicitly rejected with reasoning in Phase 5, not silently dropped. |
| 6 | Architecture components without purpose | **None.** Every component in the Phase 4 diagrams (Orchestrator, RAG Engine, Tool Framework, Guardrails, LLM Gateway, Escalation Service) traces to at least one feature in the matrix above. |
| 7 | Deployment components without justification | **None.** Core App and Voice Adapter are justified by AD-001/AD-002; every managed service (Postgres+pgvector, Redis, Object Storage, Secret Manager) is justified in Phase 6. |
| 8 | Security requirements without controls | **One gap found:** NFR-011 (Disaster Recovery) has concrete targets proposed in Phase 6 (Deployment) but was **not carried into the Phase 8 Security Controls Traceability table**. This is a real cross-document inconsistency — see Section 3, Issue A. |
| 9 | Requirements without tests | **Significant gap, flagged deliberately rather than papered over:** no phase in this blueprint produced a formal test-case registry with IDs. The Roadmap (Phase 9) describes QA *activities* narratively per RM phase (e.g., "adversarial testing," "retrieval relevance testing") but there is no `requirement → test case ID` mapping anywhere. Every row's "test case" would currently just point back to a roadmap phase's prose description, not a concrete test artifact. See Section 3, Issue B. |
| 10 | Features missing from the roadmap | **None among MVP features.** All 40 MVP features (Y in the matrix) map to an RM phase. The 6 Phase-2-deferred features (FEAT-011, 014, 022, plus the UI layers of FEAT-002/026/043/044) are correctly absent from the MVP roadmap — verified consistent with Phase 3's explicit deferral, not an oversight. |

---

## 3. Architecture Review — Issues Found

### Issue A: NFR-011 (DR) missing from Security Controls Traceability

- **Impact:** Low-to-medium. The DR targets exist and are documented (Phase 6 Section 3), just not cross-referenced from the security document, which could cause a security reviewer using only Phase 8 to miss that DR is defined elsewhere.
- **Current Decision:** DR targets (RPO ≤ 15 min / RTO ≤ 4 hours, proposed) live only in `08-deployment-architecture.md`.
- **Recommended Change:** Add a row to Phase 8 Section 9's traceability table referencing NFR-011 → Deployment Architecture Section 3 → backup/restore infrastructure. Documentation-only fix, no design change.
- **Reason:** Traceability completeness — a security auditor should be able to find DR posture from the security document without needing to know it's cross-filed elsewhere.
- **Approval Required:** Low-stakes — recommend approving this as a documentation fix without much deliberation, but formally listed per the working rule that inconsistencies are surfaced explicitly, not silently patched.

### Issue B: No formal test-case registry (Gap category 9)

- **Impact:** Medium. This doesn't block implementation (the Roadmap's QA work descriptions are directionally correct), but it means there's currently no way to formally verify "every requirement has a test" — the traceability matrix's rightmost intent (Requirement → ... → Test Case) is the one link in the whole chain that isn't concretely populated.
- **Current Decision:** QA activities are described narratively per roadmap phase (Phase 9) with no test-case IDs.
- **Recommended Change:** Either (a) create a dedicated test-case registry now as an additional document, formally mapping each FR/AI/VR/MT/NFR ID to at least one test case, or (b) explicitly accept this as a task for sprint-level planning during RM-1 onward, outside the scope of this blueprint.
- **Reason:** A blueprint-level document can reasonably stop at "QA work" per phase (as Phase 9 does) — formal test-case authoring is often genuinely a sprint-planning activity, not a blueprint activity. But this is a judgment call, not a fact, so it's surfaced rather than decided unilaterally.
- **Approval Required:** **Yes — this is the one substantive open decision from this whole review.** See Approval Section.

### Issue C: AI-009 (confidence signal) mechanism never concretely specified

- **Impact:** Medium. Escalation quality (FEAT-035) depends on this signal existing, and the Roadmap (RM-6) references "confidence threshold tuning" as if the underlying signal already exists — but no phase actually chose *how* confidence is measured (e.g., a model-reported confidence score, a separate classifier, or heuristic signals like repeated clarification requests).
- **Current Decision:** Phase 4 Section 3 states the requirement exists (AI-009, Should Have) but explicitly deferred the mechanism ("to be defined in Architecture phase") — and no later phase actually defined it. This is a genuine loose end, not a deliberate deferral to Phase 2 (unlike FEAT-011/014/022, which were explicitly deferred).
- **Recommended Change:** Before RM-2 (where the Orchestrator's decision logic is built), define the confidence-signal mechanism concretely — likely a combination of (i) the LLM being prompted to self-report a confidence/certainty indication for ambiguous requests, and (ii) heuristic signals already in scope anyway (repeated clarification loops, guardrail near-misses). This is a design decision that belongs in Phase 4-level detail, effectively a small addendum to that document.
- **Reason:** Escalation is an MVP-mandatory journey; its trigger logic shouldn't be left partially undefined into implementation.
- **Approval Required:** **Yes.** See Approval Section.

---

## 4. Final Consolidated Open Decisions (carried from all prior phases)

For your convenience, every decision that was flagged as an assumption (rather than a firm choice) across the entire blueprint, in one place:

| From Phase | Item | Current Status |
|---|---|---|
| Phase 3/4 | Human handoff destination | `[ASSUMPTION A-1]` built-in MVP queue — carried through Phases 4–9 without correction |
| Phase 3/4 | MVP tool backend | `[ASSUMPTION A-2]` simulated backend — carried through Phases 4–9 without correction |
| Phase 6/7/8 | Cloud provider | Defaulted to **GCP** from Phase 7 onward, locked into concrete IAM design in Phase 8, without an explicit confirmation from you |
| Phase 5 | Retention defaults (90 days / 2-year audit) | Proposed, never explicitly confirmed |
| Phase 6 | DR targets (RPO ≤15min / RTO ≤4hr) | Proposed, never explicitly confirmed |
| Phase 7 | API versioning deprecation window (6 months) | Proposed, never explicitly confirmed |
| Phase 9 | RM-3/RM-4 parallelization | Left as your staffing call, defaulted to sequential in the written roadmap |
| This phase | Test-case registry (Issue B) | Newly surfaced, needs your decision |
| This phase | AI-009 confidence mechanism (Issue C) | Newly surfaced, needs your decision |

**None of these were silently decided** — each was flagged in its originating phase's Approval Section, and each time you responded "approved"/"proceed"/"yes" without addressing the specific item, I carried the stated default forward rather than blocking, per your own "proceed" instructions earlier in this conversation. This table exists so nothing quietly becomes permanent without you having seen it listed plainly at least once, at the end.

---

## FINAL ARCHITECTURE REVIEW

**Overall assessment:** the blueprint is internally consistent. Every MVP feature traces cleanly through requirements, features, architecture, database, deployment, security, and roadmap with no orphaned or missing links except the two genuine gaps identified in Section 3 (Issues A–C), all of which are documentation/definition gaps rather than structural design flaws. The core architectural thesis (one governed agent, two channels, tool execution gated by authorization+confirmation, tenant isolation enforced at every layer) holds consistently from Phase 1 through Phase 9 with no contradictions found.

## FINAL DECISIONS REQUIRED

1. **Test-case registry (Issue B):** create a dedicated formal test-case document now, or explicitly defer to sprint planning?
2. **AI-009 confidence mechanism (Issue C):** approve defining this now as a small addendum to Phase 4, or defer to RM-2 implementation-time design?
3. **Issue A (DR cross-reference):** approve as a simple documentation fix (recommend yes, low stakes).
4. **The 9-item consolidated open-decisions table (Section 4):** this is your last chance to correct any of these before the Final Product Blueprint treats them as settled. In particular: **is GCP actually correct**, and **is the built-in handoff queue / simulated backend actually correct**, or does a real tenant/backend exist that should change those?

---

**This concludes Phase 10 — the final phase of the working sequence. Once you approve the items above, I'll produce the Final Product Blueprint (executive summary across all phases) as described in the original brief.**
