# 5. Agent and team definitions
<!-- BEGIN GENERATED CONTENTS -->
## Contents

- 5.1 Agent definition contract
- 5.2 Team definition contract
- 5.3 Prompt structure
- 5.4 Coordinator responsibilities
- 5.5 Worker responsibilities
- 5.6 Verifier independence
<!-- END GENERATED CONTENTS -->

An enterprise agent is a versioned capability bundle, not a persona paragraph.

## 5.1 Agent definition contract

Each definition should include:

```yaml
api_version: enterprise.agents/v1
kind: AgentDefinition
metadata:
  id: security-reviewer
  version: 12
  owner: application-security
  lifecycle: production
spec:
  purpose: "Review bounded artifacts for authentication and authorization risks."
  model_policy: security-review-standard
  instruction_ref: prompts/security-reviewer@sha256:...
  output_schema_ref: schemas/security-review-result/v3
  allowed_task_types:
    - review.security
  tools:
    allow:
      - artifact.read
      - code.search
      - findings.create_draft
    deny:
      - repository.merge
      - deployment.apply
  data_scopes:
    - project.current
  memory:
    read_namespaces:
      - tenant/{tenant_id}/security-standards
    write_policy: candidates_only
  knowledge:
    collections:
      - secure-coding-standards
    max_classification: confidential
  runtime:
    isolation: container
    max_turns: 12
    wall_clock_seconds: 600
    max_tool_calls: 30
    max_parallel_tools: 4
  budgets:
    max_input_tokens: 120000
    max_output_tokens: 16000
    max_cost_usd: 4.00
  approvals:
    risk_tier: read_only
  telemetry:
    content_capture: redacted
  evaluation:
    required_suites:
      - security-review-regression
      - tool-policy-regression
```

Store money values in fixed-precision decimal units and make budget currencies configurable. The example amount is illustrative, not a recommendation.

## 5.2 Team definition contract

```yaml
api_version: enterprise.agents/v1
kind: TeamDefinition
metadata:
  id: change-review-team
  version: 7
  owner: engineering-platform
spec:
  coordinator: change-review-coordinator@18
  roster:
    - agent: security-reviewer@12
      min_instances: 0
      max_instances: 2
    - agent: correctness-reviewer@9
      min_instances: 0
      max_instances: 2
    - agent: test-reviewer@5
      min_instances: 0
      max_instances: 1
  topology:
    mode: coordinator_workers
    max_depth: 1
    max_active_workers: 4
    peer_messages: bounded
  synthesis:
    agent: change-review-coordinator@18
    verifier: final-review-verifier@4
    conflict_policy: verify_material_conflicts
  budgets:
    max_tasks: 12
    max_wall_clock_seconds: 1200
    max_cost_usd: 15.00
  completion:
    require_all_critical_tasks: true
    allow_partial_noncritical: true
```

## 5.3 Prompt structure

Keep prompts lean, explicit, and versioned:

1. Purpose and scope.
2. Authoritative rules and autonomy boundary.
3. Available tools and when to use them.
4. Task contract and acceptance criteria.
5. Evidence and provenance requirements.
6. Error, uncertainty, and escalation behavior.
7. Output schema.
8. Stop conditions.

Do not repeat platform policy in every prompt. Enforce it in code and provide the agent a concise explanation of the boundary. Anthropic’s context-engineering guidance recommends the smallest high-signal context that fully specifies desired behavior, with minimal overlapping tools and just-in-time retrieval. See [Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents).

## 5.4 Coordinator responsibilities

The coordinator may:

- Clarify the objective within defined rules.
- Propose a task graph.
- Choose from an approved roster.
- Provide task-specific context.
- Monitor structured progress.
- Ask for bounded follow-up work.
- Compare evidence and synthesize results.
- Request verification when confidence is low.

The coordinator must not:

- Expand the run’s authority.
- Grant tool access.
- Increase budget above policy.
- Mark a task complete without an acceptance gate.
- Treat worker messages as trusted user approval.
- Write directly to trusted procedural memory.
- Create unbounded nested teams.
- Hide partial failures in a confident final answer.

## 5.5 Worker responsibilities

Each worker:

- Accepts or rejects a task based on capability and missing prerequisites.
- Works only inside the task boundary.
- Emits progress at meaningful milestones, not stream-of-consciousness updates.
- Stores large work in artifacts and sends references.
- Separates facts, inferences, assumptions, and unresolved questions.
- Returns evidence and validation results.
- Stops at task budget or deadline.
- Does not claim global completion.

## 5.6 Verifier independence

A verifier should not simply repeat the producing worker’s prompt and context. Give it:

- Acceptance criteria.
- The candidate result and evidence.
- Relevant source artifacts.
- Known risk areas.
- A distinct prompt and, when justified, a different model or deterministic checker.

Do not expose the producer’s hidden reasoning. Verify observable outputs, tool receipts, sources, and environment state.

---

