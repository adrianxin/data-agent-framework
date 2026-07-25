# 13. Error handling, recovery, and fallback
<!-- BEGIN GENERATED CONTENTS -->
## Contents

- 13.1 Error taxonomy
- 13.2 Standard error envelope
- 13.3 Retry rules
- 13.4 Response matrix
- 13.5 Idempotency and unknown outcomes
- 13.6 Deadlines, timeouts, and budgets
- 13.7 Circuit breakers, bulkheads, and backpressure
- 13.8 Durable recovery
- 13.9 Compensation and sagas
- 13.10 Dead-letter, quarantine, and replay
- 13.11 Fallback ladder
- 13.12 Semantic fallback and verification
- 13.13 Degraded modes
- 13.14 Reliability tests
- 13.15 Required runbooks
<!-- END GENERATED CONTENTS -->

Reliability must surround nondeterministic reasoning with deterministic controls. Model calls can vary; state transitions, retries, authorization, deadlines, side effects, and recovery cannot be left to improvisation.

## 13.1 Error taxonomy

Classify:

- Input validation and schema.
- Authentication.
- Authorization and policy.
- Approval.
- Rate limit and quota.
- Transport, timeout, and provider/server failure.
- Tool business-rule/precondition.
- Unknown write outcome.
- Malformed model output.
- Semantic/quality failure.
- Coordination: lease, message, dependency, deadlock, livelock.
- Memory or knowledge integrity/freshness.
- Budget and deadline.
- Cancellation and human rejection.
- Harness, code, or infrastructure defect.

## 13.2 Standard error envelope

```json
{
  "error_id": "err-01J...",
  "code": "TOOL_TIMEOUT_UNKNOWN_OUTCOME",
  "category": "tool",
  "class": "transient_transport",
  "source": "crm.customer.update@4.2.0",
  "retryable": false,
  "unknown_outcome": true,
  "attempt": 2,
  "deadline": "...",
  "retry_after_ms": null,
  "correlation_id": "...",
  "idempotency_key_hash": "...",
  "safe_message": "The update outcome could not be confirmed.",
  "remediation": "Query operation status before another commit.",
  "details_ref": "encrypted-error://incident/..."
}
```

Keep internal diagnostics behind an access-controlled reference. The model should see only safe, actionable details.

## 13.3 Retry rules

- Put retries in one designated layer for each operation. Layered retries can multiply traffic.
- Propagate an end-to-end deadline and cancellation.
- Retry only failures classified as transient.
- Honor `Retry-After`.
- Use exponential backoff with full jitter.
- Limit attempts and total retry time, tokens, and cost.
- Retry model schema repair only a small fixed number of times.
- Change strategy rather than repeating an identical low-quality prompt.
- Never retry authorization, policy, or approval denial without a real state change.
- Record every retry and its incremental cost and latency.

