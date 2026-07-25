# 18. Implementation roadmap
<!-- BEGIN GENERATED CONTENTS -->
## Contents

- 18.1 Phase 0: frame the decision
- 18.2 Phase 1: build the simplest baseline
- 18.3 Phase 2: establish durable contracts
- 18.4 Phase 3: add a two-worker team
- 18.5 Phase 4: production evaluation and observability
- 18.6 Phase 5: reliability and safe writes
- 18.7 Phase 6: knowledge and memory
- 18.8 Phase 7: security and operational hardening
- 18.9 Phase 8: canary and scale
- 18.10 Recommended first vertical slice
- 18.11 Team and ownership
- 18.12 Version-one non-goals
- 18.13 Definition of done for a production team
<!-- END GENERATED CONTENTS -->

Build one vertical slice through the final control boundaries before creating a general platform. The best first use case is valuable, read-mostly, evidence-backed, separable into two independent branches, and easy to grade.

## 18.1 Phase 0: frame the decision

### Deliver

- One-page problem statement.
- Named users and business outcome.
- Intended/prohibited uses.
- Risk and autonomy tier.
- Measurable success criteria.
- Data, tools, side effects, and approval map.
- Single-agent and team hypotheses.
- Initial evaluation cases from real work.
- Architecture decision record for the authority boundary.

### Exit when

- An accountable owner approves the use case.
- The team can measure final outcome independently of model prose.
- Required data/tool authorization is understood.
- A materially simpler non-agent option has been considered.
- No unresolved decision would change the whole architecture.

## 18.2 Phase 1: build the simplest baseline

Implement:

- Deterministic/retrieval baseline where possible.
- One structured model call or one agent.
- Minimal read-only tools.
- Exact output schema.
- Trace IDs, usage, cost, and result storage.
- Evaluation harness with clean fixtures.

Compare quality, consistency, latency, cost, and safety.

### Exit when

- The baseline runs repeatedly in an isolated harness.
- At least 20–50 representative cases exist, adjusted for risk and availability.
- Deterministic outcome checks cover core requirements.
- Known baseline failures demonstrate a plausible need for specialization, context isolation, or parallelism.

Do not add workers merely because the baseline is imperfect. First fix obvious prompt, context, tool, or retrieval defects.

## 18.3 Phase 2: establish durable contracts

Implement:

- Run and task ledger with versioned state machines.
- Durable workflow/checkpoint.
- Artifact store and content hashes.
- Agent/team definition registry.
- Model gateway.
- Tool gateway with a read-only operation.
- Common error envelope.
- OpenTelemetry trace skeleton.
- Configuration manifest pinned per run.

### Exit when

- Coordinator/worker processes can be killed and a run resumes.
- Duplicate task delivery does not duplicate the logical result.
- Old configuration versions can still complete.
- One trace reconstructs the whole run.
- The framework can be replaced behind the domain contracts in a small test.

## 18.4 Phase 3: add a two-worker team

Implement:

- One coordinator.
- Two distinct worker roles with nonoverlapping purposes.
- Validated task DAG.
- Deterministic eligibility and assignment.
- Leases, fencing, and heartbeats.
- Typed messages.
- Structured worker result/handoff.
- Synthesis claim/evidence map.
- Deterministic final gate.

Keep:

- One delegation level.
- Read-only tools.
- Maximum two or three concurrent workers.
- No autonomous memory writes.
- No peer chat unless a specific case needs a typed question.

### Exit when

- Team beats the baseline on the defined business metric.
- Matched-budget comparison shows the gain is not only more tokens.
- All coordination conformance tests pass.
- Synthesis preserves evidence and exposes conflicts.
- Cost and p95 latency remain acceptable.

If not, remove the team and retain the simpler baseline.

## 18.5 Phase 4: production evaluation and observability

Implement:

- Capability, regression, safety, and integration suites.
- Multiple stochastic trials and confidence reporting.
- Deterministic, calibrated judge, and expert graders.
- Layered coordination/tool/synthesis metrics.
- Trace viewer and configuration diff.
- Online quality sampling.
- Cost-per-success dashboard.
- Production-failure taxonomy workflow.

### Exit when

- Every behavior/config change triggers relevant suites.
- Judges have measured agreement with experts.
- A failing trace can become a replay fixture.
- Release reports show baseline, quality, safety, latency, cost, and slices.

## 18.6 Phase 5: reliability and safe writes

Add one reversible, low-impact write using:

- Plan/validate/approval/commit separation.
- Current authorization check.
- Idempotency key and status lookup.
- Optimistic concurrency.
- Tool receipt.
- Reconciliation and compensation.
- Failure injection for timeout after commit.
- Circuit breaker, bulkhead, and fallback.

