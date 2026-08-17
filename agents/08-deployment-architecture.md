# 08 — Deployment Architecture
## AI-Enabled Text and Voice Agent Platform

**Status:** DRAFT — awaiting approval
**Phase:** 6 of 10 (Deployment Architecture)
**Based on:** Approved `01` through `06` (PRD, Features, MVP, System Architecture, Database Design)

*(Filed as `08-deployment-architecture.md` per the document-structure list in the working brief; this is Phase 6 of the 10-phase working sequence.)*

---

## 1. Deployable Units (recap from Phase 4)

Per AD-001/AD-002, MVP has exactly **two** deployable application units — deliberately few, per the "avoid unnecessary complexity" principle:

1. **Core Application (modular monolith)** — Conversation Service, Agent Orchestrator, RAG Engine, Tool Invocation Framework, Escalation Service, Admin/Config Service, Analytics Service, Text Channel Adapter.
2. **Voice Channel Adapter** — separate process for real-time streaming media handling (AD-002).

Plus supporting managed infrastructure: PostgreSQL, Redis, Vector DB, Object Storage, Secrets Manager — none of which are custom-deployed application code.

---

## 2. MVP Deployment

**Keep it simple, per PRD Principle 10.**

- Both deployable units run as **serverless containers** (not Kubernetes — justification in Section 5).
- Single region, single environment tier beyond dev/staging/prod separation.
- Managed database/cache/storage services — no self-managed database servers.
- One reference tenant live; a second tenant stood up in a test environment only, per the Phase 3 isolation-testing requirement.
- CI/CD: build → test → deploy to staging → manual promote to production (no complex progressive-delivery tooling needed yet).
- Secrets pulled from a managed Secrets Manager at container startup — never baked into images or environment files committed to source control.

## 3. Production (post-MVP maturity target)

Once past MVP validation, production-grade posture adds:

