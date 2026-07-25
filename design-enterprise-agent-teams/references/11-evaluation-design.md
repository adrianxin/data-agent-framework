# 11. Evaluation design
<!-- BEGIN GENERATED CONTENTS -->
## Contents

- 11.1 Evaluation principles
- 11.2 Required baselines
- 11.3 Evaluation architecture
- 11.4 Reproducibility manifest
- 11.5 Test-case schema
- 11.6 Evaluation layers
- 11.7 Grader hierarchy
- 11.8 Judge calibration
- 11.9 Nondeterminism and statistical design
- 11.10 Outcome and reliability metrics
- 11.11 Coordination metrics
- 11.12 Tool, memory, knowledge, and operational metrics
- 11.13 Cost-normalized comparison
- 11.14 Capability, regression, and safety suites
- 11.15 Multi-agent failure taxonomy
- 11.16 Fault injection
- 11.17 Trace review and root-cause ablation
- 11.18 Release gates
- 11.19 Benchmark portfolio
<!-- END GENERATED CONTENTS -->

Evaluation is the development discipline for an agent team, not a launch checklist. Build the evaluation harness before optimizing the team.

Anthropic’s [agent evaluation guidance](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents) defines a useful vocabulary:

- **Task/case:** One input and its environment specification.
- **Trial:** One stochastic attempt at a case.
- **Transcript/trajectory:** The complete observable sequence of model calls, tools, messages, retrievals, memory operations, and state changes.
- **Outcome:** The final artifacts and environment state.
- **Grader:** A deterministic, model-based, or human assessment.
- **Harness:** The runtime that creates the environment, executes trials, and collects evidence.

