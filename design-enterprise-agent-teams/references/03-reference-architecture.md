# 3. Reference architecture
<!-- BEGIN GENERATED CONTENTS -->
## Contents

- 3.1 Logical architecture
- 3.2 Plane separation
- 3.3 Authoritative data stores
- 3.4 Request lifecycle
- 3.5 Tenancy and isolation
- 3.6 Runtime and sandbox choices
- 3.7 Deployment control models
<!-- END GENERATED CONTENTS -->

## 3.1 Logical architecture

```mermaid
flowchart TB
    U["User or enterprise event"] --> E["API / Event Ingress"]
    E --> A["Authentication + Tenant Context"]
    A --> R["Run Service"]
    R --> W["Durable Workflow Engine"]
    W <--> L["Run / Task / Message Ledger"]
    W --> C["Coordinator Runtime"]
    C --> S["Task Scheduler + Assignment Policy"]
    S --> Q["Durable Work Queue"]
    Q --> P["Isolated Agent Runtime Pool"]
    P --> M["Model Gateway"]
    P --> T["Tool Gateway"]
    P --> K["Knowledge Service"]
    P --> MS["Memory Service"]
    P <--> O["Artifact Store / Workspace Service"]
    T --> PE["Policy + Approval Engine"]
    T --> ES["Enterprise Systems"]
    C --> SY["Synthesis + Verification"]
    SY --> W
    W --> R
    R --> U

    E -. telemetry .-> OT["OpenTelemetry Collector"]
    W -. telemetry .-> OT
    C -. telemetry .-> OT
    P -. telemetry .-> OT
    M -. telemetry .-> OT
    T -. telemetry .-> OT
    K -. telemetry .-> OT
    MS -. telemetry .-> OT
    OT --> OB["Traces / Logs / Metrics / Cost"]
    OT --> EV["Evaluation + Improvement Pipeline"]
```

## 3.2 Plane separation

### Control plane

Owns definitions and policy:

- Agent, team, prompt, tool, skill, policy, grader, and model-routing versions.
- Tenant configuration, data residency, quotas, and feature flags.
- Agent registry and capability manifests.
- Deployment promotion, rollback, and kill switches.
- Experiment and evaluation registry.

Changes are auditable, reviewed, and promoted through environments. A production run receives a snapshot of the relevant versions; it does not silently adopt the latest prompt or tool schema halfway through.

### Execution plane

Owns live work:

- Run lifecycle and durable checkpoints.
- Task graph, leases, queues, messages, and cancellation.
- Coordinator and worker runtimes.
- Isolated sandboxes/workspaces.
- Tool and model calls.
- Approvals and compensating actions.
- Artifact production.

### Context plane

Owns information supplied to models:

- Prompt assembly and context manifests.
- Session history and compaction.
- Knowledge retrieval.
- Memory retrieval and curation.
- Artifact references.
- Data-loss prevention and classification filters.

### Telemetry and evaluation plane

Owns evidence about system behavior:

- Distributed traces and state-transition events.
- Operational metrics and SLOs.
- Cost and token accounting.
- Outcome records and graders.
- Production sampling, incident review, and eval dataset mining.

## 3.3 Authoritative data stores

Use one source of truth for each class of state:

| State | Recommended authority | Notes |
|---|---|---|
| Runs, tasks, dependencies, leases, messages, approvals, budgets | Relational ledger | Transactions, optimistic concurrency, append-only history |
| Durable workflow history | Workflow engine | Do not create a second competing state machine |
| Large artifacts and raw evidence | Object store | Content hash, immutable versions, malware/DLP scan |
| Agent definitions, prompts, policies, schemas | Git plus configuration registry | Signed, versioned, promoted |
| Active session checkpoints | Framework checkpointer or workflow state | Encrypted and tenant-scoped |
| Long-term memories | Memory store with metadata and version history | Candidate/approved/tombstoned lifecycle |
| Knowledge chunks and indexes | Search/vector service plus source catalog | Preserve source ACL and corpus version |
| Traces and logs | Telemetry backend | Not authoritative for task state |
| Hot cache and short leases | Redis or equivalent | Never the sole durable authority |

