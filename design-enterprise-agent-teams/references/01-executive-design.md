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