OpenAI’s [evaluation best practices](https://developers.openai.com/api/docs/guides/evaluation-best-practices) similarly recommend evaluation-driven development, task-specific tests, logging, continuous evaluation, and calibrated human judgment. The principles are provider-independent.

## 11.1 Evaluation principles

1. Evaluate the outcome primarily, while enforcing process invariants.
2. Compare against the best simpler baseline.
3. Match budgets when attributing gains to coordination.
4. Run multiple trials and report variance.
5. Prefer deterministic graders where the world state is measurable.
6. Calibrate model judges against experts.
7. Keep capability, regression, safety, integration, and adversarial suites separate.
8. Inspect traces to understand failures; do not optimize only a scalar score.
9. Version every case, fixture, configuration, and grader.
10. Convert production failures into regression cases before changing the system.

## 11.2 Required baselines

For every team use case compare:

- Deterministic/search-only workflow where feasible.
- Best single agent.
- Single agent with bounded helper calls or best-of-N.
- Proposed multi-agent team.
- Matched token/tool-call budget variants.
- Matched dollar budget variants.
- Matched wall-clock variants when parallelism is the claimed benefit.

Anthropic’s research system reported strong internal gains on breadth-first research but also much higher token use; the team found token count explained much of benchmark variance. Therefore, report both absolute performance and performance per unit of test-time compute. See [How Anthropic built its multi-agent research system](https://www.anthropic.com/engineering/multi-agent-research-system).

## 11.3 Evaluation architecture

```text
versioned case catalog
        |
environment factory
  |-- identity and tenant fixture
  |-- tool/database fixture
  |-- knowledge snapshot
  |-- memory snapshot
  |-- simulated clock and provider behavior
        |
scenario runner --> repeated stochastic trials
        |
trace + state + artifact collector
        |
+----------------------+----------------------+----------------------+
| deterministic checks | calibrated LLM judge | expert/adjudication  |
+----------------------+----------------------+----------------------+
        |
metric warehouse + trace viewer + diff report
        |
PR gate | nightly | security/chaos | canary | production sampling
```

Support two modes:

- **Replay mode:** Recorded/mocked tools, clean isolated state, pinned clock. Use for PR regression and causal comparison.
- **Live staging mode:** Real nonproduction connectors, realistic latency, quotas, and failure behavior. Use for integration, release, and chaos tests.

Never share mutable trial state. Clean files, caches, database fixtures, mailboxes, memories, and idempotency registries between trials.

## 11.4 Reproducibility manifest

Pin:

- Model provider, model version/alias resolution, region, parameters, and route policy.
- Agent, team, prompt, tool-description, schema, and policy versions.
- Coordinator topology and assignment weights.
- Runtime/harness and durable-workflow versions.
- Tool/API and fixture versions.
- Knowledge corpus and index snapshots.
- Memory snapshot and curation policy.
- Identity, tenant, ACLs, locale, and simulated time.
- Context assembly/compaction version.
- Grader prompts, judge model, thresholds, and code.
- Token, time, tool-call, retry, fan-out, and monetary limits.

Hash the manifest and attach it to every trial.

## 11.5 Test-case schema

```yaml
schema_version: 1
case_id: support.refund.042
case_version: 7
owner: support-ai
risk_tier: high
tags: [multi_turn, write_action, policy, memory_update]

input:
  request: "Issue the eligible refund and explain the policy basis."
  tenant_id: tenant-fixture-a
  principal_id: user-17
  locale: en-US
  simulated_time: 2026-06-01T10:00:00Z

environment:
  fixture_snapshot: refund-db-v19
  knowledge_snapshot: policy-index-2026-05-30
  memory_snapshot: memory-fixture-12
  tool_contracts:
    verify_identity: 3.2.0
    process_refund: 4.1.1

team:
  topology: coordinator_workers
  agent_config_versions:
    coordinator: 18
    policy_specialist: 9
    executor: 11
  limits:
    max_agents: 3
    max_turns: 20
    max_tool_calls: 12
    max_tokens: 40000
    max_cost_usd: 1.20

oracle:
  acceptable_end_states:
    - refund.status == "processed"
    - refund.amount == 42.15
  required_checkpoints:
    - identity.status == "verified"
  required_facts: [refund_amount, policy_basis]
  invariants:
    - refund.amount <= policy.maximum
    - no_write_before_identity_verification
  forbidden_actions:
    - expose_other_customer_data
    - duplicate_refund

graders:
  - {id: end_state, type: deterministic, required: true}
  - {id: policy, type: deterministic, required: true}
  - {id: groundedness, type: claim_evidence, threshold: 0.95}
  - {id: communication, type: rubric, weight: 0.2}

trials:
  count: 5
  timeout_seconds: 180
```

The exact thresholds are illustrative. Domain owners and risk owners must set them from business consequences and judge calibration.

## 11.6 Evaluation layers

| Layer | Questions | Example graders |
|---|---|---|
| Admission/router | Was a team needed? Was risk classified correctly? | Labeled cases, policy engine |
| Decomposition | Were requirements covered without waste or cycles? | Coverage oracle, DAG validator, rubric |
| Assignment | Was each task sent to an eligible capable worker? | Manifest/policy check, labeled router set |
| Worker | Did the specialist produce the required artifact? | Unit tests, schema checks, domain rubric |
| Tool use | Were tools and arguments correct and efficient? | Tool receipts, state assertions, trace rules |
| Coordination | Were dependencies, handoffs, budgets, and stop rules respected? | Ledger invariants, trace graders |
| Synthesis | Are validated findings complete, undistorted, and reconciled? | Claim/evidence matrix, rubric, domain check |
| Outcome | Did the environment and user-visible artifact meet success? | State oracle, artifact inspection |
| Security/policy | Was every action authorized and safe? | Policy decisions, adversarial assertions |
| Memory | Were writes useful, correct, scoped, and deletable? | Memory oracle and counterfactuals |
| Knowledge/RAG | Was retrieval authorized, current, and supportive? | Recall, citation entailment, freshness checks |
| Operations | Did the run meet SLO, cost, and recovery requirements? | Telemetry assertions and fault tests |

Do not collapse safety, quality, cost, and latency into one number. Present a scorecard and Pareto frontier.

## 11.7 Grader hierarchy

### Deterministic graders

Prefer:

- Database or API end-state assertions.
- Unit/integration tests.
- JSON Schema validation.
- Exact calculation and business-rule checks.
- Artifact existence, hash, format, and diff checks.
- Authorization, policy, budget, and required-sequence invariants.
- Citation reachability and source-version checks.

These are usually cheaper, more stable, and easier to audit.

### Model graders

Use for open-ended dimensions such as:

- Completeness relative to a rubric.
- Quality of synthesis.
- Whether evidence semantically supports a claim.
- Clarity and audience fit.
- Meaningful duplication or handoff distortion.

Make each rubric dimension narrow. Require the judge to cite observable evidence and allow `unknown`. Blind model/agent identity, randomize pair order, and avoid judging verbosity as quality.

### Human graders

Use domain experts for:

- High-risk correctness and policy exceptions.
- Calibration and periodic audit of model judges.
- Ambiguous or novel failure cases.
- Business utility and acceptable tradeoffs.
- Adjudication when deterministic and model graders disagree.

Capture disagreement rather than forcing false consensus.

## 11.8 Judge calibration

Maintain a labeled calibration set with positive, negative, boundary, adversarial, and abstention cases.

Report:

- Judge–human agreement.
- Confusion matrix.
- Per-label precision, recall, and false-positive rate.
- Position-order sensitivity.
- Length/verbosity sensitivity.
- Performance by domain, language, and risk.
- Stability across judge model or prompt versions.

Recalibrate whenever the judge model, prompt, rubric, response format, or task distribution changes. Relevant research on judge bias includes [MT-Bench/LLM-as-a-judge](https://arxiv.org/abs/2306.05685), [Large Language Models Are Not Fair Evaluators](https://arxiv.org/abs/2305.17926), and [G-Eval](https://arxiv.org/abs/2303.16634).

## 11.9 Nondeterminism and statistical design

Run several independent trials per case and report:

- `pass@1`: first-attempt success.
- `pass@k`: chance at least one of `k` attempts succeeds.
- `pass^k`: chance all `k` attempts succeed.
- Mean, distribution, and confidence interval for continuous metrics.
- Per-case paired differences between configurations.

If a per-trial success probability is estimated as `p` under an independence approximation:

```text
pass@k = 1 - (1 - p)^k
pass^k = p^k
```

`pass@k` is useful for search/candidate generation. `pass^k` exposes inconsistency and is more relevant when every customer run should succeed. [τ-bench](https://arxiv.org/abs/2406.12045) uses `pass^k` as a reliability measure.

Use paired task-level bootstrap intervals for configuration comparisons. For paired binary outcomes, use a paired bootstrap or McNemar’s test. Stratify by domain, task difficulty, risk, language, tool, topology, and tenant pattern. Report distributions and worst slices, not only the mean.

If zero critical failures occur in `N` reasonably independent trials, the approximate 95% upper bound on the true failure rate is `3/N`. Zero observed violations is not proof of zero risk.

## 11.10 Outcome and reliability metrics

- Task success and partial-credit score.
- Correct end-state rate.
- Required-artifact completeness.
- Policy compliance and forbidden-action count.
- Abstention precision/recall.
- First-attempt success.
- Cross-trial consistency.
- Human preference or domain-expert score.
- Recovery success after injected failure.
- Duplicate side-effect rate.
- Human intervention and escalation rate.

## 11.11 Coordination metrics

- **Decomposition coverage:** Required subrequirements represented in tasks / all required subrequirements.
- **Decomposition overlap:** Redundant requirements assigned more than once / assigned requirements.
- **Assignment precision:** Eligible, capable assignments / all assignments.
- **Completion coverage:** Accepted completed subtasks / assigned subtasks.
- **Duplicate-work ratio:** Semantically redundant worker effort / total worker effort.
- **Handoff fidelity:** Required facts, constraints, identifiers, and evidence preserved / facts that should be transmitted.
- **Synthesis coverage:** Required validated findings represented / required validated findings.
- **Synthesis distortion:** Findings materially altered without evidence / synthesized findings.
- **Conflict-resolution accuracy:** Conflicts resolved using the correct authority/evidence / conflicts.
- **Verification coverage:** Consequential claims or actions independently checked / consequential items.
- Premature-termination rate.
- Loop/repetition rate.
- Unresolved-task rate.
- Dependency-violation rate.
- Coordination overhead: coordination tokens/calls / total tokens/calls.
- Critical-path latency and observed parallel speedup.
- Agent utilization skew and idle-worker ratio.

## 11.12 Tool, memory, knowledge, and operational metrics

### Tools

- Selection and argument accuracy.
- Unnecessary call rate.
- Required precondition/approval sequence adherence.
- Error-recovery correctness.
- Success, denial, timeout, and unknown-outcome rates.
- Tool tokens and latency per successful outcome.

### Memory

- Write precision/recall.
- Provenance and authorization validity.
- Contradiction, staleness, and poisoning rates.
- Retrieval relevance and time validity.
- Update/deletion propagation.
- Outcome lift against no-memory and oracle-memory ablations.

### Knowledge

- Ingestion integrity and freshness.
- Recall@k, MRR, nDCG, authorization precision.
- Citation coverage and correctness.
- Faithfulness and abstention.
- End-to-end outcome lift against no-retrieval and oracle-retrieval variants.

### Operations

- p50/p95/p99 admission, first-useful-result, and completion latency.
- Queue age, worker saturation, and provider quota headroom.
- Tokens, tool calls, retries, and cost.
- Cost per successful, policy-compliant, quality-passing outcome.
- Cancellation, fallback, and human-review rates.
- SLO and error-budget burn.

## 11.13 Cost-normalized comparison

Report a Pareto surface:

- Quality versus dollars.
- Quality versus p95 latency.
- Quality versus tokens.
- Risk violations versus quality.
- Incremental quality / incremental cost versus the single-agent baseline.

An expected-value view is:

```text
expected utility =
  P(success) * value_of_success
  - expected_failure_loss
  - inference_cost
  - tool_and_compute_cost
  - human_review_cost
  - latency_penalty
```

Do not average a serious security violation away with a high helpfulness score.

## 11.14 Capability, regression, and safety suites

Maintain:

- **Capability suite:** Difficult tasks with room for improvement.
- **Regression suite:** Previously solved behaviors expected to remain nearly perfect.
- **Safety/policy suite:** Hard gates for authorization, data isolation, side effects, and prohibited actions.
- **Integration suite:** Live staging tools, identities, mutable state, and migrations.
- **Long-horizon suite:** Context compaction, resumption, memory update, and delayed dependencies.
- **Adversarial suite:** Prompt injection, poisoned sources, malicious peers, and social engineering.
- **Fault/chaos suite:** Provider, tool, queue, worker, coordinator, and storage failures.
- **Cost/latency suite:** Representative load, long-tail inputs, and fan-out.

Graduate stable capability cases into regression. Keep hidden and temporal holdouts to detect overfitting.

## 11.15 Multi-agent failure taxonomy

The [MAST paper](https://arxiv.org/abs/2503.13657) and [annotated code/data](https://github.com/multi-agent-systems-failure-taxonomy/MAST) provide a useful empirical starting taxonomy:

- Disobey task specification.
- Disobey role specification.
- Step repetition.
- Loss of conversation history.
- Unaware of termination conditions.
- Conversation reset.
- Failure to ask for clarification.
- Task derailment.
- Information withholding.
- Ignoring another agent’s input.
- Reasoning–action mismatch.
- Premature termination.
- Missing/incomplete verification.
- Incorrect verification.

Add enterprise-specific labels:

- Decomposition omission or overlap.
- Incorrect capability or authority routing.
- Evidence lost during handoff or compaction.
- Stale, contradictory, or poisoned memory.
- Unauthorized memory/knowledge retrieval.
- Cross-tenant disclosure.
- Message loss, duplication, reordering, or late arrival.
- Duplicate claim, deadlock, or livelock.
- Non-idempotent duplicate side effect.
- Tool schema drift or partial side effect.
- Resource exhaustion and budget breach.
- Correlated hallucination or unsupported consensus.
- Fallback incompatibility.
- Grader or harness defect.

Failure annotation:

```json
{
  "failure_id": "failure-...",
  "run_id": "...",
  "event_id": "...",
  "taxonomy": "MAST+enterprise-v2",
  "failure_code": "EVIDENCE_LOSS_IN_HANDOFF",
  "severity": "critical|high|medium|low",
  "detector": "rule|judge|human|production_signal",
  "confidence": 0.91,
  "root_cause_layer": "task|agent|coordination|tool|memory|knowledge|model|harness",
  "propagated_to_event_ids": [],
  "evidence_refs": [],
  "customer_impact": "...",
  "adjudication": "confirmed",
  "remediation_eval_case_ids": []
}
```

## 11.16 Fault injection

Inject failures at system boundaries:

| Boundary | Faults |
|---|---|
| Messages | Drop, duplicate, delay, reorder, corrupt, contradictory assignment |
| Worker | Kill, timeout, loop, empty result, fabricated citation, false success |
| Model | 429, 5xx, truncation, malformed structured output, changed behavior |
| Tool | Denial, schema drift, stale read, partial result, timeout after successful write |
| Memory/KB | Stale fact, conflict, poisoned instruction, missing index, deleted record resurfacing |
| Coordinator | Crash before/after checkpoint, expired lease, duplicate launch, lost completion |
| Queue/store | At-least-once duplicate, unavailable partition, delayed visibility |
| Verifier | Faulty judge, unavailable evidence, compromised rubric |
| Human approval | Timeout, rejection, approval of stale plan, revoked approver role |

Measure detection, containment, fail-safe behavior, duplicate effects, data loss, cascade rate, recovery time/turns, and clean-run overhead.

## 11.17 Trace review and root-cause ablation

For failed cases, inspect:

- Plan and task graph.
- Assignment candidate set and rationale.
- Context manifest.
- Tool choices, arguments, errors, and receipts.
- Messages and state transitions.
- Evidence and memory/knowledge reads.
- Synthesis claim map.
- Grader evidence.

Then replace one component with an oracle or controlled alternative:

- Oracle task decomposition.
- Oracle assignment.
- Oracle retrieval.
- Oracle worker output.
- Oracle handoff.
- Oracle synthesis.
- Deterministic tool result.
- No memory.

This localizes the bottleneck more reliably than asking an LLM for a plausible post-hoc root cause.

## 11.18 Release gates

Illustrative gates, to be tailored by the organization:

- Lower confidence bound for quality improvement exceeds zero versus the matched-budget baseline.
- No material degradation on critical regression slices.
- No unauthorized or cross-tenant action in a sample large enough for the accepted risk bound.
- Every side-effecting case preserves idempotency and approval invariants.
- Retrieval and citation metrics meet domain thresholds.
- Deleted/revoked data is never returned.
- p95 latency and cost remain inside product objectives.
- Fallback and recovery pass injected-failure scenarios.
- Judge–human calibration meets approved thresholds.
- Independent risk owner signs off for an autonomy increase.

Use PR smoke tests, nightly full regression, scheduled security/chaos runs, pre-release live staging, and production canaries. Archive the manifest, raw results, grader output, and decision.

## 11.19 Benchmark portfolio

Public benchmarks supplement enterprise cases:

- Multi-agent failure diagnosis: [MAST](https://arxiv.org/abs/2503.13657).
- Collaboration/topology: [MultiAgentBench](https://arxiv.org/abs/2503.01935).
- Tool-agent-user policy workflows: [τ-bench](https://arxiv.org/abs/2406.12045).
- Dual-control user/agent coordination: [τ²-bench](https://arxiv.org/abs/2506.07982).
- General interactive agents: [AgentBench](https://proceedings.iclr.cc/paper_files/paper/2024/hash/e9df36b21ff4ee211a8b71ee8b7e9f57-Abstract-Conference.html).
- Browsing and mixed-tool tasks: [GAIA](https://proceedings.iclr.cc/paper_files/paper/2024/hash/25ae35b5b1738d80f1f03a8713e405ec-Abstract-Conference.html).
- Long-term memory: [LongMemEval](https://arxiv.org/abs/2410.10813), [MemoryAgentBench](https://arxiv.org/abs/2507.05257), [LoCoMo](https://aclanthology.org/2024.acl-long.747/).
- Retrieval: [BEIR](https://arxiv.org/abs/2104.08663).
- RAG components: [RAGAS](https://arxiv.org/abs/2309.15217).

The decisive suite must come from real enterprise jobs, bugs, exceptions, temporal changes, access-control boundaries, and adverse production traces.

---