The default in this guide makes the relational ledger authoritative for business run/task versions and outcome records. The workflow engine invokes idempotent ledger commands and uses its own history for timers, activity recovery, and replay; it must not maintain an independently writable shadow task state. If a selected graph/workflow runtime is instead declared authoritative for domain state, make PostgreSQL a read-only/materialized projection and adapt the schemas accordingly. In either design, exactly one component validates each transition and conflicts are reconciled explicitly.

## 3.4 Request lifecycle

1. Ingress authenticates the caller and creates an immutable request envelope.
2. Policy classifies tenant, risk tier, data scope, allowed autonomy, and maximum budget.
3. The run service snapshots agent, model, prompt, tool, policy, memory, and corpus versions.
4. A deterministic eligibility gate chooses no-agent, workflow, single-agent, or team mode.
5. In team mode, the coordinator proposes a task DAG and estimated budget.
6. Code validates depth, cycles, ownership, acceptance criteria, permissions, and total budget.
7. Ready tasks are leased to compatible workers.
8. Workers receive a minimal context manifest and scoped capability token.
9. Model, tool, knowledge, memory, and artifact operations emit correlated telemetry.
10. Workers return structured results and evidence, not just prose.
11. Quality gates verify task outcomes before marking tasks complete.
12. The coordinator normalizes, compares, and synthesizes results. Material conflicts trigger targeted verification.
13. A final outcome gate checks completeness, groundedness, policy, cost, and side effects.
14. The run commits a final result or a clear partial/failure outcome.
15. Post-run jobs evaluate the trace and produce memory candidates; neither blocks the user unless required by policy.

## 3.5 Tenancy and isolation

At minimum, isolate:

- Database rows and indexes by tenant ID with defense-in-depth row-level policies.
- Object-store prefixes and encryption keys.
- Memory namespaces.
- Knowledge ACL filters.
- model/provider credentials and spend budgets.
- Tool credentials and delegated user scopes.
- Network egress policies.
- Agent runtime identity and sandbox.
- Logs, traces, and evaluation datasets.

For regulated or mutually distrusting tenants, use separate queues, worker pools, keys, and possibly clusters. Never rely on a prompt to enforce tenant isolation.

## 3.6 Runtime and sandbox choices

Use one of these execution units:

- **In-process async worker:** Only for trusted, read-only, low-risk tools with short execution.
- **Container per run:** Good default for medium-lived work with filesystem or code tools.
- **Container or microVM per worker:** Stronger isolation for untrusted code, browser automation, or different tool privileges.
- **Serverless invocation:** Suitable for bounded, stateless tasks; awkward for long interactive loops unless paired with durable state.
- **Long-lived actor:** Useful for stateful conversations, but externalize authoritative state and implement lease/failover.

Every sandbox should have a time limit, CPU/memory/disk limits, an egress allowlist, a read-only base image, ephemeral credentials, and a cleanup policy. Treat model-generated code and retrieved files as untrusted.

## 3.7 Deployment control models

### A. Vendor-managed agent runtime

Choose when speed matters more than runtime control and the vendor’s data, networking, region, beta maturity, and isolation model meet policy. Anthropic Managed Agents, for example, supports a coordinator with context-isolated persistent threads, versioned agent rosters, agent-scoped tools/MCP servers, session-scoped credentials, and hosted or self-hosted sandboxes. As of the research cutoff it uses a beta API surface and allows one delegation level. Its stateful sessions are not then eligible for Zero Data Retention or HIPAA Business Associate Agreement coverage, which can rule it out for some enterprises; review current eligibility and limits before adoption. See the [Managed Agents overview](https://platform.claude.com/docs/en/managed-agents/overview) and [multiagent orchestration](https://platform.claude.com/docs/en/managed-agents/multiagent-orchestration).

### B. Agent framework plus managed platform

Choose when the enterprise accepts a platform opinion for deployment, checkpoints, traces, and evaluation. This can reduce undifferentiated infrastructure but increases platform coupling.

### C. Self-hosted agent framework plus durable workflow engine

This is the recommended default when customization, model portability, private networking, or detailed policy control matters. The agent library provides model/tool abstractions; the durable engine and enterprise services own reliability and governance.

### D. Custom loop plus durable workflow engine

Choose when the workflow is narrow, the team can own the runtime, or framework abstraction would obscure critical behavior. A basic agent loop is small; the difficult production work is durability, state, security, evaluation, and operations.

---

