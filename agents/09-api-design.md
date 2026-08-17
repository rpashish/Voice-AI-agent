# 09 — API Design
## AI-Enabled Text and Voice Agent Platform

**Status:** DRAFT — awaiting approval
**Phase:** 7 of 10 (API Architecture)
**Based on:** Approved `01` through `08`

**Cloud provider note:** Since no preference was given in Phase 6, this document (and the roadmap phase after it) proceeds with **GCP as the default assumed provider** where a provider-specific detail matters (none do at the API-contract level — this note exists so the assumption is visible, not because it changes anything below). Flagged again in the Approval Section.

---

## 1. API Design Principles

- **Style by purpose, not uniformly REST:** CRUD/config operations (tenants, tools, knowledge, users) are REST. Real-time conversational turns use **WebSocket** (bidirectional, needed for voice and for mid-response barge-in signaling); text-only streaming responses can alternatively use **Server-Sent Events (SSE)** where a client doesn't need bidirectional real-time signaling. Voice always requires WebSocket (or an equivalent bidirectional media stream) because of barge-in.
- **Versioning:** URI-based, `/v1/...`. Breaking changes ship as `/v2/...` with `/v1` supported for a defined deprecation window (proposed: 6 months minimum notice) — not fixed here as policy, flagged for approval.
- **Pagination:** cursor-based on all list endpoints — `?cursor=<token>&limit=<n>`, response includes `next_cursor` (null when no more pages). Chosen over offset pagination because conversation/audit-style data is high-volume and append-heavy, where offset pagination degrades and can skip/duplicate rows under concurrent writes.
- **Rate limiting:** token-bucket, enforced per tenant + per endpoint class (e.g., conversational turns vs. admin config calls have separate buckets so a burst of customer traffic can't starve tenant-admin operations). Standard headers: `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset`. `429 Too Many Requests` on exceed, with `Retry-After`.
- **Idempotency:** any `POST` that creates a resource with a real-world side effect (starting a conversation, executing a sensitive tool, creating a support ticket) accepts an `Idempotency-Key` header; duplicate requests with the same key within a 24-hour window return the original result rather than re-executing. This is specifically required for FEAT-030's ticket-creation tool and any tool execution generally, given voice/network retries are expected.
- **Authentication (transport-level, distinct from the product's *customer* Authentication requirement FEAT-031):** all API calls carry either a **JWT bearer token** (customer session, tenant-admin/human-agent/platform-admin users — issued after login/auth) or a **service-to-service API key** (for internal calls, e.g., Voice Adapter → Core Application). Raw customer PII is never used as a credential.
- **Authorization:** every endpoint checks both `tenant_id` scoping (a token can only act within its own tenant, platform-admin tokens excepted) and role (customer / tenant_admin / human_agent / supervisor / platform_admin), per the roles defined in the `users` table (Phase 5).

---

## 2. Error Model

All errors return a consistent envelope:

```json
{
  "error": {
    "code": "TOOL_EXECUTION_DENIED",
    "message": "Authorization check failed for this action.",
    "request_id": "req_9f2a...",
    "details": {}
  }
}
```

| HTTP Status | Meaning | Example |
|---|---|---|
| 400 | Validation error | Malformed request body |
| 401 | Not authenticated | Missing/expired token |
| 403 | Not authorized | Wrong tenant, wrong role, sensitive-action check failed |
| 404 | Not found | Unknown conversation/tenant/tool ID |
| 409 | Conflict | Duplicate idempotency key with different payload |
| 422 | Semantically invalid | Confirmation required but not provided for a sensitive tool |
| 429 | Rate limited | See Section 1 |
| 500 | Internal error | Unhandled failure |
| 503 | Dependent service unavailable | LLM/STT/TTS/RAG/tool downstream failure — maps to Phase 4 Section 9 Failure Architecture |

`request_id` is always present and is the correlation key logged across the Observability stack (Phase 6) for debugging.

---

## 3. Authentication API

| Method | URI | Purpose |
|---|---|---|
| POST | `/v1/auth/initiate` | Begin customer authentication (e.g., trigger OTP to a channel-appropriate destination) |
| POST | `/v1/auth/verify` | Verify the authentication challenge, returns a session JWT |
| POST | `/v1/auth/staff-login` | Tenant-admin / human-agent / supervisor / platform-admin login (separate from customer auth) |

- **Request (`/initiate`):** `{ "tenant_id": "...", "channel": "text|voice", "identifier": "<phone or account ref>" }`
- **Response (`/initiate`):** `{ "challenge_id": "...", "delivery": "sms|voice_prompt" }`
- **Request (`/verify`):** `{ "challenge_id": "...", "code": "..." }`
- **Response (`/verify`):** `{ "session_token": "<jwt>", "customer_id": "...", "expires_at": "..." }`
- **Auth/Authz:** `/initiate` and `/verify` are themselves unauthenticated (that's the point) but rate-limited hard per identifier to prevent brute force; `/staff-login` uses standard credential exchange (mechanism — password/SSO — deferred to Phase 8 Security Architecture).
- **Validation:** `identifier` format checked against tenant's configured auth method; `code` checked for expected length/format before hitting the verification provider.
- **Errors:** `401` on invalid code, `429` after configurable failed-attempt threshold (ties to Phase 8 brute-force protection).
- **Retry:** `/initiate` is safe to retry but rate-limited; `/verify` is not automatically retried by clients on failure (a wrong code is a user-correctable error, not a transient one).
- **Idempotency:** not required — these are inherently single-use, short-lived challenges.

---

## 4. Conversation API

**Primary channel-agnostic API** — both Text and Voice adapters ultimately create/continue a `Conversation` record (Phase 5) through this API, consistent with Principle 1.

| Method | URI | Purpose |
|---|---|---|
| POST | `/v1/conversations` | Start a new conversation (text) |
| GET | `/v1/conversations/{conversationId}` | Get conversation metadata/status |
| POST | `/v1/conversations/{conversationId}/messages` | Send a customer message (non-streaming fallback) |
| GET | `/v1/conversations/{conversationId}/messages` | Paginated message history |
| WS | `/v1/conversations/{conversationId}/stream` | Streaming bidirectional text turn exchange (FEAT-013) |

- **Request (`POST /conversations`):** `{ "tenant_id": "...", "channel": "text", "customer_identifier": "<optional, pre-auth>" }`
- **Response:** `{ "conversation_id": "...", "status": "active" }`
- **Request (`POST .../messages`):** `{ "content": "...", "content_type": "text" }`
- **Response:** `{ "message_id": "...", "response": { "content": "...", "message_id": "..." } }` (non-streaming variant; streaming variant delivers the same response incrementally over the WebSocket)
- **Auth:** customer session JWT (post-auth) or a pre-auth anonymous session token for the pre-authentication portion of a conversation (Journey 3 shows auth happening mid-conversation, not necessarily before it starts).
- **Authz:** caller must own the `conversation_id` (i.e., token's `customer_id`/session matches the conversation's, or the token is a valid human-agent token post-handoff).
- **Validation:** `content` non-empty and under a max length; `channel` must be a supported enum value.
- **Errors:** `404` if conversation not found or not owned by caller; `503` if the orchestrator's downstream dependencies fail per Phase 4 Failure Architecture (never a silent empty response).
- **Retry:** `POST .../messages` is **not** safe to blindly retry without an idempotency key (a duplicate "yes, confirm the ticket" could double-submit) — see Section 1 idempotency requirement.
- **Idempotency:** required (`Idempotency-Key` header) on `POST .../messages` specifically when the message content represents a confirmation for a sensitive tool action (FEAT-034); optional but recommended otherwise.
- **Pagination:** `GET .../messages` uses the standard cursor pattern.

---

## 5. Voice Session API

| Method | URI | Purpose |
|---|---|---|
| POST | `/v1/voice-sessions` | Establish a voice session tied to a conversation |
| WS | `/v1/voice-sessions/{voiceSessionId}/stream` | Bidirectional audio stream (customer audio in, TTS audio out) |
| POST | `/v1/voice-sessions/{voiceSessionId}/transfer` | Initiate transfer to a human agent (FEAT-019) |
| POST | `/v1/voice-sessions/{voiceSessionId}/terminate` | End the voice session |

- **Request (`POST /voice-sessions`):** `{ "tenant_id": "...", "provider_session_ref": "..." }` (provider_session_ref links to the telephony provider's own call ID, per Phase 5 `voice_sessions` table)
- **Response:** `{ "voice_session_id": "...", "conversation_id": "...", "stream_url": "wss://..." }`
- **WS protocol:** binary audio frames in both directions, plus a small set of control messages (`barge_in_detected`, `silence_timeout`, `turn_complete`) multiplexed alongside audio — this is the concrete transport realization of Phase 4 Section 5's barge-in coordination.
- **Auth:** service-to-service API key (the Voice/Telephony Provider integration, or the Voice Channel Adapter itself) — not a customer-facing credential, since the customer never calls this API directly (they interact via the phone call itself).
- **Authz:** `tenant_id` scoping only; no customer-level authorization at the transport layer (customer identity/auth happens inside the conversation, per Section 4).
- **Validation:** `provider_session_ref` must be unique (maps to the DB unique constraint on `conversation_id` in `voice_sessions`).
- **Errors:** `503` on STT/TTS/telephony provider failure, per Phase 4 Failure Architecture — the WS connection itself should stay open with a control message rather than dropping abruptly where possible.
- **Retry:** session establishment (`POST`) is idempotent on `provider_session_ref`; the WS stream itself is not "retried" in the traditional sense — a dropped connection triggers the Phase 4 Section 9 voice-provider failure handling (attempt to preserve state, not silently reconnect).
- **Idempotency:** `provider_session_ref` uniqueness serves this purpose for `POST /voice-sessions`.

---

## 6. Agent / Configuration API

Tenant-admin/platform-admin only — not customer-facing.

| Method | URI | Purpose |
|---|---|---|
| GET | `/v1/tenants/{tenantId}/agent-config` | Get active configuration |
| PUT | `/v1/tenants/{tenantId}/agent-config` | Create a new configuration version (per FEAT-002/Phase 5 `agent_configurations`) |
| GET | `/v1/tenants/{tenantId}/prompts` | List prompts and their active versions |
| POST | `/v1/tenants/{tenantId}/prompts/{promptId}/versions` | Create a new prompt version |
| POST | `/v1/tenants/{tenantId}/prompts/{promptId}/versions/{versionId}/activate` | Roll forward/back to a specific version |

- **Auth:** staff JWT (`tenant_admin` role for tenant-scoped calls, `platform_admin` for cross-tenant).
- **Authz:** `tenant_admin` tokens restricted to their own `tenant_id`; attempting another tenant's ID returns `403`, not `404` (deliberately — Phase 8 will confirm whether `404` is preferred to avoid confirming tenant existence; flagged as a Security Architecture question, not decided here).
- **Validation:** `PUT .../agent-config` validates `policy_settings` against a JSON schema before accepting (e.g., silence-timeout must be a positive integer, escalation thresholds within sane bounds).
- **Errors:** `422` on schema-valid-but-semantically-invalid config (e.g., referencing a `tool_id` that doesn't exist for that tenant).
- **Retry:** safe to retry (idempotent PUT/GET); `POST .../versions` is a creation and should carry an idempotency key to avoid duplicate versions on client retry.

---

## 7. Knowledge API

| Method | URI | Purpose |
|---|---|---|
| POST | `/v1/tenants/{tenantId}/knowledge-documents` | Upload/register a new document (FEAT-025) |
| GET | `/v1/tenants/{tenantId}/knowledge-documents` | List documents (paginated) |
| DELETE | `/v1/tenants/{tenantId}/knowledge-documents/{documentId}` | Mark a document deleted (soft delete, per Phase 5 `status`) |

- **Request (`POST`):** multipart upload or `{ "source_type": "url", "url": "..." }`.
- **Response:** `{ "document_id": "...", "status": "processing" }` — ingestion (chunk/embed) happens asynchronously; status transitions to `active` once complete.
- **Auth/Authz:** `tenant_admin` role, tenant-scoped.
- **Validation:** file type/size limits (specific limits deferred to Phase 12 NFRs); URL source must resolve and be fetchable.
- **Errors:** `422` if ingestion fails after upload (e.g., unparseable file) — surfaced via a status field, not just an HTTP error, since ingestion is async.
- **Retry:** `POST` should carry an idempotency key to avoid duplicate ingestion of the same document on client retry.

---

## 8. Tools API

| Method | URI | Purpose |
|---|---|---|
| GET | `/v1/tenants/{tenantId}/tools` | List configured tools |
| PUT | `/v1/tenants/{tenantId}/tools/{toolId}` | Update tool config (enable/disable, sensitivity, contract) |
| POST | `/v1/tenants/{tenantId}/api-integrations` | Register a business API connection (FEAT-029) |

- **Auth/Authz:** `tenant_admin`, tenant-scoped.
- **Validation:** `contract_schema` must be valid JSON Schema; `is_sensitive` cannot be changed to `false` for a tool that has prior `tool_executions` with `authorization_required = true` without an explicit override flag (a safety guard against accidentally de-classifying a sensitive tool — a design detail worth flagging for your review, not firmly settled here).
- **Note:** this API manages tool *configuration*. Actual tool *invocation* is internal (Section 10, Agent-to-Tool Contract) — never customer- or even admin-facing as a direct call.

---

## 9. Escalation API

Used by the built-in MVP human-agent queue/console (`[ASSUMPTION A-1]`, Phase 4 Section 8).

| Method | URI | Purpose |
|---|---|---|
| GET | `/v1/tenants/{tenantId}/escalations` | List queued/assigned escalations |
| POST | `/v1/escalations/{escalationId}/assign` | Human agent picks up an escalation |
| GET | `/v1/escalations/{escalationId}/context` | Fetch the context package (FEAT-036) |
| POST | `/v1/escalations/{escalationId}/resolve` | Mark resolved |

- **Auth/Authz:** `human_agent` or `supervisor` role, tenant-scoped; `assign` additionally checks the escalation isn't already assigned (optimistic concurrency — `409` on race).
- **Validation:** `resolve` requires the escalation to be in `assigned` status first.
- **Errors:** `409` on assignment race (two agents picking up simultaneously).
- **Retry:** `assign`/`resolve` should be idempotent per escalation — retrying an already-assigned-to-you request returns success, not an error.

---

## 10. Tool Contract & Agent-to-Tool Contract (internal, not a public API)

This is the internal contract between the **Agent Orchestrator** and the **Tool Invocation Framework** (Phase 4 Section 7) — not exposed outside the Core Application process, but specified here because it's the most safety-critical "API" in the system.

**Request (Orchestrator → Tool Framework):**
```json
{
  "tool_name": "check_sim_status",
  "tenant_id": "...",
  "conversation_id": "...",
  "customer_id": "...",
  "auth_state": { "authenticated": true, "verified_at": "..." },
  "parameters": { "sim_number": "..." },
  "idempotency_key": "..."
}
```

**Response (Tool Framework → Orchestrator):**
```json
{
  "status": "success | denied | failure",
  "result": { "...tool-specific output..." },
  "denial_reason": "not_authenticated | confirmation_required | confirmation_declined",
  "execution_id": "..."
}
```

- The Tool Framework — **not** the Orchestrator — enforces the sensitivity check, authorization check, and confirmation-flow gating (Phase 4 Section 7 diagram) before ever calling the underlying Business API Adapter. The Orchestrator cannot bypass this by constructing its own request to the Business API — there is no code path that allows it (this is the concrete API-level enforcement of Principle 3/4).
- **Confirmation flow specifically:** a sensitive tool call that hasn't yet been confirmed returns `status: "denied", denial_reason: "confirmation_required"` along with a `confirmation_prompt` the orchestrator must surface to the customer verbatim-or-close before re-invoking with `parameters.confirmed: true`.

---

## Consistency Validation

| Check | Result |
|---|---|
| Every MVP feature (Phase 3) has a corresponding API or is explicitly internal-only | ✅ — e.g., Turn-level decisioning (FEAT-005) has no public API by design; it's reached only via Conversation/Voice APIs |
| Every database entity (Phase 5) with an admin-facing lifecycle has a corresponding API | ✅ — tenants, users (implied, not detailed above — flagged as a gap, see below), customers (intentionally no direct public API — accessed only via conversation context, consistent with the "minimal customer data" design in Phase 5), conversations, messages, voice_sessions, tools, api_integrations, knowledge_documents, agent_configurations, prompts, escalations |
| Sensitive-action flow (FEAT-033/034) is enforced at the API/contract layer, not just conceptually | ✅ — Section 10's `denial_reason: confirmation_required` pattern is the concrete mechanism |
| Idempotency requirements align with Phase 4's "never claim success without confirmation" principle | ✅ — Idempotency-Key requirement on sensitive-action messages and tool-adjacent POSTs directly supports this |

**Gap identified:** a **Users API** (`/v1/tenants/{tenantId}/users` — for tenant admins to manage human-agent/supervisor accounts, FR-028 adjacent) was implied by the `users` table in Phase 5 but not explicitly specified above. **Flagged for approval** — either add it now as a standard CRUD API (low effort, consistent pattern with the others above) or explicitly defer staff-account management to a manual/platform-admin-only process for MVP.

---

## Approval Section

### API ARCHITECTURE DECISIONS REQUIRING YOUR APPROVAL

1. **Users API gap:** add a standard tenant-scoped Users API now, or defer human-agent/supervisor account creation to a manual platform-admin process for MVP?
2. **Versioning deprecation window:** approve the proposed 6-month `/v1` deprecation notice policy, or specify a different window (this is a commitment, not just an implementation detail, once tenants integrate).
3. **403 vs. 404 for cross-tenant access attempts (Section 6):** confirm whether the platform should reveal tenant existence via `404` (mask it) or use `403` (simpler, slightly more revealing) — this is a real security/UX trade-off best decided explicitly in Phase 8, but flagged here since it surfaced during API design.
4. **Cloud provider default (carried from Phase 6):** still unresolved — GCP is being assumed by default going forward. Confirm or correct before Phase 9 (Roadmap) locks in specifics.
5. **Tool de-sensitization guard (Section 8):** approve the proposed safety rule preventing a previously-sensitive tool from being marked non-sensitive if it has prior authorized executions, without an explicit override.

---

**This concludes Phase 7. Please review, request changes, or approve to proceed to Phase 8: Security Architecture.**
