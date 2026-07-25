# 12. Logging and observability
<!-- BEGIN GENERATED CONTENTS -->
## Contents

- 12.1 Trace hierarchy
- 12.2 Required correlation and version attributes
- 12.3 Structured event
- 12.4 Separate operational, audit, and content records
- 12.5 What to log
- 12.6 Core metrics
- 12.7 Dashboards
- 12.8 SLOs and alerts
- 12.9 Sampling and retention
- 12.10 Audit requirements
- 12.11 Trace review workflow
<!-- END GENERATED CONTENTS -->

An agent team is a distributed, stateful workflow system. Operators need to reconstruct what happened from observable decisions and effects without storing private reasoning or leaking sensitive content.

Use one distributed trace per run. Propagate trace context across queues, workflow signals, agent runtimes, model gateways, tool gateways, memory/knowledge services, artifact operations, and approvals.

## 12.1 Trace hierarchy

```text
agent.run
  admission
  policy.evaluate
  plan
    model.invoke
    plan.validate
  task.create *
  task.execute *
    agent.invoke
      context.assemble
      memory.retrieve
      knowledge.retrieve
      model.invoke *
      tool.execute *
      artifact.write *
      message.send *
    task.acceptance
  synthesize
    conflict.resolve *
    model.invoke
  verify
  outcome.commit
  memory.candidates
```

Use the hierarchy to separate critical-path time from the sum of parallel worker time.