- **High availability:** multi-zone deployment within the region for both compute and database (managed DB multi-zone/HA option enabled).
- **Autoscaling:** serverless container platforms scale on concurrent requests/CPU automatically; Voice Adapter scales on concurrent active call count specifically (a different scaling signal than the core app's request volume).
- **Security:** WAF in front of public endpoints, private networking between application and data layers (no direct public database exposure), full RLS enforcement (Phase 5) active in all environments.
- **Observability:** full stack per `11-observability.md` (structured logs, metrics, distributed tracing) — MVP's "basic" observability (FEAT-046) is extended here, not replaced.
- **Backup:** automated point-in-time recovery for PostgreSQL (continuous WAL archiving or equivalent managed feature), daily snapshot retention per the retention policy in Phase 5.
- **Disaster recovery:** documented RPO/RTO targets (proposed default, pending approval: RPO ≤ 15 minutes, RTO ≤ 4 hours for MVP-to-production maturity; tightened as enterprise tenants demand it).

## 4. Enterprise Evolution

The MVP architecture evolves toward enterprise scale along these specific, anticipated axes — each triggered by a real signal, not built pre-emptively:

| Trigger | Evolution |
|---|---|
| Multiple large tenants with strict data-residency requirements | Move from shared-instance/namespaced isolation (AD-005) to per-tenant (or per-region-group) database/vector DB instances for affected tenants only. |
| Sustained high call volume | Voice Adapter scales independently (already decoupled per AD-002); consider dedicated regional media edge points if latency demands it. |
| Team/service count grows past what one modular monolith can support cleanly | Extract additional services along the module boundaries already established in Phase 4 (e.g., Tool Invocation Framework, RAG Engine) — the monolith's internal structure was designed for this. |
| Need for fine-grained per-service autoscaling policies, sidecars, or complex traffic-shaping across many services | Only at this point does Kubernetes become justified (see Section 5) — not before. |
| Multi-region requirement (latency or regulatory) | Introduce regional read replicas for Postgres, regional Vector DB namespoted, and geo-routing at the API Gateway/load-balancer layer. |
| Vector DB outgrows Postgres/pgvector (Section 6) at scale | Migrate to a dedicated vector database service, using the same tenant-namespace model already established. |

---

## 5. Compute: Serverless Containers vs. Kubernetes

| | Serverless Containers (Cloud Run / App Runner / Fargate) | Kubernetes (GKE / EKS) |
|---|---|---|
| Operational overhead | Low — no cluster to manage, scale-to-zero possible | High — cluster upgrades, node management, more moving parts |
| Fit for 2 deployable units | Excellent — exactly the scale this tooling is built for | Overkill — cluster overhead dwarfs the actual workload at MVP scale |
| Autoscaling | Built-in, request/concurrency-based | Available but requires more configuration (HPA, cluster autoscaler) |
| Cost at MVP scale | Lower — pay only for actual usage, scale-to-zero on low traffic | Higher baseline — cluster control plane and node costs exist even at low traffic |
| Long-run flexibility | Sufficient until the "enterprise evolution" triggers in Section 4 are hit | More flexible for complex multi-service topologies, but that flexibility isn't needed yet |

**Recommendation: Serverless containers for MVP and through initial production.** This directly satisfies the working brief's instruction not to recommend Kubernetes unless justified — at 2 deployable units serving a small number of tenants, no stated requirement justifies the operational cost of a cluster. Revisit only when an Enterprise Evolution trigger from Section 4 is actually hit.

---

## 6. GCP vs. AWS Evaluation

| Concern | GCP | AWS | MVP Recommendation |
|---|---|---|---|
| Compute (serverless containers) | Cloud Run | App Runner or ECS Fargate | Either — functionally equivalent for this workload; final choice is an organizational/cost decision, not a technical one |
| API Gateway | Cloud API Gateway / Apigee | Amazon API Gateway | Either — thin layer, low switching cost |
| Networking | VPC + Cloud Load Balancing | VPC + Application Load Balancer | Either |
| PostgreSQL | Cloud SQL for PostgreSQL | RDS for PostgreSQL (or Aurora PostgreSQL for HA maturity) | Either; Aurora worth considering at Production-maturity stage for its HA/read-replica model |
| Redis | Memorystore for Redis | ElastiCache for Redis | Either |
| Vector DB | pgvector on Cloud SQL (MVP) → dedicated service later | pgvector on RDS (MVP) → dedicated service later | **pgvector, colocated with the primary Postgres instance, for MVP** — see rationale below |
| Object Storage | Google Cloud Storage | Amazon S3 | Either |
| Secrets | Secret Manager | Secrets Manager | Either |
| Container Registry | Artifact Registry | Elastic Container Registry (ECR) | Either |
| CI/CD | Cloud Build (or cloud-neutral GitHub Actions) | CodeBuild/CodePipeline (or cloud-neutral GitHub Actions) | **GitHub Actions**, cloud-neutral, deploying to whichever cloud is chosen — keeps CI/CD portable per Principle 12 |
| Monitoring/Logging/Tracing | Cloud Monitoring, Cloud Logging, Cloud Trace | CloudWatch, X-Ray | Instrument with **OpenTelemetry** (cloud-neutral) exporting to whichever native backend is chosen, or a third-party (Grafana Cloud/Datadog) if genuine multi-cloud portability is a hard requirement |
| Autoscaling | Native to Cloud Run | Native to App Runner/Fargate | Either |
| DR | Multi-zone native; multi-region requires explicit design | Multi-zone native; multi-region requires explicit design | Comparable — no strong differentiator at MVP scale |

**Overall: no strong technical reason to prefer one cloud over the other for this workload at MVP scale.** The logical architecture (Phase 4) and this deployment plan are written to be portable between them — final selection should be driven by existing organizational cloud commitments, credits, or team familiarity, none of which are known at this stage.

**Vector DB rationale:** Using `pgvector` inside the existing PostgreSQL instance for MVP (rather than standing up a dedicated vector database service) directly follows the "simplest architecture that satisfies requirements" principle — one fewer managed service to operate, secure, and back up, at the scale of a single reference tenant. This is explicitly flagged as **temporary** — the Enterprise Evolution table (Section 4) already names "Vector DB outgrows pgvector" as an anticipated future trigger, so this is a conscious, reversible MVP simplification, not a permanent architectural commitment.

---

## 7. Deployment Diagram

```mermaid
flowchart TB
    subgraph Internet["Internet"]
        USER((Customer - Text/Voice))
    end

    subgraph PublicZone["Public Zone"]
        LB[Load Balancer / API Gateway]
        WAF[WAF]
    end

    subgraph PrivateZone["Private Zone (VPC)"]
        subgraph AppTier["Application Tier"]
            CORE[Core Application<br/>Modular Monolith<br/>serverless container]
            VOICE[Voice Channel Adapter<br/>serverless container]
        end

        subgraph AITier["AI Services"]
            ORCH[Agent Orchestrator]
            RAGENG[RAG Engine]
            GW[LLM Gateway]
        end

        subgraph DataTier["Databases"]
            PG[(PostgreSQL<br/>+ pgvector)]
            REDIS[(Redis)]
            OBJ[(Object Storage)]
        end

        SECRETS[Secrets Manager]
    end

    subgraph ExternalAI["External AI"]
        LLMPROV[LLM Provider]
        STTPROV[STT/TTS Provider]
    end

    subgraph VoiceProviderZone["Voice Provider"]
        TELCO[Telephony/Voice Provider]
    end

    subgraph BusinessSystems["Business Systems"]
        BAPI["Tenant Business API<br/>(MVP: simulated backend, ASSUMPTION A-2)"]
    end

    subgraph Monitoring["Monitoring"]
        OTEL[OpenTelemetry Collector]
        DASH[Dashboards / Alerts]
    end

    USER -->|HTTPS| WAF --> LB
    USER -->|SIP/media| TELCO
    LB --> CORE
    TELCO <--> VOICE
    CORE --> ORCH
    VOICE --> ORCH
    ORCH --> RAGENG --> PG
    ORCH --> GW --> LLMPROV
    VOICE --> STTPROV
    CORE --> PG
    CORE --> REDIS
    CORE --> OBJ
    CORE --> SECRETS
    CORE -->|tool calls| BAPI
    CORE -.telemetry.-> OTEL --> DASH
    VOICE -.telemetry.-> OTEL
```

---

## 8. Architecture Decisions (Deployment-Specific)

| ID | Decision | Reason | Alternative | Trade-off |
|---|---|---|---|---|
| DD-001 | Serverless containers over Kubernetes for MVP and initial production | Only 2 deployable application units; cluster overhead unjustified at this scale | Kubernetes (GKE/EKS) | Less flexibility for complex service topologies, but that flexibility isn't needed yet; revisit at the Enterprise Evolution triggers in Section 4 |
| DD-002 | pgvector colocated with primary PostgreSQL instead of a dedicated vector DB service for MVP | One fewer managed service; MVP scale (single reference tenant, tested with a second) doesn't need dedicated vector infrastructure | Dedicated vector DB (e.g., managed Pinecone/Qdrant/Weaviate) | Query performance/features may lag a purpose-built vector DB at high scale; explicitly flagged as a future migration, not a permanent choice |
| DD-003 | Cloud-neutral CI/CD (GitHub Actions) and observability instrumentation (OpenTelemetry) regardless of cloud choice | Preserves Principle 12 (cloud neutrality) even though compute/data services themselves are cloud-specific | Cloud-native CI/CD and monitoring tooling | Slightly more setup than "fully native" tooling, but avoids CI/CD and telemetry lock-in even if compute/data does lock in |
| DD-004 | GCP vs. AWS left as an open organizational decision, not a technical recommendation | No requirement in this project favors one over the other | Recommend one outright | Slightly less concrete for planning purposes, but avoids a technically unjustified recommendation — **flagged for your decision in the Approval Section** |

---

## Approval Section

### DEPLOYMENT ARCHITECTURE DECISIONS REQUIRING YOUR APPROVAL

1. **Cloud provider selection (DD-004):** GCP or AWS? This is now a blocking decision for Phase 9 (Implementation Roadmap) to reference concrete service names, and affects Phase 8's Security Architecture (IAM model specifics differ).
2. **Serverless containers over Kubernetes (DD-001):** Approve, or is there an existing organizational Kubernetes standard that should be followed instead regardless of MVP scale?
3. **pgvector for MVP (DD-002):** Approve colocating vectors in Postgres for MVP, with a dedicated vector DB deferred to Enterprise Evolution — or should a dedicated vector DB be stood up from the start (e.g., if RAG scale/quality needs are already known to exceed pgvector's capability)?
4. **DR targets (Section 3):** Approve the proposed RPO ≤ 15 min / RTO ≤ 4 hours defaults for production maturity, or provide different targets.
5. **CI/CD and telemetry tooling (DD-003):** Approve GitHub Actions + OpenTelemetry as cloud-neutral defaults, or is there an existing organizational standard (e.g., GitLab CI, Datadog) that should be used instead?

---

**This concludes Phase 6. Please review, request changes, or approve to proceed to Phase 7: API Architecture.**
