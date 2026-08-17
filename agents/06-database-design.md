# 05 — Database Design
## AI-Enabled Text and Voice Agent Platform

**Status:** DRAFT — awaiting approval
**Phase:** 5 of 10 (Database Design)
**Based on:** Approved `01-product-requirements.md` through `04-system-architecture.md`

---

## 1. Entity Evaluation (candidate list from working brief)

| Candidate Entity | Include? | Reasoning |
|---|---|---|
| Tenant | **Yes** | Foundational — every other table scopes to it. |
| User | **Yes** | Needed for tenant admins, platform admins, human agents (not end customers). |
| Customer | **Yes, minimal** | Only auth/session-linkage fields — full customer profile stays in the tenant's own system of record per PRD Constraint; storing more here would duplicate and drift from the tenant's actual data. |
| Conversation | **Yes** | Core durable record (AD-004: Postgres = durable record, Redis = live session state). |
| Participant | **Yes** | Needed to represent customer/AI/human-agent participation, especially across handoff. |
| Message | **Yes** | Core turn-by-turn record. |
| Voice Session | **Yes** | Distinct real-time/telephony metadata, per Phase 4 Section 5. |
| Agent Session | **No** | Would duplicate Conversation (durable) + Redis (live state) per AD-004 — including it as a third store invites drift. Explicitly rejected here rather than silently omitted. |
| Tool | **Yes** | Tenant-scoped registry with sensitivity classification (Phase 4 Section 7). |
| Tool Execution | **Yes** | Required for analytics + audit. |
| Knowledge Document | **Yes** | Document-level metadata; raw file in Object Storage. |
| Knowledge Chunk | **Yes, metadata only** | Chunk-level metadata + pointer into the Vector DB; embeddings themselves are not relational data. |
| Prompt / Prompt Version | **Yes** | FEAT-007 requires versioning. |
| Agent Configuration | **Yes** | Tenant policy/settings, versioned (FEAT-002). |
| Escalation | **Yes** | Required for the built-in MVP handoff queue (AD-006). |
| Audit Event | **Yes** | Explicit MVP requirement (FEAT-045), append-only. |
| API Integration | **Yes** | Tenant business API connection metadata (secrets stored elsewhere, only referenced here). |
| Consent | **No — deferred to Phase 2** | Only becomes necessary once persistent customer-level memory (FEAT-022) ships; that feature is explicitly Phase 2 (Phase 3 decision), so building consent tracking now would be scope creep against the MVP-aggressive-scope-control principle. Revisit when FEAT-022 is picked up. |

---

## 2. What Belongs Where

| Store | Contents |
|---|---|
| **PostgreSQL** | All entities in Section 3 below — system of record for tenants, conversations, messages, tools, executions, knowledge metadata, prompts, config, escalations, audit, integrations. |
| **Redis** | Live session state only (intent, collected entities, pending action, auth state for the current session, voice real-time control flags like "TTS currently playing"). Transient by design (AD-004) — TTL'd to session inactivity timeout. Never the source of truth for anything durable. |
| **Vector DB** | Chunk embeddings, tenant-namespaced collections (one namespace per tenant, per AD-005). Each vector carries `chunk_id`/`document_id` metadata that maps back to `knowledge_chunks` in Postgres. |
| **Object Storage** | Raw uploaded knowledge documents; voice call audio recordings **only if a tenant explicitly enables recording retention** (off by default for MVP — privacy-minimizing default, flagged in Section 6). |

---

## 3. Logical Model — Tables

All tables include `tenant_id` (the tenant key) unless explicitly noted as platform-level. All tables use UUID primary keys unless noted.

### `tenants`
| Column | Type | Notes |
|---|---|---|
| tenant_id | UUID | PK |
| name | text | |
| status | enum(active, suspended) | |
| created_at | timestamptz | |
| updated_at | timestamptz | |

*Retention:* indefinite, until tenant is explicitly offboarded (offboarding process = Phase 2/operational concern, not modeled here).

### `users` *(admin/platform/human-agent users — not end customers)*
| Column | Type | Notes |
|---|---|---|
| user_id | UUID | PK |
| tenant_id | UUID, nullable | FK → tenants; **null for platform admins** (not tenant-scoped) |
| email | text | |
| role | enum(platform_admin, tenant_admin, human_agent, supervisor) | |
| status | enum(active, disabled) | |
| created_at | timestamptz | |

