# Policy: Architecture

Non-negotiable. Enforced primarily by Architecture Agent, referenced by the Orchestrator for approval-gate triggers.

## Rules

1. **The supplied blueprint documents (`01` through `19`) win over generic best practice, always**, when they conflict. An agent's training-data instinct toward a "more standard" pattern does not override an explicit architecture decision in the source documents.
2. **Two deployable units only** for MVP: Core Application (modular monolith) and Voice Channel Adapter. No feature introduces a third service, however small, without going through the Human Approval Trigger list below.
3. **No Kubernetes** unless the supplied deployment architecture explicitly requires it (it currently doesn't — DD-001). Serverless containers (Cloud Run) are the deployment target.
4. **The Tool Invocation Framework is the sole enforcement boundary for business actions.** No alternative execution path may be created, under any framing — performance, convenience, "just for this internal case," or an AI Agent's confidence in having already validated something.
5. **MVP exclusions are not implemented.** Channel-switch continuity, rich text response elements, persistent customer memory, full self-service admin/config UI, any channel beyond text/voice, no-code builder, outbound campaigns, native mobile SDK — none of these are built during MVP feature work, even if a feature request seems to imply one of them. If a request does imply one, that's a scope-change trigger (below), not something to quietly build.
6. **Internal-only features do not get invented public APIs.** If `04-system-architecture.md`/`09-api-design.md` mark something internal (e.g., the Tool Contract, the Orchestrator's decision logic), it stays internal. Don't expose it "for testability" or "for future flexibility" without an explicit architecture-change approval.
7. **Agents cannot silently change approved architecture.** Any deviation is proposed (labeled `PROPOSED`), never self-approved by the proposing agent, and requires human sign-off before implementation proceeds.
8. **Assumptions, proposals, and open items carry their status forward.** If a source document marks something `ASSUMPTION`, `PROPOSED`, `PENDING APPROVAL`, `OPEN`, or `DEFERRED`, every agent that touches it preserves that label — it does not become a fact because enough time has passed or enough features have depended on it.

## Human Approval Triggers (canonical list — Orchestrator checks against this exact list)

- Unresolved product requirement (ambiguity Product Agent couldn't resolve)
- Scope change (a feature request implies work outside `03-mvp-scope.md`)
- MVP change (adding, removing, or reclassifying an MVP feature)
- Architecture change (any deviation from `04-system-architecture.md`/`08-deployment-architecture.md`)
- Destructive database migration (any drop/destructive-alter/RLS-removal, per `database.md`)
- Security exception (any BLOCKER or CRITICAL Security Agent finding not resolved by a code fix)
- Secret exposure (immediate halt, not a routine approval request — treated as an incident)
- Production deployment (any release to production, per `release.md` workflow)
- Unresolved major security finding (CRITICAL or BLOCKER left open past a retry cycle)
- Unresolved blocker of any kind past the 3-retry limit (`orchestrator.md`)
- Cloud provider change (currently GCP — see `00-AGENT-ARCHITECTURE-OVERVIEW.md` Open Items)
- Infrastructure architecture change (deployment topology, new managed service)
- Implementation outside approved scope (anything not traceable to a `FEAT-XXX` and its source requirement)
- **AI-009 confidence signal mechanism** — implementation is blocked pending explicit approval (`ai-agent.md`)
- **Formal test-case registry structure changes** — the registry itself (`policies/testing.md`) is being actively built during MVP implementation; structural changes to its format require sign-off since downstream traceability depends on it staying stable
