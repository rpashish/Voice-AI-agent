# Skill: Multi-Tenancy

Loaded by: Backend Agent, Database Agent, AI Agent, Security Agent.

## Scope

Tenant isolation is enforced at every layer named in `10-security-architecture.md` Section 1 — not just one. A feature that gets isolation right at the API layer but wrong at the cache layer is still a tenant-isolation failure.

## The Full Chain (every feature touching data must satisfy every link)

```
API layer: tenant_id claim (JWT) checked against path/body tenant_id
    ↓
Application layer: tenant context set before any downstream call
    ↓
PostgreSQL: RLS policy, keyed on session-local current_tenant_id
    ↓
Redis: tenant-prefixed keys
    ↓
Vector DB: tenant-namespaced collection
    ↓
Object Storage: tenant-prefixed path + IAM condition
    ↓
Tool registry: tools resolved only within the requesting tenant's scope
    ↓
Analytics: tenant-scoped query/access
    ↓
Audit: tenant-scoped, `tenant_id` on every row
```

## Cross-Tenant Masking

- Cross-tenant access attempts (e.g., a valid token for tenant A requesting tenant B's resource) return `404`, not `403` (per `10-security-architecture.md` Section 2 — tenant existence is masked, not confirmed to an unauthorized caller).

## Two Independent Enforcement Layers

- The API layer's claim check and PostgreSQL's RLS are **independent** — a bug in one must not be the only thing standing between a request and another tenant's data. Never write code that relies solely on the API-layer check "because RLS will also catch it anyway" — implement both, correctly, every time.

## What This Means Per Agent

- **Backend Agent:** every controller checks `tenant_id` from the JWT against the resource being accessed before calling any service method.
- **Database Agent:** every new tenant-scoped table gets RLS in the same migration; every query goes through the tenant-scoped repository layer.
- **AI Agent:** every RAG retrieval and every tool-registry lookup is namespaced/filtered by the requesting tenant, never a "search everything then filter" pattern (filter at the query, not after).
- **Security Agent:** explicitly tests cross-tenant access at every layer above, not just the API layer — a passing API-level test alone is not sufficient evidence of isolation.

## Testing

- A standing test pattern, applied to every new data-touching feature: create two test tenants, populate near-identical data in each, query as tenant A, assert zero tenant-B rows/documents/keys/analytics are visible — at *every* layer in the chain above, not just the top one.
