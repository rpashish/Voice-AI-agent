# Skill: PostgreSQL

Loaded by: Database Agent (primary), Backend Agent (access patterns), AI Agent (pgvector queries).

## Scope

`06-database-design.md` is the canonical schema reference — this skill covers *how* to work with it correctly, not what the schema contains.

## Row-Level Security (the primary isolation mechanism)

- Every tenant-scoped table has RLS enabled, with a policy keyed on `tenant_id`, checked against a session-local `current_tenant_id` variable set at the start of every request's database session.
- The application's database role has **no ability to bypass RLS** (not a superuser role, not `BYPASSRLS`) — isolation must hold even if application code has a bug.
- New tenant-scoped tables get RLS enabled **in the same migration** that creates them — never a follow-up migration, which would leave a window where the table exists unprotected.
- `tenant_id` is denormalized onto `messages`, `tool_executions`, and `knowledge_chunks` deliberately (per `06-database-design.md` Section 4) specifically so RLS can be enforced directly on each table without relying on join correctness — when writing to these tables, always populate `tenant_id` directly, never assume it can be derived later.

## Migrations

- Additive by default: new tables, new nullable columns, new indexes. Never drop, never destructively alter type, without the human-approval gate in `database-agent.md`.
- Every migration has a working `down` migration, tested.
- Migrations that add a tenant-scoped table include the RLS policy as part of the same migration file.

## Indexing

- Tenant-scoped tables get `tenant_id`-first composite indexes matching actual query patterns (e.g., `(tenant_id, status)`, `(tenant_id, created_at)`), per `06-database-design.md`'s stated indexing strategy — because virtually every query filters by tenant first.
- Don't add speculative indexes; add them matching the query patterns the current feature's implementation actually introduces.

## Audit Table Immutability

- `audit_events` is INSERT-only at the database grant level for the application role — no `UPDATE`/`DELETE` privilege. This is enforced via `GRANT`, not a trigger — simpler to verify, harder to accidentally bypass. Any migration touching `audit_events` must preserve this grant restriction.

## pgvector (MVP vector search)

- Colocated in the primary Postgres instance (DD-002) — a temporary MVP simplification, not permanent. Vector columns/indexes live alongside `knowledge_chunks` metadata; embeddings themselves are queried via `pgvector`'s similarity operators, always scoped by `tenant_id` in the same query (never a bare similarity search without a tenant filter).

## Testing

- RLS tests query as tenant A and assert zero rows are visible from tenant B's data — tested directly against a real Postgres instance with RLS active, never mocked away.
- Migration tests run both `up` and `down` against a disposable test database.
- Constraint tests confirm unique constraints and foreign keys behave as specified in `06-database-design.md` (e.g., `unique(tenant_id, name)` on `tools`).
