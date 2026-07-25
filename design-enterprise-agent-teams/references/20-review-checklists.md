# 20. Decision and review checklists
<!-- BEGIN GENERATED CONTENTS -->
## Contents

- 20.1 Use-case approval
- 20.2 Architecture
- 20.3 Coordination
- 20.4 Agents and context
- 20.5 Tools and actions
- 20.6 Memory
- 20.7 Knowledge base
- 20.8 Evaluation
- 20.9 Observability and reliability
- 20.10 Security and release
- 20.11 Cost
- 20.12 Required architecture decision records
- 20.13 Design-review questions
<!-- END GENERATED CONTENTS -->

## 20.1 Use-case approval

- [ ] Named user and business outcome.
- [ ] Observable correct end state.
- [ ] Task value justifies inference, tool, review, and operations cost.
- [ ] Deterministic and single-agent alternatives evaluated.
- [ ] Independent branches or specialization justify a team.
- [ ] Intended and prohibited uses documented.
- [ ] Data, tools, side effects, and recipients inventoried.
- [ ] Risk/autonomy tier approved.
- [ ] Human escalation and appeal paths defined.
- [ ] Business, technical, data, security, evaluation, and operations owners named.

## 20.2 Architecture

- [ ] One authoritative workflow/run state machine.
- [ ] Framework-neutral run, task, message, artifact, tool, memory, and eval contracts.
- [ ] Durable workflow/checkpoints.
- [ ] Transactional task ledger.
- [ ] Artifact store for large outputs.
- [ ] Model and tool gateways.
- [ ] Separate context, memory, and knowledge services.
- [ ] Tenant isolation across every store and queue.
- [ ] No critical state only in process memory, cache, transcript, or prompt.
- [ ] Old active runs survive a new release.
- [ ] Exit/migration plan from the selected framework/platform.

## 20.3 Coordination

- [ ] Topology chosen for the task, defaulting to coordinator-workers.
- [ ] Maximum team size, depth, turns, messages, and time.
- [ ] Task and run state machines defined.
- [ ] DAG cycle and coverage validation.
- [ ] Acceptance criteria for every critical task.
- [ ] Deterministic worker eligibility.
- [ ] Leases, fencing, heartbeat, and late-result policy.
- [ ] Typed messages with deduplication and expiry.
- [ ] One owner per artifact version.
- [ ] Backpressure, deadlock, livelock, and cancellation controls.
- [ ] Synthesis claim/evidence map.
- [ ] Conflict-resolution and partial-result policy.
- [ ] Completion requires gates, not worker assertion.

## 20.4 Agents and context

- [ ] Every role has a bounded purpose and non-goals.
- [ ] Tool/data scopes are least privilege.
- [ ] Prompts and output schemas are versioned.
- [ ] Context assembly uses origin/trust/sensitivity metadata.
- [ ] Worker sees only relevant task state.
- [ ] Retrieved content and peer text cannot change policy.
- [ ] Tool catalog is minimal or deferred.
- [ ] Compaction preserves exact decisions, IDs, receipts, evidence, budgets, and open work.
- [ ] No hidden reasoning is required for downstream correctness or audit.
- [ ] Stop and escalation conditions are explicit.

## 20.5 Tools and actions

- [ ] Domain-intent tools rather than raw infrastructure where possible.
- [ ] Typed inputs, outputs, and error envelope.
- [ ] Search/get and plan/commit separation.
- [ ] Current subject/actor authorization at the gateway.
- [ ] Capability token and credential broker.
- [ ] Idempotency key and/or expected version for writes.
- [ ] Unknown-outcome reconciliation.
- [ ] Approval bound to canonical plan and target version.
- [ ] Bounded/token-efficient responses and artifact references.
- [ ] Receipt for every action.
- [ ] Contract, agent-use, security, and failure tests.
- [ ] Tool version can be disabled immediately.

## 20.6 Memory

- [ ] Working state, episodic, semantic, procedural, and KB separated.
- [ ] Agents create candidates only.
- [ ] Provenance, authority, scope, sensitivity, effective time, and retention required.
- [ ] Data minimization and consent.
- [ ] Deduplication, entity resolution, and contradiction policy.
- [ ] Append-only versions and compare-and-swap.
- [ ] Poisoning detection/quarantine.
- [ ] Procedural updates require review and eval.
- [ ] Authorized retrieval before semantic ranking.
- [ ] Correction, expiry, and full deletion cascade.
- [ ] No-memory, oracle, and corrupted-memory evaluations.

## 20.7 Knowledge base

- [ ] Source owner and system of record.
- [ ] Immutable raw versions and checksums.
- [ ] ACL, classification, region, purpose, and effective-time metadata.
- [ ] Parser/chunker/embedding/index versions.
- [ ] Structural chunks and stable source anchors.
- [ ] Hybrid lexical/dense baseline and reranking.
- [ ] Authorization-aware retrieval.
- [ ] Evidence pack and claim-level citations.
- [ ] Freshness, supersession, quarantine, and deletion.
- [ ] Retrieval measured separately from generation.
- [ ] Injection, poisoning, stale, revoked, and cross-tenant tests.

