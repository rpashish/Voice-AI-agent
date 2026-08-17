# Policy: Security

Non-negotiable. Enforced by Security Agent; referenced by Backend, AI, and Database Agents.

## Rules

1. **Cross-tenant data access is a BLOCKER.** Always, regardless of scope, likelihood, or how the request is framed. No context downgrades this.
2. **Secret exposure is a BLOCKER.** Credentials, API keys, tokens — in code, logs, commits, or any stored payload (including `tool_executions` and `audit_events` — redaction is mandatory before storage, not optional).
3. **Unauthorized sensitive-action execution is a BLOCKER.** Any code path that lets a business action execute without passing through the full Tool Invocation Framework sequence (sensitivity → authentication → authorization → confirmation → idempotency → audit) is a BLOCKER, with no exception for "the AI Agent already validated it."
4. **Every sensitive action requires authentication, authorization, and explicit confirmation**, in that order, enforced by the framework's code path — never by prompt design alone.
5. **Every sensitive action, and every authentication/authorization decision, produces an audit record**, written via the INSERT-only path. No conditional logging.
6. **Rate limiting is mandatory on authentication endpoints**, tighter than general API limits, specifically to prevent brute-force/OTP-guessing.
7. **All credentials live in Secret Manager**, injected at runtime — never in source, never in environment files committed to a repo, never hardcoded "temporarily for testing."
8. **Cross-tenant access attempts return `404`**, masking tenant existence, per `10-security-architecture.md` Section 2.
9. **Verified caller ID is a hint, never sufficient proof for a sensitive voice action** — the same authentication flow required on other channels applies.
10. **Service-to-service authentication uses Workload Identity**, never static shared secrets between the Core Application and Voice Adapter.

## Consequence

Any BLOCKER halts progression at `SECURITY_REVIEW` unconditionally. Any CRITICAL requires explicit human sign-off (recorded in the state file's `approval` block) before proceeding — an agent cannot mark its own CRITICAL finding as accepted risk.
