# 10 — Security Architecture
## AI-Enabled Text and Voice Agent Platform

**Status:** DRAFT — awaiting approval
**Phase:** 8 of 10 (Security Architecture)
**Based on:** Approved `01` through `09`

**Carried-forward decisions now locked for this phase (flagged again in Approval Section):**
- **Cloud provider: GCP** (unresolved through two prior phases; locking in now since Security Architecture genuinely cannot proceed without a concrete IAM model. **Change this and Section 3/9 below need rework.**)
- **Cross-tenant access masking (Phase 7 open item):** resolved below as `404` (mask tenant existence) — see Section 2.

---

## 1. Identity

### Authentication
- **Customers:** channel-appropriate (FR-022) — OTP via SMS/voice prompt for MVP (per Phase 7's `/v1/auth/initiate`/`verify`). No password-based customer authentication in MVP.
- **Staff (tenant_admin, human_agent, supervisor, platform_admin):** federated identity via **Google Cloud Identity Platform / Workforce Identity Federation** (GCP-native), supporting SSO where a tenant's organization already has an identity provider — avoids the platform owning staff password storage at all. Local password fallback only if a tenant has no IdP (lower priority, Phase 2).
- **Service-to-service:** GCP **Workload Identity** for platform-internal calls between the Core Application and Voice Adapter (no long-lived static API keys between the platform's own components); external partner integrations (if any, future) use API keys issued and rotated via Secret Manager.

### Authorization / RBAC
| Role | Scope | Can Do |
|---|---|---|
| `customer` | Own conversation/session only | Converse, trigger tools within their own authenticated context |
| `human_agent` | Own tenant, assigned escalations | View/continue escalated conversations, resolve escalations |
| `supervisor` | Own tenant | Above, plus view all tenant conversations/analytics, reassign escalations |
| `tenant_admin` | Own tenant | Configure tools, knowledge, prompts, agent config, manage staff users |
| `platform_admin` | All tenants (operational only) | Onboard tenants, view platform health/operational metrics — **never** business/conversation content across tenants without an explicit, audited break-glass process |

**Enforcement points:** every API request (Phase 7) carries a JWT with `role` and `tenant_id` claims; the API layer checks both before reaching application logic; the database layer independently re-enforces via PostgreSQL Row-Level Security (Phase 5) as defense-in-depth — **two independent enforcement layers, not one**, so a bug in either doesn't alone cause a tenant-isolation breach.

### Tenant Isolation
Enforced at every layer named in the PRD (NFR-008), concretely:
- **API layer:** `tenant_id` claim checked against path/body `tenant_id` on every request.
- **Application layer:** the Core Application never issues a query without an active tenant context.
- **Database layer:** PostgreSQL RLS policies (Phase 5) — the actual last line of defense.
- **Vector DB layer:** tenant-namespaced collections (AD-005) — a retrieval call is structurally incapable of crossing namespaces.
- **Cache layer:** Redis keys are tenant-prefixed (`session:{tenant_id}:{conversation_id}`).
- **Object storage layer:** tenant-prefixed paths (`tenants/{tenant_id}/...`) with bucket-level IAM conditions restricting cross-prefix access where the platform's own service accounts are scoped per-function.

---

## 2. API Security

- **JWT:** short-lived (proposed: 15 min access token / longer-lived refresh token for staff; customer session tokens scoped to conversation lifetime plus a grace period) — specific TTLs are a tuning decision for implementation, not fixed here.
- **API keys:** used only for service-to-service and any future partner integrations — never issued to end customers, never used for staff authentication.
- **Rate limiting:** per Phase 7 Section 1, additionally hardened specifically on `/v1/auth/*` endpoints (tighter, per-identifier limits) to prevent OTP brute-forcing — this is a security control, not just a fairness control, on those specific endpoints.
- **Input validation:** schema validation on every request body (Phase 7 groundwork) plus explicit allow-listing (not block-listing) for any field that flows into a downstream tool call or RAG query, to reduce injection surface.
- **Cross-tenant masking (resolves Phase 7 open item):** cross-tenant access attempts return **`404 Not Found`**, not `403` — chosen to avoid confirming that a given `tenant_id` exists at all to an unauthorized caller. Trade-off accepted: legitimate callers with a typo'd tenant ID get a slightly less informative error; this is judged the right side of the trade-off for a multi-tenant B2B2C platform. **Flagged for your confirmation, since Phase 7 explicitly left this open.**

---

## 3. Service Security

- **Service-to-service authentication:** GCP Workload Identity (no shared static secrets between the platform's own internal services).
- **Secrets:** all credentials (business API secrets referenced in `api_integrations.secret_ref`, LLM/STT/TTS provider keys, database credentials) live in **Secret Manager**, injected at container startup, never in source control, never in application logs (log scrubbing enforced — see Section 4).
- **Certificates:** TLS termination at the load balancer/API Gateway (Phase 6); internal service-to-service traffic within the VPC uses GCP-managed internal TLS; no plaintext internal traffic.

---

## 4. Data Security

- **Encryption in transit:** TLS 1.2+ everywhere — customer↔platform, platform↔LLM/STT/TTS providers, platform↔tenant business APIs, platform↔telephony provider, and internal service-to-service.
- **Encryption at rest:** default cloud-managed encryption on Cloud SQL (PostgreSQL), Memorystore is transient-only (Phase 5 — nothing durable there to protect long-term, but encryption at rest still applies as a platform default), Cloud Storage, and the Secret Manager itself.
- **PII:** minimized by design — `customers` table (Phase 5) intentionally stores only a hashed auth identifier and the tenant's own external reference, not a full profile; conversation transcripts may contain PII incidentally (customers stating their own details) and are governed by the retention policy (Phase 5 Section 6), not treated as immune from it.
- **Data masking:** tool execution logs (`tool_executions.input_payload`/`output_payload`) have credential/secret fields redacted before storage (Phase 5 note, reaffirmed here as a security control, not just a data-hygiene one); audit event `details` follow the same redaction rule.
- **Retention:** per Phase 5 Section 6 — flagged there for approval, reaffirmed here as a security-relevant control (shorter retention = smaller breach blast radius).

---

## 5. AI Security

This section is where the platform's specific risk profile (an LLM-driven agent with tool access) most differs from a conventional web application's security model.

| Threat | Control |
|---|---|
| **Prompt injection** (malicious instructions embedded in customer input, RAG-retrieved documents, or tool/business-API responses) | Retrieved RAG content and tool results are passed to the LLM as clearly-delimited **data**, never concatenated as if they were system instructions (structural mitigation, not just a prompt-wording mitigation); the orchestrator's control-loop design (AD-003, Phase 4) means even a successfully-injected instruction cannot cause an out-of-registry tool call — the tool registry is the enforcement boundary, not the LLM's good behavior |
| **Jailbreak** (attempts to make the agent ignore its policy/guardrails) | Input/output guardrails (FEAT-038) run outside the LLM call itself, as an independent check — so a successful jailbreak of the LLM's own instruction-following doesn't bypass guardrails entirely; escalation is the designed fallback when the agent can't proceed confidently |
| **RAG poisoning** (a malicious or compromised document injected into the knowledge base to manipulate answers) | Only `tenant_admin`-role uploads are accepted into `knowledge_documents` (Phase 7); ingestion pipeline should scan for known injection patterns before chunking (Phase 2 hardening item, per Phase 3's MVP note that only baseline controls ship in MVP); every grounded answer is traceable to specific chunks (Phase 4 Section 6), enabling after-the-fact audit if a bad answer is reported |
| **Data leakage** (agent exposing another tenant's or another customer's data) | Tenant isolation (Section 1) makes cross-tenant leakage structurally difficult; **within** a tenant, the agent only has access to the current conversation's context and the current authenticated customer's tool results — no cross-customer memory access exists in MVP (FEAT-022 persistent memory, which would expand this surface, is explicitly deferred) |
| **Tool abuse** (agent invoking tools outside intended use, or an attacker manipulating conversation to trigger unintended tool calls) | Tool registry sensitivity classification + mandatory authorization/confirmation gate (Phase 4 Section 7, Phase 7 Section 10) is the primary control — no tool executes without passing through this framework regardless of how the LLM was steered |
| **Model manipulation** (attempts to extract system prompts, other tenants' configuration, or manipulate model behavior via crafted input) | Output guardrails specifically screen for system-prompt/config leakage patterns; prompts themselves (Phase 5 `prompts`/`prompt_versions`) are treated as sensitive configuration, not customer-visible content |

**Threat model note:** the single highest-leverage control across this entire table is the same one repeated from Phase 4 (AD-003) and Phase 7 (Section 10) — **the agent can suggest, but only the governed Tool Invocation Framework can act.** Every AI-security control above is ultimately backstopping that one architectural decision, not replacing it.

---

## 6. Transaction Security

- **Sensitive action confirmation:** enforced at the Tool Contract layer (Phase 7 Section 10) — a sensitive tool cannot execute without an explicit `confirmed: true` parameter following a `confirmation_required` denial, which itself requires prior successful authentication (Section 1).
- **Authorization:** the sensitivity check (`tools.is_sensitive`) plus authentication state check happens **inside** the Tool Invocation Framework, not in the orchestrator/LLM layer — meaning it cannot be bypassed by prompt manipulation (ties directly to the AI Security table above).
- **Audit:** every sensitive action produces an `audit_events` row (Phase 5) that is structurally immutable (INSERT-only DB grant) — this is what makes "we can always answer what happened and why" (PRD Objective) actually true rather than aspirational.

---

## 7. Voice Security

- **Voice session authentication:** the Voice Session API (Phase 7 Section 5) is service-to-service (Voice Adapter/telephony provider ↔ Core Application) — the *caller's* identity/authentication happens inside the conversation itself (Section 1's customer auth flow), not at the transport/session level. This means a compromised telephony session alone cannot impersonate an authenticated customer without also passing the same OTP/verification flow a text customer would.
- **Session hijacking:** `voice_sessions.provider_session_ref` uniqueness (Phase 5) plus the WebSocket stream being scoped to a single `voice_session_id` prevents a second party from attaching to an in-progress call's media stream; the stream URL (Phase 7) is itself a short-lived, single-use credential.
- **Caller identity:** verified caller ID (if the telephony provider supports it) is treated as a **hint**, not proof of identity — actual sensitive-action authorization still requires the same OTP/verification flow as any other channel (this directly answers PRD Open Question 4 in the conservative direction — caller ID alone is not sufficient for sensitive actions).
- **Call transfer security:** the warm transfer to the human queue (Phase 4 Section 8) carries the context package over the internal, authenticated Escalation API (Phase 7 Section 9) — never over the voice/telephony channel itself, so the transfer mechanism can't be spoofed by manipulating call audio.

---

## 8. Threat Model & Trust Boundaries

```mermaid
flowchart TB
    subgraph Untrusted["Untrusted Zone"]
        CUST((Customer))
        DOC[Uploaded Knowledge Document<br/>*trusted uploader, untrusted content*]
    end

    subgraph DMZ["Trust Boundary 1: Edge"]
        WAF[WAF / API Gateway]
    end

    subgraph AppTrust["Trust Boundary 2: Application"]
        CORE[Core Application]
        VOICE[Voice Adapter]
        ORCH[Orchestrator + Guardrails]
    end

    subgraph ToolTrust["Trust Boundary 3: Tool Execution<br/>(highest-privilege zone)"]
        TOOLFW[Tool Invocation Framework]
    end

    subgraph DataTrust["Trust Boundary 4: Data"]
        PG[(PostgreSQL + RLS)]
        VEC[(Vector DB - namespaced)]
    end

    subgraph ExternalTrust["Trust Boundary 5: External Systems"]
        LLM[LLM Provider]
        BAPI[Business API]
        TELCO[Telephony Provider]
    end

    CUST -->|1: least trusted input| WAF
    DOC -->|content is data, not instructions| WAF
    WAF --> CORE
    WAF --> VOICE
    CORE --> ORCH
    VOICE --> ORCH
    ORCH -->|2: guardrailed| LLM
    ORCH -->|3: only via governed contract| TOOLFW
    TOOLFW -->|4: authorized+confirmed only| BAPI
    CORE --> PG
    ORCH --> VEC
    VOICE <--> TELCO
```

**Key boundary:** Trust Boundary 3 (Tool Execution) is deliberately drawn as the **highest-privilege, most tightly controlled zone** — everything crossing into it from the Orchestrator (Trust Boundary 2) must pass the authentication + authorization + confirmation gate, regardless of how convincingly the LLM was steered to request it. This is the same principle reasserted at every layer of this document because it's the platform's single most important security property.

---

## 9. Security Controls Traceability

| Requirement | API | Service | Database | Infrastructure |
|---|---|---|---|---|
| FR-021/022 Authentication | `/v1/auth/*` | Auth flow | `customers.auth_identifier_hash` | Identity Platform / Workforce Identity Federation |
| FR-023/024 Authorization + Confirmation | Tool Contract (internal) | Tool Invocation Framework | `tools.is_sensitive`, `tool_executions.confirmed_by_customer` | — |
| FR-034/035 Multi-tenant isolation | All APIs (tenant_id claim check) | RLS-aware data access layer | PostgreSQL RLS, Vector DB namespaces | Redis key prefixing, GCS path prefixing + IAM conditions |
| FR-032 Audit | Escalation/Tool APIs (indirectly) | Audit logging middleware | `audit_events` (INSERT-only) | Cloud Logging (secondary, non-authoritative copy) |
| AI-011 Prompt injection protection | Conversation/Voice APIs (input validation) | Orchestrator guardrail layer | — | — |
| NFR-006/007 Security/Privacy | All APIs (TLS) | All services | Encryption at rest (Cloud SQL, GCS) | Secret Manager, TLS everywhere |
| VR-... Voice security | Voice Session API | Voice Adapter | `voice_sessions` | Workload Identity for Adapter↔Core |

---

## Approval Section

### SECURITY ARCHITECTURE DECISIONS REQUIRING YOUR APPROVAL

1. **Cloud provider locked to GCP** — this is now baked into concrete IAM references (Identity Platform, Workload Identity, Secret Manager). If AWS is actually preferred, this section needs rework before proceeding further (equivalent: Cognito/IAM Roles/Secrets Manager).
2. **404 masking for cross-tenant access** (Section 2) — confirm this resolves the Phase 7 open item as proposed.
3. **Verified caller ID as a hint only, never sufficient for sensitive actions** (Section 7) — confirm this conservative stance, since it means even a verified/trusted caller must still complete OTP-style verification for anything sensitive, which is a real UX cost worth consciously accepting.
4. **Break-glass process for platform_admin cross-tenant access** (Section 1) is named but not designed in this document — confirm it should be specified in a later phase (Roadmap/NFR) rather than blocking this phase.
5. **RAG-poisoning injection-pattern scanning** is noted as a Phase 2 hardening item, not MVP — confirm this is acceptable risk for MVP given only `tenant_admin`-uploaded documents are accepted (i.e., the attacker would need a compromised or malicious tenant admin, not an arbitrary outsider).

---

**This concludes Phase 8. Please review, request changes, or approve to proceed to Phase 9: Implementation Roadmap.**
