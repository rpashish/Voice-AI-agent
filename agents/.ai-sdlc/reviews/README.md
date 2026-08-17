# .ai-sdlc/reviews/

Code Review Agent's output: one `FEAT-XXX-code-review.md` per feature (per review cycle — a retry cycle appends a new dated section to the same file, never overwrites the prior cycle's findings), listing every finding with severity (BLOCKER/CRITICAL/MAJOR/MINOR/SUGGESTION) and resolution status. Read-only agent, so this directory contains findings only, never a modified copy of source code. See `.claude/agents/review-agent.md`.
