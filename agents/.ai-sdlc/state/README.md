# .ai-sdlc/state/

Orchestrator's machine-readable state per feature: `FEAT-XXX.json`, matching the handoff contract schema in `.claude/agents/orchestrator.md`. This is the single source of truth for "where is this feature right now" — every agent reads it on invocation and the Orchestrator alone writes `current_state`. Never edited by hand; never edited by any agent other than through the Orchestrator's write path.
