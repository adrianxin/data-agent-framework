# 19. Reference implementation blueprint
<!-- BEGIN GENERATED CONTENTS -->
## Contents

- 19.1 Suggested stack
- 19.2 Repository layout
- 19.3 Core ledger model
- 19.4 Public/internal APIs
- 19.5 Event topics
- 19.6 Core interfaces
- 19.7 Admission pseudocode
- 19.8 Worker activity pseudocode
- 19.9 Synthesis data path
- 19.10 Framework adapter boundary
- 19.11 Policy placement
- 19.12 Migration strategy
- 19.13 Test layout
- 19.14 Implementation order for a lighter coding model
<!-- END GENERATED CONTENTS -->

This section is technology-neutral enough to survive framework changes but concrete enough to seed a repository.

## 19.1 Suggested stack

Choose equivalents that fit the enterprise:

| Concern | Default |
|---|---|
| API and services | Organization-standard language/framework |
| Durable execution | Temporal, cloud durable workflow, or proven graph runtime |
| Authoritative ledger | PostgreSQL |
| Queue | Workflow task queue or durable broker |
| Hot cache/short leases | Redis only if needed; never sole authority |
| Artifacts | Versioned object storage |
| Search | Lexical engine plus vector capability |
| Policy | Central policy engine plus service authorization |
| Secrets/identity | Workload identity, vault, token exchange |
| Telemetry | OpenTelemetry collector and approved backends |
| Configuration | Git plus signed deployment registry |
| Evaluation | Framework-independent scenario runner and metric warehouse |

Avoid two competing durable orchestration engines. If LangGraph or another runtime is authoritative for recovery and state, do not also model every internal step as a separate Temporal workflow. If Temporal is authoritative, execute agent/model/tool operations as activities whose completed results are recorded and whose retries, cost, idempotency, and reconciliation semantics are explicit; activities are not intrinsically safe to replay.

## 19.2 Repository layout

```text
agent-platform/
  README.md
  docs/
    architecture/
    adr/
    runbooks/
    threat-models/
  contracts/
    run/
    task/
    message/
    artifact/
    agent/
    team/
    tool/
    memory/
    knowledge/
    evaluation/
    telemetry/
  services/
    ingress/
    run-service/
    coordinator/
    scheduler/
    worker-runtime/
    model-gateway/
    tool-gateway/
    approval-service/
    artifact-service/
    context-service/
    memory-service/
    knowledge-service/
    evaluation-service/
  workflows/
    team-run/
    memory-curation/
    knowledge-ingestion/
  agents/
    coordinator/
    workers/
    verifiers/
  tools/
    connectors/
    manifests/
    contract-tests/
  policies/
    authorization/
    data/
    budgets/
    approvals/
  evals/
    cases/
    fixtures/
    graders/
    fault-injection/
    reports/
  deploy/
    environments/
    migrations/
    dashboards/
    alerts/
  tests/
    unit/
    contract/
    integration/
    recovery/
    security/
    load/
```

Keep generated provider/framework adapters behind interfaces. Store prompts, schemas, policies, and agent manifests as reviewed, versioned artifacts.

## 19.3 Core ledger model

Minimum relational entities:

### `team_run`

```text
tenant_id, run_id, version, requester_subject
team_definition_id/version, release_bundle_hash
risk_tier, autonomy_tier
status, prior_status, status_reason
objective_ref, final_artifact_ref
knowledge_snapshot, memory_policy_version
deadline, created_at, updated_at, completed_at
token/tool/time/cost limits and actuals
trace_id
```

### `task`

```text
tenant_id, run_id, task_id, version
parent_task_id, task_type, objective_ref
acceptance_criteria_ref, output_schema_ref
criticality, priority, status
capability/tool/data requirements
max_attempts, accepted_attempt, deadline
budget allocation/aggregate actuals
terminal_reason
created_at, updated_at, terminal_at
```

### `task_dependency`

```text
tenant_id, run_id, predecessor_task_id, successor_task_id
dependency_kind, condition_ref
```

### `task_attempt`

```text
tenant_id, run_id, task_id, attempt
agent_definition_id/version, model_route_version
lease_id, fencing_token, agent_instance_id
context_manifest_ref/hash, checkpoint_ref
status, started_at, last_heartbeat_at, ended_at
token/tool/time/cost limits and actuals
result_ref, evidence_refs, error_ref
acceptance_decision, criterion_results_ref
trace_id
```

Each retry or revision creates a new immutable attempt record. Do not overwrite prior contexts, outputs, evidence, errors, usage, or acceptance findings. The current `task` row points to the accepted attempt, if any; the attempt history is the audit and recovery record.

### `task_lease`

