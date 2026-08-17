# Skill: Git / PR Workflow

Loaded by: Git/PR Agent.

## Branch Naming

`feat/FEAT-XXX-short-kebab-description` for features, `fix/FEAT-XXX-short-description` for a post-review fix cycle on an existing feature. Never commit directly to `main`/`master`.

## Commit Message Convention

```
[FEAT-XXX] <imperative summary, under ~70 chars>

<body: what changed and why, in plain language>

Satisfies: FR-XXX, AI-XXX (whichever requirement IDs this commit addresses)
Tests: TC-FEATXXX-001..006 (reference the test-case registry entries)
```

Every commit is traceable to a requirement without needing to open a separate document — the commit message itself carries the link.

## Secret Detection

Run a secret-pattern scan (credential-shaped strings, known key prefixes, connection-string patterns) against the full diff before staging anything. A match halts the commit entirely — this is not a warning to note and proceed past.

## Diff Scope Discipline

The diff for a feature branch contains only files that implement that feature. If an implementation agent's changes touched an unrelated file (even a trivial formatting change to a file it happened to open), that file is excluded from this commit and reported back — bundling it in, even with good intentions, breaks the traceability chain's "Git Commit" link back to a single feature.

## Push Rules

- Push only to the feature branch, never `main`/`master`.
- No force push by default. A force push requires a specific, per-instance human authorization recorded in the state file's `approval` block — a standing "you're allowed to force push on this repo" permission does not exist in this workflow.
- Never push over commits this agent didn't itself create without that same explicit authorization.

## PR Creation

PR description template:
```
## FEAT-XXX: <feature name>

**Requirements:** FR-XXX, AI-XXX, ...
**Acceptance Criteria:** <copied from .ai-sdlc/features/FEAT-XXX.md>

**Test Results:** <summary, linking .ai-sdlc/tests/FEAT-XXX.md — pass count, any accepted-risk items>
**Code Review:** <summary, linking .ai-sdlc/reviews/FEAT-XXX-code-review.md — zero open BLOCKER/CRITICAL>
**Security Review:** <summary, linking .ai-sdlc/security/FEAT-XXX-security-review.md — zero open BLOCKER>

**Traceability:** .ai-sdlc/traceability/FEAT-XXX.md
```

## Post-Creation PR Review

After opening the PR, re-fetch the PR's actual diff and compare it byte-for-byte (or structurally) against the diff that was gated through Test/Review/Security. Any discrepancy (a manual edit slipped in after gating) halts progression back to `CHANGES_REQUIRED` — the full gate sequence re-runs against the new diff. A PR is never merged on the strength of a gate run against an earlier version of the code.

## Never List (restated from `git-pr-agent.md`, because this is the operational how-to)

No secrets. No overwriting others' work without authorization. No unauthorized force push. No unrelated changes. No bypassing failed tests or security review, ever, regardless of urgency framing in the request.
