# Workflow: Release

Governs moving `COMPLETED` features from a feature branch's merged state toward an actual production deployment. This workflow does not run automatically — **production deployment is a standing `HUMAN_APPROVAL_REQUIRED` trigger** (`policies/architecture.md`), every time, regardless of how many prior releases have gone smoothly.

## Preconditions

- All features included in this release are individually `COMPLETED`, with full traceability chains populated.
- No feature in this release has an open `accepted_risk` finding that hasn't been explicitly reconfirmed as still acceptable for production (an accepted risk at feature-completion time is not an automatic standing acceptance forever).
- The RM-phase this release corresponds to (per `13-implementation-roadmap.md`) has met its stated exit criteria.

## Steps

1. Orchestrator compiles a release candidate: the list of `FEAT-XXX` IDs included, each with its traceability file linked.
2. **Human approval requested explicitly** — this is not a gate an agent can pass on its own. The approval request names: what's included, any accepted-risk items still outstanding, current environment (staging/prod), and rollback plan.
3. On approval: deployment proceeds per `08-deployment-architecture.md`'s topology (Cloud Run, GCP) — no ad hoc deployment steps invented outside that document.
4. Post-deployment: Observability (per `13-implementation-roadmap.md` RM-8 build-out) is checked for the specific metrics tied to this release's features before declaring the release healthy — not just "the deploy command succeeded."
5. Release record appended (never overwritten) to `.ai-sdlc/execution/release-log.md`: date, features included, approver, any issues found post-deploy.

## Rollback

- A rollback is itself a `HUMAN_APPROVAL_REQUIRED` production-deployment action, following the same approval step as forward deployment — an agent does not autonomously decide to roll back, even if it detects a post-deploy metric regression (it reports the regression and requests the decision).

## What This Workflow Explicitly Does Not Cover

Destructive database migrations bundled into a release get their own separate approval per `policies/database.md` — a release approval is not a blanket approval for every destructive change any included feature happens to carry.
