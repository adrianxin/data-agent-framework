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
