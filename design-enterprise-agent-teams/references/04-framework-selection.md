# 4. Framework and platform selection
<!-- BEGIN GENERATED CONTENTS -->
## Contents

- 4.1 Selection criteria
- 4.2 Representative options as of the research cutoff
- 4.3 Opinionated selection guidance
- 4.4 Durable workflow engine versus agent graph
- 4.5 Proof-of-concept scorecard
- 4.6 Architecture decision record: framework
<!-- END GENERATED CONTENTS -->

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

