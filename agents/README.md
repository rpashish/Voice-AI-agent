# AI-SDLC Agent Architecture Package

This package implements the Claude Code agent architecture for the AI-Enabled Text and Voice Agent Platform, built strictly on top of the 10-phase product/architecture blueprint (`01-product-requirements.md` through `19-requirement-traceability.md` — supplied separately, not included in this package, and remaining the source of truth).

## Start Here

1. `00-AGENT-ARCHITECTURE-OVERVIEW.md` — executive summary, agent architecture, diagrams, matrices, state machine, handoff protocol, directory structure, and the **Open Architecture / Implementation Decisions** list (read this section before doing anything else).
2. `.claude/CLAUDE.md` — root context for Claude Code.
3. `.claude/agents/orchestrator.md` — the most important file; the full state machine, dependency resolution, handoff contract schema, and a complete worked example.

## Install

Copy `.claude/` and `.ai-sdlc/` into the root of your repository, alongside the 10 source blueprint documents (place them wherever your repo convention prefers — the agent files reference them by filename, not by a fixed path, so keep the filenames as given: `01-product-requirements.md`, `02-feature-decomposition.md`, `03-mvp-scope.md`, `04-system-architecture.md`, `06-database-design.md`, `08-deployment-architecture.md`, `09-api-design.md`, `10-security-architecture.md`, `13-implementation-roadmap.md`, `19-requirement-traceability.md`).

## Two Items Left Genuinely Open (do not resolve silently)

- **AI-009 confidence signal mechanism** — `PENDING_DESIGN`, tracked in `.ai-sdlc/architecture/AI-009-confidence-mechanism.md`.
- **Formal test-case registry** — being actively built during implementation at `.ai-sdlc/tests/registry.md`, starting empty.

## Next Step (per your own stated plan)

Once this package is reviewed, the recommended next prompt is a gap-report pass: review every generated `.md` file against the 10 source documents, looking for contradictions, duplicated responsibilities, missing handoffs, unsafe autonomy, missing quality gates, missing security controls, and incorrect assumptions — reported first, corrected only after you confirm the report looks right.
