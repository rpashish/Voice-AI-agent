# Policy: Multi-Tenancy

Non-negotiable. Enforced by Security Agent; implemented by Backend, Database, and AI Agents.

## Rules

1. **Every tenant-scoped table has PostgreSQL RLS enabled, in the same migration that creates it.** No exceptions, no "we'll add RLS in a follow-up."
2. **`tenant_id` is set on every write** to a tenant-scoped table or cache key or object-storage path, denormalized where the schema calls for it (`messages`, `tool_executions`, `knowledge_chunks`) — never derived-only-via-join at query time for isolation-critical checks.
3. **API-layer tenant checks and database-layer RLS are both required, independently.** Neither substitutes for the other.
4. **RAG retrieval is namespace-scoped per tenant**, with zero fallback to a shared/global collection.
5. **Redis keys are tenant-prefixed**, always.
6. **Analytics and audit data are tenant-scoped** on read, matching the isolation applied to the underlying data.
7. **Cross-tenant access attempts return `404`**, not `403` (masks tenant existence — see `security.md`).
8. **Every feature that touches data gets an explicit cross-tenant-access-fails test**, at every layer the feature actually touches — not inferred from a prior feature's test having covered "isolation in general."

## Consequence

Any violation is a BLOCKER, unconditionally. This is the platform's single most catastrophic possible failure mode (per the source blueprint's risk register), and this policy treats it accordingly — no severity downgrade, ever, regardless of how narrow or unlikely the leak scenario seems.
