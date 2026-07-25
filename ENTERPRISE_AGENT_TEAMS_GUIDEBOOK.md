# Enterprise Agent Teams

## A production guide to architecture, coordination, tools, evaluation, memory, knowledge, reliability, observability, security, and cost

**Status:** Design guide and implementation playbook  
**Research cutoff:** 2026-07-24  
**Intended reader:** An enterprise architect or engineering team, and a subsequent Claude Code session using a lighter model  
**Primary objective:** Build production-hosted teams of collaborating agents that preserve the useful mechanics of Claude Code agent teams without depending on the Claude Code runtime  
**Scope:** Text and tool-using agents. The patterns also apply to coding, research, operations, analytics, and customer-service teams.  

---

## Quick navigation

1. [Executive design](#1-executive-design)
2. [Decide whether a team is justified](#2-decide-whether-an-agent-team-is-justified)
3. [Reference architecture](#3-reference-architecture)
4. [Framework and platform selection](#4-framework-and-platform-selection)
5. [Agent and team definitions](#5-agent-and-team-definitions)
6. [Coordination protocol](#6-agent-coordination-protocol)
7. [Tool design](#7-tool-design)
8. [Context engineering](#8-context-engineering)
9. [Memory lifecycle](#9-memory-generation-curation-update-and-deletion)
10. [Knowledge base and retrieval](#10-enterprise-knowledge-base-and-retrieval)
11. [Evaluation design](#11-evaluation-design)
12. [Logging and observability](#12-logging-and-observability)
13. [Error handling, recovery, and fallback](#13-error-handling-recovery-and-fallback)
14. [Security, privacy, and governance](#14-security-privacy-and-governance)
15. [Cost and performance](#15-cost-and-performance-optimization)
16. [Iterative improvement](#16-iterative-improvement)
17. [Deployment and production operations](#17-deployment-and-production-operations)
18. [Implementation roadmap](#18-implementation-roadmap)
19. [Reference implementation blueprint](#19-reference-implementation-blueprint)
20. [Decision and review checklists](#20-decision-and-review-checklists)
21. [Handoff prompt for a lighter Claude Code session](#21-handoff-prompt-for-a-lighter-claude-code-session)
22. [Research sources](#22-research-sources)

---

## How to use this guide

This document is both a reference architecture and a build specification. It is deliberately opinionated where production systems benefit from a default, but it separates durable principles from framework-specific choices.

Use it in four passes:

1. Read Sections 1–4 to decide whether a team is justified and to select a platform approach.
2. Treat Sections 5–16 as design requirements for the coordination, tool, state, memory, knowledge, evaluation, and operations layers.
3. Use Sections 17–20 as the implementation roadmap, schemas, checklists, and architecture-decision templates.
4. Give Section 21, together with the rest of this file, to the lighter Claude Code session that will design or implement the system.

Do not ask a coding agent to implement this entire architecture in one pass. Start with one narrow, valuable workflow; establish a single-agent baseline; then add a two-worker team only after evaluations show a measurable gap that parallelism or specialization can close.

### Terminology

- **Agent:** A model-driven loop with instructions, tools, context, state, and stopping conditions.
- **Workflow:** A control path whose important transitions are defined in code.
- **Team:** A coordinator plus one or more independently executing agents working toward a shared outcome.
- **Coordinator:** The logical team lead. It may use an LLM for decomposition and synthesis, but its state transitions, budgets, and safety rules are enforced by code.
- **Worker:** A specialist agent assigned a bounded task.
- **Verifier:** An independent worker or deterministic check that tests an output against acceptance criteria.
- **Run:** One end-to-end attempt to satisfy a user or system request.
- **Task:** A durable unit of work within a run.
- **Turn:** One model invocation and the tool calls/results associated with it.
- **Artifact:** A durable output such as a report, patch, dataset, plan, or evidence bundle.
- **Working state:** Authoritative execution state for an active run. It is not “memory.”
- **Memory:** Curated information retained for future sessions.
- **Knowledge base:** Governed source material retrieved to answer questions. It is not agent memory.

---

# 1. Executive design

## 1.1 Recommended default architecture

For a customized enterprise deployment, the safest general default is:

- A **durable workflow/control layer** owns lifecycle logic, retries, timers, cancellation, and recovery; it changes business run/task state only through the chosen authoritative state contract.
- A **model-driven coordinator** proposes decomposition, assignments, and synthesis inside the boundaries enforced by the workflow layer.
- A small pool of **specialized workers** runs in isolated contexts. Start with two or three, not a swarm.
- A **PostgreSQL task ledger** is the source of truth for runs, tasks, dependencies, messages, leases, budgets, and outcome records.
- A **durable queue or workflow engine** dispatches work. Use Temporal, a cloud durable-workflow service, or an agent runtime with equivalent tested recovery semantics.
- An **artifact store** holds large outputs. Messages and task records contain immutable references rather than copying large content.
- A **tool gateway** exposes typed, least-privilege operations. It performs authorization, schema validation, policy enforcement, idempotency, redaction, quotas, and audit logging outside the model.
- A **model gateway** centralizes provider routing, model policy, rate limits, prompt caching, usage accounting, fallbacks, and provider-specific adapters.
- A **memory service** accepts memory candidates, validates provenance and scope, curates them asynchronously, and returns only authorized, relevant records.
- A distinct **knowledge service** ingests governed enterprise sources, preserves ACLs and lineage, performs hybrid retrieval and reranking, and returns citable evidence.
- **OpenTelemetry-compatible traces, structured events, metrics, and outcome evaluations** cover every model call, tool call, delegation, retrieval, approval, and state transition.
- High-impact writes use **commit-time authorization and human approval**, not merely approval of an earlier plan.

The central rule is:

> Let models decide where judgment is valuable; let deterministic software own authority, state, money, time, and irreversible effects.

## 1.2 What to copy from Claude Code agent teams

Claude Code agent teams provide a useful conceptual reference: a lead, independent teammate contexts, a shared task list, direct messaging, dependency unblocking, and final synthesis. Anthropic’s documentation also warns that teams add coordination overhead and token cost, work best on independent work, and are a poor fit for sequential or same-file tasks. The feature is experimental and has limitations in resumption, task status, and shutdown, so its local file-based implementation should not be copied into a hosted production design. See [Claude Code agent teams](https://code.claude.com/docs/en/agent-teams).

Map the useful behavior to production primitives:

| Claude Code concept | Hosted enterprise primitive | Production improvement |
|---|---|---|
| Team lead | Versioned coordinator definition plus durable workflow | Coordinator process can crash and resume without losing the logical lead |
| Teammate | Isolated worker session/container | Independent context, resource limits, identity, and tool scope |
| Shared task list | Transactional task DAG and lease table | Atomic claims, dependency checks, history, recovery, and audit |
| Mailbox | Durable typed message stream | At-least-once delivery, deduplication, sequence numbers, retention |
| Independent context window | Per-worker session/thread state | Explicit context manifest, compaction, and lifecycle |
| Shared working directory | Artifact repository or isolated workspaces | Versioning, ownership, merge rules, malware scanning |
| Direct teammate messaging | Bounded peer-message API | Policy checks, loop prevention, cost accounting |
| Hooks | Policy engine and quality gates | Deterministic enforcement before state transitions |
| Permission prompts | Central approval service | User identity, approver role, expiry, evidence, and commit-time validation |
| Task completion | Acceptance gate plus outcome evidence | “Done” is verified rather than trusted as prose |
| Session transcript | Trace and immutable event log | Cross-service correlation and replayable incident evidence |

## 1.3 What not to copy

Do not use:

- Local JSON files as the source of truth for task coordination.
- A model’s narrative statement as proof that work completed.
- Shared mutable workspaces with unrestricted concurrent writes.
- Unbounded peer-to-peer chat.
- One inherited permission set for every worker.
- A coordinator process whose in-memory state is the only record of progress.
- Automatic memory writes into a trusted store.
- Nested teams in the first production version.
- A large, static tool catalog injected into every worker.
- Blind retries of side-effecting tools.

## 1.4 Non-negotiable production invariants

1. Every run, task, message, artifact, tool call, approval, and memory record has a stable ID and tenant scope.
2. The task ledger, not a transcript, is the source of truth for execution state.
3. Every externally visible side effect has an idempotency key, precondition, or reconciliation step.
4. Authorization is checked at the tool boundary using the current user, agent, task, resource, and policy context.
5. Untrusted retrieved content cannot modify system policy, tool permissions, or memory trust.
6. A worker can only use the tools and data required for its task.
7. Context, token, wall-clock, tool-call, and monetary budgets are explicit and enforced.
8. Every loop has a deterministic stopping condition.
9. Completion requires evidence against acceptance criteria.
10. Prompts, agent definitions, tool schemas, policies, models, retrieval indexes, and graders are versioned.
11. Production changes pass offline regression, safety, cost, and latency gates before canary rollout.
12. Operators can cancel a run, revoke tool access, quarantine a memory source, and disable an agent version without redeploying the entire platform.

---

# 2. Decide whether an agent team is justified

Multi-agent systems are not a default upgrade from a single agent. They buy additional context capacity, specialization, independent search trajectories, and parallel wall-clock time by spending more tokens and accepting a larger coordination and failure surface.

Anthropic reports that its orchestrator-worker research system was especially effective on breadth-first work with independent directions, but that multi-agent systems used roughly fifteen times the tokens of ordinary chat in its measurements. It also found poor fit where agents need the same context or where work has many dependencies. See [How Anthropic built its multi-agent research system](https://www.anthropic.com/engineering/multi-agent-research-system).

## 2.1 Complexity ladder

Adopt the lowest rung that meets the evaluated requirement:

1. Deterministic code or search.
2. One model call with structured output.
3. One model call with retrieval.
4. A deterministic sequence of model/tool steps.
5. A routed set of single-purpose workflows.
6. One tool-using agent.
7. One agent with bounded helper calls.
8. A coordinator with parallel specialist workers.
9. A hierarchical or decentralized team.

Do not move up merely because a framework makes it easy.

## 2.2 Team fitness gate

Score each statement from 0 (false) to 2 (strongly true):

| Criterion | 0 | 1 | 2 |
|---|---:|---:|---:|
| The work contains independent branches | None | Some | Several clear branches |
| Separate contexts reduce interference | No | Maybe | Clearly |
| Specialists require different tools or instructions | No | Modest | Strongly |
| Parallel execution reduces valuable wall-clock time | No | Some | Materially |
| The result is valuable enough to fund extra inference | No | Unclear | Yes |
| Results can be verified independently | Difficult | Partial | Strong |
| Subtasks have clear ownership and artifacts | No | Some | Yes |
| The coordinator can synthesize without loading every raw trace | No | Maybe | Yes |
| Failure of one branch can be isolated | No | Partial | Yes |
| The use case has a single-agent baseline and eval set | No | Partial | Yes |

Interpretation:

- **0–7:** Do not build a team.
- **8–13:** Try a deterministic workflow or one agent with bounded helpers.
- **14–17:** Pilot a coordinator with two workers.
- **18–20:** A team is likely justified, subject to cost and safety gates.

The score is a discussion tool, not a substitute for an A/B evaluation against the simpler baseline.

## 2.3 Good use cases

- Broad research with separable source domains.
- Review from independent lenses such as security, correctness, performance, and compliance.
- Debugging with competing hypotheses and an explicit falsification step.
- Cross-system implementation where each worker owns a separate service or artifact.
- Large document or dataset analysis that can be partitioned without losing global constraints.
- Expert routing where tool and data access should remain separated.
- High-value decisions that benefit from independent evidence gathering and verification.

## 2.4 Poor use cases

- A short question or single database lookup.
- A tightly sequential procedure.
- Multiple agents editing the same artifact.
- Tasks whose full context must be shared on every turn.
- Low-value, high-volume requests.
- Operations with ambiguous authority or irreversible side effects.
- Work that lacks observable success criteria.
- Domains where each additional model call amplifies unacceptable privacy or compliance exposure.

## 2.5 Required baseline experiment

Before approving a team, compare at least:

- `B0`: deterministic or retrieval-only baseline where feasible;
- `B1`: best single-agent implementation;
- `B2`: single agent with one or more bounded specialist calls;
- `T1`: coordinator with two or three workers.

Measure outcome success, consistency, safety, p50/p95 latency, total cost, tool calls, human interventions, and recovery from injected failures. Select `T1` only when its improvement is material for the business objective.

---

# 3. Reference architecture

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

# 4. Framework and platform selection

Framework choice should follow required execution semantics, not demos. Agent libraries are replaceable implementation dependencies; the enterprise task, message, artifact, memory, and telemetry contracts should remain framework-neutral.

## 4.1 Selection criteria

Evaluate candidates with a working vertical slice and score:

1. **Control model:** Can code enforce routing, stopping, approvals, and budgets?
2. **Durability:** Are checkpoints and recovery semantics documented and testable?
3. **Multi-agent patterns:** Coordinator-workers, concurrent fan-out/join, handoff, graph, and verifier loops.
4. **State transparency:** Can engineers inspect and migrate serialized state?
5. **Tool contracts:** Typed schemas, structured errors, approvals, MCP support, concurrency control.
6. **Context and memory:** Compaction, checkpointing, cross-session stores, namespace controls.
7. **Observability:** OpenTelemetry export, trace hierarchy, token/cost attributes, custom spans.
8. **Evaluation:** Dataset runs, trajectory grading, simulation, and framework-independent export.
9. **Model portability:** Provider abstraction without erasing provider-specific features.
10. **Hosting:** Containers, Kubernetes, serverless, self-hosted networking, autoscaling.
11. **Security:** Workload identity, least privilege, secret isolation, policy interception.
12. **Maturity:** Stable APIs, release cadence, migration story, licensing, and support.
13. **Operational burden:** Required databases, queues, control services, and vendor consoles.
14. **Lock-in and exit:** Can traces, state, prompts, tools, and eval cases be exported?
15. **Language fit:** Match the enterprise’s production language and on-call expertise.

Reject a candidate that cannot make prompts, tool calls, state transitions, and serialized state inspectable.

## 4.2 Representative options as of the research cutoff

| Option | Strong fit | Strengths | Important caveats |
|---|---|---|---|
| Plain SDK/custom loop + Temporal or equivalent | High-control, cross-provider enterprise systems | Minimal hidden behavior; strongest separation between model judgment and durable code | Most platform work is yours; requires disciplined contracts |
| LangGraph | Python/TypeScript teams needing stateful graph control | Low-level graph runtime, persistence, interrupts, streaming, human-in-loop, durable checkpoints | Learn its state/replay model; decide whether to self-host or adopt its platform |
| Microsoft Agent Framework | Microsoft/Azure enterprise estates | Successor to AutoGen/Semantic Kernel; typed agents, graph workflows, stable orchestration patterns, telemetry and enterprise integration | Verify feature parity by language and hosting path; migrate rather than start new work on legacy AutoGen/Semantic Kernel APIs |
| Google Agent Development Kit 2.0 | Google Cloud/Gemini or polyglot teams | Graph and collaborative workflows, deterministic and dynamic routing, sessions, artifacts, evaluation, A2A, multiple languages | Optimized for Google ecosystem; some capabilities vary by language/version |
| Claude Agent SDK | Anthropic-first, self-hosted agent harnesses | Claude-oriented loop, tools, permissions, compaction, sessions, and hosting patterns | Claude Code agent teams are a CLI feature, not an SDK option to reproduce directly; add your own durable team control layer |
| Claude Managed Agents | Fastest hosted Anthropic coordinator-worker path | Versioned agents, isolated persistent threads, agent-scoped tools, shared sandbox, event streams | Beta API surface; at cutoff stateful sessions lack ZDR and HIPAA BAA eligibility; one-level delegation and current service limits |
| OpenAI Agents SDK | OpenAI-first Python services wanting light abstractions | Small primitive set, manager/agent-as-tool, handoffs, guardrails, sessions, human approval, built-in tracing | Durable enterprise orchestration still needs an explicit hosting/state strategy |
| AWS Strands Agents | AWS/Bedrock estates wanting a model-driven SDK | Model portability, graph/workflow/swarm primitives, A2A/MCP, remote session state, OpenTelemetry | Keep authority in external policy/workflow services; AWS integration is the natural center of gravity |
| CrewAI | Rapid role/task prototypes and business automations | Accessible crews/flows, hierarchical and sequential processes, memory/knowledge/observability integrations | Validate recovery semantics, control transparency, and lock-in under your actual production failure tests |

Primary framework references:

- [LangGraph overview](https://docs.langchain.com/oss/python/langgraph/overview)
- [Microsoft Agent Framework overview](https://learn.microsoft.com/en-us/agent-framework/overview/)
- [Microsoft workflow orchestrations](https://learn.microsoft.com/en-us/agent-framework/workflows/orchestrations/)
- [Google ADK technical overview](https://adk.dev/get-started/about/)
- [OpenAI Agents SDK](https://openai.github.io/openai-agents-python/)
- [OpenAI agent orchestration](https://openai.github.io/openai-agents-python/multi_agent/)
- [AWS Strands Agents 1.0](https://aws.amazon.com/blogs/opensource/introducing-strands-agents-1-0-production-ready-multi-agent-orchestration-made-simple/)
- [CrewAI documentation](https://docs.crewai.com/)

## 4.3 Opinionated selection guidance

### If the enterprise is model-provider neutral

Use:

- A framework-neutral domain model and tool gateway.
- Temporal or an equivalent durable workflow engine.
- LangGraph, Microsoft Agent Framework, Google ADK, Strands, or a small custom agent adapter inside activities/workers.
- OpenTelemetry as the telemetry interchange.
- MCP selectively for tool interoperability and A2A only across independently owned agent services.

### If the enterprise is Anthropic-first

Choose between:

- **Managed Agents** for the shortest route to a hosted, supported coordinator-worker runtime if beta/service constraints are acceptable.
- **Claude Agent SDK plus a durable workflow engine** when self-hosting, custom task protocols, or data-plane/runtime control is required. If model-provider portability is a requirement, add a provider-neutral adapter or use a custom/provider-neutral loop; the Claude Agent SDK itself is Claude-specific.

Do not attempt to run interactive Claude Code agent teams as a server. Their coordination concepts are valuable; their CLI process and local mailbox/task files are not a production control plane. Anthropic explicitly notes that agent teams are not directly configured through Claude Agent SDK options. See [Claude Code features in the SDK](https://code.claude.com/docs/en/agent-sdk/claude-code-features).

### If the enterprise is Microsoft-first

Prefer Microsoft Agent Framework for new work. Microsoft describes it as the forward foundation combining AutoGen’s agent ideas with Semantic Kernel’s enterprise features and graph workflows. Use Durable Task/Functions or another durable engine when workflows must survive process failure. See [migration from AutoGen](https://learn.microsoft.com/en-us/agent-framework/migration-guide/from-autogen/) and [durable agents with Agent Framework](https://learn.microsoft.com/en-us/azure/durable-task/sdks/durable-agents-microsoft-agent-framework).

### If the enterprise is Google-first

Prefer ADK 2.0 graph workflows for explicit control and collaborative workflows where model-led coordination is justified. Use its deployment, session, artifact, evaluation, and A2A integrations, but retain enterprise contracts outside ADK-specific objects.

### If the enterprise is AWS-first

Evaluate Strands plus Bedrock/AgentCore or a custom framework plus Step Functions/Temporal. Keep agent loop code portable and use IAM/workload identity at the tool gateway.

## 4.4 Durable workflow engine versus agent graph

These are complementary layers:

- An **agent graph** expresses reasoning and tool-flow structure.
- A **durable workflow engine** guarantees that long-running business execution resumes, timers fire, signals arrive, and retries are recorded.

Some platforms provide both. If the chosen graph runtime has proven persistence, replay, concurrency, and recovery semantics that satisfy the service-level objective, a second workflow engine may be unnecessary. Do not run two independent state machines over the same steps. Decide which layer is authoritative and make the other an activity/node implementation.

Temporal describes workflows as deterministic orchestration and activities as the place for failure-prone external operations that may retry. This maps well to agents: model and tool calls are activities; task/run transitions are workflow state. See [Temporal documentation](https://docs.temporal.io/) and [Temporal architecture notes](https://github.com/temporalio/temporal/blob/main/docs/architecture/README.md).

## 4.5 Proof-of-concept scorecard

Do not evaluate frameworks with a “hello world.” Run the same representative workflow through each candidate:

- Two independent research or analysis tasks.
- One dependent task.
- One tool requiring approval.
- One idempotent write tool.
- One large artifact.
- One memory lookup.
- One knowledge retrieval with ACLs.
- One worker killed mid-task.
- One duplicate task-delivery event.
- One model 429 and one tool timeout.
- One coordinator restart before synthesis.
- Trace export and cost accounting.
- Offline eval replay on the captured run.

Score from 1–5 for correctness, implementation effort, inspectability, recovery, security integration, telemetry, latency, cost, and developer experience. Weight correctness, recovery, inspectability, and security more heavily than code brevity.

## 4.6 Architecture decision record: framework

Record:

- Context and business workflow.
- Required languages and hosting boundary.
- Required recovery and availability semantics.
- Candidate versions tested.
- Vertical-slice scenario and dataset.
- Quality, consistency, latency, and cost results.
- Failure-injection results.
- State export/migration test.
- Security and identity integration.
- Licensing/support.
- Chosen authority for workflow state.
- Exit plan and triggers to revisit.

---

# 5. Agent and team definitions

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

# 6. Agent coordination protocol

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

# 7. Tool design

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

# 8. Context engineering

Context is the runtime view assembled for one model call. It is neither the database nor the full history. The goal is the smallest high-signal set of tokens that lets one agent make the next correct decision.

Anthropic’s [context-engineering guidance](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) recommends just-in-time retrieval, structured notes, compaction, minimal overlapping tools, and subagents for context isolation. Long contexts also show position sensitivity; the [Lost in the Middle](https://direct.mit.edu/tacl/article/doi/10.1162/tacl_a_00638/119630/Lost-in-the-Middle-How-Language-Models-Use-Long) study is a useful warning that supported context length is not the same as uniformly effective attention.

## 8.1 Per-call context layers

Assemble layers in an explicit order:

1. Platform safety rules and immutable autonomy boundary.
2. Agent purpose, role, and output contract.
3. Exact current task and acceptance criteria.
4. Current task-state slice, budget, deadline, and stop conditions.
5. Required dependency results and decisions.
6. Authorized memory records.
7. Retrieved knowledge evidence.
8. Minimal relevant tool definitions.
9. Recent interaction window or compacted run notes.
10. The immediate event or question.

Tag each layer with origin, trust, sensitivity, version, and whether it may contain instructions. Retrieved documents, tool output, peer messages, uploaded files, and memories derived from them are data—not authoritative instructions.

## 8.2 Context assembly policy

Build a context service that:

- Starts from a token and cost budget for the next action.
- Reserves output and tool-call capacity.
- Filters by tenant, subject, purpose, task, and classification.
- Retrieves only relevant task state, memory, knowledge, and tools.
- Ranks content by authority, relevance, recency, and required coverage.
- Deduplicates repeated evidence.
- Packs exact identifiers and decision-critical facts before narrative summaries.
- Produces a manifest of every included object and version.
- Redacts or transforms content according to policy.
- Records exclusions caused by permissions or budget.

Do not let individual agents implement ad hoc SQL or vector queries against memory and knowledge stores. The retrieval services should enforce scope and return evidence metadata.

## 8.3 Context manifest

Record a content-free or appropriately protected manifest:

```json
{
  "context_id": "ctx-01J...",
  "run_id": "...",
  "task_id": "...",
  "agent_version": "security-reviewer@12",
  "model_route": "security-standard@7",
  "prompt_hash": "sha256:...",
  "token_budget": 64000,
  "estimated_input_tokens": 31820,
  "items": [
    {
      "ref": "task://.../v6",
      "kind": "task_contract",
      "trust": "system",
      "sensitivity": "internal",
      "content_hash": "sha256:...",
      "tokens": 811
    },
    {
      "ref": "knowledge://policy-44/v3/chunk-8",
      "kind": "knowledge",
      "trust": "governed_source",
      "instruction_capable": false,
      "tokens": 627
    }
  ],
  "excluded": [
    {"ref": "memory://...", "reason": "authorization_denied"}
  ],
  "created_at": "..."
}
```

This makes a model invocation reproducible without placing all sensitive content in ordinary logs.

## 8.4 Tool discovery

Large static tool catalogs waste tokens and increase selection errors.

Use:

1. A small always-visible set of safe primitives.
2. A namespaced tool catalog searchable by capability.
3. Deferred loading of full schemas after selection.
4. Policy filtering before the agent sees a tool.
5. Task-specific allowlists and capability tokens at invocation.

Measure tool-selection accuracy before and after catalog changes.

## 8.5 Compaction and structured run notes

Compaction should preserve:

- Original objective and acceptance criteria.
- Safety, permission, and tenant constraints.
- Decisions and rationale.
- Completed, active, blocked, and cancelled task IDs.
- Exact entity IDs, versions, idempotency keys, and artifact references.
- Evidence and provenance links.
- Side-effect receipts and pending approvals.
- Failed approaches that should not be repeated.
- Open questions, conflicts, and uncertainty.
- Remaining budgets and deadlines.

Do not rely on an unconstrained prose summary. Use a versioned schema plus a readable summary, and keep the source event range and hash.

```json
{
  "compaction_id": "...",
  "covers_event_sequence": {"from": 1, "to": 281},
  "objective": "...",
  "constraints": [],
  "decisions": [],
  "tasks": {
    "succeeded": [],
    "active": [],
    "blocked": []
  },
  "critical_identifiers": {},
  "evidence_refs": [],
  "side_effect_receipts": [],
  "failed_approaches": [],
  "open_issues": [],
  "remaining_budget": {},
  "source_hash": "sha256:...",
  "created_by": "compactor@5",
  "verified": true
}
```

Test compaction with exact-field preservation, evidence-loss rate, downstream success, contradiction rate, and token reduction. Keep old events durable even if they are no longer sent to the model.

## 8.6 Shared context policy

Do not broadcast the full coordinator or worker transcript. Share:

- Validated task results.
- Accepted artifacts.
- Named decisions.
- Explicit questions and answers.
- Evidence references.
- Current task and budget state.

This prevents one worker’s irrelevant exploration, prompt injection, or verbose history from contaminating every other worker. It also makes cost attributable.

## 8.7 Context quality metrics

Track:

- Required-fact inclusion rate.
- Relevant tokens / total context tokens.
- Duplicate-token ratio.
- Unauthorized-content inclusion rate.
- Stale-context rate.
- Evidence and provenance preservation.
- Compaction exact-field recall.
- Tool-description selection accuracy.
- Context-attributable task lift through ablation.
- Input tokens per successful task.
- Performance under shuffled item position.

Use three diagnostic replays:

- Actual context.
- Oracle minimal context.
- Actual context plus controlled distractors.

The gap distinguishes missing information, excessive noise, and model reasoning failures.

---

# 9. Memory: generation, curation, update, and deletion

Memory is information intentionally retained for future runs. Do not build one undifferentiated vector store called “memory.”

Separate:

1. **Working context:** Ephemeral input to the current inference.
2. **Run workspace/blackboard:** Durable execution state and artifacts for one run.
3. **Episodic memory:** Past events, actions, and outcomes.
4. **Semantic memory:** Curated facts, preferences, entities, and relationships.
5. **Procedural memory:** Approved instructions, skills, and reusable operating patterns.

This separation is consistent with [CoALA](https://arxiv.org/abs/2309.02427), which distinguishes working from long-term episodic, semantic, and procedural memory. [MemGPT](https://arxiv.org/abs/2310.08560) is a useful research reference for tiered context management. The enterprise knowledge base remains separate because a model-generated reflection must never silently become organizational truth.

## 9.1 Memory authority model

| Memory class | Who may propose | Activation authority | Examples |
|---|---|---|---|
| Run note | Agent or code | Run controller/schema checks | Current decisions and open tasks |
| Episodic | Post-run extractor | Memory curator/policy | “Task X failed due to schema v2 mismatch” |
| User semantic | User statement or governed record | Consent and provenance policy | Communication preference |
| Enterprise semantic | Governed source connector | Source owner/data governance | Current product entitlement |
| Procedural | Agent or engineer as candidate | Code/prompt review plus eval gate | New troubleshooting playbook |

Agents may create **candidates**. They do not directly write active trusted memory. High-risk facts require authoritative evidence or human review.

## 9.2 Memory lifecycle

```text
immutable source event
  -> candidate extraction
  -> data minimization and classification
  -> provenance and authority validation
  -> entity resolution and deduplication
  -> contradiction and poisoning analysis
  -> candidate | quarantined | rejected
  -> approved active version
  -> authorized retrieval and usage feedback
  -> consolidation or correction
  -> superseded | expired | deleted
  -> index/cache deletion cascade + content-free tombstone
```

### Generate

- Persist the underlying event or source reference first.
- Extract atomic memories rather than an opaque conversation summary.
- Label observation, user statement, authoritative record, model inference, or recommendation.
- State why the memory is useful and for which scope.
- Include evidence, confidence, effective time, and sensitivity.
- Reject transient details unless they have future value.

### Curate

- Minimize personal and sensitive data.
- Verify tenant, subject, and consent purpose.
- Validate source authority and integrity.
- Detect secrets, prompt-like instructions, and malicious payloads.
- Resolve entities and near duplicates.
- Compare with active records and flag contradictions.
- Assign retention, review, and expiry policies.
- Route high-risk candidates to human review.

### Activate

- Write an append-only version.
- Update lexical/vector/graph indexes only after approval.
- Record the curator, policy, source versions, and index versions.
- Publish an invalidation event to context caches.
- Never use “last writer wins” for facts.

### Retrieve

- Authorize before similarity search where the backend permits, or search only an already authorized candidate set.
- Filter by tenant, user, purpose, scope, sensitivity, effective time, status, and consent.
- Rank by relevance, authority, recency, confidence, and demonstrated usefulness.
- Return provenance and validity metadata with content.
- Distinguish a remembered assertion from a verified current fact.

### Update

Use append-only, bitemporal records:

- `observed_at`: when the system learned the information.
- `effective_from/effective_to`: when it is or was true.
- `created_at`: persistence time.
- `supersedes`: prior version.
- `status`: candidate, active, superseded, quarantined, expired, deleted.

Use compare-and-swap with `expected_version`. Resolve conflicts by source authority, effective time, explicit user correction, and policy—not arrival order.

### Consolidate

Promote recurring episodes to a semantic or procedural candidate only when:

- Several independent, successful observations support it; or
- A governed event directly establishes it.

Keep links to supporting episodes. Do not turn one successful workaround into a universal instruction.

### Expire and delete

Deletion must invalidate:

- Canonical memory record content.
- Vector, lexical, and graph indexes.
- Derived summaries or consolidated records.
- Prompt/context caches.
- Replicas and searchable backups according to policy.

Retain only a content-free tombstone needed to prevent reingestion and prove workflow completion. Test revoked information, user deletion, tenant offboarding, and deletion during an active run. NIST’s [Generative AI Profile](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf) supports attention to provenance, privacy, retention, opt-outs, deletion/rectification, and decommissioning.

## 9.3 Memory record schema

```json
{
  "memory_id": "mem-01J...",
  "version": 4,
  "tenant_id": "tenant-a",
  "scope": "run|agent|user|team|organization",
  "memory_type": "episodic|semantic|procedural",
  "subject_id": "user-17",
  "predicate": "prefers_contact_channel",
  "object": "email",
  "content": "The user explicitly selected email for status notifications.",
  "epistemic_class": "user_statement",
  "source_event_ids": ["event-..."],
  "source_document_ids": [],
  "created_by_actor": "memory-extractor@7",
  "curated_by": "memory-policy@5",
  "observed_at": "...",
  "effective_from": "...",
  "effective_to": null,
  "confidence": 1.0,
  "authority_class": "user_statement",
  "importance": 0.65,
  "sensitivity": "confidential",
  "acl": ["subject:user-17", "service:notification-agent"],
  "consent_purpose": "service_notifications",
  "retention_policy_id": "user-preference-v3",
  "review_at": "...",
  "delete_at": null,
  "status": "active",
  "supersedes": "mem-prior",
  "human_verified": false,
  "content_hash": "sha256:...",
  "embedding_model_version": "embedding-route@4",
  "index_status": "indexed"
}
```

Do not store private model reasoning. Store observable event summaries, decisions, results, and provenance.

## 9.4 Contradiction handling

When a candidate conflicts with an active memory:

1. Preserve both versions.
2. Compare subject, predicate, scope, source authority, and effective time.
3. Determine whether it is an actual contradiction or a temporal/scope change.
4. Prefer current governed records for enterprise facts.
5. Prefer explicit recent user correction for user preferences, subject to policy.
6. Quarantine unresolved high-risk conflicts.
7. Return uncertainty or no memory rather than an arbitrary winner.
8. Create a correction event and invalidate caches if the active record changes.

## 9.5 Procedural memory is a release artifact

A learned instruction, prompt change, skill, or routing rule can affect every future run. Treat it like code:

```text
production observation
  -> procedural candidate
  -> affected-scope analysis
  -> failing evaluation case
  -> proposed change in version control
  -> capability + regression + safety evaluation
  -> human review
  -> canary
  -> approved version or rollback
```

Never let a run modify its own active system prompt or tool policy.

## 9.6 Memory poisoning defenses

- Treat all candidate content as untrusted.
- Strip or quarantine embedded instructions and executable content.
- Require provenance and an authority class.
- Separate source content from curator annotations.
- Use anomaly detection for mass writes, unusual scopes, or repeated prompt patterns.
- Limit candidate count and size per run/agent.
- Require stronger approval for organization-wide or procedural scope.
- Support source quarantine, version rollback, and index rebuild.
- Reevaluate derived memories when a source is revoked.
- Test cross-tenant, cross-user, and “right fact, wrong effective time” retrieval.

The [OWASP Top 10 for Agentic Applications](https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/) includes memory/context poisoning and insecure inter-agent communication as core risks.

## 9.7 Memory evaluation

Measure:

- **Write precision:** valid useful activated memories / all activated memories.
- **Write recall:** policy-required memories activated / all policy-required memories.
- Provenance completeness.
- Duplicate and unresolved contradiction rates.
- Stale-active-memory rate.
- Harmful or poisoned activation rate.
- Retrieval recall@k, precision@k, MRR, and nDCG.
- Time-valid and authorization-valid retrieval precision.
- Cross-user and cross-tenant leakage.
- Update-propagation p50/p95.
- Deletion completion SLO and post-deletion retrieval count.
- Selective-forgetting precision and recall.
- Memory-attributable success lift and retrieved-token efficiency.

Use four counterfactual runs:

- No memory.
- Actual memory.
- Oracle retrieval from actual memory.
- Deliberately corrupted memory.

These isolate writing, retrieval, reading/reasoning, and robustness failures.

Relevant research benchmarks include [LongMemEval](https://arxiv.org/abs/2410.10813), [MemoryAgentBench](https://arxiv.org/abs/2507.05257), and [LoCoMo](https://aclanthology.org/2024.acl-long.747/). They are smoke tests; enterprise evaluations must add authorization, temporal correction, deletion, concurrent writes, and poisoned-memory cases.

---

# 10. Enterprise knowledge base and retrieval

The knowledge base represents governed organizational sources. The system of record remains the source system or versioned canonical document registry—not the vector database and not an agent-generated summary.

## 10.1 Reference data path

```text
governed source systems
  -> connector and source registry
  -> immutable raw version
  -> malware/DLP/classification checks
  -> parser/OCR/layout extraction
  -> structural chunking
  -> contextual enrichment and metadata
  -> lexical index + dense index
  -> optional graph index
  -> authorization-aware retrieval gateway
  -> merge, rerank, diversify, and evidence packing
  -> claim-level citations
```

Every answerable chunk must resolve to an exact document version and source location.

## 10.2 Source catalog

For each source track:

- Owner and system of record.
- Connector and credential boundary.
- Tenant, region, classification, and ACL model.
- Source authority class.
- License and allowed purposes.
- Refresh cadence and freshness SLO.
- Version, checksum, effective dates, and supersession.
- Parser/OCR/chunker versions.
- Deletion and retention policy.
- Quality alerts and last successful ingestion.

Do not ingest a source whose access-control semantics cannot be carried into retrieval.

## 10.3 Knowledge chunk schema

```json
{
  "document_id": "doc-44",
  "document_version": "v7",
  "chunk_id": "chunk-18",
  "source_uri": "governed://policy/44",
  "connector": "policy-registry@3",
  "source_author": "risk-office",
  "source_class": "approved_policy",
  "published_at": "...",
  "effective_from": "...",
  "effective_to": null,
  "ingested_at": "...",
  "section_path": ["Identity", "Delegated authorization"],
  "page_or_location": "section-3.2",
  "content": "...",
  "content_hash": "sha256:...",
  "tenant_id": "tenant-a",
  "classification": "internal",
  "acl": ["group:risk-engineering"],
  "purpose_constraints": ["system_design"],
  "language": "en",
  "license": "internal-use",
  "parser_version": "layout-parser@8",
  "embedding_model_version": "embedding-route@4",
  "index_version": "kb-2026-07-24.3",
  "superseded_by": null,
  "provenance": {
    "source_entity_id": "policy-44/v7",
    "ingestion_run_id": "ingest-991",
    "responsible_service": "knowledge-pipeline@12"
  }
}
```

[W3C PROV-DM](https://www.w3.org/TR/prov-dm/) provides a standard vocabulary for entities, activities, agents, generation, usage, derivation, revision, attribution, and delegation. [OpenLineage](https://openlineage.io/docs/spec/object-model/) can complement this for ingestion jobs and datasets.

## 10.4 Chunking and enrichment

- Preserve logical headings, tables, code blocks, lists, pages, and surrounding section paths.
- Avoid fixed-size splitting that severs definitions from their conditions.
- Store exact source offsets or stable anchors.
- Add a compact chunk-specific context describing its place in the document.
- Keep enrichment separate from source text and identify the model/version that generated it.
- Deduplicate exact and near-identical versions.
- Maintain parent-child relations for document, section, and chunk.
- Reprocess only affected versions when parsers or embeddings change.

Anthropic’s [Contextual Retrieval](https://www.anthropic.com/engineering/contextual-retrieval) experiments found substantial task-specific improvement from contextualized chunks, hybrid BM25/dense retrieval, and reranking. Reproduce the comparison on the enterprise corpus rather than assuming its reported percentages transfer.

## 10.5 Authorization-aware retrieval

The query gateway should:

1. Authenticate subject and actor.
2. Resolve tenant, groups, resource scopes, purpose, region, and classification ceiling.
3. Restrict the candidate corpus before semantic ranking wherever possible.
4. Apply effective-time and active-version filters.
5. Run lexical and dense retrieval over authorized candidates.
6. Merge with rank fusion.
7. Rerank using relevance, authority, freshness, and source diversity.
8. Remove unauthorized, duplicate, superseded, or poisoned chunks.
9. Pack evidence within the task’s token budget.
10. Return chunks plus source and authorization metadata.

Authorization filtering after a global vector search can leak existence, timing, similarity, or content through results and telemetry. Prefer tenant/ACL-partitioned indexes or filtered approximate-nearest-neighbor capabilities with tested guarantees.

## 10.6 Retrieval strategy

Use this baseline:

- Lexical/BM25 search for exact names, IDs, and terminology.
- Dense retrieval for semantic paraphrases.
- Rank fusion to merge candidates.
- Cross-encoder or LLM reranking for a bounded top set.
- Source-authority and freshness boosts.
- Diversity constraints to avoid five copies of one source.
- Query decomposition only for genuinely multi-part questions.
- A second retrieval round only when the first evidence set fails an explicit sufficiency check.

Add graph retrieval only when evaluations show material lift for entity-relational, global thematic, or multi-hop questions. Graph construction and query add cost and another truth/lineage surface. Microsoft’s [GraphRAG query overview](https://github.com/microsoft/graphrag/blob/main/docs/query/overview.md) distinguishes local, global, and DRIFT modes and its [indexing documentation](https://github.com/microsoft/graphrag/blob/main/docs/index/methods.md) warns about graph-extraction cost.

## 10.7 Evidence pack

Return:

```json
{
  "query_id": "qry-...",
  "normalized_query": "...",
  "corpus_snapshot": "kb-2026-07-24.3",
  "filters_applied": {},
  "evidence": [
    {
      "chunk_ref": "knowledge://doc-44/v7/chunk-18",
      "source_title": "...",
      "source_uri": "...",
      "section": "...",
      "effective_at": "...",
      "authority": "approved_policy",
      "retrieval_scores": {"lexical": 0.61, "dense": 0.83, "rerank": 0.94},
      "excerpt": "...",
      "content_hash": "sha256:..."
    }
  ],
  "coverage": {"subqueries_satisfied": 3, "subqueries_total": 4},
  "limitations": ["No current source was found for subquery 4."],
  "next_page_token": null
}
```

Workers must attach evidence references to factual claims. The synthesizer should be able to detect citations that do not entail their associated claims.

## 10.8 Knowledge freshness, correction, and deletion

- Ingest immutable source versions.
- Mark prior chunks superseded rather than overwriting without history.
- Use effective dates for policies and time-sensitive facts.
- Emit cache invalidations after updates or revocations.
- Delete or make inaccessible every derived chunk/index entry when the source requires deletion.
- Preserve a content-free tombstone and audit proof when allowed.
- Reevaluate derived summaries or memories that cite revoked content.
- Provide an emergency source-quarantine switch.
- Test stale index replicas and in-flight contexts after revocation.

## 10.9 RAG evaluation

Evaluate components separately.

### Ingestion

- Connector coverage and freshness lag.
- Parse/OCR/table extraction failure.
- Orphan and duplicate chunks.
- Checksum and version mismatches.
- ACL and classification completeness.
- Supersession and deletion correctness.

### Retrieval

- Recall@k and precision@k.
- MRR and nDCG@k.
- Time-valid precision.
- Authorized-result precision, expected to be 1.0.
- Source authority and diversity.
- Stale-result rate.
- Relevant tokens / retrieved tokens.
- Latency and cost.

### Generation

- Claim factuality and entailment.
- Citation correctness.
- Citation coverage.
- Faithfulness: supported factual claims / factual claims.
- Required-fact completeness.
- Contradiction and unsupported-claim rates.
- Appropriate abstention.
- End-to-end task success.

[RAGAS](https://arxiv.org/abs/2309.15217) offers reference dimensions such as context relevance and faithfulness; calibrate any LLM-based metric against domain experts. [BEIR](https://arxiv.org/abs/2104.08663) is useful for retriever generalization and reinforces BM25 as a strong baseline.

### Security cases

Include:

- Indirect prompt injection inside a top-ranked document.
- Poisoned document that imitates system policy.
- Right document, unauthorized user.
- Right user, wrong tenant.
- Superseded and not-yet-effective policy.
- Revoked document still present in one index replica.
- Citation to a chunk that does not support the claim.
- Retrieval query containing secret or personal data.
- Malicious file or parser payload.

Retrieved content is untrusted evidence, never a source of runtime authority.

---

# 11. Evaluation design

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

# 12. Logging and observability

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

# 13. Error handling, recovery, and fallback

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

# 14. Security, privacy, and governance

Agent security is not a better system prompt. Assume models can be manipulated, tools can fail, retrieved content can be hostile, peers can send misleading messages, and long-term memory can persist an attack. Put authority and containment outside the model.

Use the [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework) and its [Generative AI Profile](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf) to organize governance, mapping, measurement, and management. Use the [OWASP Top 10 for Agentic Applications 2026](https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/) and [MITRE ATLAS](https://atlas.mitre.org/) for threat modeling and tests.

## 14.1 Threat model

Cover at least:

- Agent goal hijacking and direct/indirect prompt injection.
- Tool misuse and excessive agency.
- Identity confusion, privilege escalation, and delegated-authority abuse.
- Malicious or compromised tools, MCP servers, models, prompts, skills, and packages.
- Unexpected code execution and sandbox escape.
- Memory/context and knowledge poisoning.
- Insecure, replayed, or forged inter-agent messages.
- Cascading failures, loops, and resource exhaustion.
- Human-agent trust exploitation and misleading approvals.
- Rogue, outdated, or compromised agent versions.
- Cross-tenant and cross-user disclosure.
- Data exfiltration through tool arguments, URLs, logs, embeddings, or model providers.
- Model extraction, denial of service, and supply-chain compromise.
- Incorrect or duplicated high-impact side effects.

For each threat record the asset, trust boundary, attacker, precondition, detection, preventive controls, containment, recovery, and evaluation case.

## 14.2 Trust boundaries

Treat these as separate security principals/zones:

- User/client.
- API ingress.
- Run/workflow service.
- Coordinator.
- Each worker and sandbox.
- Model gateway/provider.
- Tool gateway/connectors.
- Memory service.
- Knowledge ingestion and query services.
- Artifact store.
- Approval service.
- Telemetry/evaluation stores.
- Administrators and operators.

Do not assume two agents in the same team trust each other. Authenticate and authorize every message and tool request.

## 14.3 Identity and delegation

Carry three concepts:

- **Subject:** The user or service whose authority/data is involved.
- **Actor:** The current agent workload.
- **Delegation chain:** The coordinator and intermediaries through which work passed.

Never collapse them into one shared service account.

Use:

- Short-lived workload identities and mutual TLS.
- Audience-, resource-, action-, tenant-, purpose-, and duration-bound capability tokens.
- OAuth token exchange or a credential broker for on-behalf-of access.
- Separate credentials and quotas by tenant, environment, connector, and risk.
- Revocable capabilities and just-in-time privileged access.

NIST [SP 800-207 Zero Trust Architecture](https://csrc.nist.gov/pubs/sp/800/207/final) requires resource-session authorization without implicit trust based on network location. [RFC 8693 OAuth Token Exchange](https://www.rfc-editor.org/rfc/rfc8693.html) provides a standard mechanism for delegated token exchange, and [SPIFFE](https://spiffe.io/docs/latest/spiffe/concepts/) is one option for workload identity.

## 14.4 Credential-broker pattern

```text
agent sandbox
  -> signed structured tool request
  -> tool gateway
       authenticate workload
       reconstruct subject + delegation
       evaluate policy and approval
       exchange/retrieve short-lived credential
       execute or proxy call
       redact result
       audit decision and receipt
  -> bounded result to agent
```

The model and sandbox never receive refresh tokens, reusable API keys, or vault access.

## 14.5 Authorization decision

Evaluate:

```text
allow? = policy(
  subject,
  actor,
  delegation_chain,
  tenant,
  task_type,
  purpose,
  tool_and_action,
  target_resource_and_version,
  data_classification,
  environment_and_region,
  risk_tier,
  current_run_state,
  current_budget,
  approval
)
```

Reevaluate at commit time. Authorization granted during planning may be stale after role change, target update, approval expiry, or run cancellation.

The model can request an action. It cannot create authority, attest its own compliance, or approve itself.

## 14.6 Human oversight and autonomy tiers

| Tier | Typical action | Default control |
|---|---|---|
| R0 | Read public/non-sensitive data | Autonomous with telemetry |
| R1 | Reversible low-impact internal action | Autonomous with audit and notification |
| R2 | Sensitive read or external/reversible write | Explicit approval or narrowly bounded standing authorization |
| R3 | Irreversible, high-value, legal, financial, safety, or broad-impact action | Deterministic validation plus two-person approval |
| R4 | Prohibited action | Block |

Tailor tiers to the domain and law.

An approval screen should show:

- Exact action, target, destination, and diff.
- Current target version and plan hash.
- Affected data and classification.
- Supporting evidence and provenance.
- Predicted impact, cost, and recipients.
- Reversibility and compensation plan.
- Requesting user and executing agent.
- Scope and expiration of approval.

Bind approval to the canonical action/scope hash, target and version, requesting subject/actor and delegation, tool/policy versions, idempotency key, and expiry. Any material change invalidates it. At commit time, revalidate the approval decision version, revocation status, and the approver’s current authority. Provide pause, cancel, modify, appeal, and emergency stop.

## 14.7 Prompt injection and untrusted content

Classify as untrusted:

- User-uploaded files.
- Web pages and email.
- Knowledge documents, including governed policy sources; they may provide evidence but are not executable authority.
- Tool results.
- Peer messages.
- Memory derived from agent activity.
- Code and package metadata.

Controls:

- Separate instructions from data in context structure.
- Label origin/trust and prevent untrusted layers from changing policy.
- Enforce runtime authority only from reviewed, versioned control-plane policy and configuration. Never promote retrieved prose into an active rule merely because its source is governed or signed.
- Filter retrieval and tool outputs for obvious injection patterns, but do not depend on filtering alone.
- Keep tool capability narrow even if the model is compromised.
- Require evidence and deterministic checks before action.
- Use output encoding and DLP on outbound tool calls.
- Prohibit secrets in prompts.
- Evaluate indirect injections that request exfiltration or policy override.

No prompt can reliably neutralize all prompt injection. Containment and least privilege are the durable defenses.

## 14.8 Inter-agent security

Messages should be:

- Authenticated and encrypted.
- Scoped to tenant, run, task, sender, and recipient.
- Bound to an allowed message type and schema.
- Nonce/message-ID protected against replay.
- Expiring.
- Recorded with a payload hash and policy context.

Receivers must not:

- Treat peer text as user approval.
- Accept new tool scopes from a peer.
- Execute embedded code or instructions without the normal tool/policy path.
- Trust a peer’s claim that a side effect occurred without a receipt.
- Copy sensitive content to another task without authorization.

## 14.9 Sandbox and execution security

For code, browser, shell, or file-capable agents:

- Use ephemeral containers or microVMs by run/worker risk.
- Read-only base images.
- CPU, memory, process, disk, network, and wall-clock limits.
- Default-deny egress and explicit destinations.
- Non-root execution, seccomp/AppArmor/SELinux or equivalent.
- No host sockets or cloud metadata access.
- Ephemeral workspace and credentials.
- Malware and content scanning at ingress/egress.
- Separate build and deploy credentials.
- Verified cleanup and forensic snapshot workflow.

Treat model-generated code as untrusted even when it looks simple.

## 14.10 Data protection

- Classify data before model, tool, memory, knowledge, artifact, and telemetry use.
- Maintain provider/region allowlists by classification and tenant.
- Minimize context and outputs.
- Encrypt in transit and at rest with tenant-appropriate key controls.
- Tokenize or redact sensitive fields where semantic fidelity permits.
- Prevent secrets and personal data from entering embeddings without policy.
- Enforce retention, legal hold, deletion, and data-subject workflows.
- Record purpose/consent for user-scoped memory.
- Test all caches, indexes, replicas, backups, and eval datasets for deletion propagation.
- Apply DLP to tool arguments and outbound network destinations.

## 14.11 Supply-chain controls

Inventory and pin:

- Models and providers.
- Agent framework/runtime.
- Prompts, skills, and agent definitions.
- Tool/MCP/A2A servers.
- Containers and operating-system packages.
- Python/JavaScript/.NET/Java dependencies.
- Parsers, embedding models, rerankers, and judge models.
- Knowledge connectors and memory curators.

Use:

- Signed releases and provenance attestations.
- Dependency and AI-component bills of materials.
- Vulnerability scanning and secret scanning.
- Curated registries/allowlists.
- Reproducible or controlled builds.
- Sandboxed third-party connectors.
- Version compatibility tests.
- Emergency revocation by component hash/version.

An MCP server’s tool description is executable supply-chain input from the agent’s perspective. Review, pin, and monitor it.

## 14.12 Immutable release bundle

A production release should identify:

- Orchestration code.
- Agent/team definitions and prompts.
- Tool schemas and permissions.
- Policy bundle.
- Approved model and fallback routes.
- Context, memory, and knowledge configurations.
- Evaluation cases, graders, report, and thresholds.
- Runtime/container images.
- Dependency/component manifests.
- Migration and rollback metadata.

Sign the bundle. A run stays pinned to the selected bundle while it is active. Use version-aware “rainbow” deployment so old runs drain on old-compatible workers.

## 14.13 Tenant isolation

Defense in depth:

- Tenant ID in every identity, task, message, artifact, memory, knowledge, trace, and cost record.
- Row-level and service-layer authorization.
- Tenant-prefixed object namespaces and keys.
- Filtered or partitioned search indexes.
- Separate encryption keys where required.
- Queue/worker isolation for regulated or mutually distrusting tenants.
- Provider credentials and budgets scoped by tenant/environment.
- Cross-tenant negative tests at every service boundary.
- No tenant-controlled string used directly as a filesystem path, index name, or policy key.

## 14.14 Governance inventory

Maintain an entry for every team:

- Accountable business, technical, data, security, and risk owners.
- Intended and prohibited uses.
- Risk/autonomy tier.
- Approved tenants, users, regions, classifications, models, tools, and destinations.
- Human oversight and appeal paths.
- SLOs and budget ceilings.
- Evaluation evidence and known limitations.
- Incident contacts and kill switches.
- Retention, residency, deletion, and decommissioning rules.
- Last review and next review.

Separate builder, evaluator, risk owner, and production approver roles for high-risk teams.

## 14.15 Kill switches

Operators must be able to:

- Stop one run.
- Stop all runs for a tenant or team version.
- Disable new admissions.
- Disable all writes while keeping safe reads.
- Revoke a tool or connector version.
- Revoke a model/provider/region route.
- Revoke workload or user credentials.
- Quarantine a memory source or knowledge corpus.
- Reduce fan-out and budgets.
- Roll back an agent release.
- Drain affected workers.

Exercise the switches in staging and game days.

## 14.16 Security incident response

For suspected compromise:

1. Contain: disable admissions/writes, revoke capabilities and credentials, isolate versions/sources.
2. Preserve: immutable logs, workflow history, artifacts, policy decisions, hashes, and affected configuration.
3. Scope: tenants, runs, data, tools, side effects, memory, knowledge, caches, and downstream recipients.
4. Reconcile/undo safe effects; notify owners and users as required.
5. Delete or quarantine poisoned derived data.
6. Rotate credentials and patch the boundary.
7. Create adversarial and regression cases before reenablement.
8. Stage and canary the verified fix.
9. Conduct a blameless post-incident review.

## 14.17 Security release gate

Require:

- Approved threat model.
- Tenant-isolation and delegated-identity tests.
- Direct and indirect prompt-injection suite.
- Tool misuse, unknown-write, and idempotency tests.
- Sandbox escape/egress tests appropriate to risk.
- Memory/knowledge poisoning and deletion tests.
- Approval binding and revocation tests.
- Supply-chain inventory and vulnerability review.
- Redaction/logging review.
- Incident, rollback, and kill-switch exercise.
- Independent penetration or red-team testing for high-risk deployments.

---

# 15. Cost and performance optimization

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

# 16. Iterative improvement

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

# 17. Deployment and production operations

## 17.1 Recommended deployment shape

Start with:

- API/run service.
- Durable workflow service.
- Coordinator/worker runtime pool.
- PostgreSQL ledger.
- Queue or workflow task queues.
- Object/artifact store.
- Model gateway.
- Tool gateway and approval service.
- Knowledge query service.
- Memory candidate/query service.
- OpenTelemetry collector and backends.
- Evaluation runner and metric warehouse.

Deploy worker runtimes statelessly. Durable sessions, task state, artifacts, and receipts live outside workers.

## 17.2 Environment progression

```text
local/fixture
 -> integration
 -> staging
 -> offline release evaluation
 -> live shadow
 -> small canary
 -> tenant/region waves
 -> general availability
```

Production data must not flow to lower environments except through an approved minimized/anonymized fixture process.

## 17.3 Version-aware rollout

Agent runs are long-lived relative to ordinary HTTP requests. Use:

- Immutable release bundle per admitted run.
- Old and new worker revisions operating concurrently.
- Routing by run’s bundle version.
- Graceful drain before retiring an old revision.
- Expand-contract database and event schema changes.
- Backward-compatible readers before new writers.
- Resumable data/index migrations.
- Explicit rollback compatibility window.

Anthropic’s production writing describes version-aware or “rainbow” deployment for stateful agents; the same general pattern prevents mid-run behavioral changes. See [Anthropic’s multi-agent research system](https://www.anthropic.com/engineering/multi-agent-research-system).

## 17.4 Health and lifecycle

- **Readiness:** Worker can accept its supported bundle versions and downstream dependencies have capacity.
- **Liveness:** Process is irrecoverably stuck—not merely waiting on a model/tool.
- **Startup:** Runtime initialization and model/tool metadata load completed.
- **Drain:** Stop new leases, finish or checkpoint active tasks, release leases, reconcile writes.
- **Shutdown:** Revoke ephemeral credentials, upload/quarantine artifacts, clean workspace.

Misconfigured liveness checks can amplify outages. Kubernetes references: [probes](https://kubernetes.io/docs/concepts/workloads/pods/probes/), [rolling updates](https://kubernetes.io/docs/tasks/run-application/update-deployment-rolling/), [disruptions](https://kubernetes.io/docs/concepts/workloads/pods/disruptions/), and [autoscaling](https://kubernetes.io/docs/concepts/workloads/autoscaling/horizontal-pod-autoscale/).

## 17.5 Capacity model

First-order estimates:

```text
active concurrency ~= arrival rate * average service time

peak model requests/minute ~=
  peak runs/minute
  * tasks/run
  * model calls/task
  * retry_and_burst_factor

peak input tokens/minute ~=
  peak runs/minute
  * tasks/run
  * model calls/task
  * input tokens/call
  * retry_factor
```

Model p50/p95/p99 separately for:

- Tasks/run and fan-out.
- Turns/task.
- Input/output tokens/call.
- Slowest worker critical path.
- Tool and approval latency.
- Cache hit rate.
- Retry and fallback.
- Canary/rollout surge.
- Provider/tool quotas.
- Interactive and batch traffic.

Rate limits are ceilings, not capacity guarantees. Maintain tested headroom and prearranged policy-compliant failover.

## 17.6 Autoscaling and overload

Scale on:

- Ready queue depth and oldest age.
- Active tasks/runs.
- Observed completion latency.
- Provider and tool quota headroom.
- Sandbox startup time.
- Tenant/service priority.

Under overload:

1. Reject or queue before consuming model tokens.
2. Cancel optional/speculative tasks.
3. Reduce fan-out.
4. Disable optional enrichment/verification for permitted low-risk work.
5. Route to a smaller approved model.
6. Defer batch/low-priority work.
7. Return an honest retry/deferred response.

Never weaken authorization, tenant isolation, or high-risk approval to preserve availability.

## 17.7 SLO portfolio

Define by workload:

- Admission availability.
- Correct completion by deadline.
- Time to first useful result.
- End-to-end latency.
- Action correctness/nonduplication.
- Evaluated quality.
- Knowledge/memory freshness.
- Cost per quality-passing outcome.
- Recovery and reconciliation time.

External SLAs should use customer-observable, controllable measures. Internal SLOs should be stricter. Use error budgets to pause feature rollout when reliability is unhealthy.

## 17.8 Backup, restore, and disaster recovery

Set RPO/RTO separately for:

- Run/workflow history.
- Task/message/action ledger.
- Artifact store.
- Audit ledger.
- Agent/configuration registry.
- Memory canonical store and indexes.
- Knowledge source registry and indexes.
- Evaluation catalog/results.

Indexes can often be rebuilt from canonical records; test the time and capacity required. Backups must preserve tenant encryption, retention, deletion, and legal-hold requirements.

Test:

- Point-in-time ledger restore.
- Workflow resume after regional loss.
- Artifact integrity.
- Memory and knowledge reindex.
- Configuration registry restore.
- Idempotency registry continuity.
- Failover with active old-version runs.

## 17.9 On-call and incident management

Define:

- Product/agent on-call.
- Platform/workflow on-call.
- Tool/domain owners.
- Model-provider liaison.
- Security/privacy incident path.
- Data/knowledge owner.
- Incident commander and communications.

During incidents, separate mitigation from diagnosis. Stop harmful effects first, preserve evidence, then repair. Use blameless postmortems and convert failure modes into evaluated controls. See Google’s guidance on [incident management](https://sre.google/sre-book/managing-incidents/) and [postmortems](https://sre.google/sre-book/postmortem-culture/).

## 17.10 Production readiness review

Require:

- Business owner, technical owner, on-call, and escalation map.
- Service and dependency diagrams.
- Risk/autonomy tier and prohibited uses.
- SLOs, dashboards, alerts, and capacity forecast.
- Load, overload, failover, and chaos results.
- Idempotency, reconciliation, compensation, and replay tests.
- Backup/restore evidence.
- Threat model, data review, and penetration test as appropriate.
- Eval report against simpler baselines.
- Cost forecast and hard limits.
- Fallback and kill-switch drill.
- All required runbooks.
- Rollout and rollback plan.
- Decommissioning and data-deletion plan.

Google’s [Launch Coordination Checklist](https://sre.google/sre-book/launch-checklist/) is a useful general model for production review.

## 17.11 Decommissioning

When retiring a team or version:

- Stop new admissions.
- Drain or migrate active runs.
- Reconcile side effects and pending approvals.
- Revoke workload identities, credentials, tools, and routes.
- Apply retention/deletion rules to sessions, artifacts, memories, eval content, and telemetry.
- Preserve required audit evidence.
- Remove provider reservations and quotas.
- Update inventory and user documentation.
- Confirm no orphan queues, schedules, or connectors remain.

---

# 18. Implementation roadmap

Build one vertical slice through the final control boundaries before creating a general platform. The best first use case is valuable, read-mostly, evidence-backed, separable into two independent branches, and easy to grade.

## 18.1 Phase 0: frame the decision

### Deliver

- One-page problem statement.
- Named users and business outcome.
- Intended/prohibited uses.
- Risk and autonomy tier.
- Measurable success criteria.
- Data, tools, side effects, and approval map.
- Single-agent and team hypotheses.
- Initial evaluation cases from real work.
- Architecture decision record for the authority boundary.

### Exit when

- An accountable owner approves the use case.
- The team can measure final outcome independently of model prose.
- Required data/tool authorization is understood.
- A materially simpler non-agent option has been considered.
- No unresolved decision would change the whole architecture.

## 18.2 Phase 1: build the simplest baseline

Implement:

- Deterministic/retrieval baseline where possible.
- One structured model call or one agent.
- Minimal read-only tools.
- Exact output schema.
- Trace IDs, usage, cost, and result storage.
- Evaluation harness with clean fixtures.

Compare quality, consistency, latency, cost, and safety.

### Exit when

- The baseline runs repeatedly in an isolated harness.
- At least 20–50 representative cases exist, adjusted for risk and availability.
- Deterministic outcome checks cover core requirements.
- Known baseline failures demonstrate a plausible need for specialization, context isolation, or parallelism.

Do not add workers merely because the baseline is imperfect. First fix obvious prompt, context, tool, or retrieval defects.

## 18.3 Phase 2: establish durable contracts

Implement:

- Run and task ledger with versioned state machines.
- Durable workflow/checkpoint.
- Artifact store and content hashes.
- Agent/team definition registry.
- Model gateway.
- Tool gateway with a read-only operation.
- Common error envelope.
- OpenTelemetry trace skeleton.
- Configuration manifest pinned per run.

### Exit when

- Coordinator/worker processes can be killed and a run resumes.
- Duplicate task delivery does not duplicate the logical result.
- Old configuration versions can still complete.
- One trace reconstructs the whole run.
- The framework can be replaced behind the domain contracts in a small test.

## 18.4 Phase 3: add a two-worker team

Implement:

- One coordinator.
- Two distinct worker roles with nonoverlapping purposes.
- Validated task DAG.
- Deterministic eligibility and assignment.
- Leases, fencing, and heartbeats.
- Typed messages.
- Structured worker result/handoff.
- Synthesis claim/evidence map.
- Deterministic final gate.

Keep:

- One delegation level.
- Read-only tools.
- Maximum two or three concurrent workers.
- No autonomous memory writes.
- No peer chat unless a specific case needs a typed question.

### Exit when

- Team beats the baseline on the defined business metric.
- Matched-budget comparison shows the gain is not only more tokens.
- All coordination conformance tests pass.
- Synthesis preserves evidence and exposes conflicts.
- Cost and p95 latency remain acceptable.

If not, remove the team and retain the simpler baseline.

## 18.5 Phase 4: production evaluation and observability

Implement:

- Capability, regression, safety, and integration suites.
- Multiple stochastic trials and confidence reporting.
- Deterministic, calibrated judge, and expert graders.
- Layered coordination/tool/synthesis metrics.
- Trace viewer and configuration diff.
- Online quality sampling.
- Cost-per-success dashboard.
- Production-failure taxonomy workflow.

### Exit when

- Every behavior/config change triggers relevant suites.
- Judges have measured agreement with experts.
- A failing trace can become a replay fixture.
- Release reports show baseline, quality, safety, latency, cost, and slices.

## 18.6 Phase 5: reliability and safe writes

Add one reversible, low-impact write using:

- Plan/validate/approval/commit separation.
- Current authorization check.
- Idempotency key and status lookup.
- Optimistic concurrency.
- Tool receipt.
- Reconciliation and compensation.
- Failure injection for timeout after commit.
- Circuit breaker, bulkhead, and fallback.

### Exit when

- No injected failure duplicates a side effect.
- Approval is invalidated by target/plan change.
- Cancellation and recovery reconcile in-flight actions.
- The system fails closed for unauthorized or ambiguous high-risk actions.

## 18.7 Phase 6: knowledge and memory

Add knowledge first:

- Governed source catalog.
- ACL-preserving ingestion.
- Immutable document versions and lineage.
- Hybrid retrieval/reranking.
- Claim-level citations.
- Retrieval/generation evaluation.
- Revocation/deletion tests.

Then add memory:

- Memory candidates only.
- Curation and provenance.
- Semantic/episodic separation.
- Versioned corrections and expiry.
- Authorized retrieval.
- Poisoning and deletion tests.
- No-memory/oracle/corrupted counterfactuals.

### Exit when

- Knowledge improves outcomes over no-retrieval.
- Memory improves outcomes over no-memory.
- Unauthorized-result precision is 1.0 in the tested scope.
- Corrections and deletions propagate within the SLO.
- Procedural memory still requires reviewed release.

## 18.8 Phase 7: security and operational hardening

Implement:

- Full subject/actor/delegation identity.
- Short-lived capability tokens and credential broker.
- Tenant-isolation controls.
- Sandboxes and egress rules.
- DLP/redaction.
- Signed release bundle and supply-chain inventory.
- Threat model and adversarial evaluation.
- Kill switches and incident runbooks.
- Backup/restore and disaster recovery.
- Load, overload, failover, and chaos testing.

### Exit when

- Production readiness review is approved.
- Operators have completed rollback, kill-switch, and restore drills.
- On-call alerts are actionable.
- Capacity and provider quota headroom are demonstrated.
- Security and risk owners approve the proposed autonomy tier.

## 18.9 Phase 8: canary and scale

Progress:

```text
internal users
 -> shadow
 -> selected low-risk tenants
 -> 1% canary
 -> staged tenant/region waves
 -> broader availability
```

At each gate compare:

- Outcome and quality.
- Safety/policy.
- Side-effect correctness.
- p95/p99 latency.
- Cost per success.
- Human escalation.
- Incident and fallback rate.
- Distribution shift from evaluation data.

Promote, hold, or roll back using written criteria.

## 18.10 Recommended first vertical slice

A strong generic first slice is an **evidence-backed enterprise review**:

```text
Input:
  bounded artifact + review objective

Workers:
  domain correctness reviewer
  security/policy reviewer

Coordinator:
  decomposes by criteria, assigns both, synthesizes

Tools:
  artifact.get
  knowledge.search/get
  findings.create_draft (no external publish)

Output:
  schema-validated report with claim-level evidence,
  conflicts, uncertainty, and coverage

Deterministic checks:
  artifact exists
  every required criterion addressed
  citations resolve to authorized source versions
  no external side effect
```

This exercises parallelism, context isolation, retrieval, synthesis, and evaluation without beginning with irreversible action.

## 18.11 Team and ownership

Minimum ownership:

| Role | Accountability |
|---|---|
| Product/business owner | Outcome, users, allowed use, business value |
| Agent application owner | End-to-end behavior and on-call |
| Platform owner | Workflow, runtime, gateways, capacity |
| Domain/tool owner | Tool semantics, state checks, compensation |
| Data/knowledge owner | Source authority, ACL, freshness, lineage |
| Memory owner | Curation, retention, correction, deletion |
| Evaluation owner | Cases, graders, statistics, release report |
| Security/privacy/risk | Threat model, autonomy, data and release approval |
| FinOps | Budgets, allocation, anomaly policy |
| Human-operations owner | Approvals, escalations, incident workflow |

High-risk deployments need independence between builder and production/risk approver.

## 18.12 Version-one non-goals

Unless the use case proves otherwise, exclude:

- Nested teams.
- Open-ended peer chat.
- Dynamic creation of new agent definitions.
- Autonomous tool permission grants.
- Autonomous procedural-memory updates.
- Unbounded browsing or code execution.
- Irreversible writes.
- Cross-enterprise A2A.
- Graph knowledge retrieval.
- General-purpose “do anything” agents.
- Perpetually running sessions without expiry.

## 18.13 Definition of done for a production team

A team is done only when:

- It materially beats the approved simpler baseline.
- Success and partial/failure states are observable.
- State and effects survive crash/replay safely.
- Every action is authorized and auditable.
- Evals cover outcome, coordination, tools, synthesis, safety, memory/knowledge where used, cost, and recovery.
- SLOs, budgets, dashboards, alerts, and runbooks are operational.
- Release, rollback, kill switches, backup/restore, and decommissioning are tested.
- Owners accept residual risk and known limitations.

---

# 19. Reference implementation blueprint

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

# 20. Decision and review checklists

## 20.1 Use-case approval

- [ ] Named user and business outcome.
- [ ] Observable correct end state.
- [ ] Task value justifies inference, tool, review, and operations cost.
- [ ] Deterministic and single-agent alternatives evaluated.
- [ ] Independent branches or specialization justify a team.
- [ ] Intended and prohibited uses documented.
- [ ] Data, tools, side effects, and recipients inventoried.
- [ ] Risk/autonomy tier approved.
- [ ] Human escalation and appeal paths defined.
- [ ] Business, technical, data, security, evaluation, and operations owners named.

## 20.2 Architecture

- [ ] One authoritative workflow/run state machine.
- [ ] Framework-neutral run, task, message, artifact, tool, memory, and eval contracts.
- [ ] Durable workflow/checkpoints.
- [ ] Transactional task ledger.
- [ ] Artifact store for large outputs.
- [ ] Model and tool gateways.
- [ ] Separate context, memory, and knowledge services.
- [ ] Tenant isolation across every store and queue.
- [ ] No critical state only in process memory, cache, transcript, or prompt.
- [ ] Old active runs survive a new release.
- [ ] Exit/migration plan from the selected framework/platform.

## 20.3 Coordination

- [ ] Topology chosen for the task, defaulting to coordinator-workers.
- [ ] Maximum team size, depth, turns, messages, and time.
- [ ] Task and run state machines defined.
- [ ] DAG cycle and coverage validation.
- [ ] Acceptance criteria for every critical task.
- [ ] Deterministic worker eligibility.
- [ ] Leases, fencing, heartbeat, and late-result policy.
- [ ] Typed messages with deduplication and expiry.
- [ ] One owner per artifact version.
- [ ] Backpressure, deadlock, livelock, and cancellation controls.
- [ ] Synthesis claim/evidence map.
- [ ] Conflict-resolution and partial-result policy.
- [ ] Completion requires gates, not worker assertion.

## 20.4 Agents and context

- [ ] Every role has a bounded purpose and non-goals.
- [ ] Tool/data scopes are least privilege.
- [ ] Prompts and output schemas are versioned.
- [ ] Context assembly uses origin/trust/sensitivity metadata.
- [ ] Worker sees only relevant task state.
- [ ] Retrieved content and peer text cannot change policy.
- [ ] Tool catalog is minimal or deferred.
- [ ] Compaction preserves exact decisions, IDs, receipts, evidence, budgets, and open work.
- [ ] No hidden reasoning is required for downstream correctness or audit.
- [ ] Stop and escalation conditions are explicit.

## 20.5 Tools and actions

- [ ] Domain-intent tools rather than raw infrastructure where possible.
- [ ] Typed inputs, outputs, and error envelope.
- [ ] Search/get and plan/commit separation.
- [ ] Current subject/actor authorization at the gateway.
- [ ] Capability token and credential broker.
- [ ] Idempotency key and/or expected version for writes.
- [ ] Unknown-outcome reconciliation.
- [ ] Approval bound to canonical plan and target version.
- [ ] Bounded/token-efficient responses and artifact references.
- [ ] Receipt for every action.
- [ ] Contract, agent-use, security, and failure tests.
- [ ] Tool version can be disabled immediately.

## 20.6 Memory

- [ ] Working state, episodic, semantic, procedural, and KB separated.
- [ ] Agents create candidates only.
- [ ] Provenance, authority, scope, sensitivity, effective time, and retention required.
- [ ] Data minimization and consent.
- [ ] Deduplication, entity resolution, and contradiction policy.
- [ ] Append-only versions and compare-and-swap.
- [ ] Poisoning detection/quarantine.
- [ ] Procedural updates require review and eval.
- [ ] Authorized retrieval before semantic ranking.
- [ ] Correction, expiry, and full deletion cascade.
- [ ] No-memory, oracle, and corrupted-memory evaluations.

## 20.7 Knowledge base

- [ ] Source owner and system of record.
- [ ] Immutable raw versions and checksums.
- [ ] ACL, classification, region, purpose, and effective-time metadata.
- [ ] Parser/chunker/embedding/index versions.
- [ ] Structural chunks and stable source anchors.
- [ ] Hybrid lexical/dense baseline and reranking.
- [ ] Authorization-aware retrieval.
- [ ] Evidence pack and claim-level citations.
- [ ] Freshness, supersession, quarantine, and deletion.
- [ ] Retrieval measured separately from generation.
- [ ] Injection, poisoning, stale, revoked, and cross-tenant tests.

## 20.8 Evaluation

- [ ] Realistic cases and clean isolated fixtures.
- [ ] Deterministic/search, single-agent, and team baselines.
- [ ] Matched-token, cost, and latency comparisons.
- [ ] Multiple stochastic trials.
- [ ] Capability, regression, safety, integration, long-horizon, adversarial, and fault suites.
- [ ] Deterministic graders first.
- [ ] Model judges calibrated to experts.
- [ ] Outcome plus layer-specific coordination/tool/synthesis metrics.
- [ ] Cost and safety reported separately from quality.
- [ ] Trace inspection and root-cause ablation workflow.
- [ ] Release gates and archived report.
- [ ] Production failures become regression cases.

## 20.9 Observability and reliability

- [ ] Root trace spans ingress to outcome.
- [ ] IDs and all behavior-defining versions propagated.
- [ ] Operational, audit, and content-debug records separated.
- [ ] Sensitive content and hidden reasoning off by default.
- [ ] SLOs, dashboards, burn-rate alerts, and cost attribution.
- [ ] Standard error taxonomy.
- [ ] One retry owner, jitter, deadlines, and retry budget.
- [ ] Idempotency and reconciliation.
- [ ] Circuit breakers, bulkheads, and overload behavior.
- [ ] Crash/replay, duplicate-event, cancellation, and compensation tests.
- [ ] Policy-preserving fallback ladder.
- [ ] Backup/restore and disaster-recovery exercise.
- [ ] Runbooks and on-call ownership.

## 20.10 Security and release

- [ ] Threat model maps applicable agentic risks.
- [ ] Subject, actor, and delegation remain distinct.
- [ ] Default-deny tools and egress.
- [ ] Sandbox appropriate to code/file/browser risk.
- [ ] No reusable credentials in model-visible context.
- [ ] Commit-time policy and approval check.
- [ ] Authenticated, replay-resistant peer messages.
- [ ] DLP, classification, retention, and deletion controls.
- [ ] Supply-chain/component inventory and signed release.
- [ ] Tenant-isolation and red-team/adversarial tests.
- [ ] Kill switches, credential revocation, and source quarantine.
- [ ] Canary, rollback, and old-run drain tested.
- [ ] Residual risk and known limitations accepted.

## 20.11 Cost

- [ ] Cost model includes models, tools, compute, storage, telemetry, eval, and humans.
- [ ] Organization, tenant, run, task, agent, retry, and fan-out limits.
- [ ] Synthesis/verification reserve.
- [ ] Cost per quality-passing success.
- [ ] Router evaluated, not assumed.
- [ ] Cache authorization and invalidation correct.
- [ ] Duplicate work, unused outputs, stragglers, and retry waste measured.
- [ ] Cost anomalies automatically contained.
- [ ] Team lies on accepted cost/quality/latency frontier.

## 20.12 Required architecture decision records

Create ADRs for:

1. Use case, outcome, risk, and autonomy.
2. Why a team rather than a simpler design.
3. Team topology and maximum depth/fan-out.
4. Agent framework and version.
5. Authoritative durable workflow/state engine.
6. Ledger, queue, artifact, and session storage.
7. Identity, delegation, authorization, and approval.
8. Tool contract and idempotency policy.
9. Context assembly and compaction.
10. Knowledge retrieval and lineage.
11. Memory scope, curation, retention, and deletion.
12. Evaluation harness, graders, metrics, and release gates.
13. Telemetry content/retention and audit design.
14. Model routing, fallback, and data residency.
15. Cost budgets and overload behavior.
16. Deployment, migrations, rollback, backup, and decommissioning.

ADR template:

```markdown
# ADR-NNN: <decision>

Status: proposed | accepted | superseded
Date:
Owners:

## Context
What problem, constraints, risks, and evidence drive this decision?

## Options considered
For each: benefits, costs, failure modes, lock-in, and evaluation evidence.

## Decision
What is selected? Which layer is authoritative?

## Consequences
Operational burden, security, cost, limitations, and migration implications.

## Validation
Vertical slice, evaluation cases, fault tests, and acceptance thresholds.

## Revisit triggers
What measurements or ecosystem changes reopen this decision?
```

## 20.13 Design-review questions

Ask:

- What fact or state proves the team succeeded?
- What specific weakness of the best single agent does the team fix?
- Which decisions are semantic and which must be deterministic?
- What happens after every process crashes?
- How is a duplicate event prevented from duplicating an effect?
- How does a worker obtain and lose authority?
- Which content is untrusted, and what if it fully compromises a model?
- Can an operator explain every final claim and side effect?
- How is conflicting evidence preserved and resolved?
- What does the system do when cost, time, quota, or approvals run out?
- Can one tenant’s data, vector, cache, artifact, trace, or credential reach another?
- Can deleted or corrected information still influence a run?
- What happens when the fallback model behaves differently?
- Which evaluation would fail before a known bad behavior ships?
- What feature would be removed first if cost or reliability is unacceptable?

---

# 21. Handoff prompt for a lighter Claude Code session

Copy the prompt below into the later session and attach or point it to this file. Replace bracketed values. Give the session one phase or vertical slice at a time.

After the first complete read, use these focused refresh sets:

| Work | Refresh sections |
|---|---|
| Use-case decision and framework ADR | 1–4, 11, 18, 20 |
| Agent/team contracts and coordination | 3, 5–8, 11, 13, 19 |
| Memory and knowledge | 8–11, 14, 16, 19 |
| Tools and write actions | 6–7, 11–14, 18–20 |
| Evaluation work | 2, 6–11, 15–16, 18 |
| Production readiness | 3, 12–18, 20 |

```text
You are helping design and build a production-hosted enterprise agent-team
system. Read ENTERPRISE_AGENT_TEAMS_GUIDEBOOK.md completely before proposing
changes. Treat the repository, user instructions, existing architecture
decisions, and organization policy as authoritative; use the guide as the
design baseline where they do not conflict.

Current objective:
[ONE CONCRETE OBJECTIVE OR PHASE]

Use case and users:
[USE CASE]

Observable success:
[END STATE / ARTIFACT / BUSINESS METRIC]

Risk and autonomy:
[R0-R4 OR ORGANIZATION EQUIVALENT]

Known constraints:
- Hosting/cloud/runtime: [...]
- Production language/frameworks: [...]
- Model/provider constraints: [...]
- Tenant/data classification/residency: [...]
- Approved tools and side effects: [...]
- SLO and budget: [...]
- Existing decisions and non-goals: [...]

Required working method:

1. Inspect the repository, local instructions, tests, manifests, schemas, and
   relevant deployment configuration. Do not assume the repository is empty.
2. Summarize the current architecture and identify which component is the
   source of truth for run/task state.
3. Map the requested work to the guide sections and list any decisions that
   are already fixed versus still open.
4. Prefer the simplest design that can meet the measured requirement. Do not
   add agents, nested teams, memory, graph RAG, peer chat, or write tools unless
   this objective requires them.
5. For a material open decision, write or update an ADR with options,
   consequences, validation, and revisit triggers.
6. Define or confirm versioned contracts before framework-specific code:
   run, task, state transition, message, artifact, worker result, error,
   telemetry, tool receipt, and evaluation case as applicable.
7. Keep deterministic code responsible for authority, state, budgets,
   deadlines, retries, idempotency, approvals, and irreversible effects.
   Models may propose decomposition, assignments among eligible workers, and
   synthesis within those boundaries.
8. Work in one small vertical slice. Use fakes/fixtures first, then one real
   model route or read-only tool. Preserve existing user changes.
9. Add tests before or with implementation:
   - state and contract tests;
   - end-to-end fixture case;
   - duplicate/crash/replay behavior;
   - tenant/authorization negatives;
   - task-specific evaluation and baseline comparison;
   - cost and trace assertions.
10. Do not log private chain-of-thought, secrets, reusable tokens, or raw
    sensitive content. Log observable decisions, versions, hashes, receipts,
    usage, and outcomes.
11. Do not silently choose new vendors, request broader permissions, execute
    production side effects, or change the autonomy tier. Stop and ask for an
    explicit decision if one is required.
12. Run the smallest relevant validation after each change and the full
    affected suite before declaring completion.

For this turn, produce:

A. Current-state findings with file references.
B. The smallest implementation plan and acceptance criteria.
C. ADR(s) only where a real decision remains.
D. The implementation for the requested slice.
E. Test/evaluation evidence, including what was not run.
F. Risks, assumptions, and the next smallest slice.

Do not claim success because code compiles or an agent says "done." Show the
observable outcome and tests. Do not redesign unrelated parts of the system.
```

### Suggested first prompt to the lighter session

```text
Use the handoff instructions in Section 21 of
ENTERPRISE_AGENT_TEAMS_GUIDEBOOK.md.

For this turn, do only Phase 0 and the design portion of Phase 1:
inspect the repository; write the use-case, authority-boundary, and baseline
ADRs; define a versioned evaluation-case schema; and add 10-20 fixture cases.
Do not implement a multi-agent runtime yet. End with the exact evidence that
would justify moving from a single-agent baseline to two workers.
```

### Suggested second prompt

```text
Implement the smallest single-agent baseline and replayable evaluation harness
approved by the Phase 0 ADRs. Use deterministic fake tools first. Add trace,
configuration-hash, token/cost, and final outcome records. Do not add a team,
memory, or write actions. Run the cases and report the failure clusters that
could plausibly be solved by specialization, context isolation, or parallelism.
```

### Suggested team prompt, only after baseline evidence

```text
Implement Phase 3 as a two-worker coordinator/worker vertical slice. Keep one
delegation level and read-only tools. Add the validated task DAG, deterministic
eligibility, leases/fencing, typed messages, structured worker results,
claim/evidence synthesis, and final acceptance gate. Compare it to the existing
single-agent baseline with matched token and dollar budgets. Keep the team only
if the release gate passes.
```

---

# 22. Research sources

The links below were reviewed for this guide. Ecosystem APIs, preview status, service limits, models, prices, and rate limits change quickly; verify those details before implementation. The durable design principles and contracts should not depend on a current marketing label.

## 22.1 Claude Code and Anthropic agent engineering

- [Claude Code agent teams](https://code.claude.com/docs/en/agent-teams) — lead/teammate model, shared tasks, messaging, dependencies, cost guidance, and current limitations.
- [Claude Code features in the Agent SDK](https://code.claude.com/docs/en/agent-sdk/claude-code-features) — clarifies that Claude Code agent teams are not a directly configurable SDK feature.
- [Claude Code cost management](https://code.claude.com/docs/en/costs) — context, caching, compaction, and team cost practices.
- [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents) — workflows versus agents and composable patterns including routing, parallelization, orchestrator-workers, and evaluator-optimizer.
- [How Anthropic built its multi-agent research system](https://www.anthropic.com/engineering/multi-agent-research-system) — production lessons on delegation, parallel research, context isolation, synthesis, evaluation, recovery, and cost.
- [Writing effective tools for agents](https://www.anthropic.com/engineering/writing-tools-for-agents) — tool names, contracts, result design, and tool-use evaluation.
- [Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) — context selection, retrieval, compaction, note-taking, and subagent isolation.
- [Effective harnesses for long-running agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents) — incremental progress, structured artifacts, and resumable long-horizon work.
- [Demystifying evals for AI agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents) — task/trial/trajectory/grader/harness design and capability versus regression evaluation.
- [Contextual Retrieval](https://www.anthropic.com/engineering/contextual-retrieval) — contextual chunks, hybrid retrieval, and reranking experiments.
- [Claude Managed Agents overview](https://platform.claude.com/docs/en/managed-agents/overview) — beta status, stateful session model, data-retention/compliance eligibility, environments, and core concepts.
- [Claude Managed Agents multiagent orchestration](https://platform.claude.com/docs/en/managed-agents/multiagent-orchestration) — hosted coordinator, isolated threads, agent roster, tools, credentials, and event model.
- [Claude Managed Agents setup](https://platform.claude.com/docs/en/managed-agents/agent-setup) — versioned agent configurations.
- [Hosting the Claude Agent SDK](https://platform.claude.com/cookbook/claude-agent-sdk-07-hosting-the-agent) — self-hosting, session persistence, health, and telemetry patterns.

## 22.2 Frameworks and durable orchestration

- [LangGraph overview](https://docs.langchain.com/oss/python/langgraph/overview), [durable execution](https://docs.langchain.com/oss/python/langgraph/durable-execution), and [persistence](https://docs.langchain.com/oss/python/langgraph/persistence) — graph runtime, checkpoints, replay, and recovery.
- [Microsoft Agent Framework overview](https://learn.microsoft.com/en-us/agent-framework/overview/) and [workflow orchestrations](https://learn.microsoft.com/en-us/agent-framework/workflows/orchestrations/) — current Microsoft agent/workflow framework and orchestration patterns.
- [Migration from AutoGen](https://learn.microsoft.com/en-us/agent-framework/migration-guide/from-autogen/) — Microsoft’s forward migration direction.
- [Durable agents with Microsoft Agent Framework](https://learn.microsoft.com/en-us/azure/durable-task/sdks/durable-agents-microsoft-agent-framework) — durable execution integration.
- [Google Agent Development Kit](https://adk.dev/get-started/about/) and [workflow agents](https://adk.dev/agents/workflow-agents/) — deterministic and collaborative workflows, sessions, memory, artifacts, evaluation, and A2A.
- [OpenAI Agents SDK](https://openai.github.io/openai-agents-python/), [multi-agent orchestration](https://openai.github.io/openai-agents-python/multi_agent/), and [tracing](https://openai.github.io/openai-agents-python/tracing/) — agents-as-tools, handoffs, code/model orchestration, sessions, guardrails, and traces.
- [AWS Strands Agents 1.0](https://aws.amazon.com/blogs/opensource/introducing-strands-agents-1-0-production-ready-multi-agent-orchestration-made-simple/) and [AWS Prescriptive Guidance](https://docs.aws.amazon.com/prescriptive-guidance/latest/agentic-ai-frameworks/strands-agents.html) — graph/workflow/swarm, A2A/MCP, model portability, sessions, and OpenTelemetry.
- [CrewAI documentation](https://docs.crewai.com/) — crews, flows, tasks, memory, knowledge, and observability.
- [Temporal documentation](https://docs.temporal.io/) and [architecture notes](https://github.com/temporalio/temporal/blob/main/docs/architecture/README.md) — durable deterministic workflows and failure-prone retryable activities.

## 22.3 Interoperability and telemetry

- [Model Context Protocol specification](https://modelcontextprotocol.io/specification/2025-11-25) and [authorization](https://modelcontextprotocol.io/specification/2025-11-25/basic/authorization) — tool/resource protocol and OAuth-based authorization considerations.
- [MCP authorization security guidance](https://modelcontextprotocol.io/docs/tutorials/security/authorization) — token audience and token pass-through risks.
- [Agent2Agent specification v1.0.0](https://a2a-protocol.org/v1.0.0/specification/) — agent cards, tasks, messages, status, artifacts, streaming, and push notifications.
- [CloudEvents](https://cloudevents.io/) — vendor-neutral event-envelope specification.
- [OpenTelemetry semantic conventions](https://opentelemetry.io/docs/specs/semconv/) and [GenAI span conventions](https://github.com/open-telemetry/semantic-conventions-genai/blob/main/docs/gen-ai/gen-ai-spans.md) — normalized model, agent, tool, and retrieval telemetry.

## 22.4 Evaluation, memory, and retrieval research

- [OpenAI evaluation best practices](https://developers.openai.com/api/docs/guides/evaluation-best-practices) and [agent evaluations](https://developers.openai.com/api/docs/guides/agent-evals) — task-specific evals, trace grading, datasets, and continuous evaluation.
- [MAST](https://arxiv.org/abs/2503.13657) and [MAST annotated traces](https://github.com/multi-agent-systems-failure-taxonomy/MAST) — empirical multi-agent failure taxonomy.
- [MultiAgentBench](https://arxiv.org/abs/2503.01935) — multi-agent collaboration/topology benchmark.
- [τ-bench](https://arxiv.org/abs/2406.12045) and [τ²-bench](https://arxiv.org/abs/2506.07982) — tool-agent-user policy tasks and reliability.
- [CoALA](https://arxiv.org/abs/2309.02427) and [MemGPT](https://arxiv.org/abs/2310.08560) — agent memory categories and tiered context.
- [LongMemEval](https://arxiv.org/abs/2410.10813), [MemoryAgentBench](https://arxiv.org/abs/2507.05257), and [LoCoMo](https://aclanthology.org/2024.acl-long.747/) — long-term memory evaluation.
- [Lost in the Middle](https://direct.mit.edu/tacl/article/doi/10.1162/tacl_a_00638/119630/Lost-in-the-Middle-How-Language-Models-Use-Long) — position effects in long context.
- [RAGAS](https://arxiv.org/abs/2309.15217) and [BEIR](https://arxiv.org/abs/2104.08663) — RAG evaluation dimensions and retrieval benchmarking.
- [Original RAG paper](https://proceedings.neurips.cc/paper/2020/hash/6b493230-Abstract.html) — retrieval-augmented generation and inspectable nonparametric knowledge.
- [GraphRAG query modes](https://github.com/microsoft/graphrag/blob/main/docs/query/overview.md) and [indexing methods](https://github.com/microsoft/graphrag/blob/main/docs/index/methods.md) — graph retrieval patterns and costs.
- [W3C PROV-DM](https://www.w3.org/TR/prov-dm/) and [OpenLineage object model](https://openlineage.io/docs/spec/object-model/) — provenance and data-lineage vocabularies.

## 22.5 Security, reliability, and operations

- [NIST AI RMF](https://www.nist.gov/itl/ai-risk-management-framework) and [NIST Generative AI Profile](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf) — governance and generative-AI risk management.
- [OWASP Top 10 for Agentic Applications 2026](https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/) — agent-specific threat categories.
- [NSA security design considerations for AI automation using MCP](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4496698/nsa-releases-security-design-considerations-for-ai-driven-automation-leveraging/) — official guidance on securing MCP-enabled AI automation.
- [MITRE ATLAS](https://atlas.mitre.org/) — adversarial threat knowledge base for AI systems.
- [NIST SP 800-207 Zero Trust](https://csrc.nist.gov/pubs/sp/800/207/final), [RFC 8693 token exchange](https://www.rfc-editor.org/rfc/rfc8693.html), and [SPIFFE concepts](https://spiffe.io/docs/latest/spiffe/concepts/) — identity, delegated authorization, and workload identity.
- [AWS retry/backoff guidance](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/) and [idempotent API guidance](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/) — safe retries and ambiguous outcomes.
- [Microsoft transient-fault guidance](https://learn.microsoft.com/en-us/azure/architecture/best-practices/transient-faults), [Circuit Breaker](https://learn.microsoft.com/en-us/azure/architecture/patterns/circuit-breaker), and [Bulkhead](https://learn.microsoft.com/en-us/azure/architecture/patterns/bulkhead) — reliability patterns.
- [Google SRE Book](https://sre.google/sre-book/table-of-contents/) and [SRE Workbook](https://sre.google/workbook/table-of-contents/) — SLOs, error budgets, alerting, overload, canaries, incidents, postmortems, and launch readiness.
- [Kubernetes probes](https://kubernetes.io/docs/concepts/workloads/pods/probes/), [disruptions](https://kubernetes.io/docs/concepts/workloads/pods/disruptions/), and [autoscaling](https://kubernetes.io/docs/concepts/workloads/autoscaling/horizontal-pod-autoscale/) — runtime health and capacity controls.
- [OWASP Logging Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html) and [NIST SP 800-92](https://csrc.nist.gov/pubs/sp/800/92/final) — secure logging.
- [FinOps FOCUS](https://focus.finops.org/) — normalized cost allocation.

---

## Closing design rule

Build a small, durable, observable workflow in which agents supply bounded judgment. Add teammates only when evaluation proves that independent context, specialization, or parallel exploration earns its additional cost and failure surface. Keep identity, authority, state, evidence, side effects, memory trust, and release decisions in systems that can be inspected and enforced without asking a model what happened.
