# 7. Tool design
<!-- BEGIN GENERATED CONTENTS -->
## Contents

- 7.1 Tool design principles
- 7.2 Tool manifest
- 7.3 Read/write and plan/commit separation
- 7.4 Idempotency and optimistic concurrency
- 7.5 Tool response design
- 7.6 Standard error contract
- 7.7 Search, fetch, and mutation tool sets
- 7.8 Tool gateway enforcement sequence
- 7.9 Tool security
- 7.10 Tool evaluation
- 7.11 Tool lifecycle
<!-- END GENERATED CONTENTS -->

Tools are the agent’s executable interface to the enterprise. Their contracts deserve the same rigor as public APIs, because an agent is a nondeterministic caller that will discover edge cases humans overlook.

Anthropic’s guidance on [writing effective tools for agents](https://www.anthropic.com/engineering/writing-tools-for-agents) emphasizes clear names and descriptions, high-signal responses, coherent namespaces, realistic multi-call evaluation, and iterative refinement from observed traces.

## 7.1 Tool design principles

1. Expose domain intent, not low-level UI operations.
2. Use narrow, typed inputs and typed outputs.
3. Separate read, propose, validate, and commit operations.
4. Make side-effect semantics explicit.
5. Return evidence and receipts, not ambiguous success prose.
6. Bound response size and support pagination or artifact references.
7. Use stable error codes with remediation guidance.
8. Enforce identity, authorization, policy, quotas, and redaction in the gateway.
9. Version contracts and advertise compatibility.
10. Evaluate tools as collections because overlap and naming affect selection.

Prefer `orders.cancel` over `http.request` or a sequence of browser clicks. If a generic code, browser, or shell tool is truly required, isolate it and mediate all external access.

## 7.2 Tool manifest

```yaml
api_version: enterprise.tools/v1
kind: ToolDefinition
metadata:
  name: crm.customer.update
  version: 4.2.0
  owner: customer-platform
spec:
  description: >
    Update the allowed fields of one customer record after validating the
    current version. Use crm.customer.get first. This is a mutating operation.
  operation_class: write
  risk_tier: R2
  input_schema_ref: schema://crm-customer-update/v4
  output_schema_ref: schema://crm-customer-update-receipt/v2
  error_schema_ref: schema://tool-error/v2
  auth:
    required_subject_scopes: [crm.customer.write]
    allowed_actor_roles: [customer-service-executor]
    resource_scope_field: customer_id
  idempotency:
    required: true
    key_field: idempotency_key
    retention: P7D
  concurrency:
    precondition_field: expected_version
  approvals:
    policy_ref: approval://customer-sensitive-update/v3
  limits:
    timeout_ms: 5000
    max_response_bytes: 32768
    rate_limit_class: customer-writes
  observability:
    redact_fields: [new_value.ssn, new_value.payment_token]
  compatibility:
    deprecated_after: null
```

The description should state when to use the tool, when not to use it, prerequisites, important side effects, and the meaning of its result.

## 7.3 Read/write and plan/commit separation

For consequential operations, use:

```text
resource.get
  -> action.plan or action.validate
  -> approval, if required
  -> action.commit
  -> resource.get or action.status
```

The plan response contains a canonical action, diff, policy findings, estimated impact, expiry, target version, and plan hash. Approval binds to that hash. Commit rechecks:

- Current user and actor authorization.
- Tenant and resource scope.
- Policy version.
- Target version/preconditions.
- Approval validity and expiry.
- Idempotency key.
- Budget and run status.

A model-generated preview is not proof of what the commit will do.

## 7.4 Idempotency and optimistic concurrency

Every mutating tool should offer at least one:

- Idempotency key with durable result lookup.
- Compare-and-swap using `expected_version`.
- Naturally unique business key.
- Transactional deduplication record.
- Compensating action with reconciliation.

A timeout after a write is `UNKNOWN_OUTCOME`, not a failed write. The caller must query status by idempotency key before retrying. Reject reuse of an idempotency key with a different canonical request hash.

## 7.5 Tool response design

Good read response:

```json
{
  "data": [],
  "source_version": "customer-db:99181",
  "retrieved_at": "...",
  "next_page_token": null,
  "truncated": false,
  "evidence_ref": "tool-result://..."
}
```

Good write receipt:

```json
{
  "operation_id": "op-01J...",
  "idempotency_key": "...",
  "status": "committed",
  "target": {"type": "customer", "id": "123", "version_before": 18, "version_after": 19},
  "canonical_action_hash": "sha256:...",
  "approval_id": "...",
  "changed_fields": ["preferred_contact_method"],
  "committed_at": "...",
  "reconciliation_ref": "tool-status://op-01J..."
}
```

Avoid returning entire tables, verbose SDK objects, HTML pages, or repeated explanatory text. Supply a structured summary plus an artifact reference when results are large.

For long-running operations, return `accepted` plus an `operation_id`, status reference, expected polling/event behavior, cancellation support, and an eventual immutable receipt. Do not keep an agent turn or HTTP connection open for hours; let the durable workflow wait on a signal or timer.

## 7.6 Standard error contract

```json
{
  "code": "VERSION_CONFLICT",
  "category": "precondition",
  "safe_message": "The target changed after it was read.",
  "retryable": false,
  "unknown_outcome": false,
  "retry_after_ms": null,
  "field_errors": [],
  "current_version": 20,
  "remediation": "Read the current record, recompute the plan, and obtain a new approval if the diff changes.",
  "details_ref": "encrypted-error://...",
  "correlation_id": "..."
}
```

Use a stable taxonomy:

- `INVALID_ARGUMENT`
- `SCHEMA_VERSION_UNSUPPORTED`
- `AUTHENTICATION_REQUIRED`
- `AUTHORIZATION_DENIED`
- `POLICY_DENIED`
- `APPROVAL_REQUIRED`
- `APPROVAL_EXPIRED`
- `NOT_FOUND`
- `VERSION_CONFLICT`
- `RATE_LIMITED`
- `DEPENDENCY_UNAVAILABLE`
- `TIMEOUT_NO_EFFECT`
- `TIMEOUT_UNKNOWN_OUTCOME`
- `BUDGET_EXCEEDED`
- `RESULT_TOO_LARGE`
- `INTERNAL_ERROR`

Do not put stack traces, secrets, or sensitive fields in model-visible errors.

## 7.7 Search, fetch, and mutation tool sets

For large domains, expose progressive disclosure:

- `domain.search(query, filters, limit)` returns compact candidates.
- `domain.get(id, fields, version)` returns one authoritative object.
- `domain.list_related(id, relation, page)` traverses bounded relationships.
- `domain.propose_action(...)` validates a plan.
- `domain.commit_action(plan_hash, approval_id, idempotency_key)` performs the write.
- `domain.action_status(operation_id)` reconciles.

This avoids one overloaded tool and avoids thousands of entity-specific tools.

## 7.8 Tool gateway enforcement sequence

For every call:

1. Authenticate the worker workload.
2. Validate the capability token and current run/task state.
3. Reconstruct subject, actor, delegation chain, tenant, and purpose.
4. Validate tool version and input schema.
5. Classify the operation and target.
6. Evaluate authorization, policy, DLP, residency, and approval.
7. Apply quotas, deadlines, concurrency controls, and circuit breakers.
8. Inject credentials from a vault or token exchange; never reveal them to the model.
9. Execute through a hardened connector.
10. Redact and validate the response.
11. Persist receipt, audit decision, cost, and trace attributes.
12. Return a bounded model-facing result.

The gateway should be able to disable one tool, connector version, tenant route, or write class immediately.

## 7.9 Tool security

- Use short-lived, audience-bound delegated credentials.
- Preserve the user subject and executing agent as separate identities.
- Deny by default; permit exact operations and resource scopes.
- Restrict network egress by tool and tenant.
- Treat tool output as untrusted content.
- Validate file types and scan artifacts.
- Sanitize logs and model-visible errors.
- Rate-limit by tenant, subject, agent, task, and tool.
- Sign or pin connector and MCP server versions.
- Never pass OAuth tokens from an MCP client to unrelated upstream services.
- Reauthorize immediately before high-impact commits.

MCP improves interoperability but is not itself a security boundary. Follow the specification’s audience restrictions and never implement token pass-through.

## 7.10 Tool evaluation

Evaluate at three levels:

### Contract

- Valid and invalid schema cases.
- Pagination, truncation, and empty results.
- Version compatibility.
- Authorization and tenant isolation.
- Redaction and classification.
- Idempotency and reconciliation.
- Deterministic error mapping.

### Agent use

- Correct tool selection among similar tools.
- Correct arguments and resource identifiers.
- Search-then-fetch behavior.
- Required plan/approval/commit sequence.
- Recovery from tool errors.
- Appropriate refusal or escalation.
- Minimal calls and result-token efficiency.

### Production behavior

- Success, denial, timeout, retry, unknown-outcome, and compensation rates.
- p50/p95/p99 latency.
- Cost per successful operation.
- Duplicate side effects.
- Schema-drift incidents.
- Abnormal egress or access patterns.

Build evaluation tasks that require several tools in realistic sequences. A tool that works in isolation may still be poorly named, overlap another tool, or return too much context.

## 7.11 Tool lifecycle

- Develop against fixtures and contract tests.
- Publish a signed version and capability manifest.
- Shadow read calls before enabling writes.
- Canary by tenant and task class.
- Support old and new versions while active runs drain.
- Deprecate with explicit dates and migration tests.
- Retain receipts for the business and audit retention period.
- Remove credentials and routes when a tool is retired.

Tool changes are agent behavior changes. A description edit, field rename, or different error code can alter model decisions and must trigger the relevant eval suites.

---