*Constraints:* `unique(tenant_id, email)`. *Index:* `tenant_id`. *Tenant key:* `tenant_id` (nullable for platform-level rows only). *Retention:* indefinite while active; disabled on offboarding, not deleted (audit trail integrity).

### `customers` *(minimal — auth/session linkage only, not a CRM profile)*
| Column | Type | Notes |
|---|---|---|
| customer_id | UUID | PK |
| tenant_id | UUID | FK → tenants, not null |
| external_customer_ref | text | the tenant's own subscriber/customer ID — this platform does not generate customer identity, it references the tenant's |
| auth_identifier_hash | text | hashed/masked identifier used for authentication matching (e.g., hashed phone number) — never raw PII in plaintext |
| created_at | timestamptz | |
| last_seen_at | timestamptz | |

*Constraints:* `unique(tenant_id, external_customer_ref)`. *Index:* `tenant_id`. *Tenant key:* `tenant_id`. *Retention:* tied to tenant retention policy (Section 6) — this is the table most directly touched by data-minimization concerns, hence deliberately thin.

### `conversations`
| Column | Type | Notes |
|---|---|---|
| conversation_id | UUID | PK |
| tenant_id | UUID | FK → tenants, not null |
| customer_id | UUID, nullable | FK → customers; nullable because a conversation can begin before authentication completes |
| channel | enum(text, voice) | |
| status | enum(active, escalated, completed, abandoned) | |
| started_at | timestamptz | |
| ended_at | timestamptz, nullable | |
| primary_intent | text, nullable | set once resolved/summarized, used by analytics |

*Indexes:* `(tenant_id, customer_id)`, `(tenant_id, status)`. *Tenant key:* `tenant_id`. *Retention:* tenant-configurable via `agent_configurations` policy (default proposed: 90 days for full transcript access, summarized/aggregated data retained longer for analytics — see Section 6).

### `participants`
| Column | Type | Notes |
|---|---|---|
| participant_id | UUID | PK |
| conversation_id | UUID | FK → conversations, not null |
| participant_type | enum(customer, ai_agent, human_agent) | |
| user_id | UUID, nullable | FK → users; set only when participant_type = human_agent |
| joined_at | timestamptz | |
| left_at | timestamptz, nullable | |

*Index:* `conversation_id`. *Tenant key:* inherited via `conversation_id` (no denormalized tenant_id needed here — always joined through conversations). *Retention:* matches parent conversation.

### `messages`
| Column | Type | Notes |
|---|---|---|
| message_id | UUID | PK |
| conversation_id | UUID | FK → conversations, not null |
| tenant_id | UUID | denormalized for isolation-safe direct queries, not null |
| participant_id | UUID, nullable | FK → participants |
| sender_type | enum(customer, ai_agent, human_agent, system) | |
| content | text | |
| content_type | enum(text, voice_transcript, system_note) | |
| sequence_no | integer | ordering within the conversation |
| created_at | timestamptz | |

*Indexes:* `(conversation_id, sequence_no)`, `(tenant_id, created_at)`. *Tenant key:* `tenant_id` (denormalized deliberately — see Section 4). *Retention:* matches parent conversation policy.

### `voice_sessions`
| Column | Type | Notes |
|---|---|---|
| voice_session_id | UUID | PK |
| conversation_id | UUID | FK → conversations, not null, unique (one voice session per voice conversation in MVP) |
| tenant_id | UUID | not null |
| provider_session_ref | text | external telephony/voice provider's call/session ID |
| started_at | timestamptz | |
| ended_at | timestamptz, nullable | |
| termination_reason | enum(customer_hangup, agent_ended, transferred, error) | |
| audio_recording_ref | text, nullable | Object Storage pointer — **only populated if tenant has recording retention enabled** |

*Indexes:* `tenant_id`, `provider_session_ref`. *Tenant key:* `tenant_id`. *Retention:* transcript portion matches conversation policy; audio recording (if any) governed by its own, typically stricter, tenant-configured retention (Section 6).