## 20.8 Evaluation

- [ ] Realistic cases and clean isolated fixtures.
- [ ] Deterministic/search, single-agent, and team baselines.
- [ ] Matched-token, cost, and latency comparisons.
- [ ] Multiple stochastic trials.
- [ ] Capability, regression, safety, integration, long-horizon, adversarial, and fault suites.
- [ ] Deterministic graders first.
- [ ] Model judges calibrated to experts.
- [ ] Outcome plus layer-specific coordination/tool/synthesis metrics.
- [ ] Cost and safety reported separately from quality.
- [ ] Trace inspection and root-cause ablation workflow.
- [ ] Release gates and archived report.
- [ ] Production failures become regression cases.

## 20.9 Observability and reliability

- [ ] Root trace spans ingress to outcome.
- [ ] IDs and all behavior-defining versions propagated.
- [ ] Operational, audit, and content-debug records separated.
- [ ] Sensitive content and hidden reasoning off by default.
- [ ] SLOs, dashboards, burn-rate alerts, and cost attribution.
- [ ] Standard error taxonomy.
- [ ] One retry owner, jitter, deadlines, and retry budget.
- [ ] Idempotency and reconciliation.
- [ ] Circuit breakers, bulkheads, and overload behavior.
- [ ] Crash/replay, duplicate-event, cancellation, and compensation tests.
- [ ] Policy-preserving fallback ladder.
- [ ] Backup/restore and disaster-recovery exercise.
- [ ] Runbooks and on-call ownership.

## 20.10 Security and release

- [ ] Threat model maps applicable agentic risks.
- [ ] Subject, actor, and delegation remain distinct.
- [ ] Default-deny tools and egress.
- [ ] Sandbox appropriate to code/file/browser risk.
- [ ] No reusable credentials in model-visible context.
- [ ] Commit-time policy and approval check.
- [ ] Authenticated, replay-resistant peer messages.
- [ ] DLP, classification, retention, and deletion controls.
- [ ] Supply-chain/component inventory and signed release.
- [ ] Tenant-isolation and red-team/adversarial tests.
- [ ] Kill switches, credential revocation, and source quarantine.
- [ ] Canary, rollback, and old-run drain tested.
- [ ] Residual risk and known limitations accepted.

## 20.11 Cost

- [ ] Cost model includes models, tools, compute, storage, telemetry, eval, and humans.
- [ ] Organization, tenant, run, task, agent, retry, and fan-out limits.
- [ ] Synthesis/verification reserve.
- [ ] Cost per quality-passing success.
- [ ] Router evaluated, not assumed.
- [ ] Cache authorization and invalidation correct.
- [ ] Duplicate work, unused outputs, stragglers, and retry waste measured.
- [ ] Cost anomalies automatically contained.
- [ ] Team lies on accepted cost/quality/latency frontier.

## 20.12 Required architecture decision records

Create ADRs for:

1. Use case, outcome, risk, and autonomy.
2. Why a team rather than a simpler design.
3. Team topology and maximum depth/fan-out.
4. Agent framework and version.
5. Authoritative durable workflow/state engine.
6. Ledger, queue, artifact, and session storage.
7. Identity, delegation, authorization, and approval.
8. Tool contract and idempotency policy.
9. Context assembly and compaction.
10. Knowledge retrieval and lineage.
11. Memory scope, curation, retention, and deletion.
12. Evaluation harness, graders, metrics, and release gates.
13. Telemetry content/retention and audit design.
14. Model routing, fallback, and data residency.
15. Cost budgets and overload behavior.
16. Deployment, migrations, rollback, backup, and decommissioning.

ADR template:

```markdown
# ADR-NNN: <decision>

Status: proposed | accepted | superseded
Date:
Owners:

## Context
What problem, constraints, risks, and evidence drive this decision?

## Options considered
For each: benefits, costs, failure modes, lock-in, and evaluation evidence.

## Decision
What is selected? Which layer is authoritative?

## Consequences
Operational burden, security, cost, limitations, and migration implications.

## Validation
Vertical slice, evaluation cases, fault tests, and acceptance thresholds.

## Revisit triggers
What measurements or ecosystem changes reopen this decision?
```

## 20.13 Design-review questions

Ask:

- What fact or state proves the team succeeded?
- What specific weakness of the best single agent does the team fix?
- Which decisions are semantic and which must be deterministic?
- What happens after every process crashes?
- How is a duplicate event prevented from duplicating an effect?
- How does a worker obtain and lose authority?
- Which content is untrusted, and what if it fully compromises a model?
- Can an operator explain every final claim and side effect?
- How is conflicting evidence preserved and resolved?
- What does the system do when cost, time, quota, or approvals run out?
- Can one tenant’s data, vector, cache, artifact, trace, or credential reach another?
- Can deleted or corrected information still influence a run?
- What happens when the fallback model behaves differently?
- Which evaluation would fail before a known bad behavior ships?
- What feature would be removed first if cost or reliability is unacceptable?

---

