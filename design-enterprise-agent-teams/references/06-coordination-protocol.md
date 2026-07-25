# 6. Agent coordination protocol
<!-- BEGIN GENERATED CONTENTS -->
## Contents

- 6.1 Select a topology deliberately
- 6.2 Protocol roles
- 6.3 Run state machine
- 6.4 Task state machine
- 6.5 Durable task contract
- 6.6 Planning and decomposition
- 6.7 Assignment and scheduling
- 6.8 Durable messaging
- 6.9 Context manifest and handoff
- 6.10 Artifact ownership and concurrent work
- 6.11 Backpressure, deadlines, and cancellation
- 6.12 Synthesis protocol
- 6.13 Completion and partial success
- 6.14 Coordinator loop pseudocode
- 6.15 Protocol conformance tests
- 6.16 Interoperability boundaries: MCP and A2A
<!-- END GENERATED CONTENTS -->

The coordination protocol is the heart of the system. It must turn an ambiguous objective into durable, bounded, observable work without making free-form chat the control plane.

The recommended default topology is **central coordinator with one level of workers**:

- The coordinator owns the global objective, task graph, budget allocation, and synthesis.
- Workers own only their leased tasks.
- Workers may send typed evidence or questions directly to peers when policy allows, but they cannot create new authority or silently change the plan.
- Code validates every state transition and resource limit.
- A verifier is invoked for material uncertainty, conflict, or high-risk output.