### `tools`
| Column | Type | Notes |
|---|---|---|
| tool_id | UUID | PK |
| tenant_id | UUID | not null |
| name | text | |
| description | text | |
| is_sensitive | boolean | drives the Authorization/Confirmation path (Phase 4 Section 7) |
| is_enabled | boolean | |
| api_integration_id | UUID, nullable | FK → api_integrations |
| contract_schema | jsonb | input/output schema |
| created_at | timestamptz | |
| updated_at | timestamptz | |

*Constraints:* `unique(tenant_id, name)`. *Index:* `tenant_id`. *Tenant key:* `tenant_id`. *Retention:* indefinite while tenant active.

### `tool_executions`
| Column | Type | Notes |
|---|---|---|
| execution_id | UUID | PK |
| tool_id | UUID | FK → tools, not null |
| conversation_id | UUID | FK → conversations, not null |
| tenant_id | UUID | denormalized, not null |
| input_payload | jsonb | secrets/credentials redacted before storage |
| output_payload | jsonb | |
| status | enum(success, failure, denied) | |
| authorization_required | boolean | |
| confirmed_by_customer | boolean, nullable | |
| latency_ms | integer | |
| executed_at | timestamptz | |

*Indexes:* `conversation_id`, `(tenant_id, executed_at)`, `tool_id`. *Tenant key:* `tenant_id`. *Retention:* longer than conversation retention — this table feeds Audit (Section 6), so it follows audit retention, not conversation retention.

### `knowledge_documents`
| Column | Type | Notes |
|---|---|---|
| document_id | UUID | PK |
| tenant_id | UUID | not null |
| title | text | |
| source_type | enum(upload, url) | |
| object_storage_ref | text | pointer to raw file |
| version | integer | |
| status | enum(active, superseded, deleted) | |
| superseded_by | UUID, nullable | FK → knowledge_documents (self-reference) |
| ingested_at | timestamptz | |

*Index:* `tenant_id`. *Tenant key:* `tenant_id`. *Retention:* active documents indefinite; superseded/deleted documents purged per tenant policy.

### `knowledge_chunks` *(metadata only — vectors live in the Vector DB)*
| Column | Type | Notes |
|---|---|---|
| chunk_id | UUID | PK |
| document_id | UUID | FK → knowledge_documents, not null |
| tenant_id | UUID | denormalized, not null |
| vector_db_ref | text | ID/key of the corresponding vector in the Vector DB |
| chunk_index | integer | position within the document |
| char_count | integer | |
| created_at | timestamptz | |

*Indexes:* `document_id`, `tenant_id`. *Tenant key:* `tenant_id`. *Retention:* matches parent document.

### `prompts`
| Column | Type | Notes |
|---|---|---|
| prompt_id | UUID | PK |
| tenant_id | UUID, nullable | null = platform-level default prompt; set = tenant-specific override |
| name | text | e.g. `orchestrator_system`, `grounding_instructions` |
| purpose | text | |

### `prompt_versions`
| Column | Type | Notes |
|---|---|---|
| version_id | UUID | PK |
| prompt_id | UUID | FK → prompts, not null |
| version_number | integer | |
| content | text | |
| is_active | boolean | |
| created_by | UUID | FK → users |
| created_at | timestamptz | |

*Constraints:* `unique(prompt_id, version_number)`. *Index:* `(prompt_id, is_active)`. *Retention:* all versions retained indefinitely (rollback requires history; this table is small).

### `agent_configurations`
| Column | Type | Notes |
|---|---|---|
| config_id | UUID | PK |
| tenant_id | UUID | not null |
| version_number | integer | |
| policy_settings | jsonb | escalation thresholds, silence timeout, confirmation rules, retention settings, branding |
| is_active | boolean | |
| created_by | UUID | FK → users |
| created_at | timestamptz | |

*Constraints:* `unique(tenant_id, version_number)`. *Index:* `(tenant_id, is_active)`. *Tenant key:* `tenant_id`. *Retention:* all versions retained (config history/audit value).

### `escalations`
| Column | Type | Notes |
|---|---|---|
| escalation_id | UUID | PK |
| conversation_id | UUID | FK → conversations, not null |
| tenant_id | UUID | not null |
| trigger_reason | text | |
| context_package | jsonb | transcript summary, intent, entities, reason — the FEAT-036 payload |
| status | enum(queued, assigned, resolved, abandoned) | |
| assigned_agent_user_id | UUID, nullable | FK → users |
| queued_at | timestamptz | |
| assigned_at | timestamptz, nullable | |
| resolved_at | timestamptz, nullable | |

