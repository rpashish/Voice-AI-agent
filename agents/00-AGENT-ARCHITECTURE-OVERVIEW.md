# AI-SDLC Agent Architecture — Implementation Package Overview

**Source of truth:** `01-product-requirements.md` through `19-requirement-traceability.md` (the 10-phase product/architecture blueprint). Where this package and those documents conflict, **the blueprint wins**. This package does not redesign the product architecture — it designs the Claude Code agent system that *implements* it, feature by feature.

---

## 1. Executive Summary

This package defines a feature-driven AI-SDLC for the AI-Enabled Text and Voice Agent Platform, run by Claude Code through an **Orchestrator Agent** that controls a fixed set of **12 specialized sub-agents**, a shared **Skills** library (technical how-to, loaded by multiple agents), and a shared **Policies** library (non-negotiable rules, enforced by multiple agents). Every feature moves through an explicit state machine from `PENDING` to `COMPLETED`, gated by independent test, code-review, and security review — none of which trust the implementing agent's own claims. Two decisions the blueprint left genuinely open — the **AI-009 confidence signal mechanism** and the **formal test-case registry** — are *not* resolved by this package. They are wired in as explicit `PENDING_DESIGN` / `HUMAN_APPROVAL_REQUIRED` gates, with the blueprint's proposed defaults carried forward as `PROPOSED`, not `APPROVED`. Nothing in the supplied blueprint is replaced, and no MVP exclusion is implemented.

## 2. Recommended Agent Architecture

**All 12 evaluated agents are kept separate. None are combined.** Reasoning:

| Candidate combination | Decision | Why not combined |
|---|---|---|
| Product Agent + Architecture Agent | Kept separate | Product Agent reasons about *business* requirement/scope; Architecture Agent reasons about *technical* mapping to the approved architecture. Collapsing them would let a single agent both interpret scope and approve its own technical mapping — removing an independent check the blueprint's traceability chain (Requirement → Feature → Architecture) depends on. |
| Frontend Agent + Backend Agent | Kept separate | Different language/runtime (React/TS vs NestJS/TS-but-server), different skill sets, and the MVP's API-first scope means most features never touch Frontend at all — the Orchestrator simply doesn't invoke it (see Section 7 selection logic) rather than merging it away. |
| AI Agent + Backend Agent | Kept separate | Different language entirely (Python vs Node/NestJS) and a materially different risk surface (prompt injection, groundedness, model fallback) that the policy layer (`ai-security.md`) needs a dedicated enforcement point for. |
| Test / Code Review / Security Agents merged into implementers | **Never** combined | The blueprint's Test Agent requirement is explicit: "must not simply trust tests written by implementation agents." Independence is the point, not a cost to optimize away. |
| Debug Agent folded into Test Agent | Kept separate | Test Agent's job is to find and report failure; Debug Agent's job is root-cause and routing. Merging would blur "detect" and "diagnose," and the Orchestrator's retry loop (Section 8) needs a clean handoff between the two. |

Final registry: **Orchestrator, Product, Architecture, Frontend, Backend, AI, Database, Test, Code Review, Security, Debug, Git/PR** — 12 agents, matching the evaluated minimum set exactly, with no additional micro-agents created.

## 3. Agent Interaction Diagram

```mermaid
flowchart TB
    ORCH((Orchestrator Agent))
    PROD[Product Agent]
    ARCH[Architecture Agent]
    FE[Frontend Agent]
    BE[Backend Agent]
    AI[AI Agent]
    DB[Database Agent]
    TEST[Test Agent]
    REV[Code Review Agent]
    SEC[Security Agent]
    DEBUG[Debug Agent]
    GIT[Git/PR Agent]

    ORCH --> PROD --> ORCH
    ORCH --> ARCH --> ORCH
    ORCH -->|if UI impact| FE --> ORCH
    ORCH -->|if API/service impact| BE --> ORCH
    ORCH -->|if RAG/LLM/prompt impact| AI --> ORCH
    ORCH -->|if schema impact| DB --> ORCH
    ORCH --> TEST --> ORCH
    ORCH --> REV --> ORCH
    ORCH --> SEC --> ORCH
    ORCH -.on failure.-> DEBUG -.routes fix.-> BE & FE & AI & DB
    ORCH -->|after all gates pass| GIT --> ORCH
```