```text
tenant_id, run_id, task_id, attempt, lease_id
agent_instance_id, fencing_token
leased_at, expires_at, last_heartbeat_at
status
```

### `message`

```text
tenant_id, run_id, task_id, message_id
causation_id, correlation_id, sequence
sender_actor, recipient_actor, message_type
payload_ref, payload_hash, sensitivity
issued_at, expires_at, processed_at
```

### `artifact`

```text
tenant_id, run_id, artifact_id, version
owner_task_id, parent_artifact_id
uri, content_hash, media_type, size
classification, acl_ref, provenance_ref
scan_status, created_at
```

### `side_effect`

```text
tenant_id, run_id, task_id, operation_id
tool_name/version, target_type/id/version
idempotency_key_hash, canonical_request_hash
approval_id, status, receipt_ref
compensation_ref, created_at, reconciled_at
```

### `approval`

```text
tenant_id, approval_id, run_id, task_id
requesting_subject, requesting_actor, delegation_ref
approver_subject, approver_role
canonical_action_hash, scope_hash
target_ref, target_version
tool_name/version, policy_version
idempotency_key_hash
status, decision_version
issued_at, expires_at, decided_at, revoked_at
commit_revalidated_at
```

### `state_event`

```text
tenant_id, event_id, aggregate_type/id
aggregate_version, event_type, actor
reason_code, payload_ref/hash
trace_id, occurred_at
```

Use row-level tenant policy, foreign keys, unique idempotency constraints, and optimistic versions. Keep state history even if current-state tables are updated.

## 19.4 Public/internal APIs

### Run API

```text
POST   /v1/runs
GET    /v1/runs/{run_id}
POST   /v1/runs/{run_id}:cancel
POST   /v1/runs/{run_id}:provide-input
GET    /v1/runs/{run_id}/events
GET    /v1/runs/{run_id}/artifacts
```

### Approval API

```text
GET    /v1/approvals/{approval_id}
POST   /v1/approvals/{approval_id}:approve
POST   /v1/approvals/{approval_id}:reject
POST   /v1/approvals/{approval_id}:revoke
```

### Internal task API

```text
POST   /internal/runs/{run_id}/plans:validate-and-commit
POST   /internal/tasks/{task_id}:lease
POST   /internal/tasks/{task_id}:heartbeat
POST   /internal/tasks/{task_id}:complete
POST   /internal/tasks/{task_id}:fail
POST   /internal/tasks/{task_id}:release
```

### Tool gateway

```text
POST   /internal/tools/{tool_name}:invoke
GET    /internal/tool-operations/{operation_id}
POST   /internal/tool-operations/{operation_id}:compensate
```

Every mutation accepts `expected_version` and/or an idempotency key. Authenticate workload and subject delegation; never trust tenant or subject values supplied only in a JSON body.

## 19.5 Event topics

Keep the vocabulary small:

```text
run.state.changed
run.budget.warning
run.cancel.requested
task.created
task.ready
task.leased
task.heartbeat
task.result.submitted
task.accepted
task.failed
message.created
artifact.created
tool.operation.changed
approval.changed
memory.candidate.created
memory.record.changed
knowledge.snapshot.changed
evaluation.completed
security.signal
```