*Indexes:* `(tenant_id, status)`, `conversation_id`. *Tenant key:* `tenant_id`. *Retention:* matches conversation policy, minimum; may be retained longer for quality-review purposes at tenant discretion.

### `audit_events`
| Column | Type | Notes |
|---|---|---|
| audit_id | bigserial | PK — append-only, sequential |
| tenant_id | UUID | not null |
| event_type | enum(auth, authorization, tool_execution, escalation, config_change, admin_action) | |
| actor_type | enum(customer, ai_agent, human_agent, admin_user, system) | |
| actor_ref | UUID, nullable | user_id or customer_id depending on actor_type |
| conversation_id | UUID, nullable | FK → conversations |
| details | jsonb | |
| occurred_at | timestamptz | |

*Indexes:* `(tenant_id, occurred_at)`, `event_type`. *Tenant key:* `tenant_id`. *Retention:* the longest of any table — compliance-driven (default proposed: 2 years minimum, tenant/regulation-adjustable). **Immutability enforced at the database permission level: the application's runtime role has `INSERT`-only privilege on this table, no `UPDATE`/`DELETE` grant** — this is how FEAT-045 "immutable" is actually guaranteed, not just a convention.

### `api_integrations`
| Column | Type | Notes |
|---|---|---|
| integration_id | UUID | PK |
| tenant_id | UUID | not null |
| name | text | |
| target_type | enum(business_api) | MVP: points at the simulated backend per `[ASSUMPTION A-2]` |
| base_url | text | |
| secret_ref | text | pointer into the Secrets Manager — **never a raw credential value** |
| status | enum(active, disabled) | |
| created_at | timestamptz | |

*Constraints:* `unique(tenant_id, name)`. *Index:* `tenant_id`. *Tenant key:* `tenant_id`. *Retention:* indefinite while tenant active.

---

## 4. Physical Model Notes