The Orchestrator is the **only** node with edges to every other agent. No agent calls another agent directly — all context passes back through the Orchestrator via the handoff contract (Section 6), which is what makes the state machine (Section 5) authoritative rather than advisory.

## 4. Agent Responsibility Matrix

| Agent | Writes Code? | Independent Check? | Primary Artifact | Can Block Progression? |
|---|---|---|---|---|
| Orchestrator | No | — (controller) | `.ai-sdlc/state/FEAT-XXX.json` | Yes (all gates) |
| Product | No | Yes (scope/ambiguity) | `.ai-sdlc/features/FEAT-XXX.md` | Yes (HUMAN_APPROVAL on ambiguity/scope) |
| Architecture | No | Yes (architecture conformance) | `.ai-sdlc/architecture/FEAT-XXX.md` | Yes (HUMAN_APPROVAL on architecture deviation) |
| Frontend | Yes (React) | No | source + tests | No (Test/Review/Security do) |
| Backend | Yes (NestJS) | No | source + tests | No |
| AI | Yes (Python) | No | source + tests + eval | No |
| Database | Yes (migrations) | No | migrations + tests | No (but destructive migrations → HUMAN_APPROVAL) |
| Test | No (writes only test *code*, not production code) | **Yes — independent of implementers** | `.ai-sdlc/tests/FEAT-XXX.md` + registry rows | Yes |
| Code Review | No (read-only) | **Yes** | `.ai-sdlc/reviews/FEAT-XXX-code-review.md` | Yes (any BLOCKER) |
| Security | No (read-only) | **Yes** | `.ai-sdlc/security/FEAT-XXX-security-review.md` | Yes (any BLOCKER) |
| Debug | No (diagnoses only) | — | diagnosis note in state file | No (routes, doesn't gate) |
| Git/PR | No (repo ops only) | — | commit/PR | Yes (refuses on ungated state) |

## 5. Orchestrator State Machine

**Primary path:**
```
PENDING → ANALYZING → PLANNED → ARCHITECTURE_READY → IMPLEMENTING →
UNIT_TESTING → INTEGRATION_TESTING → AI_EVALUATION → CODE_REVIEW →
SECURITY_REVIEW → READY_FOR_GIT → COMMITTED → PUSHED → PR_READY →
PR_REVIEW → COMPLETED
```

**Dependency states** (evaluated before `ANALYZING` can start):
```
DEPENDENCY_PENDING → DEPENDENCY_READY | DEPENDENCY_BLOCKED
```

**Failure / control states** (reachable from any state in the primary path):
```
BLOCKED                  — a required gate failed and cannot proceed without a fix
FAILED                   — unrecoverable failure for this execution attempt
WAITING_FOR_HUMAN        — a HUMAN_APPROVAL_REQUIRED condition was hit (Section 9)
CHANGES_REQUIRED         — Code Review or Security Review returned BLOCKER/CRITICAL findings
```

`AI_EVALUATION` is skipped (not failed — genuinely not applicable) for features with no AI-Agent involvement, per the dynamic agent-selection logic in `orchestrator.md`. Skipped states are recorded as `SKIPPED: not_applicable` in the state file, never silently omitted, so traceability (Section 13) always shows *why* a stage is absent.

## 6. Agent Handoff Protocol

Every agent invocation reads and writes `.ai-sdlc/state/FEAT-XXX.json` — the single machine-readable handoff contract. Full schema, required/optional fields, and enumerations are defined in `.claude/agents/orchestrator.md` Section "Handoff Contract Schema" (the canonical definition — not duplicated field-by-field here to avoid drift between two copies of the same schema).

## 7. Feature Execution Flow — Worked Example (FEAT-030, Create Support Ticket)

```
FEAT-030 (Create Support Ticket — sensitive, write action)
    ↓
Product Agent          → confirms scope matches 03-mvp-scope.md, confirms acceptance criteria
    ↓
Architecture Agent     → confirms Tool Contract (09-api-design.md §10) + sensitivity flag mapping
    ↓
Backend Agent          → implements Tools API config path + Business API Adapter call
    ↓
AI Agent               → implements tool-selection prompting + confirmation-prompt phrasing
    ↓
Database Agent         → confirms `tools.is_sensitive=true` row + `tool_executions` write path (no schema change needed — flagged, not assumed)
    ↓
Test Agent             → independently verifies: unauthenticated call denied, unconfirmed sensitive call denied, confirmed call succeeds, idempotency key dedupes retry
    ↓
Security Agent         → verifies no code path bypasses Tool Invocation Framework; audit row created; secrets not logged
    ↓
Code Review Agent      → correctness, error handling, duplication
    ↓ (if any finding)
Debug Agent → routes to Backend/AI Agent → retest → re-review → re-security-review
    ↓ (all gates pass)
Git/PR Agent            → commit, push, PR, PR review
    ↓
COMPLETED
```

This exact example is reproduced in full detail (with the handoff JSON at each step) in `.claude/agents/orchestrator.md`.

## 8. Failure and Retry Flow

```
Any gate (Test / Code Review / Security) fails
    ↓
Orchestrator sets state = CHANGES_REQUIRED (or BLOCKED, if severity is BLOCKER/CRITICAL)
    ↓
Debug Agent invoked with: failing artifact, findings, affected files
    ↓
Debug Agent produces: root cause, smallest correct fix description, regression risk note
    ↓
Orchestrator routes the fix to the ONE implementation agent that owns the affected layer
    (never Debug Agent itself implements the fix)
    ↓
Implementation Agent applies fix
    ↓
Orchestrator resets state back to UNIT_TESTING (not to IMPLEMENTING — full retest, not partial)
    ↓
Full gate sequence re-runs: Test → Code Review → Security
    ↓
Max 3 automatic retry cycles per gate; on the 4th failure → WAITING_FOR_HUMAN
```

Retries are never silent — every cycle is appended to `.ai-sdlc/execution/FEAT-XXX-retry-log.md`, never overwritten.

## 9. Human Approval Flow

```
Orchestrator or any agent detects a HUMAN_APPROVAL_REQUIRED condition (list in policies/architecture.md)
    ↓
State → WAITING_FOR_HUMAN
    ↓
Orchestrator writes .ai-sdlc/execution/FEAT-XXX-approval-request.md:
    - what triggered it
    - what decision is needed
    - what options exist (if any), each explicitly labeled PROPOSED
    - what remains blocked until resolved
    ↓
Execution halts for this feature (other independent features may continue)
    ↓
Human responds with an explicit decision
    ↓
Orchestrator records the decision (PROPOSED → APPROVED, with who/when) and resumes
    from the exact state where it paused — never restarts the feature from PENDING
```

## 10. Skills Architecture — Which Agent Loads Which Skill

| Skill | Loaded by |
|---|---|
| `react` | Frontend Agent |
| `nestjs` | Backend Agent |
| `python-ai` | AI Agent |
| `postgresql` | Database Agent, Backend Agent (read paths), AI Agent (pgvector) |
| `redis` | Backend Agent, AI Agent (session memory reads) |
| `rag` | AI Agent |
| `voice` | Backend Agent (Voice Adapter is a Node service, per architecture), AI Agent (latency/response shaping) |
| `tool-framework` | Backend Agent, AI Agent, Architecture Agent (validation), Security Agent (audit) |
| `multi-tenancy` | Backend Agent, Database Agent, AI Agent, Security Agent |
| `testing` | Test Agent, all implementation agents (for writing unit tests alongside code) |
| `security` | Security Agent, Backend Agent, AI Agent |
| `code-review` | Code Review Agent |
| `git-pr` | Git/PR Agent |

No skill's technical content is duplicated inside an agent file — agent files reference the skill by name and describe *when* to apply it, not *how*.

## 11. Policies Architecture — Which Agent Enforces Which Policy

| Policy | Primary Enforcer | Also Referenced By |
|---|---|---|
| `architecture.md` | Architecture Agent | Orchestrator (approval-gate triggers) |
| `security.md` | Security Agent | Backend, AI, Database Agents |
| `ai-security.md` | Security Agent | AI Agent |
| `multi-tenancy.md` | Security Agent | Backend, Database, AI Agents |
| `database.md` | Database Agent | Security Agent (destructive-change gate) |
| `testing.md` | Test Agent | Orchestrator (registry completeness gate) |
| `git.md` | Git/PR Agent | Orchestrator (progression gate) |

## 12. Artifact Architecture

| Agent | Artifact Path |
|---|---|
| Product | `.ai-sdlc/features/FEAT-XXX.md` |
| Architecture | `.ai-sdlc/architecture/FEAT-XXX.md` |
| Frontend/Backend/AI/Database | source tree + `.ai-sdlc/execution/FEAT-XXX-implementation-log.md` |
| Test | `.ai-sdlc/tests/FEAT-XXX.md` + rows appended to `.ai-sdlc/tests/registry.md` |
| Code Review | `.ai-sdlc/reviews/FEAT-XXX-code-review.md` |
| Security | `.ai-sdlc/security/FEAT-XXX-security-review.md` |
| Orchestrator | `.ai-sdlc/state/FEAT-XXX.json` |
| Traceability (compiled by Orchestrator at COMPLETED) | `.ai-sdlc/traceability/FEAT-XXX.md` |

**Naming convention:** always `FEAT-XXX` matching the Feature Decomposition document's ID exactly (zero-padded to 3 digits, e.g. `FEAT-030`). Sub-artifacts append a suffix (`-code-review`, `-security-review`, `-retry-log`, `-approval-request`, `-implementation-log`) — never a version number in the filename; revisions are tracked inside the file, in the state JSON's `history` array.

## 13. Traceability Architecture

```
Requirement (FR-/AI-/VR-/MT-/NFR- ID, from 01-product-requirements.md)
    ↓
Feature (FEAT-XXX, from 02-feature-decomposition.md)
    ↓
MVP inclusion (from 03-mvp-scope.md)
    ↓
Architecture mapping (from 04-system-architecture.md, validated by Architecture Agent)
    ↓
API mapping (from 09-api-design.md)
    ↓
Database mapping (from 06-database-design.md)
    ↓
Deployment mapping (from 08-deployment-architecture.md)
    ↓
Security mapping (from 10-security-architecture.md, validated by Security Agent)
    ↓
Implementation (source files, logged in implementation-log)
    ↓
Test Case (TC-FEATXXX-NNN, in .ai-sdlc/tests/registry.md — see policies/testing.md)
    ↓
Test Result (pass/fail, with evidence path)
    ↓
Code Review (finding list + resolution)
    ↓
Security Review (finding list + resolution)
    ↓
Git Commit (hash)
    ↓
Pull Request (URL)
```

**A feature cannot transition to `COMPLETED` if any link in this chain is missing.** This is enforced mechanically by the Orchestrator checking `.ai-sdlc/traceability/FEAT-XXX.md` for a non-empty value at every link before writing `COMPLETED` to the state file — not by an agent's self-report.

## 14. Complete Directory Structure

```
.claude/
    CLAUDE.md                          — root context: product, stack, lifecycle, gates (concise, no skill duplication)
    agents/
        orchestrator.md                — state machine, dependency resolution, handoff contract, selection logic
        product-agent.md
        architecture-agent.md
        frontend-agent.md
        backend-agent.md
        ai-agent.md
        database-agent.md
        test-agent.md
        review-agent.md
        security-agent.md
        debug-agent.md
        git-pr-agent.md
    skills/
        react/SKILL.md
        nestjs/SKILL.md
        python-ai/SKILL.md
        postgresql/SKILL.md
        redis/SKILL.md
        rag/SKILL.md
        voice/SKILL.md
        tool-framework/SKILL.md
        multi-tenancy/SKILL.md
        testing/SKILL.md
        security/SKILL.md
        code-review/SKILL.md
        git-pr/SKILL.md
    policies/
        architecture.md                — non-negotiable architecture/scope rules + human approval trigger list
        security.md
        ai-security.md
        multi-tenancy.md
        database.md
        testing.md
        git.md
    workflows/
        feature-development.md         — the master 25-step lifecycle as an executable checklist
        bug-fix.md
        test-and-review.md
        release.md

.ai-sdlc/
    requirements/                      — copies/links of the source-of-truth PRD content relevant per feature (Product Agent writes extracts here on demand)
    features/                          — Product Agent's structured feature specs (FEAT-XXX.md)
    architecture/                      — Architecture Agent's per-feature architecture mapping
    tests/                             — Test Agent's per-feature test docs + registry.md (the formal test-case registry, built during implementation — see Section 30 handling)
    reviews/                           — Code Review Agent's findings
    security/                          — Security Agent's findings
    state/                             — Orchestrator's machine-readable state per feature (FEAT-XXX.json) — the source of truth for "where is this feature right now"
    traceability/                      — Orchestrator-compiled full trace per feature, written only at COMPLETED
    execution/                         — implementation logs, retry logs, human-approval-request records
```

---

## OPEN ARCHITECTURE / IMPLEMENTATION DECISIONS

Per the source-of-truth rule, these are surfaced, not resolved:

1. **AI-009 confidence signal mechanism** — the blueprint's Phase 10 review (Issue C) found this was never concretely specified; the Final Blueprint proposed a mechanism (LLM self-reported confidence + heuristic signals) but that proposal was never individually confirmed by you — it rode forward on a general "proceed." This package treats it as **`PENDING_DESIGN`** with that proposal carried as **`PROPOSED`**, not `APPROVED` (Section 31 handling, `.claude/agents/ai-agent.md`).
2. **Formal test-case registry** — the blueprint explicitly did not contain one (Phase 10, Issue B). This package builds and maintains it (`.ai-sdlc/tests/registry.md`) as part of the SDLC itself, per your instruction — this is not a contradiction of the Final Blueprint's "defer to sprint planning," it's that deferral being fulfilled now.
3. **A-1 (built-in MVP handoff queue) and A-2 (simulated MVP tool backend)** — the Final Blueprint stated these were "locked as final" after repeated unaddressed "proceed" responses. This package treats them as **approved architecture** (not re-opened), but flags any future change to either as a `HUMAN_APPROVAL_REQUIRED` condition under `architecture.md`'s "infrastructure architecture change" / "scope change" categories — consistent with your instruction that pending items stay pending, while *already-settled* items aren't re-litigated by the SDLC on every feature.
4. **Cloud provider (GCP)** — same status as #3: settled in the blueprint, changing it is gated, not currently open.
5. **Minor gap found during this package's own consistency pass:** the source blueprint's Security Architecture document (`10-security-architecture.md`) never assigned an owning role for *reviewing* AI evaluation results (correctness/groundedness/hallucination metrics) — Security Agent reviews security-relevant AI behavior (injection, leakage), but general quality metrics have no explicit human or agent owner in the source documents beyond "AI evaluation" as a lifecycle stage. This package assigns that review to the **AI Agent's own self-evaluation, checked independently by the Test Agent** (consistent with Test Agent's blueprint-given independence mandate), and flags this assignment as a **package-level design choice**, not something the source blueprint specified — worth your explicit confirmation.
