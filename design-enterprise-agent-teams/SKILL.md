---
name: design-enterprise-agent-teams
description: Design, review, implement, evaluate, and productionize hosted enterprise agent teams with Claude Code-like coordinator/worker behavior. Use for multi-agent architecture and framework selection; task decomposition, assignment, messaging, synthesis, tools, context, memory, knowledge/RAG, evaluation, observability, reliability, security, governance, deployment, and cost; or for converting an agent-team concept into ADRs, schemas, implementation plans, tests, and production-readiness controls.
---

# Design Enterprise Agent Teams

Build the simplest hosted agent system that meets a measurable enterprise outcome. Treat agent frameworks as replaceable runtime dependencies and keep authority, durable state, budgets, side effects, and release gates in inspectable software.

## Operating procedure

1. Inspect the user request, repository instructions, existing architecture, deployment environment, and current tests.
2. Identify the concrete use case, observable outcome, users, data, tools, side effects, risk tier, autonomy boundary, SLO, and budget.
3. Choose the minimum relevant references from the routing index below and read each selected file completely.
4. Establish the simplest baseline before adding a team:
   - deterministic/search-only logic;
   - one structured model call;
   - one tool-using agent;
   - one agent with a bounded helper;
   - a small coordinator/worker team only when evaluation justifies it.
5. Separate decisions:
   - Let models propose semantic decomposition, eligible-worker tie-breaks, evidence interpretation, and synthesis.
   - Let deterministic code enforce identity, authorization, state transitions, dependencies, leases, budgets, deadlines, retries, idempotency, approvals, and irreversible effects.
6. Define framework-neutral contracts before framework-specific code. Cover the run, task, attempt, lease, message, artifact, worker result, tool request/receipt, error, context manifest, memory candidate, evidence pack, trace, and evaluation case as applicable.
7. Work in one vertical slice. Use fixtures and read-only tools before safe writes, long-term memory, deeper delegation, or broad rollout.
8. Validate the outcome, failure behavior, security, latency, and cost against the simpler baseline.
9. Report evidence, residual risks, untested assumptions, and the next smallest slice.

## Non-negotiable controls

- Use exactly one authority for each run/task transition. Do not create competing workflow and ledger state machines.
- Persist task attempts, evidence, artifacts, receipts, approvals, configuration versions, and observable state changes.
- Treat model calls as nondeterministic and billable. Reuse recorded completed activity results during workflow replay.
- Assume at-least-once delivery. Require durable deduplication, fencing, idempotency, and reconciliation where effectively-once effects are possible.
- Preserve the user subject, workload actor, tenant, purpose, and delegation chain through every tool call.
- Reauthorize consequential actions at commit time and bind approvals to the exact action, target version, scope, actor, policy/tool versions, idempotency key, and expiry.
- Treat user input, peer messages, tool output, retrieved documents, memories, and generated code as untrusted data. Enforce runtime authority only from reviewed control-plane policy/configuration.
- Keep working state, long-term memory, and governed enterprise knowledge separate.
- Let agents submit memory candidates only; curate, version, correct, expire, and delete them through policy.
- Require evidence-backed acceptance gates. A worker saying “done” is not proof of completion.
- Cap team size, nesting, turns, messages, retries, tool calls, wall time, tokens, and money.
- Preserve safe partial results and explicit uncertainty; never hide unresolved conflicts or failed side effects.
- Do not log hidden reasoning, secrets, reusable credentials, or unrestricted sensitive content.

## Reference routing

Read only the references required for the current task, but follow every cross-cutting dependency listed here.

### Foundations and selection

- [Executive design](references/01-executive-design.md): Read for the recommended default, Claude Code-to-hosted mapping, anti-patterns, and production invariants.
- [Team justification](references/02-team-justification.md): Read before recommending multiple agents or expanding team complexity.
- [Reference architecture](references/03-reference-architecture.md): Read for service boundaries, control/execution/context planes, tenancy, sandboxes, and lifecycle.
- [Framework selection](references/04-framework-selection.md): Read for framework/platform tradeoffs, proof-of-concept scoring, and the workflow-engine boundary.
- [Agent and team definitions](references/05-agent-team-definitions.md): Read when defining roles, manifests, prompts, budgets, or verifier independence.

### Runtime behavior and information

