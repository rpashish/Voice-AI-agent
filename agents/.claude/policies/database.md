# Policy: Database

Non-negotiable. Enforced by Database Agent; referenced by Security Agent.

## Rules

1. **Additive migrations only, by default.** New tables, new nullable columns, new indexes.
2. **Any destructive change — dropping a column, dropping a table, a data-lossy type alteration, or removing an RLS policy — requires explicit human approval before it can be applied, regardless of the Database Agent's confidence that it's safe.** The migration is written and labeled `PROPOSED`; it is not run until approved.
3. **New tenant-scoped tables get RLS enabled in the same migration**, not a follow-up.
4. **Every migration has a tested `down` path.**
5. **The `Consent` and `Agent Session` entities, explicitly rejected in `06-database-design.md` Phase 5, are not silently reintroduced.** If a feature seems to need either, that is itself a signal to re-open the original decision explicitly (human approval), not a signal to just add the table.
6. **`audit_events` keeps its INSERT-only grant restriction on the application role** in every migration that touches the table — this is checked explicitly, not assumed to persist automatically.
7. **Indexes match actual query patterns introduced by the current feature** — no speculative indexing "just in case," which adds write overhead without a demonstrated read benefit.

## Consequence

Violating rule 2 (an unapproved destructive change reaching `READY_FOR_GIT`) is a BLOCKER, caught by Security Agent's review even if Database Agent's own process failed to flag it — this is a deliberate double-check, not redundant.
