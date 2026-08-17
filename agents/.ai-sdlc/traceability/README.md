# .ai-sdlc/traceability/

Orchestrator-compiled full trace per feature, written only when a feature reaches `COMPLETED` (and updated, not replaced, on any subsequent bug-fix cycle per `.claude/workflows/bug-fix.md`). Contains the full chain: Requirement → Feature → MVP → Architecture → API → Database → Deployment → Security → Implementation → Test Case → Test Result → Code Review → Security Review → Git Commit → Pull Request. A feature is not `COMPLETED` if this file has any empty link.