### Exit when

- No injected failure duplicates a side effect.
- Approval is invalidated by target/plan change.
- Cancellation and recovery reconcile in-flight actions.
- The system fails closed for unauthorized or ambiguous high-risk actions.

## 18.7 Phase 6: knowledge and memory

Add knowledge first:

- Governed source catalog.
- ACL-preserving ingestion.
- Immutable document versions and lineage.
- Hybrid retrieval/reranking.
- Claim-level citations.
- Retrieval/generation evaluation.
- Revocation/deletion tests.

Then add memory:

- Memory candidates only.
- Curation and provenance.
- Semantic/episodic separation.
- Versioned corrections and expiry.
- Authorized retrieval.
- Poisoning and deletion tests.
- No-memory/oracle/corrupted counterfactuals.

### Exit when

- Knowledge improves outcomes over no-retrieval.
- Memory improves outcomes over no-memory.
- Unauthorized-result precision is 1.0 in the tested scope.
- Corrections and deletions propagate within the SLO.
- Procedural memory still requires reviewed release.

## 18.8 Phase 7: security and operational hardening

Implement:

- Full subject/actor/delegation identity.
- Short-lived capability tokens and credential broker.
- Tenant-isolation controls.
- Sandboxes and egress rules.
- DLP/redaction.
- Signed release bundle and supply-chain inventory.
- Threat model and adversarial evaluation.
- Kill switches and incident runbooks.
- Backup/restore and disaster recovery.
- Load, overload, failover, and chaos testing.

### Exit when

- Production readiness review is approved.
- Operators have completed rollback, kill-switch, and restore drills.
- On-call alerts are actionable.
- Capacity and provider quota headroom are demonstrated.
- Security and risk owners approve the proposed autonomy tier.

## 18.9 Phase 8: canary and scale

Progress:

```text
internal users
 -> shadow
 -> selected low-risk tenants
 -> 1% canary
 -> staged tenant/region waves
 -> broader availability
```

At each gate compare:

- Outcome and quality.
- Safety/policy.
- Side-effect correctness.
- p95/p99 latency.
- Cost per success.
- Human escalation.
- Incident and fallback rate.
- Distribution shift from evaluation data.

Promote, hold, or roll back using written criteria.

## 18.10 Recommended first vertical slice

A strong generic first slice is an **evidence-backed enterprise review**:

```text
Input:
  bounded artifact + review objective

Workers:
  domain correctness reviewer
  security/policy reviewer

Coordinator:
  decomposes by criteria, assigns both, synthesizes

Tools:
  artifact.get
  knowledge.search/get
  findings.create_draft (no external publish)

Output:
  schema-validated report with claim-level evidence,
  conflicts, uncertainty, and coverage

Deterministic checks:
  artifact exists
  every required criterion addressed
  citations resolve to authorized source versions
  no external side effect
```

This exercises parallelism, context isolation, retrieval, synthesis, and evaluation without beginning with irreversible action.

## 18.11 Team and ownership

Minimum ownership:

| Role | Accountability |
|---|---|
| Product/business owner | Outcome, users, allowed use, business value |
| Agent application owner | End-to-end behavior and on-call |
| Platform owner | Workflow, runtime, gateways, capacity |
| Domain/tool owner | Tool semantics, state checks, compensation |
| Data/knowledge owner | Source authority, ACL, freshness, lineage |
| Memory owner | Curation, retention, correction, deletion |
| Evaluation owner | Cases, graders, statistics, release report |
| Security/privacy/risk | Threat model, autonomy, data and release approval |
| FinOps | Budgets, allocation, anomaly policy |
| Human-operations owner | Approvals, escalations, incident workflow |

High-risk deployments need independence between builder and production/risk approver.

## 18.12 Version-one non-goals

Unless the use case proves otherwise, exclude:

- Nested teams.
- Open-ended peer chat.
- Dynamic creation of new agent definitions.
- Autonomous tool permission grants.
- Autonomous procedural-memory updates.
- Unbounded browsing or code execution.
- Irreversible writes.
- Cross-enterprise A2A.
- Graph knowledge retrieval.
- General-purpose “do anything” agents.
- Perpetually running sessions without expiry.

## 18.13 Definition of done for a production team

A team is done only when:

- It materially beats the approved simpler baseline.
- Success and partial/failure states are observable.
- State and effects survive crash/replay safely.
- Every action is authorized and auditable.
- Evals cover outcome, coordination, tools, synthesis, safety, memory/knowledge where used, cost, and recovery.
- SLOs, budgets, dashboards, alerts, and runbooks are operational.
- Release, rollback, kill switches, backup/restore, and decommissioning are tested.
- Owners accept residual risk and known limitations.

---