This topology matches the strongest parts of Claude Code’s lead/teammate model while avoiding unbounded delegation and ambiguous ownership. It also aligns with the orchestrator-worker pattern described in [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents) and Anthropic’s [multi-agent research system](https://www.anthropic.com/engineering/multi-agent-research-system).

## 6.1 Select a topology deliberately

| Topology | Use when | Avoid when |
|---|---|---|
| Deterministic fan-out/fan-in | Branches are known before execution | The work must be discovered dynamically |
| Coordinator-workers | The objective needs dynamic decomposition and independent branches | Every worker needs the full shared context |
| Router to specialist | Exactly one specialist should own each request | Several perspectives must be combined |
| Handoff chain | Ownership genuinely transfers between stages | Global oversight and final synthesis are required |
| Blackboard/shared artifact | Specialists iteratively contribute structured facts | The shared object cannot support versioning and conflict control |
| Debate/critic | High-value judgments benefit from competing hypotheses | Consensus is treated as truth or cost is constrained |
| Decentralized swarm | Research proves local autonomy improves the target workflow | The system has strict authority, audit, latency, or cost requirements |
| Hierarchical teams | A validated domain truly needs multi-level decomposition | First production release; depth multiplies failures and cost |

Prefer centralized coordination until evaluations demonstrate a specific benefit from decentralization. “More autonomous” is not an outcome metric.

## 6.2 Protocol roles

Define roles by authority, not personality:

- **Requester:** Supplies the objective and any user approvals.
- **Admission controller:** Authenticates, classifies risk, establishes budgets, and selects the execution mode.
- **Coordinator:** Proposes and revises the task graph, assigns work, requests verification, and synthesizes.
- **Scheduler:** Deterministically decides which validated tasks are ready and leases them to eligible workers.
- **Worker:** Executes one bounded task and produces a structured result.
- **Verifier:** Tests claims, artifacts, or side effects against explicit criteria.
- **Tool gateway:** Authorizes and records tool operations.
- **Approval service:** Collects valid human decisions and binds them to exact actions.
- **Memory curator:** Validates long-term memory candidates after the run.
- **Run controller:** Enforces lifecycle, deadlines, cancellation, and terminal outcomes.

One service may implement several roles, but their contracts and authority should remain distinct.
There is one **logical** coordinator per run even if the process executing it changes after failure. Serialize coordinator decisions through the durable workflow or a fenced coordinator lease; never let two coordinator processes independently revise the same plan.

## 6.3 Run state machine

Use an explicit run state machine:

```text
CREATED
  -> ADMITTED
  -> PLANNING
  -> RUNNING
  -> SYNTHESIZING
  -> VERIFYING
  -> SUCCEEDED | PARTIAL | FAILED

Any nonterminal state
  -> WAITING_FOR_INPUT | WAITING_FOR_APPROVAL
  -> prior logical state

Any nonterminal state
  -> CANCELLING
  -> CANCELLED
```

Rules:

- Transitions use optimistic concurrency or workflow-history ordering.
- Every transition records actor, reason, prior version, new version, and trace ID.
- `SUCCEEDED` requires the final acceptance gate.
- `PARTIAL` identifies exactly which criteria and tasks are incomplete.
- `FAILED` preserves valid artifacts and a safe error summary.
- `CANCELLED` stops new dispatch, propagates cancellation, and reconciles in-flight writes.
- A paused process does not imply a paused run; only durable state has meaning.

## 6.4 Task state machine

```text
PROPOSED
  -> READY
  -> LEASED
  -> RUNNING
  -> REVIEW
  -> SUCCEEDED | PARTIAL

PROPOSED | READY
  -> BLOCKED
BLOCKED
  -> READY | SKIPPED | FAILED | CANCELLED

LEASED | RUNNING
  -> READY          # only after lease expiry and reconciliation
  -> BLOCKED        # after checkpointing and releasing the lease
  -> FAILED
  -> CANCELLED

REVIEW
  -> READY          # bounded revision with explicit feedback
  -> SUCCEEDED | PARTIAL | FAILED

PROPOSED | READY
  -> SKIPPED | CANCELLED
```

State invariants:

- A task becomes `READY` only when all hard dependencies succeeded and its preconditions remain true.
- When a hard dependency reaches `FAILED`, `CANCELLED`, `SKIPPED`, or an unacceptable `PARTIAL`, propagate the declared policy: make the dependent `SKIPPED` or `FAILED`, or replan it with a new satisfiable contract. Do not leave it blocked forever.
- A worker can start only a currently valid lease.
- A task lease has one owner, one fencing token, and an expiry.
- Results from an expired or superseded lease are quarantined until reconciled.
- `SUCCEEDED` means acceptance criteria were evaluated, not that a worker said “done.”
- A worker result marked `partial` enters `REVIEW`; only the acceptance gate can commit terminal `PARTIAL`, with satisfied and unsatisfied criteria recorded. A resumably blocked worker checkpoints, releases its lease, and moves the task to `BLOCKED`.
- Revision creates a new attempt with a bounded budget; it does not erase prior evidence.
- A task must never be both ready for dispatch and terminal.

## 6.5 Durable task contract

Use a framework-neutral record similar to:

```json
{
  "schema_version": 1,
  "tenant_id": "tenant-a",
  "run_id": "run-01J...",
  "task_id": "task-01J...",
  "task_version": 6,
  "parent_task_id": null,
  "task_type": "research.security_controls",
  "title": "Identify applicable authorization controls",
  "objective": "Produce an evidence-backed control map for the approved scope.",
  "acceptance_criteria": [
    {"criterion_id": "c1", "type": "schema", "rule_ref": "control-map/v2"},
    {"criterion_id": "c2", "type": "evidence", "minimum_authoritative_sources": 2},
    {"criterion_id": "c3", "type": "policy", "rule_ref": "no-out-of-scope-data/v4"}
  ],
  "dependencies": [
    {"task_id": "task-scope", "kind": "hard"}
  ],
  "criticality": "required",
  "priority": 70,
  "capability_requirements": ["security.research", "evidence.citation"],
  "tool_requirements": ["knowledge.search", "artifact.write"],
  "data_scopes": ["project:alpha"],
  "context_refs": ["artifact://run-01J/scope/v3"],
  "output_schema_ref": "schema://research-result/v3",
  "owner": {
    "agent_instance_id": "worker-17",
    "lease_id": "lease-9",
    "fencing_token": 12,
    "expires_at": "2026-07-24T18:20:00Z"
  },
  "attempt": 2,
  "limits": {
    "deadline": "2026-07-24T18:30:00Z",
    "max_turns": 8,
    "max_tool_calls": 20,
    "max_input_tokens": 50000,
    "max_output_tokens": 8000,
    "max_cost": {"amount": "1.25", "currency": "USD"}
  },
  "status": "RUNNING",
  "result_refs": [],
  "evidence_refs": [],
  "error": null,
  "idempotency_key": "run-01J:task-01J:attempt-2",
  "created_at": "...",
  "updated_at": "..."
}
```

Store acceptance criteria as machine-checkable rules where possible. Natural-language criteria should name an owner and grader.

## 6.6 Planning and decomposition

The coordinator may propose the plan, but code should validate it.

### Planning input

Give the coordinator:

- The immutable objective and success criteria.
- The autonomy and approval boundary.
- Available agent capabilities—not runtime secrets.
- Task and total budgets.
- Relevant knowledge or artifact summaries.
- Maximum parallelism and depth.
- Required output schema.
- Known dependencies and deadlines.

### Required plan output

Require:

- A concise plan rationale.
- Tasks with unique local IDs.
- Objectives, deliverables, and acceptance criteria.
- Required capabilities, tools, data scopes, and risk.
- Hard and soft dependencies.
- Estimated cost, turns, and duration.
- Which tasks may run in parallel.
- Stop conditions and synthesis requirements.
- Expected information gain for speculative tasks.

### Deterministic validation

Reject or repair a plan if:

- It contains a dependency cycle.
- A task lacks a measurable deliverable.
- Requested tools or data exceed the run’s authority.
- Total estimated budget exceeds the remaining budget.
- Fan-out or depth exceeds policy.
- Multiple workers claim an exclusive artifact.
- A critical criterion has no task or final gate.
- A write task lacks an idempotency or compensation strategy.
- It delegates approval, policy interpretation, or another nondelegable responsibility.

### Replanning

Replanning creates a new graph version. Preserve completed tasks and prior attempts; mark newly obsolete tasks `SKIPPED` or `CANCELLED` with a reason. Revalidate cycles, dependency satisfaction, acceptance coverage, authority, remaining budget, artifact ownership, and in-flight side effects before activating the revision. Never silently edit a worker’s active task contract; cancel/release it and issue a new version.

### Decomposition heuristics

Good tasks are:

- Independently executable after named prerequisites.
- Large enough that coordination overhead is justified.
- Small enough for one context and bounded budget.
- Assigned one primary artifact owner.
- Expressed as an outcome, not “think about X.”
- Accompanied by the minimum necessary context.

Anthropic reports that detailed delegation prompts specifying objective, output format, tools, boundaries, and sources improve its research workers. It also recommends breadth-first exploration before narrowing. Treat those as hypotheses to test for the enterprise workload, not universal laws.

## 6.7 Assignment and scheduling

Do not let the model assign an ineligible worker. Use a two-stage process.

### Stage 1: deterministic eligibility

Filter the roster by:

- Allowed task type and capability manifest.
- Tenant, environment, region, and data-classification policy.
- Required tools and data scopes.
- Model/provider restrictions.
- Runtime and sandbox requirements.
- Current health and version approval.
- Concurrency quota and remaining budget.

### Stage 2: ranked selection

Rank eligible workers using a policy such as:

```text
score =
  0.30 × capability_match
+ 0.15 × tool_locality
+ 0.10 × relevant_context_affinity
+ 0.15 × historical_quality_for_task_slice
+ 0.10 × reliability
+ 0.10 × expected_latency
+ 0.10 × expected_cost
- risk_penalty
- load_penalty
```

Normalize components and version the weights. Do not use production success history without correcting for selection bias: a worker assigned only easy tasks will otherwise look superior.

Use an LLM only to break semantic ties or explain a choice among already eligible workers. Record the candidate set, scores, policy version, and final reason.

### Self-claiming

Self-claiming can reduce coordinator traffic for a homogeneous pool, but use transactional claims:

```sql
UPDATE task
SET status = 'LEASED',
    lease_owner = :worker,
    lease_id = :lease,
    fencing_token = fencing_token + 1,
    lease_expires_at = :expiry
WHERE task_id = :task
  AND status = 'READY'
  AND task_version = :expected_version;
```

Treat the SQL as illustrative. The update must also recheck tenant and capability policy in the actual transaction.

### Leases and heartbeats

- Lease duration should exceed normal heartbeat jitter but remain short enough for recovery.
- Heartbeats report phase, progress category, last successful external action, and remaining budget—not hidden reasoning.
- Lease renewal is refused after cancellation, deadline, revoked authority, or unhealthy status.
- A fencing token prevents a recovered worker and a stale worker from both committing.
- A worker losing its lease must stop tool writes and submit any local artifact as quarantined evidence.

### Fairness and scarce capabilities

- Use tenant- and priority-aware fair queues so one high-volume run cannot starve the fleet.
- Age waiting tasks within their priority class.
- Reserve scarce specialist/tool capacity for critical tasks before launching speculative work.
- Detect priority inversion where a critical task waits on a low-priority dependency.
- Keep admission and scheduling policy deterministic and auditable.
- Use speculative duplicate execution only for approved, high-value, read-only tail-latency cases; accept one validated result and cancel the rest.

## 6.8 Durable messaging

Messages coordinate work; they do not replace task state.

### Message envelope

```json
{
  "schema_version": 1,
  "message_id": "msg-01J...",
  "tenant_id": "tenant-a",
  "run_id": "run-01J...",
  "task_id": "task-01J...",
  "causation_id": "msg-parent-or-event-id",
  "correlation_id": "question-22",
  "sender": {"actor_id": "worker-17", "role": "researcher"},
  "recipient": {"actor_id": "coordinator-3", "role": "coordinator"},
  "type": "task.evidence",
  "sequence": 19,
  "issued_at": "...",
  "expires_at": "...",
  "payload_schema_ref": "schema://task-evidence/v2",
  "payload_ref": "artifact://run-01J/evidence/44",
  "payload_hash": "sha256:...",
  "sensitivity": "internal",
  "policy_context_ref": "policy-decision://...",
  "signature": "..."
}
```

Support a small typed vocabulary:

- `task.assignment`
- `task.accepted`
- `task.rejected`
- `task.progress`
- `task.question`
- `task.answer`
- `task.evidence`
- `task.result`
- `task.blocked`
- `task.critique`
- `task.revision_requested`
- `task.cancel`
- `run.budget_warning`
- `run.policy_change`
- `worker.heartbeat`

### Delivery semantics

Use at-least-once delivery with:

- Stable `message_id` deduplication.
- Transactional outbox from the task ledger.
- Inbox processing records.
- Per-task or per-sender sequence numbers where order matters.
- Expiry for stale questions and assignments.
- Idempotent consumers.
- Dead-letter/quarantine for invalid messages.

Exactly-once network delivery is not required. Durable idempotency, deduplication, state transitions, and reconciliation can provide **effectively-once** behavior only when the downstream domain supports them. Inherently non-idempotent effects remain at-least-once risks and require domain-specific confirmation, deduplication, human control, or explicit residual-risk acceptance.

### Communication rules

- The task ledger is authoritative if a message conflicts with state.
- Free-form text cannot grant permissions, change a budget, or approve a write.
- Direct peer messages are limited to named task dependencies or evidence requests.
- Every question has a deadline and a blocking/nonblocking flag.
- Repeated exchanges are capped; unresolved loops return to the coordinator.
- Large content goes to the artifact store; messages carry hashes and references.
- Broadcasts are exceptional because they multiply context and cost.
- Never forward a complete private worker transcript by default.

## 6.9 Context manifest and handoff

Each worker receives a signed context manifest:

```json
{
  "run_id": "...",
  "task_id": "...",
  "objective": "...",
  "acceptance_criteria": [],
  "constraints": [],
  "dependency_result_refs": [],
  "knowledge_query_scope": {},
  "memory_query_scope": {},
  "tool_capability_token_ref": "...",
  "output_schema_ref": "...",
  "artifact_namespace": "...",
  "remaining_budget": {},
  "deadline": "...",
  "stop_conditions": [],
  "manifest_hash": "sha256:..."
}
```

A worker result should separate:

```json
{
  "task_id": "...",
  "attempt": 2,
  "status": "completed|partial|blocked",
  "summary": "...",
  "claims": [
    {
      "claim_id": "cl-1",
      "statement": "...",
      "kind": "fact|inference|recommendation",
      "confidence": 0.91,
      "evidence_refs": ["knowledge://doc/chunk"],
      "scope": "...",
      "limitations": []
    }
  ],
  "artifacts": [
    {"ref": "artifact://...", "hash": "sha256:...", "media_type": "..."}
  ],
  "decisions": [],
  "assumptions": [],
  "unresolved_questions": [],
  "verification_performed": [],
  "side_effect_receipts": [],
  "recommended_next_action": null,
  "usage": {"tokens": 0, "tool_calls": 0, "cost": {"amount": "0", "currency": "USD"}}
}
```

This envelope is the handoff contract. The coordinator should not need the worker’s full context to use it.
Treat worker-reported confidence as uncalibrated metadata. Evidence authority, deterministic checks, historical calibration, and independent verification determine acceptance.

## 6.10 Artifact ownership and concurrent work

Prefer immutable, content-addressed artifacts.

- Assign one writer per artifact version.
- Use isolated branches/workspaces for code or document edits.
- Require an explicit merge task when outputs must be combined.
- Store source version, parent artifact, owner task, content hash, media type, classification, and provenance.
- Use `expected_version` for mutable enterprise objects.
- Validate and scan files before another agent consumes them.
- Never use shared filesystem timing as a coordination signal.

When several workers must update a shared logical object, submit patches or proposals to a deterministic merger rather than granting concurrent write access.

## 6.11 Backpressure, deadlines, and cancellation

The run controller should:

- Admit work only when tenant budget, worker capacity, model quota, and downstream tool capacity exist.
- Cap ready tasks, active workers, peer messages, and outstanding tool calls.
- Allocate sub-deadlines backward from the run deadline.
- Reserve synthesis and verification budget before dispatch.
- Cancel speculative branches when their expected information value falls below remaining cost.
- Propagate cancellation tokens through queues, model calls, tools, and sandboxes.
- Drain or quarantine late results rather than silently merging them.
- Return a partial result when policy allows and the remaining criteria are explicit.

Detect:

- **Deadlock:** blocked tasks form a cycle or wait on an event no actor can produce.
- **Livelock:** state changes or messages repeat without reducing unresolved work.
- **Straggler:** expected completion threatens the synthesis deadline.
- **Runaway fan-out:** task creation rate or projected spend exceeds its envelope.

These are deterministic operational conditions; do not wait for a model to notice them.

## 6.12 Synthesis protocol

Synthesis is not “paste all answers into a large prompt.” Use a staged pipeline.

1. **Eligibility:** Accept only results from current task attempts with valid leases or reconciled late-result status.
2. **Contract validation:** Validate output schemas, artifact hashes, tool receipts, evidence accessibility, and required fields.
3. **Normalization:** Convert claims, units, time zones, identifiers, confidence, and source references to canonical forms.
4. **Coverage mapping:** Map each accepted task result and claim to final acceptance criteria.
5. **Deduplication:** Cluster semantically equivalent claims while preserving all evidence.
6. **Authority ranking:** Rank evidence by source authority, recency, directness, and scope.
7. **Conflict detection:** Create explicit pairs or sets of incompatible claims.
8. **Targeted resolution:** Use deterministic truth, retrieve authoritative evidence, or assign a bounded verifier task.
9. **Draft synthesis:** Produce the final result from normalized claims and artifacts.
10. **Final gates:** Check completeness, citations, unsupported claims, policy, side effects, cost, and formatting.
11. **Outcome commit:** Atomically record the terminal run state and final artifact reference.

### Claim/provenance matrix

Maintain:

| Final claim | Source task | Evidence | Authority | Confidence | Conflict status | Verification |
|---|---|---|---|---:|---|---|
| `claim-A` | `task-2` | `chunk-14`, `receipt-7` | system record | 0.98 | none | deterministic |
| `claim-B` | `task-4` | `doc-v3/chunk-8` | approved policy | 0.89 | resolved | verifier-2 |

The final output does not need to expose internal IDs unless useful, but the audit record should.

### Conflict protocol

For a material conflict:

1. Preserve both claims and their evidence.
2. Determine whether they differ in scope, effective time, or definition.
3. Prefer deterministic system state or a governed authoritative source.
4. If still unresolved, assign a verifier a precise question and evidence set.
5. If uncertainty remains, expose it; do not fabricate consensus.
6. Escalate when the decision exceeds the run’s authority or risk tolerance.

Majority vote is not evidence. Multiple workers may share the same wrong prior, retrieval source, or model failure.

## 6.13 Completion and partial success

The outcome gate should calculate:

- Required criteria satisfied.
- Optional criteria satisfied.
- Critical tasks accepted.
- Required evidence present and authorized.
- Material conflicts resolved or disclosed.
- Required verification passed.
- Side effects reconciled.
- Pending approvals or questions.
- Budget and deadline status.

Suggested terminal semantics:

- **Succeeded:** All required criteria and gates passed.
- **Partial:** A useful, safe subset passed; missing criteria are named and policy allows delivery.
- **Failed:** Required outcome was not achieved or cannot be delivered safely.
- **Cancelled:** The requester or controller stopped the run; side effects were reconciled.

Never convert provider timeout, worker silence, or budget exhaustion into a confident success.

## 6.14 Coordinator loop pseudocode

```python
async def coordinate(run_id: str) -> Outcome:
    run = await ledger.load_run(run_id)
    while not run.is_terminal:
        policy.assert_run_valid(run)
        budgets.assert_within_limits(run)

        if run.needs_plan:
            proposal = await invoke_coordinator_for_plan(run.snapshot())
            plan = validate_and_normalize_plan(proposal, run)
            await ledger.commit_plan(plan, expected_version=run.version)

        await scheduler.release_ready_tasks(run_id)
        await scheduler.lease_tasks_to_eligible_workers(run_id)
        await collect_and_validate_results(run_id)
        await detect_deadlocks_stragglers_and_budget_risk(run_id)

        if await ledger.ready_for_synthesis(run_id):
            draft = await synthesize_from_validated_artifacts(run_id)
            gate = await evaluate_outcome(draft, run_id)
            if gate.passed:
                return await ledger.commit_success(run_id, draft, gate)
            if gate.can_revise and gate.revision_budget_available:
                await ledger.create_revision_tasks(gate)
            else:
                return await ledger.commit_partial_or_failure(run_id, draft, gate)

        await workflow.wait_for_signal_or_timer(run_id)
        run = await ledger.load_run(run_id)

    return run.outcome
```

The actual durable-workflow SDK will constrain syntax. Workflow replay must reuse recorded results of already completed activities rather than invoke them again. A retried model call is a new nondeterministic, billable attempt with explicit accounting; a mutating tool call requires durable idempotency and reconciliation. Workflow state-transition code itself must remain deterministic.

## 6.15 Protocol conformance tests

Automate tests for:

- Duplicate admission request and crash after run commit but before workflow start acknowledgement.
- Cyclic and unsatisfiable dependency graphs.
- Failed hard dependency propagation.
- Two workers claiming one task.
- Expired lease returning a result.
- Retry/revision preserving every prior task attempt and its evidence.
- Duplicate and out-of-order messages.
- Coordinator crash before and after plan commit.
- Worker crash before and after a side effect.
- Cancellation during a model call and during a write.
- Approval or approver role revoked immediately before commit.
- Missing, corrupt, or unauthorized artifact references.
- Conflicting worker claims.
- Peer-message loop.
- Budget exhausted before reserved synthesis.
- Task succeeds in prose but fails an outcome check.
- Late result after terminal run.
- Schema migration while old runs are active.

## 6.16 Interoperability boundaries: MCP and A2A

Use the protocols for different purposes:

- **Model Context Protocol (MCP):** A standard boundary for exposing tools, resources, and prompts to an agent. It does not replace enterprise authorization, sandboxing, idempotency, or policy.
- **Agent2Agent (A2A):** A boundary for tasks, messages, status, and artifacts between independently deployed agent services. It is useful across organizational or platform boundaries; it is usually unnecessary inside one tightly controlled runtime.
- **Internal coordination contract:** The richer enterprise ledger and message protocol defined above.

At the boundary, translate MCP or A2A objects into internal IDs, policy context, audit events, and artifact records. Pin protocol and server versions, authenticate both sides, restrict audiences, validate agent cards/capabilities, and never accept a remote agent’s claim of user authority without independent verification.

Primary references:

- [MCP specification](https://modelcontextprotocol.io/specification/2025-11-25)
- [MCP authorization](https://modelcontextprotocol.io/specification/2025-11-25/basic/authorization)
- [MCP security guidance](https://modelcontextprotocol.io/docs/tutorials/security/authorization)
- [A2A specification v1.0.0](https://a2a-protocol.org/v1.0.0/specification/)

---