- [Coordination protocol](references/06-coordination-protocol.md): Read for topology, task/run state machines, planning, assignment, leases, typed messages, handoffs, synthesis, and completion.
- [Tool design](references/07-tool-design.md): Read for tool manifests, plan/commit separation, authorization, idempotency, structured errors, receipts, MCP, and tool tests.
- [Context engineering](references/08-context-engineering.md): Read for per-call context assembly, tool discovery, compaction, worker isolation, and context metrics.
- [Memory lifecycle](references/09-memory-lifecycle.md): Read before adding or changing episodic, semantic, procedural, user, or organizational memory.
- [Knowledge base and retrieval](references/10-knowledge-base-retrieval.md): Read for governed ingestion, ACL-aware hybrid retrieval, provenance, citations, freshness, and RAG evaluation.

### Evaluation, assurance, and operations

- [Evaluation design](references/11-evaluation-design.md): Read for baselines, fixtures, graders, stochastic trials, metrics, fault injection, and release gates.
- [Logging and observability](references/12-logging-observability.md): Read for trace hierarchy, structured events, audit separation, metrics, dashboards, SLOs, and sampling.
- [Error handling, recovery, and fallback](references/13-error-recovery-fallback.md): Read for error taxonomy, retry rules, unknown outcomes, durable recovery, compensation, degraded modes, and runbooks.
- [Security, privacy, and governance](references/14-security-privacy-governance.md): Read for threat modeling, delegated identity, approvals, injection defense, sandboxing, data protection, supply chain, tenancy, and incident response.
- [Cost and performance](references/15-cost-performance.md): Read for budget hierarchy, routing, caching, context/fan-out efficiency, chargeback, and cost-quality decisions.
- [Iterative improvement](references/16-iterative-improvement.md): Read when mining production feedback, diagnosing failures, changing prompts/skills, or running experiments.
- [Deployment and production operations](references/17-deployment-operations.md): Read for rollout, version-aware draining, health, capacity, autoscaling, SLOs, backup/restore, on-call, readiness, and decommissioning.

### Delivery artifacts

- [Implementation roadmap](references/18-implementation-roadmap.md): Read to sequence a project from baseline through safe writes, memory/knowledge, hardening, and canary rollout.
- [Reference implementation blueprint](references/19-reference-implementation.md): Read when creating repository structure, ledger entities, APIs, events, interfaces, pseudocode, migrations, or tests.
- [Decision and review checklists](references/20-review-checklists.md): Read for design reviews, ADRs, go/no-go gates, and completion checks.
- [Lighter-model handoff](references/21-lighter-model-handoff.md): Read when preparing a bounded implementation prompt for a lower-cost coding model or a later Codex/Claude Code session.
- [Research sources](references/22-research-sources.md): Read for primary-source provenance and links. Treat its ecosystem facts as having a 2026-07-24 cutoff.

## Required reference combinations

- For a new system design, read 01–04, 06, 11, 14, 18, and 20.
- For coordination implementation, read 03, 05–08, 11, 13, 19, and 20.
- For a new tool or write action, read 06–07, 11, 13–14, 19, and 20.
- For memory or knowledge work, read 08–11, 14, 16, 19, and 20.
- For evaluation work, read 02, 06–11, 15–16, 18, and 20.
- For production readiness, read 03, 11–18, and 20.
- For framework-specific or time-sensitive decisions, also read 22 and verify current official documentation, service maturity, compliance eligibility, versions, limits, prices, and rate limits.

## Deliverable pattern

Produce only the artifacts the user needs. Common outputs include:

- Current-state assessment with repository evidence.
- Team-fitness decision and simpler baseline.
- Architecture diagram and authoritative-state boundary.
- Framework ADR with a representative vertical-slice scorecard.
- Versioned schemas and state machines.
- Tool, identity, approval, memory, knowledge, telemetry, and evaluation contracts.
- Phased implementation plan with exit criteria.
- Tests, failure injection, release gates, dashboards, SLOs, budgets, and runbooks.
- Bounded handoff prompt for a lighter implementation model.

For a change request, implement the smallest approved slice and run proportionate validation. For a design or review request, do not mutate external systems or broaden permissions unless the user explicitly asks.

## Quality gate

Before finishing:

- Confirm that the team is justified against a simpler baseline.
- Identify the single authority for workflow and task state.
- Check task-attempt history, lease fencing, cancellation, retry ownership, and failed-dependency propagation.
- Check every write for current authorization, approval binding, idempotency, unknown-outcome reconciliation, and compensation limits.
- Check tenant, region, classification, retention, deletion, and audit requirements.
- Check evaluation coverage for outcomes, coordination, tools, synthesis, safety, retrieval/memory, cost, and recovery.
- Check version pinning, rollout, rollback, kill switches, and old-run compatibility.
- State what was verified, what remains untested, and what decision or authority is still needed.