Primary reliability references include [AWS guidance on timeouts, retries, and jitter](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/), [Microsoft transient-fault guidance](https://learn.microsoft.com/en-us/azure/architecture/best-practices/transient-faults), and [Google SRE on cascading failures](https://sre.google/sre-book/addressing-cascading-failures/).

## 13.4 Response matrix

| Failure | Retry? | Action |
|---|---:|---|
| Invalid input/schema | No identical retry | Correct once if deterministically repairable; otherwise return error |
| Authentication | No | Refresh through trusted broker or stop |
| Authorization/policy denial | No | Report boundary; request new authority only from a valid human flow |
| Approval required/expired | No | Pause and request/bind a current approval |
| 429 or transient 5xx | Bounded | Backoff with jitter; honor delay; then circuit/failover |
| Read-only tool timeout | Usually bounded | Retry or use labeled cache if policy permits |
| Write timeout with confirmed no effect | Bounded | Retry with same idempotency key |
| Write timeout with unknown outcome | No blind retry | Reconcile by operation/idempotency key |
| Version conflict | No | Reread, replan, reapprove if diff changes |
| Malformed model output | Bounded | One or two schema-repair calls; then fallback/human |
| Low-quality grader result | Not identical | Targeted revision, more evidence, stronger verifier, or stop |
| Expired worker lease | Reassign | Fence old worker; reconcile any possible effect |
| Coordinator/worker crash | Resume | Replay from durable checkpoint |
| Memory/KB integrity alert | No | Quarantine source/index; fail safe; security response |
| Budget/deadline exhausted | No | Cancel, checkpoint, partial/defer/human according to policy |

## 13.5 Idempotency and unknown outcomes

For every write persist:

```text
idempotency_key
canonical_request_hash
tenant + subject + target
status: accepted | executing | committed | compensated | unknown
result_or_receipt_ref
first_seen_at
last_updated_at
expiry
```

A repeated key with the same canonical request returns the original equivalent result. The same key with different content is a conflict. Retention must cover the maximum replay and recovery window.

A timeout after dispatch is not proof of failure. Query the downstream service by operation or idempotency key. If it cannot reconcile, require a human or a domain-specific safe procedure before another write. See [Making retries safe with idempotent APIs](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/).

## 13.6 Deadlines, timeouts, and budgets

Use an absolute run deadline and allocate:

```text
admission + planning
+ worker critical path
+ retry reserve
+ synthesis reserve
+ verification reserve
+ delivery margin
<= run deadline
```

Each downstream call receives the smaller of its service timeout and remaining run/task deadline. Reject new speculative work when it threatens reserved synthesis time or money.

Budget exhaustion is a normal terminal condition, not an exception to hide. Return a safe partial outcome with completed evidence when allowed.

## 13.7 Circuit breakers, bulkheads, and backpressure

Use:

- Circuit breakers scoped by provider/model/region/tool/tenant class.
- Separate interactive, batch, high-risk, and low-priority queues.
- Per-tenant and per-tool concurrency pools.
- Provider quota headroom.
- Admission control based on queue age and downstream saturation.
- Load shedding of speculative branches before required work.
- Worker pool autoscaling on queue age, active runs, quota headroom, and latency—not CPU alone.

References: [Circuit Breaker pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/circuit-breaker) and [Bulkhead pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/bulkhead).

## 13.8 Durable recovery

Persist:

- Append-only run and message events.
- Task graph and versions.
- Leases/fencing tokens.
- Context and artifact manifests.
- Model/tool activity requests and results.
- Side-effect receipts and reconciliation status.
- Budgets and deadlines.
- Approval states.

Recovery procedure:

1. Rehydrate workflow state from history/checkpoint.
2. Reconcile every in-flight side-effecting activity.
3. Expire or renew worker leases using fencing.
4. Reuse recorded results for completed activities. Redispatch only unfinished model/read operations under their explicit retry policy; count a model retry as a new billable attempt and reconcile every possibly started write before any retry.
5. Resume from the last committed logical transition.
6. Preserve the original run configuration bundle.

Never restart a compound run from scratch when it could duplicate effects or discard expensive validated work.

## 13.9 Compensation and sagas

For multi-system changes:

- Define a forward action, outcome check, and compensation for each step.
- Record compensation preconditions and expiry.
- Execute compensations in reverse dependency order when appropriate.
- Make compensation idempotent.
- Recognize that some effects—external messages, disclosed data, financial settlement—cannot truly be undone.
- Require stronger upfront approval for irreversible effects.

Do not describe a compensating action as a transaction rollback unless the domain guarantees it.

## 13.10 Dead-letter, quarantine, and replay

- Send repeatedly invalid tasks/messages to quarantine with reason and trace.
- Do not automatically replay policy denials, poison content, or unknown writes.
- Provide a reviewed replay operation that pins the original or explicitly selected configuration.
- Preserve idempotency keys and distinguish “resume same run” from “create new trial.”
- Limit replay permissions because it can repeat side effects or expose data.
- Track dead-letter age and ownership.

## 13.11 Fallback ladder

Preapprove fallback routes by task class:

```text
1. retry same deployment for classified transient failure
2. same approved model in another region
3. approved alternate model/provider
4. stronger model for one targeted step or verifier
5. simpler deterministic/single-agent mode
6. reduced read-only, cached, retrieval, or template mode
7. durable queue and defer
8. human operator
9. fail closed
```

Rules:

- Preserve tenant, residency, classification, tool, and authorization policy.
- Never send sensitive content to an unapproved region/provider for availability.
- Distinguish availability fallback from quality escalation.
- Pin and regression-test fallback versions, structured output, tool behavior, and safety.
- Label partial, stale, or fallback-generated results.
- Recompute expected cost and latency before escalation.
- Fail closed for high-risk writes.

## 13.12 Semantic fallback and verification

For a low-quality result:

1. Identify the failed acceptance dimension.
2. Ask the same worker for one targeted correction only if new feedback is available.
3. Retrieve missing evidence or invoke the appropriate specialist.
4. Use an independent verifier or stronger model on the disputed portion.
5. Stop at the revision budget.
6. Expose uncertainty or escalate.

Do not run open-ended producer/critic loops. Each iteration must have a changed input, a measurable target, and a deterministic cap.

## 13.13 Degraded modes

Define modes in advance:

- Read-only results with no enterprise writes.
- Retrieval-only answers with citations.
- Cached answer with visible freshness time.
- Deterministic template or rules engine.
- Single-agent execution with reduced fan-out.
- Deferred batch completion.
- Human-only workflow.

The response should state limitations, missing sources/tasks, staleness, and whether any side effect occurred.

## 13.14 Reliability tests

- Kill coordinator before and after every durable commit point.
- Kill worker before model call, after tool call, and before result commit.
- Deliver every message twice.
- Delay and reorder completions.
- Expire a lease while a worker is active.
- Return `429`, `500`, timeout-no-effect, and timeout-unknown-effect.
- Open circuits and remove one provider/region.
- Exhaust tokens, cost, tool calls, and wall-clock independently.
- Revoke authorization during a run.
- Reject or expire an approval after planning.
- Corrupt an artifact hash.
- Make memory and knowledge unavailable separately.
- Restore from backup and resume old-version runs.

Success means correct containment and recovery, not merely an eventual answer.

## 13.15 Required runbooks

Create and exercise runbooks for:

- Model provider outage or degraded quality.
- Tool/connector outage.
- Unknown or duplicate write.
- Runaway fan-out or spend.
- Stuck queue or mass lease expiry.
- Coordinator release defect.
- Credential compromise.
- Cross-tenant exposure.
- Prompt injection or memory poisoning.
- Bad knowledge ingestion.
- Erroneous bulk action.
- Audit/logging outage.
- Human approval service outage.

Each runbook names detection, immediate containment, kill switches, evidence preservation, recovery, user communication, and follow-up evaluation cases.

---

