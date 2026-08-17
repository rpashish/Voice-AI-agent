# Skill: NestJS (Backend / Core Application)

Loaded by: Backend Agent.

## Scope

The Core Application (modular monolith, AD-001) is built in NestJS. Module boundaries follow the epic structure from `02-feature-decomposition.md` (Conversation, Agent Orchestrator interface, RAG interface, Tool Invocation Framework, Escalation, Admin/Config, Analytics) — one NestJS module per boundary, each owning its own controllers/services/DTOs and its own slice of the data access layer. This is what makes future service extraction (Phase 4 Section 4 "Enterprise Evolution") possible without a rewrite — don't blur module boundaries for short-term convenience.

## Module Structure

- Controller → Service → Data Access, strictly layered. Controllers contain no business logic — they validate input (via DTOs), call a service method, and shape the response.
- DTOs for every request and response body, with class-validator decorators matching `09-api-design.md`'s validation rules exactly (field types, required/optional, format constraints).
- One module never directly imports another module's internal service — cross-module calls go through an exported public interface only.

## Authentication and Authorization

- Every endpoint has an explicit guard — no endpoint relies on "it's internal, nobody will call it directly." JWT validation extracts `tenant_id` and `role` claims; a dedicated guard checks both against the requested resource before the controller method runs.
- Customer-facing endpoints and staff-facing endpoints use separate guard strategies — never conflate a customer session token with a staff JWT's role model.

## Business Logic

- Any operation that maps to a business action (tool execution) is *requested* by a service, never executed by it directly. The service calls into the Tool Invocation Framework module's public interface (see `tool-framework` skill) and receives back a structured result — it never holds credentials for or a direct client to any Business API Adapter.

## Redis

See `redis` skill for key conventions. NestJS services access Redis through a shared injectable client, never a raw connection instantiated per-service.

## Database Access

See `postgresql` skill. Services use the shared data-access layer (repository pattern), which is where `tenant_id` scoping and RLS session-context-setting live centrally — a service method should never need to remember to add a `WHERE tenant_id = ?` manually if the repository layer is used correctly.

## Error Handling

- Every thrown exception maps to the standard error envelope (`09-api-design.md` Section 2) via a global exception filter — services throw typed exceptions (e.g., `ToolExecutionDeniedException`), the filter translates them to the HTTP response shape, so no controller hand-rolls error JSON.

## Logging and Observability

- Structured logging (JSON) on every request, including `request_id`, `tenant_id`, and `execution_id` (where applicable) for correlation. Never log a raw JWT, raw credential, or unredacted `tool_executions` payload.

## Testing

- Unit tests at the service layer (mocking the data access layer). Integration tests at the controller layer against a real (test) database with RLS active — a test that mocks away RLS isn't actually testing isolation.
