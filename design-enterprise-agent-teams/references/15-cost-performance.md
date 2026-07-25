# 15. Cost and performance optimization
<!-- BEGIN GENERATED CONTENTS -->
## Contents

- 15.1 Total cost model
- 15.2 Why team cost compounds
- 15.3 Budget hierarchy
- 15.4 Admission and complexity routing
- 15.5 Model routing
- 15.6 Context and token efficiency
- 15.7 Caching
- 15.8 Coordination efficiency
- 15.9 Verification efficiency
- 15.10 Batching and priority
- 15.11 Cost telemetry and chargeback
- 15.12 Cost anomaly controls
- 15.13 Cost/quality decision
<!-- END GENERATED CONTENTS -->

Optimize **cost per successful, policy-compliant, quality-passing outcome**. A cheap failed run and an expensive unused worker are both waste.

## 15.1 Total cost model

```text
total run cost =
  model input + output + cache charges
  + embedding and reranking
  + external tool/API fees
  + agent compute/sandbox time
  + workflow, queue, database, and artifact storage
  + telemetry and evaluation
  + human approval/review
  + expected retry and failure-recovery cost
```

Keep current provider prices, limits, discounts, and model capabilities in a versioned registry. Do not hardcode them into orchestration logic or this guide.

## 15.2 Why team cost compounds

Cost grows with:

- Number of active agents.
- Repeated system/tool/context prefixes.
- Peer messages and coordinator summaries.
- Duplicate or speculative work.
- Long-running transcripts and compaction.
- Verification and revision loops.
- Retries and fallbacks.
- Large tool and retrieval results.
- Fan-out across expensive models.

Parallelism can reduce wall-clock time while increasing total cost.

## 15.3 Budget hierarchy

Enforce:

- Organization/provider monthly and daily budget.
- Product/team budget.
- Tenant and use-case quota.
- Concurrent-run and provider-rate quotas.
- Per-run token, tool-call, wall-clock, retry, fan-out, and currency limits.
- Per-task and per-agent allocation.
- Reserved synthesis, verification, and recovery budget.

Budget checks occur at admission, plan validation, task leasing, every model/tool call, fallback, and revision. Use fixed-precision money values and a canonical internal currency plus billing-source currency.

## 15.4 Admission and complexity routing

Before launching a team, estimate:

- Expected task value.
- Complexity and branch independence.
- Risk and verification cost.
- Single-agent confidence.
- Predicted fan-out, tokens, tools, duration, and spend.

Route:

```text
deterministic/search
 -> one structured model call
 -> single agent
 -> single agent with one helper
 -> small team
```

Escalate only when the expected value of added quality or latency exceeds incremental cost and risk.

## 15.5 Model routing

Use a measured router:

- Cheapest model that passes quality/safety thresholds for classification, extraction, formatting, or simple worker tasks.
- Strong coordinator only when decomposition or synthesis requires it.
- Specialist model by domain/tool capability where evaluations support it.
- Stronger model for one disputed step rather than rerunning the entire team.
- Independent verifier model when correlated error matters.
- Provider/region only if permitted for the data.

Evaluate routing accuracy, false-cheap and false-expensive decisions, downstream quality, and total cost. Route policies are versioned release artifacts.

## 15.6 Context and token efficiency

- Assemble only task-relevant state.
- Send artifact references plus structured summaries rather than full worker histories.
- Use search-then-fetch tools.
- Bound and compress tool responses.
- Deduplicate retrieved chunks.
- Keep stable system/tool content together to improve prefix caching.
- Retrieve memory/knowledge just in time.
- Compact long sessions with verified structured state.
- Avoid broadcasting peer messages.
- Precount or estimate tokens before dispatch.
- Reserve output capacity and fail early on oversized inputs.

## 15.7 Caching

Cache only when authorization, freshness, and provenance permit:

- Stable prompt/tool prefixes.
- Deterministic tool reads.
- Retrieval candidates/reranking.
- Parsed documents and embeddings.
- Content-addressed artifacts.
- Safe model outputs for identical bounded requests where policy allows.

Cache key must include relevant:

- Tenant/authorization scope.
- Input and context hash.
- Model/tool/prompt/policy version.
- Knowledge and memory snapshot.
- Locale and effective time.

Invalidate on source, ACL, policy, model, tool, memory, or deletion changes. A cross-user cache hit without equivalent authority is a data leak.

Provider-specific examples include Anthropic’s [prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching); treat current prices and semantics as registry data.

## 15.8 Coordination efficiency

- Start with two or three workers.
- Cap depth at one.
- Require estimated information gain for speculative tasks.
- Prefer disjoint ownership and evidence scopes.
- Deduplicate the proposed plan before dispatch.
- Cancel stragglers when enough evidence exists.
- Stop search when coverage/sufficiency gates pass.
- Avoid peer debate unless the eval shows benefit.
- Reuse validated, content-addressed artifacts.
- Reserve the coordinator for planning, conflict resolution, and synthesis—not redundant research.

Track unused result ratio, duplicate-work ratio, coordination-token ratio, and straggler waste.

## 15.9 Verification efficiency

Use risk-based verification:

- Deterministic checks first.
- Verify consequential claims and actions, not every stylistic sentence.
- Sample low-risk repetitive cases after confidence is established.
- Invoke a model verifier only where deterministic evidence is insufficient.
- Give the verifier a bounded claim/evidence set.
- Stop after one targeted revision unless policy requires human review.

## 15.10 Batching and priority

- Batch embeddings, document enrichment, offline evaluations, memory curation, and noninteractive synthesis.
- Separate interactive and batch quotas/queues.
- Use provider batch APIs only when data and latency policy allow.
- Schedule capability sweeps and large reindexing outside peak windows.
- Backfill gradually with tenant and provider rate controls.

## 15.11 Cost telemetry and chargeback

Tag every cost with:

- Tenant and product.
- Use case and risk tier.
- Run/task/agent/team version.
- Model route/provider/region.
- Tool and knowledge/memory service.
- Experiment or production status.
- Success/quality/policy outcome.

Report:

- Cost per admitted run.
- Cost per successful run.
- Cost per quality-passing and policy-compliant success.
- Cost per business outcome.
- Cost by team component.
- Retry and fallback waste.
- Abandoned/unused worker cost.
- Cache savings.
- Human-review cost.
- Incremental team cost versus single-agent lift.

The [FinOps FOCUS specification](https://focus.finops.org/) can help normalize model, cloud, SaaS, and tool charges.

## 15.12 Cost anomaly controls

Alert or contain when:

- Projected run spend exceeds plan.
- Fan-out/task creation spikes.
- Tokens per task or tool result size changes sharply.
- Retry/fallback rates surge.
- Cache hit rate collapses.
- A tenant or version deviates from its normal cost distribution.
- Quality is flat while cost increases.
- Provider price/capability registry is stale.

Containment order:

1. Cancel speculative tasks.
2. Stop revisions.
3. Reduce fan-out.
4. Use a smaller approved route for remaining low-risk work.
5. Disable optional enrichment.
6. Return partial/defer.
7. Stop the run.

## 15.13 Cost/quality decision

Approve the team only if it lies on the organization’s accepted Pareto frontier. A useful decision record states:

- Baseline and team success/quality with confidence intervals.
- Baseline and team p95 latency.
- Baseline and team cost per success.
- Safety and human-review changes.
- Business value of the incremental outcomes.
- Traffic forecast and worst-case budget.
- Conditions that trigger downshift to a simpler design.

---