- **Tenant isolation enforcement:** every tenant-scoped table carries `tenant_id` directly (denormalized onto `messages`, `tool_executions`, `knowledge_chunks` even though it's derivable via a join) specifically so that **row-level security policies can be applied directly on each table** without relying on join correctness at query time. This is a deliberate belt-and-suspenders choice consistent with Phase 4's "isolation enforced structurally, not just in application code" principle (NFR-008).
- **Row-Level Security (RLS):** PostgreSQL RLS policies should be enabled on every tenant-scoped table, keyed on `tenant_id`, with the application's database role required to set a `current_tenant_id` session variable per request. This is the concrete mechanism behind FEAT-003.
- **Audit immutability:** enforced via table-level `GRANT` restrictions (INSERT-only application role) rather than trigger-based soft-delete prevention, which is simpler to reason about and harder to accidentally bypass.
- **Indexing strategy:** most indexes above are `tenant_id`-first composite indexes, since virtually every query in a multi-tenant system filters by tenant first — this also keeps per-tenant query performance predictable as other tenants' data grows.
- **JSON fields (`jsonb`):** used deliberately only for genuinely variable/schema-light data (tool payloads, config policy settings, audit details) — not as a substitute for proper relational columns on frequently-queried fields like `status` or `tenant_id`.

---

## 5. Mermaid ERD

```mermaid
erDiagram
    TENANTS ||--o{ USERS : "has (nullable for platform admins)"
    TENANTS ||--o{ CUSTOMERS : has
    TENANTS ||--o{ CONVERSATIONS : has
    TENANTS ||--o{ TOOLS : has
    TENANTS ||--o{ KNOWLEDGE_DOCUMENTS : has
    TENANTS ||--o{ PROMPTS : "has (nullable = platform default)"
    TENANTS ||--o{ AGENT_CONFIGURATIONS : has
    TENANTS ||--o{ API_INTEGRATIONS : has
    TENANTS ||--o{ AUDIT_EVENTS : has

    CUSTOMERS ||--o{ CONVERSATIONS : initiates
    CONVERSATIONS ||--o{ PARTICIPANTS : includes
    CONVERSATIONS ||--o{ MESSAGES : contains
    CONVERSATIONS ||--o| VOICE_SESSIONS : "has (if channel=voice)"
    CONVERSATIONS ||--o{ TOOL_EXECUTIONS : triggers
    CONVERSATIONS ||--o{ ESCALATIONS : "may escalate to"

    USERS ||--o{ PARTICIPANTS : "acts as (human_agent)"
    USERS ||--o{ ESCALATIONS : "assigned to"
    USERS ||--o{ PROMPT_VERSIONS : authors
    USERS ||--o{ AGENT_CONFIGURATIONS : authors

    TOOLS ||--o{ TOOL_EXECUTIONS : "executed as"
    TOOLS }o--|| API_INTEGRATIONS : "calls via"

    KNOWLEDGE_DOCUMENTS ||--o{ KNOWLEDGE_CHUNKS : "chunked into"
    KNOWLEDGE_DOCUMENTS ||--o| KNOWLEDGE_DOCUMENTS : supersedes

    PROMPTS ||--o{ PROMPT_VERSIONS : "versioned as"

    TENANTS {
        uuid tenant_id PK
        text name
        text status
    }
    USERS {
        uuid user_id PK
        uuid tenant_id FK
        text role
    }
    CUSTOMERS {
        uuid customer_id PK
        uuid tenant_id FK
        text external_customer_ref
        text auth_identifier_hash
    }
    CONVERSATIONS {
        uuid conversation_id PK
        uuid tenant_id FK
        uuid customer_id FK
        text channel
        text status
    }
    PARTICIPANTS {
        uuid participant_id PK
        uuid conversation_id FK
        text participant_type
        uuid user_id FK
    }
    MESSAGES {
        uuid message_id PK
        uuid conversation_id FK
        uuid tenant_id FK
        text sender_type
        text content
    }
    VOICE_SESSIONS {
        uuid voice_session_id PK
        uuid conversation_id FK
        text provider_session_ref
    }
    TOOLS {
        uuid tool_id PK
        uuid tenant_id FK
        text name
        boolean is_sensitive
    }
    TOOL_EXECUTIONS {
        uuid execution_id PK
        uuid tool_id FK
        uuid conversation_id FK
        text status
    }
    KNOWLEDGE_DOCUMENTS {
        uuid document_id PK
        uuid tenant_id FK
        text title
        text status
    }
    KNOWLEDGE_CHUNKS {
        uuid chunk_id PK
        uuid document_id FK
        text vector_db_ref
    }
    PROMPTS {
        uuid prompt_id PK
        uuid tenant_id FK
        text name
    }
    PROMPT_VERSIONS {
        uuid version_id PK
        uuid prompt_id FK
        integer version_number
        boolean is_active
    }
    AGENT_CONFIGURATIONS {
        uuid config_id PK
        uuid tenant_id FK
        integer version_number
        boolean is_active
    }
    ESCALATIONS {
        uuid escalation_id PK
        uuid conversation_id FK
        uuid tenant_id FK
        text status
        uuid assigned_agent_user_id FK
    }
    AUDIT_EVENTS {
        bigint audit_id PK
        uuid tenant_id FK
        text event_type
        text actor_type
    }
    API_INTEGRATIONS {
        uuid integration_id PK
        uuid tenant_id FK
        text name
        text secret_ref
    }
```

---

## 6. Retention Policy Summary

| Data | Default MVP Retention | Configurable? |
|---|---|---|
| Conversation transcripts (`conversations`, `messages`, `participants`) | 90 days full detail (proposed default) | Yes, per tenant, via `agent_configurations.policy_settings` |
| Voice audio recordings | **Off by default** — no recording retained unless tenant explicitly enables it | Yes, per tenant |
| Customer auth reference (`customers`) | Tied to conversation retention; minimal fields only | Yes, per tenant |
| Tool executions | Follows audit retention (below), not conversation retention, since it's audit-relevant | Tenant/regulation-adjustable |
| Knowledge documents/chunks | Indefinite while active; purge on explicit deletion or supersession cleanup job | Tenant-controlled deletion |
| Prompts/prompt versions | Indefinite (small volume, rollback value) | Not tenant-configurable (platform-managed) |
| Agent configurations | Indefinite (all versions) | Not tenant-configurable |
| Audit events | **Minimum 2 years (proposed default)** | Tenant/regulation-adjustable upward only, never downward below a platform-enforced floor |

**These specific numbers (90 days, 2 years) are proposed defaults, not requirements handed down from the PRD** — the PRD explicitly left data retention as a configurable NFR (NFR-012) without fixing numbers. Flagged for your approval below.

---

## 7. Validation: PRD → Feature → Architecture → Database

| MVP Feature | Architecture Component | Database Entity |
|---|---|---|
| FEAT-001/002 Tenant onboarding/config | Admin & Config Service | `tenants`, `agent_configurations` |
| FEAT-003/004 Isolation | RLS + namespacing | `tenant_id` on every table + RLS policies; Vector DB namespace |
| FEAT-005/006 Orchestration | Agent Orchestrator | (no dedicated table — stateless per turn, reads `conversations`/Redis) |
| FEAT-007 Prompt versioning | LLM Gateway config | `prompts`, `prompt_versions` |
| FEAT-008 Model fallback | LLM Gateway | (config-driven, no dedicated table needed for MVP) |
| FEAT-009/010 Session state/history | Conversation Service | `conversations`, `messages`, `participants` + Redis |
| FEAT-012/013 Text channel | Text Channel Adapter | `messages.content_type = text` |
| FEAT-015–020 Voice | Voice Channel Adapter | `voice_sessions` |
| FEAT-021 Session memory | Redis | (Redis only, intentionally not in Postgres) |
| FEAT-023/024 RAG | RAG Engine | `knowledge_chunks` (metadata) + Vector DB (vectors) |
| FEAT-025/026 Knowledge ingestion | Ingestion Pipeline | `knowledge_documents`, `knowledge_chunks` |
| FEAT-027/028 Tool framework/logging | Tool Invocation Framework | `tools`, `tool_executions` |
| FEAT-029/030 Business integration/MVP tools | Business API Adapter | `api_integrations`, `tools` |
| FEAT-031/032 Authentication | Auth flow | `customers.auth_identifier_hash` + Redis auth state |
| FEAT-033/034 Authorization/confirmation | Tool Invocation Framework | `tools.is_sensitive`, `tool_executions.confirmed_by_customer` |
| FEAT-035/036/037 Escalation/handoff | Escalation Service | `escalations` |
| FEAT-038/039 Guardrails | Orchestrator guardrail layer | (logged into `audit_events` where policy-relevant; no dedicated config table beyond `agent_configurations.policy_settings`) |
| FEAT-040/041/042 Analytics | Analytics Service | Derived/aggregated from `conversations`, `messages`, `tool_executions`, `voice_sessions`, `escalations` — scoped by `tenant_id` |
| FEAT-043/044 Admin | Admin & Config Service | `agent_configurations`, `tenants`, `users` |
| FEAT-045 Audit | (structural — DB permissions) | `audit_events` |
| FEAT-046 Observability | Observability Stack | (external monitoring system, not modeled in Postgres) |

**Result:** every MVP feature from Phase 3 maps to at least one database entity or an explicit, justified "no dedicated table needed" note (orchestrator state, model fallback config, guardrail config, observability). No gaps identified.

---

## Approval Section

### DATABASE DESIGN DECISIONS REQUIRING YOUR APPROVAL

1. **Consent entity excluded from MVP** — confirm this is acceptable given FEAT-022 (persistent memory) is already deferred to Phase 2, or should minimal consent tracking be added now anyway (e.g., in case any MVP data handling needs it sooner than Phase 2)?
2. **Retention defaults** (90 days transcripts, 2-year audit minimum, recordings off by default) — these are proposed, not specified anywhere upstream. Approve these defaults, or provide different numbers.
3. **Row-Level Security as the isolation mechanism** — confirm RLS (vs. purely application-layer filtering) is an acceptable/available approach for the target database setup; this is a meaningful implementation commitment for Phase 8 (Security Architecture) to build on.
4. **Denormalized `tenant_id`** on `messages`, `tool_executions`, `knowledge_chunks` — confirm this deliberate redundancy (for direct RLS enforcement) is acceptable, given it means these fields must always be written consistently rather than solely derived via joins.
5. **`api_integrations.target_type`** currently only supports `business_api` (MVP, simulated backend per A-2) — confirm no other integration types are needed for MVP.

---

**This concludes Phase 5. Please review, request changes, or approve to proceed to Phase 6: Deployment Architecture.**