OpenTelemetry’s Generative AI semantic conventions cover model, agent, tool, and retrieval telemetry. They remain under active development, so place an internal compatibility schema between application events and the current conventions. See the [OpenTelemetry semantic conventions](https://opentelemetry.io/docs/specs/semconv/) and [GenAI span conventions](https://github.com/open-telemetry/semantic-conventions-genai/blob/main/docs/gen-ai/gen-ai-spans.md).

## 12.2 Required correlation and version attributes

Carry:

- `trace_id`, `span_id`, and causal parent.
- `tenant_id`, `run_id`, `task_id`, `parent_task_id`, `attempt`.
- `message_id`, `artifact_id`, `operation_id`, and approval ID where applicable.
- Request subject, workload actor, and delegation-chain reference.
- Agent/team definition, prompt, policy, model-route, tool, schema, harness, and grader versions.
- Knowledge corpus/index snapshot and memory-policy version.
- Environment, region, sandbox class, and worker revision.
- Input/output/cache tokens, tool calls, duration, retries, and estimated/actual cost.
- Data classification, content-capture mode, and redaction policy.
- Status, error code, retryability, fallback route, and cancellation reason.

Avoid high-cardinality IDs as metric labels; keep them in logs/traces and aggregate metrics by bounded dimensions.

## 12.3 Structured event

```json
{
  "schema_version": "1.0",
  "timestamp": "2026-07-24T18:15:00Z",
  "event_type": "tool.authorization",
  "severity": "INFO",
  "trace_id": "...",
  "run_id": "...",
  "task_id": "...",
  "tenant_id": "...",
  "subject_id_hash": "...",
  "actor_id": "worker-17",
  "agent_version": "executor@11",
  "tool_version": "crm.customer.update@4.2.0",
  "policy_version": "customer-write@9",
  "decision": "allow",
  "outcome": "success",
  "attempt": 1,
  "deadline": "...",
  "idempotency_key_hash": "...",
  "data_classification": "confidential",
  "approval_id": "...",
  "latency_ms": 138,
  "usage": {
    "input_tokens": 512,
    "output_tokens": 82,
    "estimated_cost": {"amount": "0.0040", "currency": "USD"}
  }
}
```

Sanitize line breaks and untrusted strings to prevent log injection.

## 12.4 Separate operational, audit, and content records

| Record | Purpose | Characteristics |
|---|---|---|
| Operational telemetry | Debugging, performance, capacity, SLO | Redacted, sampled, engineering access, shorter retention |
| Security/audit ledger | Who authorized/performed what against which object and policy | Append-only or tamper-evident, restricted access, longer retention |
| Content-debug/eval corpus | Approved investigation and evaluation | Opt-in or policy-approved, encrypted, case-bound access, deletion workflow |

Do not turn ordinary application logs into a permanent prompt archive. The [OWASP Logging Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html) and [NIST SP 800-92](https://csrc.nist.gov/pubs/sp/800/92/final) recommend excluding secrets and sensitive values while protecting log integrity and access.

## 12.5 What to log

Log:

- Input/output schema and content hashes.
- Sanitized observable prompts or content references when policy allows.
- Task state transitions and their actors/reasons.
- Coordinator plan summaries and assignment reasons.
- Context manifest IDs and included source references.
- Tool names, sanitized arguments, authorization decisions, errors, and receipts.
- Memory candidates, curation decisions, and retrieval IDs.
- Knowledge queries, filters, chunk IDs, and corpus versions.
- Model route, token usage, cache usage, latency, and stop reason.
- Budget changes, warnings, and exhaustion.
- Human approval request, decision, scope hash, and expiry.
- Synthesis coverage, conflicts, and final gate results.

Do not log by default:

- Hidden chain-of-thought or private model reasoning.
- Passwords, API keys, access/refresh tokens, session cookies, or raw secrets.
- Full personal or regulated data unnecessary for operations.
- Complete retrieved documents.
- Reusable approval or capability tokens.
- Raw sandbox files.

Capture concise decision summaries and observable evidence instead of private reasoning.

## 12.6 Core metrics

### Traffic and outcome

- Admitted, rejected, queued, succeeded, partial, failed, cancelled, and expired runs.
- Outcomes by use case, risk tier, tenant tier, team/agent version, and model route.
- Correct end-state and online-eval pass rates.

### Latency

- Admission delay.
- Queue age.
- Time to first useful result.
- End-to-end p50/p95/p99.
- Task critical path versus total worker time.
- Model, retrieval, memory, tool, approval, and synthesis latency.

### Coordination

- Tasks/run, maximum fan-out/depth, peer messages, revisions, loops, duplicate work.
- Worker utilization, lease expiry, stragglers, and cancellation.
- Handoff and synthesis coverage.

### Reliability

- Provider/tool error, timeout, retry, circuit-open, and fallback rates.
- Unknown write outcome and reconciliation time.
- Duplicate-effect and compensation rates.
- Checkpoint resume and dead-letter counts.

### Security

- Policy denials.
- Cross-tenant access attempts.
- Prompt-injection and memory-poisoning detections.
- Abnormal egress or tool use.
- Approval rejection/expiry.
- Credential or capability-token anomalies.

### Cost

- Input/output/cache tokens.
- Model, tool, retrieval, compute, storage, telemetry, and human-review cost.
- Cost per success and quality-passing success.
- Retry waste, abandoned work, and unused worker output.

## 12.7 Dashboards

At minimum:

1. **Executive/product:** Volume, success, quality, p95 latency, cost/success, human escalation, incidents.
2. **On-call:** SLO burn, queue age, worker/provider/tool health, failures, fallbacks, circuits, expensive runs.
3. **Agent quality:** Eval slices by version, decomposition/assignment/tool/synthesis metrics, production drift.
4. **Security/governance:** Denials, high-risk writes, approvals, tenant-isolation signals, source/memory quarantine.
5. **FinOps:** Spend by tenant/use case/model/team/tool, cache rate, fan-out, retry waste, budget breaches.
6. **Memory/knowledge:** Freshness, write quality, retrieval quality, contradiction, poisoning, deletion SLO.

Every chart should link to trace examples and the exact configuration version.

## 12.8 SLOs and alerts

Define workload-specific service-level indicators:

- Eligible requests durably admitted.
- Accepted runs completed correctly by deadline.
- First-useful-result and completion latency.
- Side-effect correctness and nonduplication.
- Online audited quality.
- Knowledge/memory freshness.
- Cost per successful outcome.

Treat authorization and serious safety violations as control failures, not ordinary error-budget events.

Alert on:

- Fast and slow SLO burn.
- Oldest queue age and worker saturation.
- Provider/tool failure or fallback surge.
- Unknown write outcomes above threshold.
- Cross-tenant or prohibited-action signal.
- Abnormal fan-out, tokens, or spend.
- Quality/citation regression by deployed version.
- Memory poisoning, contradiction surge, or deletion failure.
- Knowledge freshness or ACL ingestion failure.

Pages should correspond to an immediate human action. Slow quality/cost drift may create tickets rather than pages.

Google’s [SLO guidance](https://sre.google/sre-book/service-level-objectives/) and [multiwindow burn-rate approach](https://sre.google/workbook/alerting-on-slos/) provide sound general operational practice.

## 12.9 Sampling and retention

Use tail-based sampling:

- Keep 100% of security events, high-risk writes, approvals, failures, quality regressions, unknown outcomes, unusually expensive runs, and canaries.
- Statistically sample ordinary successful runs.
- Retain aggregate metrics longer than detailed content.
- Store raw model or user content only under explicit policy with encryption and access logs.
- Apply tenant, legal hold, privacy, and deletion policies consistently across traces and eval corpora.

Maintain a content-free trace skeleton where possible: versions, hashes, IDs, timings, decisions, usage, and result classifications.

## 12.10 Audit requirements

For a consequential action, the audit chain should answer:

- Who requested it?
- Which agent/workload acted?
- What delegation and scopes were used?
- What exact target and version were affected?
- Which policy and tool versions evaluated the action?
- What evidence and plan were shown to the approver?
- Who approved, when, and for which hash?
- What idempotency key and connector performed the commit?
- What was the resulting state and reconciliation result?
- Which run output reported the action?

Use tamper-evident storage, retention controls, clock synchronization, and restricted audit access.

## 12.11 Trace review workflow

Provide a trace UI or query workflow that reconstructs:

```text
request
 -> admission and policy
 -> plan and DAG
 -> assignments
 -> each worker context and observable trajectory
 -> tools/retrieval/memory
 -> messages and artifacts
 -> synthesis claim graph
 -> verification
 -> outcome and side effects
```

Support comparison of two configuration hashes on the same evaluation case. Allow operators to export a redacted incident bundle and to convert a failing run into a replay fixture.

---