Use an outbox so database commit and event publication cannot diverge. Consumers deduplicate by event ID and track schema version.
Where events cross platform boundaries, a [CloudEvents](https://cloudevents.io/) envelope can standardize common metadata while the domain payload remains governed by the internal contracts.

## 19.6 Core interfaces

```python
class ModelGateway:
    async def invoke(self, request: ModelRequest, policy: ModelPolicy) -> ModelResult: ...

class ToolGateway:
    async def invoke(self, request: ToolRequest, auth: DelegationContext) -> ToolResult: ...
    async def reconcile(self, operation_id: str) -> OperationStatus: ...

class TaskLedger:
    async def load_run(self, run_id: str) -> RunSnapshot: ...
    async def commit_plan(self, plan: ValidatedPlan, expected_version: int) -> None: ...
    async def lease_ready_task(self, query: LeaseQuery) -> TaskLease | None: ...
    async def submit_result(self, lease: TaskLease, result: WorkerResult) -> AcceptanceResult: ...

class ArtifactStore:
    async def put(self, stream, metadata: ArtifactMetadata) -> ArtifactRef: ...
    async def get_authorized(self, ref: ArtifactRef, auth: DelegationContext): ...

class ContextService:
    async def assemble(self, request: ContextRequest) -> ContextPackage: ...

class MemoryService:
    async def retrieve(self, query: MemoryQuery, auth: DelegationContext) -> MemoryEvidence: ...
    async def submit_candidate(self, candidate: MemoryCandidate) -> CandidateReceipt: ...

class KnowledgeService:
    async def retrieve(self, query: KnowledgeQuery, auth: DelegationContext) -> EvidencePack: ...

class PolicyService:
    async def decide(self, request: PolicyRequest) -> PolicyDecision: ...

class Evaluator:
    async def grade(self, trial: TrialBundle) -> EvaluationReport: ...
```

The types are illustrative. Define them in a versioned schema language and generate language-specific bindings where practical.

## 19.7 Admission pseudocode

```python
async def create_run(request, authenticated_subject, client_idempotency_key):
    request = validate_request(request)
    tenant = resolve_tenant(authenticated_subject)
    require_client_idempotency_key(client_idempotency_key)

    existing = await ledger.find_admission(
        tenant=tenant,
        idempotency_key=client_idempotency_key
    )
    if existing:
        return run_receipt(existing)

    classification = classify_data_and_risk(request, tenant)
    policy = await policy_service.decide(
        AdmissionPolicyRequest(subject=authenticated_subject,
                               tenant=tenant,
                               classification=classification,
                               requested_use=request.use_case)
    )
    if not policy.allowed:
        return rejected(policy.safe_reason)

    mode = eligibility_router.choose(
        request=request,
        policy=policy,
        baseline_capabilities=capability_registry.current()
    )
    bundle = release_registry.resolve_and_pin(
        tenant=tenant,
        use_case=request.use_case,
        mode=mode
    )
    request_ref = await secure_store.put_idempotent(
        request,
        key=f"{tenant}:{client_idempotency_key}",
        temporary_retention=True
    )
    reservation = await budget_service.reserve(
        policy.max_budget,
        request.priority,
        idempotency_key=f"{tenant}:{client_idempotency_key}",
        expires_at=admission_reservation_deadline()
    )

    try:
        # One ledger transaction creates the admitted run and its workflow-start
        # outbox command. It also binds the external reservation ID.
        run = await ledger.create_run_and_start_outbox(
            admission_idempotency_key=client_idempotency_key,
            request_ref=request_ref,
            subject=authenticated_subject,
            tenant=tenant,
            policy=policy,
            release_bundle=bundle,
            budget_reservation=reservation,
            workflow_id=stable_workflow_id(tenant, client_idempotency_key)
        )
    except Exception:
        await budget_service.release_if_unbound(reservation.id)
        raise

    return run_receipt(run)
```

An outbox consumer starts the workflow idempotently using the stable workflow ID and then records acknowledgement. A reconciler republishes admitted-but-unacknowledged start commands and releases/expires reservations for admissions that never commit. Temporary request objects are promoted when the run commits or garbage-collected. Retrying `POST /runs` with the same client key returns the same run; a different canonical request under that key is rejected.

## 19.8 Worker activity pseudocode

```python
async def execute_task_attempt(lease: TaskLease) -> AcceptanceResult:
    # This is workflow/orchestration code, not one opaque retryable activity.
    lease = await ledger.assert_and_renew_lease(lease)
    task = await ledger.get_task(lease.task_id)
    attempt = await ledger.get_task_attempt(
        task_id=task.task_id,
        attempt=lease.attempt
    )
    capability = capability_broker.issue_for_attempt(task, attempt, lease)

    context = await workflow.invoke_activity(
        context_service.assemble,
        ContextRequest(task=task, attempt=attempt, capability=capability),
        activity_id=f"context:{task.task_id}:{attempt.attempt}",
        retry_policy=READ_RETRY_POLICY
    )

    session = await agent_runtime.start_session(
        agent_definition=agent_registry.get(
            attempt.agent_definition_id,
            attempt.agent_definition_version
        ),
        context=context,
        capabilities=capability,
        limits=attempt.remaining_limits
    )

    callbacks = DurableRuntimeCallbacks(
        # Recheck/renew before every external model or tool boundary. Refusal
        # fences the session and prevents any further write.
        before_external_call=lambda: ledger.assert_and_renew_lease(lease),
        invoke_model=lambda call: workflow.invoke_activity(
            model_gateway.invoke,
            call,
            activity_id=call.stable_call_id,
            retry_policy=MODEL_RETRY_POLICY
        ),
        invoke_tool=lambda call: invoke_tool_with_current_capability_and_reconciliation(
            workflow=workflow,
            tool_gateway=tool_gateway,
            call=call,
            lease=lease,
            capability=capability
        ),
        persist_checkpoint=lambda checkpoint: ledger.record_attempt_checkpoint(
            attempt=attempt,
            lease=lease,
            checkpoint=checkpoint
        )
    )
    result = await session.run(callbacks)

    validate_worker_result_schema(result, task.output_schema)
    lease = await ledger.assert_and_renew_lease(lease)
    for receipt in result.side_effect_receipts:
        await tool_gateway.reconcile(receipt.operation_id)
    return await ledger.submit_result(lease, result)
```

Completed activity results are reused by workflow replay. A failed/retried model invocation is recorded as a new call attempt and charged accordingly. The tool callback gives every write a durable idempotency key and reconciles unknown outcomes before the workflow can retry. Lease loss or capability revocation fences the session at every external-call boundary. If a framework hides those boundaries inside one opaque `run()` call, add framework callbacks/middleware or do not use it for side-effecting production work.

## 19.9 Synthesis data path

```text
accepted task result refs
 -> schema/artifact/receipt validation
 -> normalized claim records
 -> acceptance-criterion coverage map
 -> evidence authority/freshness scoring
 -> conflict graph
 -> targeted verifier tasks
 -> synthesis context package
 -> final artifact
 -> deterministic + calibrated outcome gates
 -> atomic outcome commit
```

Do not load raw worker transcripts unless a targeted incident or unresolved conflict requires them.

## 19.10 Framework adapter boundary

Wrap each framework:

```python
class AgentRuntimeAdapter:
    async def start_session(
        self,
        agent_definition: AgentDefinition,
        context: ContextPackage,
        capabilities: CapabilitySet,
        limits: Limits
    ) -> AgentSession: ...

class AgentSession:
    async def run(self, callbacks: DurableRuntimeCallbacks) -> StructuredAgentResult: ...
    async def signal(self, message: TypedMessage) -> None: ...
    async def checkpoint(self) -> CheckpointRef: ...
    async def cancel(self, reason: str) -> None: ...

class DurableRuntimeCallbacks:
    async def before_external_call(self) -> None: ...
    async def invoke_model(self, request: ModelRequest) -> ModelResult: ...
    async def invoke_tool(self, request: ToolRequest) -> ToolResult: ...
    async def persist_checkpoint(self, checkpoint: Checkpoint) -> CheckpointRef: ...
```

The framework adapter must not own enterprise authorization, money, task truth, or long-term memory. Export normalized model/tool events even if the framework has its own tracing.

## 19.11 Policy placement

| Decision | Model may propose | Code/policy must enforce |
|---|---:|---:|
| Task decomposition | Yes | Depth, budget, cycles, required coverage |
| Worker choice | Tie-break among eligible | Eligibility, data/tool access, quota |
| Tool call | Yes | Schema, auth, policy, approval, idempotency |
| Memory write | Candidate | Validation, activation, scope, retention |
| Knowledge use | Query | ACL, corpus, time, classification |
| Completion | Draft/assert | Acceptance, side effects, policy |
| Fallback | Suggest | Approved routes, data/region, budget |
| Budget increase | No | Authorized human/service only |
| New permission | No | Authorized identity/policy process only |

## 19.12 Migration strategy

For contract/schema changes:

1. Add tolerant readers.
2. Deploy readers capable of old and new.
3. Add new fields/tables/events.
4. Deploy dual-compatible writers.
5. Migrate/reindex in resumable batches.
6. Verify old active runs resume.
7. Switch new admissions.
8. Drain old runs.
9. Remove old path after the compatibility window.

Never migrate only the current state while ignoring workflow history, messages, artifacts, idempotency records, and eval fixtures.

## 19.13 Test layout

```text
unit:
  DAG validation, scoring, budgets, schemas, policy helpers

contract:
  model adapters, tools, messages, artifacts, memory, knowledge

integration:
  one end-to-end run with fixture services

recovery:
  crash/replay at each checkpoint, duplicate events, lease fencing

evaluation:
  baseline and team repeated cases

security:
  tenant isolation, delegation, injection, DLP, approval binding

fault:
  model/tool/store/queue/memory/KB/approval failures

load:
  typical and p99 context, fan-out, quotas, overload

migration:
  old run and old event versions through new deployment
```

## 19.14 Implementation order for a lighter coding model

Give a lighter implementation model small, verifiable increments:

1. Read repository conventions and this guide.
2. Write an ADR for the first use case and authority boundary.
3. Define schemas and state-machine tests.
4. Implement the ledger repository and invariants.
5. Implement a deterministic fake model/tool harness.
6. Implement one single-agent workflow.
7. Add trace and cost records.
8. Add coordinator plus two fake workers.
9. Add leases, typed messages, and synthesis.
10. Prove crash/duplicate recovery.
11. Replace fakes with one real model route and read-only tool.
12. Run evaluation before adding memory, writes, or more agents.

At every step, require tests and a short evidence-backed handoff. Do not ask the lighter model to infer missing authority or redesign the whole platform in one turn.

---

