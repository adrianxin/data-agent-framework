# 17. Deployment and production operations
<!-- BEGIN GENERATED CONTENTS -->
## Contents

- 17.1 Recommended deployment shape
- 17.2 Environment progression
- 17.3 Version-aware rollout
- 17.4 Health and lifecycle
- 17.5 Capacity model
- 17.6 Autoscaling and overload
- 17.7 SLO portfolio
- 17.8 Backup, restore, and disaster recovery
- 17.9 On-call and incident management
- 17.10 Production readiness review
- 17.11 Decommissioning
<!-- END GENERATED CONTENTS -->

## 17.1 Recommended deployment shape

Start with:

- API/run service.
- Durable workflow service.
- Coordinator/worker runtime pool.
- PostgreSQL ledger.
- Queue or workflow task queues.
- Object/artifact store.
- Model gateway.
- Tool gateway and approval service.
- Knowledge query service.
- Memory candidate/query service.
- OpenTelemetry collector and backends.
- Evaluation runner and metric warehouse.

Deploy worker runtimes statelessly. Durable sessions, task state, artifacts, and receipts live outside workers.

## 17.2 Environment progression

```text
local/fixture
 -> integration
 -> staging
 -> offline release evaluation
 -> live shadow
 -> small canary
 -> tenant/region waves
 -> general availability
```

Production data must not flow to lower environments except through an approved minimized/anonymized fixture process.

## 17.3 Version-aware rollout

Agent runs are long-lived relative to ordinary HTTP requests. Use:

- Immutable release bundle per admitted run.
- Old and new worker revisions operating concurrently.
- Routing by run’s bundle version.
- Graceful drain before retiring an old revision.
- Expand-contract database and event schema changes.
- Backward-compatible readers before new writers.
- Resumable data/index migrations.
- Explicit rollback compatibility window.

Anthropic’s production writing describes version-aware or “rainbow” deployment for stateful agents; the same general pattern prevents mid-run behavioral changes. See [Anthropic’s multi-agent research system](https://www.anthropic.com/engineering/multi-agent-research-system).

## 17.4 Health and lifecycle

- **Readiness:** Worker can accept its supported bundle versions and downstream dependencies have capacity.
- **Liveness:** Process is irrecoverably stuck—not merely waiting on a model/tool.
- **Startup:** Runtime initialization and model/tool metadata load completed.
- **Drain:** Stop new leases, finish or checkpoint active tasks, release leases, reconcile writes.
- **Shutdown:** Revoke ephemeral credentials, upload/quarantine artifacts, clean workspace.

Misconfigured liveness checks can amplify outages. Kubernetes references: [probes](https://kubernetes.io/docs/concepts/workloads/pods/probes/), [rolling updates](https://kubernetes.io/docs/tasks/run-application/update-deployment-rolling/), [disruptions](https://kubernetes.io/docs/concepts/workloads/pods/disruptions/), and [autoscaling](https://kubernetes.io/docs/concepts/workloads/autoscaling/horizontal-pod-autoscale/).

## 17.5 Capacity model

First-order estimates:

```text
active concurrency ~= arrival rate * average service time

peak model requests/minute ~=
  peak runs/minute
  * tasks/run
  * model calls/task
  * retry_and_burst_factor

peak input tokens/minute ~=
  peak runs/minute
  * tasks/run
  * model calls/task
  * input tokens/call
  * retry_factor
```

Model p50/p95/p99 separately for:

- Tasks/run and fan-out.
- Turns/task.
- Input/output tokens/call.
- Slowest worker critical path.
- Tool and approval latency.
- Cache hit rate.
- Retry and fallback.
- Canary/rollout surge.
- Provider/tool quotas.
- Interactive and batch traffic.

Rate limits are ceilings, not capacity guarantees. Maintain tested headroom and prearranged policy-compliant failover.

## 17.6 Autoscaling and overload

Scale on:

- Ready queue depth and oldest age.
- Active tasks/runs.
- Observed completion latency.
- Provider and tool quota headroom.
- Sandbox startup time.
- Tenant/service priority.

Under overload:

1. Reject or queue before consuming model tokens.
2. Cancel optional/speculative tasks.
3. Reduce fan-out.
4. Disable optional enrichment/verification for permitted low-risk work.
5. Route to a smaller approved model.
6. Defer batch/low-priority work.
7. Return an honest retry/deferred response.

Never weaken authorization, tenant isolation, or high-risk approval to preserve availability.

## 17.7 SLO portfolio

Define by workload:

- Admission availability.
- Correct completion by deadline.
- Time to first useful result.
- End-to-end latency.
- Action correctness/nonduplication.
- Evaluated quality.
- Knowledge/memory freshness.
- Cost per quality-passing outcome.
- Recovery and reconciliation time.

External SLAs should use customer-observable, controllable measures. Internal SLOs should be stricter. Use error budgets to pause feature rollout when reliability is unhealthy.

## 17.8 Backup, restore, and disaster recovery

Set RPO/RTO separately for:

- Run/workflow history.
- Task/message/action ledger.
- Artifact store.
- Audit ledger.
- Agent/configuration registry.
- Memory canonical store and indexes.
- Knowledge source registry and indexes.
- Evaluation catalog/results.

Indexes can often be rebuilt from canonical records; test the time and capacity required. Backups must preserve tenant encryption, retention, deletion, and legal-hold requirements.

Test:

- Point-in-time ledger restore.
- Workflow resume after regional loss.
- Artifact integrity.
- Memory and knowledge reindex.
- Configuration registry restore.
- Idempotency registry continuity.
- Failover with active old-version runs.

## 17.9 On-call and incident management

Define:

- Product/agent on-call.
- Platform/workflow on-call.
- Tool/domain owners.
- Model-provider liaison.
- Security/privacy incident path.
- Data/knowledge owner.
- Incident commander and communications.

During incidents, separate mitigation from diagnosis. Stop harmful effects first, preserve evidence, then repair. Use blameless postmortems and convert failure modes into evaluated controls. See Google’s guidance on [incident management](https://sre.google/sre-book/managing-incidents/) and [postmortems](https://sre.google/sre-book/postmortem-culture/).

## 17.10 Production readiness review

Require:

- Business owner, technical owner, on-call, and escalation map.
- Service and dependency diagrams.
- Risk/autonomy tier and prohibited uses.
- SLOs, dashboards, alerts, and capacity forecast.
- Load, overload, failover, and chaos results.
- Idempotency, reconciliation, compensation, and replay tests.
- Backup/restore evidence.
- Threat model, data review, and penetration test as appropriate.
- Eval report against simpler baselines.
- Cost forecast and hard limits.
- Fallback and kill-switch drill.
- All required runbooks.
- Rollout and rollback plan.
- Decommissioning and data-deletion plan.

Google’s [Launch Coordination Checklist](https://sre.google/sre-book/launch-checklist/) is a useful general model for production review.

## 17.11 Decommissioning

When retiring a team or version:

- Stop new admissions.
- Drain or migrate active runs.
- Reconcile side effects and pending approvals.
- Revoke workload identities, credentials, tools, and routes.
- Apply retention/deletion rules to sessions, artifacts, memories, eval content, and telemetry.
- Preserve required audit evidence.
- Remove provider reservations and quotas.
- Update inventory and user documentation.
- Confirm no orphan queues, schedules, or connectors remain.

---

