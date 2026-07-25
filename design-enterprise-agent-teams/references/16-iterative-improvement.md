# 16. Iterative improvement
<!-- BEGIN GENERATED CONTENTS -->
## Contents

- 16.1 Improvement loop
- 16.2 Feedback sources
- 16.3 Root-cause process
- 16.4 Improvement artifact
- 16.5 Change rules
- 16.6 Safe prompt and skill improvement
- 16.7 Experimentation in production
- 16.8 Improvement metrics
- 16.9 Periodic architecture review
<!-- END GENERATED CONTENTS -->

Production agents will reveal failure modes that offline design cannot predict. Improve through evidence, controlled experiments, and versioned releases—not autonomous prompt mutation.

## 16.1 Improvement loop

```text
production and evaluation traces
  -> redact and sample
  -> cluster + taxonomy label
  -> prioritize by severity * frequency * exposure * cost
  -> reproduce as a failing evaluation case
  -> root-cause ablation
  -> smallest targeted change
  -> matched-budget repeated comparison
  -> full regression + safety + cost suites
  -> shadow/canary release
  -> monitor, promote, or roll back
  -> approved procedural lesson
```

The evaluation case comes before the fix. Otherwise the team cannot know whether the change solved the issue or merely changed the demonstration.

## 16.2 Feedback sources

Use:

- Explicit user rating with reason.
- Corrected final artifact or environment state.
- User abandonment or immediate rework.
- Human approver changes/rejections.
- Operator incident labels.
- Outcome and policy graders.
- Tool error and reconciliation data.
- Memory/knowledge freshness and citation failures.
- Cost, latency, fallback, and cancellation anomalies.
- Domain expert audits of sampled successes.

Do not interpret a thumbs-down alone as a specific root cause. Link feedback to the exact run/configuration and seek observable correction evidence.

## 16.3 Root-cause process

1. Confirm the evaluation harness and grader are correct.
2. Find the first event where behavior diverges from a valid path.
3. Assign a failure taxonomy and severity.
4. Determine whether the defect is in input, context, decomposition, assignment, model, tool, memory, retrieval, coordination, synthesis, policy, or infrastructure.
5. Run component ablations or oracle substitutions.
6. Measure how often the signature appears in production.
7. Choose the narrowest layer that can prevent recurrence.

Fix deterministic problems in code or schemas. Use prompt changes for behavior that genuinely requires model judgment.

## 16.4 Improvement artifact

```json
{
  "improvement_id": "imp-...",
  "failure_signature": "EVIDENCE_LOSS_IN_HANDOFF:v2",
  "supporting_run_ids": [],
  "root_cause_hypothesis": "...",
  "target_layer": "prompt|routing|tool|memory|retrieval|coordination|model|harness",
  "proposed_change": "...",
  "applicability_scope": [],
  "risk": "...",
  "eval_case_ids": [],
  "baseline_results": {},
  "candidate_results": {},
  "confidence": 0.88,
  "owner": "...",
  "review_status": "candidate|approved|rejected|deprecated",
  "expires_at": null
}
```

Link the change, evaluation report, reviewer, release version, canary, and rollback.

## 16.5 Change rules

- One causal hypothesis per experiment where practical.
- Compare on identical cases and fixtures.
- Match budgets unless budget is the independent variable.
- Repeat stochastic trials.
- Inspect regressions and changed behavior slices.
- Do not promote an average gain that introduces a critical failure.
- Recalibrate judges after judge changes.
- Rerun retrieval suites after corpus/parser/embedding/reranker changes.
- Rerun memory suites after extraction, curation, schema, or retention changes.
- Rerun tool suites after descriptions, schemas, permissions, or connector changes.
- Rerun coordination suites after topology, assignment, messaging, lease, or budget changes.

## 16.6 Safe prompt and skill improvement

Agent-generated reflections remain candidates. For a prompt/skill update:

1. Cite several supporting failures or a high-severity incident.
2. Define the intended behavioral change and affected scope.
3. Add positive and negative evaluation cases.
4. Check for conflicts with system policy and tool semantics.
5. Review the diff as code.
6. Run capability, regression, safety, cost, and judge-hacking suites.
7. Canary under a new immutable version.
8. Monitor for distribution shift and roll back if needed.

Never allow one successful run to rewrite active procedural memory.

## 16.7 Experimentation in production

- Use shadow mode for changes that should not affect the user or state.
- Use deterministic traffic assignment and record experiment cohort.
- Never allow both control and treatment to execute the same side effect.
- Split by stable unit such as tenant/user, not individual turns in one run.
- Guard high-risk users/actions from unapproved experiments.
- Define success, guardrail, sample-size, and stop criteria in advance.
- Stop immediately on security or correctness guardrail breach.

## 16.8 Improvement metrics

- Mean time from detection to labeled failure.
- Mean time from failure to regression case.
- Mean time to verified fix.
- Failure recurrence rate.
- Regression escape rate.
- Production incidents represented in the eval catalog.
- Capability-suite saturation.
- Quality improvement per dollar and engineer-hour.
- Canary rollback rate.
- Procedural-candidate precision and deprecation rate.
- Percentage of changes with causal ablation evidence.

## 16.9 Periodic architecture review

Quarterly or after material change, reassess:

- Whether a team still outperforms a simpler design.
- Whether agent roles remain distinct.
- Tool overlap and unused tools.
- Top coordination and context waste.
- Model/provider routes and fallback compatibility.
- Memory usefulness, staleness, and deletion.
- Knowledge freshness, ACL correctness, and retrieval lift.
- Evaluation representativeness and judge drift.
- On-call incidents and error-budget consumption.
- Unit cost and business value.
- Risk tier, autonomy, and required approvals.

Delete complexity that no longer earns its operational cost.

---

