# Building Production Agent Teams: An Engineering Guidebook

**Purpose.** This document enables a Claude Code session (including one running a lighter model) to design and build multi-agent "agent teams" — architecturally similar to Claude Code's orchestrator/subagent model — for a customized enterprise setting, running in a **hosted production environment** (not inside Claude Code). It is prescriptive and self-contained: patterns, checklists, decision frameworks, and copyable templates, not a survey.

**How this document was built and how to trust it.** Claims were gathered by a multi-agent research pipeline (23 sources, 115 extracted claims, 3-vote adversarial verification per claim) and merged with Anthropic's official API documentation. Each section is labeled:

- **[VERIFIED]** — survived adversarial verification against primary sources, cited in §16.
- **[DOCS]** — from official Anthropic API/SDK documentation (authoritative but version-dated; re-verify version-specific identifiers against current docs before shipping).
- **[JUDGMENT]** — engineering judgment where no claim survived verification (notably: cross-framework comparisons, RAG integration patterns, OpenTelemetry/LangSmith/Langfuse specifics). Treat these as sound defaults to validate with your own evals, not as sourced fact.

**Known evidence caveats, up front:**
- The headline performance number (+90.2% for multi-agent over single-agent) and the 4×/15× token multipliers are Anthropic's *self-reported internal* data, scoped to a breadth-first research workload. Use them as order-of-magnitude planning numbers, not universal laws.
- No comparative claims about LangGraph, CrewAI, AutoGen, or the OpenAI Agents SDK survived verification. §3.3 gives a *criteria-based* selection framework instead of a vendor scorecard.
- One frequently-cited "production multi-agent failure taxonomy" paper (SSRN) was refuted 0-3 in verification. Do not cite it; §11 builds a failure model from verified mechanisms instead.

---

## Table of Contents

1. [Core principles](#1-core-principles)
2. [The reference architecture: orchestrator–worker](#2-the-reference-architecture-orchestratorworker)
3. [Deployment shape and framework selection](#3-deployment-shape-and-framework-selection)
4. [Coordination protocol: assigning work, running it, synthesizing results](#4-coordination-protocol)
5. [Tool design](#5-tool-design)
6. [Context engineering: the discipline underneath everything](#6-context-engineering)
7. [Memory: generation, curation, update](#7-memory)
8. [Knowledge base and RAG integration](#8-knowledge-base-and-rag-integration)
9. [Evaluation design](#9-evaluation-design)
10. [Logging and observability](#10-logging-and-observability)
11. [Error handling and fallback](#11-error-handling-and-fallback)
12. [Iterative improvement loops](#12-iterative-improvement-loops)
13. [Cost optimization](#13-cost-optimization)
14. [Decision frameworks and build checklists](#14-decision-frameworks-and-build-checklists)
15. [Reference: models, pricing, and API features](#15-reference-models-pricing-and-api-features)
16. [Sources](#16-sources)

---

## 1. Core principles

These five principles drive every design decision in this document.

### 1.1 Multi-agent is a cost/quality trade you must justify **[VERIFIED]**

In Anthropic's production data, a single agent uses roughly **4× the tokens of a chat interaction, and a multi-agent system roughly 15×**. The corresponding quality gain in their internal research eval was large (**+90.2%** for an Opus-lead + Sonnet-workers team over single-agent Opus), but the economics only work for **high-value, parallelizable, breadth-first tasks**. Both numbers are Anthropic internal measurements on a fan-out research architecture — a two-agent pipeline or a linear handoff chain will not show 15×.

**Decision rule:** Before building an agent *team*, require a "yes" to all four:

| Question | If "no" |
|---|---|
| Is the task multi-step and hard to fully specify in advance? | Use a single API call or a code-orchestrated workflow |
| Does the outcome justify ~10–15× chat-level token cost? | Use a single agent |
| Is the work decomposable into *independent, parallelizable* subtasks? | Use a single agent or a sequential pipeline |
| Can errors be caught and recovered from (tests, review, rollback)? | Reduce autonomy; add human gates |

### 1.2 Context is the scarce resource — "context rot" is real and measured **[VERIFIED]**

Model recall degrades as token count grows, *even when the relevant content is still present in the window*. This is independently corroborated: Anthropic's engineering docs describe it, and a controlled Chroma Research study (18 frontier models incl. GPT-4.1, Claude 4, Gemini 2.5) showed reasoning accuracy falling from 0.92 to 0.68 as inputs grew from hundreds to ~3K tokens, with 10/12 models dropping below half their short-context score by 32K tokens.

This single fact justifies most of the architecture: subagent context isolation (§2), bounded tool outputs (§5), compaction (§6), and external memory (§7) all exist to fight it. **Treat context as a lifecycle to be managed, never as an append-only log.**

### 1.3 The delegation prompt is the highest-leverage surface **[VERIFIED]**

Anthropic's documented production failure mode: a vague "research the semiconductor shortage" delegation sent one subagent to the 2021 automotive chip crisis while two others duplicated each other on 2025 supply chains. Their fix is a fixed four-field contract on *every* delegation (§4.2). Get this right before investing anywhere else.

### 1.4 Model tiering is structural, not an optimization **[VERIFIED]**

The reference architecture *is* "expensive reasoning model for orchestration and synthesis, cheaper model for parallel workers" (Anthropic's production system: Opus lead, Sonnet subagents). Choose orchestrator/worker models as part of the topology decision, not as a later tuning pass.

### 1.5 Production reliability = durable execution + tracing + safe deploys **[VERIFIED]**

Long-running, non-deterministic agents require three specific mechanisms (all from Anthropic's production system): **checkpointed, resumable execution** (resume from the failure point, never restart from scratch — restarts are expensive and user-hostile), **full production tracing** (to diagnose failures systematically), and **rainbow deployments** (gradually shift traffic between versions so in-flight agent runs are never disrupted). Design these in from day one; they are hard to retrofit.

---

## 2. The reference architecture: orchestrator–worker

### 2.1 Topology **[VERIFIED]**

```
                    ┌─────────────────────────────┐
   User request ───▶│  LEAD / ORCHESTRATOR        │  strong model (Opus-tier)
                    │  - analyze & decompose      │  owns: plan, delegation,
                    │  - spawn subagents          │        synthesis, user comms
                    │  - synthesize results       │
                    └──────┬───────┬───────┬──────┘
                           │       │       │        3–5 parallel subagents
                     ┌─────▼─┐ ┌───▼───┐ ┌─▼─────┐  cheaper model (Sonnet-tier)
                     │ SUB 1 │ │ SUB 2 │ │ SUB 3 │  each: fresh isolated context,
                     └───┬───┘ └───┬───┘ └───┬───┘  3+ tools used in parallel,
                         │         │         │       returns ONLY a condensed
                         └────► condensed ◄──┘       final report
                               findings
```

Key verified properties:

- The lead **spins up 3–5 subagents in parallel** rather than serially, and each subagent uses **3+ tools in parallel**, cutting research time by up to 90% on complex queries.
- Each subagent acts as an **intelligent filter**: it burns its own context window on exploration and returns only a condensed final message. Intermediate tool calls never touch the orchestrator's context.
- Each subagent runs in a **fresh conversation** — it receives *none* of the parent's history or tool results; the only parent→child payload is the delegation prompt itself. Only its final message returns to the parent.
- Independent subtasks running concurrently complete in the time of the *slowest one*, not the sum — with the caveat that concurrency caps and API rate limits degrade `max(times)` toward `sum(times)` at high fan-out. Plan fan-out width against your rate limits.

### 2.2 When to use which topology **[JUDGMENT, built on verified components]**

| Topology | Shape | Use when | Cost profile |
|---|---|---|---|
| **Single agent + tools** | one loop | Task fits one context; no parallelism | ~4× chat |
| **Sequential pipeline** | A → B → C, code-controlled | Fixed, known stages (extract → transform → validate); determinism wanted | Low; each stage sized independently |
| **Orchestrator–worker (fan-out/fan-in)** | lead + N parallel workers | Breadth-first, decomposable, high-value (research, audits, migrations, multi-file code review) | ~15× chat; the reference architecture |
| **Worker → verifier** | producer + independent adversarial checker | Output correctness matters and is checkable | +1 agent per artifact; cheap insurance |
| **Hierarchical (lead → sub-leads → workers)** | two-level fan-out | Only when a single lead's context can't hold the plan + all reports | Highest; add only under demonstrated need |

Rules of thumb:
- **Start with the fewest agents that can work.** Every added agent multiplies cost, latency, and failure surface. Escalate topology only when evals show the simpler shape failing.
- **Keep orchestration logic in code wherever the control flow is known.** Deterministic loops, conditionals, and fan-out belong in your application code / workflow engine; reserve model-driven orchestration for genuinely open-ended decomposition.
- **One level of delegation** is the default. (Managed Agents enforces exactly this: coordinator rosters may not themselves contain coordinators.)

### 2.3 Scaling boundary: conversational delegation vs. scripted orchestration **[VERIFIED]**

Turn-by-turn delegation (the orchestrator model deciding, inside its conversation, to spawn each subagent) works well for **a few delegated tasks per turn**. For runs that coordinate **dozens to hundreds** of agents, move the orchestration into a **script the runtime executes outside the conversation context** — deterministic code that fans out `agent()` calls, pipelines stages, and enforces caps, with the model used *inside* each agent rather than to sequence them. This is a concrete, documented decision boundary; below a handful of tasks/turn use model-driven delegation, above it use scripted workflows.

Practical implications for your hosted system:
- Build a small **workflow layer** (or adopt a durable-execution engine — see §3.3) that exposes: `agent(prompt, opts) → result`, `parallel([...])`, `pipeline(items, ...stages)`, per-stage model/effort overrides, structured-output schemas, and a concurrency cap.
- Default to **pipelining** (no barrier between stages; each item flows through independently) and add barriers only when a stage genuinely needs all prior results together (dedup, early-exit, cross-item comparison).
- Enforce **hard caps**: max concurrent agents (align with your rate limits; ~10–16 is a practical default), max total agents per run (a runaway-loop backstop), and per-run token budgets (§13).

---

## 3. Deployment shape and framework selection

### 3.1 The two-axis mental model **[DOCS]**

Every way of building an agent answers two independent questions: **who supplies the harness** (the agent loop + context management) and **who supplies the deployment** (the infra it runs on).

| # | Approach | You write | Harness | Deployment | Best for |
|---|---|---|---|---|---|
| 1 | **Claude API — manual loop** | the `while stop_reason == "tool_use"` loop | you | you | Full control; no beta deps; custom control flow |
| 2 | **Claude API — Tool Runner** (`client.beta.messages.tool_runner`) | just tool functions | SDK (loop only, no built-in tools) | you | Most custom-tool agents; per-turn hooks give approval gates, interception, retries, streaming, compaction |
| 3 | **Managed Agents** (hosted REST, beta) | agent config + your custom-tool results | Anthropic | **Anthropic** (per-session sandbox, event log, versioned agent configs) | Long-running production sessions without operating sandbox/session infra |
| 4 | **Claude Agent SDK** (`claude-agent-sdk`) | a prompt + options | SDK (full Claude Code harness: Read/Write/Edit/Bash/Grep/WebSearch + subagents + hooks) | you | Batteries-included coding/filesystem agents on your own infra |

Only option 3 provides managed deployment; 1, 2, and 4 leave hosting to you. **The verified recommended path: prototype with the Agent SDK locally, then move to Managed Agents for production** when you want Anthropic to run the loop and host the sandbox **[VERIFIED]** — or stay on option 1/2/4 self-hosted when you need in-process custom tools, your own VPC/compliance boundary, or a non-Anthropic orchestration layer.

### 3.2 Choosing for an enterprise hosted environment **[JUDGMENT]**

Decision sequence:

1. **Can tool execution leave your network?**
   - No (strict data-residency / on-prem) → self-host: Agent SDK or Tool Runner on your infra. (Managed Agents also supports *self-hosted sandboxes* — Anthropic runs the loop, your worker executes tools via outbound-only polling — a middle path worth evaluating.)
   - Yes → Managed Agents is the lowest-ops production option.
2. **Do agents need filesystem/bash/coding primitives?**
   - Yes → Agent SDK (self-hosted) or Managed Agents (its built-in toolset covers bash/read/write/edit/glob/grep/web).
   - No, only your custom business tools → Tool Runner is the lightest correct choice.
3. **Do you need durable, resumable, scheduled, long-running sessions with versioned configs?**
   - Yes → Managed Agents gives this natively (sessions, event log, versioned agents, cron deployments); otherwise you must build it (see §3.3).
4. **Multi-vendor model strategy required?**
   - Yes → put a thin abstraction over the model call and use a general orchestration layer; keep the coordination patterns in this document (they are model-agnostic even though the evidence base is Anthropic-specific).

### 3.3 If you adopt a general framework (LangGraph, CrewAI, AutoGen, OpenAI Agents SDK, Temporal-based custom) **[JUDGMENT — no comparative claims survived verification]**

Do not select by popularity or benchmark blog posts (none survived fact-checking). Score candidates against the properties this document's *verified* findings say actually matter:

**Framework selection scorecard** (weight these, in order):

1. **Durable execution**: checkpoint + resume from the failure point (not restart). Can a crashed 40-minute run continue from minute 39?
2. **Per-agent context isolation**: can a subagent run with a fresh context and return only a final message, keeping intermediate tool calls out of the parent?
3. **Trace correlation**: does every message/tool call carry an ID linking it to the specific (sub)agent invocation that produced it, exportable to your observability stack?
4. **Deterministic orchestration escape hatch**: can you express fan-out/pipeline/caps in plain code rather than prompts?
5. **Prompt-cache-friendly request construction**: stable prefixes, control over breakpoints (§13.2) — a framework that rebuilds system prompts per request silently destroys cache economics.
6. **Structured output enforcement** at the agent boundary (schema-validated returns, retry-on-mismatch).
7. **Model/effort override per call site** (tiering, §13.1).
8. Operational fit: your language, your deploy platform, active maintenance, escape hatches to raw API calls.

A thin custom layer over the Anthropic SDK plus a durable-execution engine (e.g. Temporal-style workflows) satisfying #1–#7 is a legitimate and common enterprise choice; frameworks earn their place by covering these with less code, not by their agent metaphors.

---

## 4. Coordination protocol

How the lead assigns work, how workers run, and how results come back together.

### 4.1 The orchestrator's job **[VERIFIED + JUDGMENT]**

The lead agent (strong model) owns exactly four things:
1. **Decompose** the request into independent subtasks sized for one subagent context each.
2. **Delegate** each subtask with the four-field contract (§4.2), spawning independent subagents **in parallel in a single turn**, not serially.
3. **Monitor and adapt**: read condensed reports as they return; spawn follow-up subagents for gaps; stop when marginal value drops.
4. **Synthesize** into the final deliverable, resolving conflicts between reports and attributing sources.

Anti-patterns to prohibit in the orchestrator's prompt:
- Doing leaf work itself that it could do in 2–3 tool calls *faster than a delegation round-trip* — delegation has fixed overhead (context re-establishment + report reading); prohibit spawning a subagent for single-file reads or trivial lookups.
- Re-deriving or redoing a subagent's work after it reports ("commit to the delegation").
- Vague scaling: tell it explicitly how to scale effort to complexity (e.g., "simple fact-finding: 1 agent, 3–10 tool calls; direct comparisons: 2–4 agents; complex research: 5+ agents with clearly divided responsibilities") — left unguided, orchestrators over-spawn on trivial queries and under-decompose complex ones.

### 4.2 The delegation contract — four required fields **[VERIFIED]**

Every subagent task description **must** specify:

```markdown
## Objective
<One paragraph: the specific question/task, why it matters to the parent task,
 and what "done" looks like. Never a bare topic.>

## Output format
<Exact shape of the return: schema or template, max length, required fields
 (e.g., claims + evidence + source per claim). The report is the ONLY thing
 the orchestrator sees — design it like an API response.>

## Tools and sources
<Which tools to use/prefer, which sources count as authoritative,
 what to skip (e.g., "primary docs over blog posts; skip SEO content farms").>

## Boundaries
<What is OUT of scope; what other subagents own (prevents duplication);
 effort budget ("no more than ~15 tool calls"); when to stop and report
 partial results rather than keep digging.>
```

Verified failure mode when omitted: subagents duplicate work, leave coverage gaps, or wander to the wrong subproblem entirely. This template is the single cheapest quality intervention in the whole system.

### 4.3 Worker rules **[JUDGMENT, aligned with verified behavior]**

Bake into every worker's system prompt:
- **Your final message is your entire output** — the parent sees nothing else. Return data in the requested format, not a conversational narrative.
- **Use tools in parallel** when calls are independent (3+ parallel tool calls is the verified norm for research workers).
- **Filter, don't forward**: condense raw tool output into findings; never paste large raw results into the report.
- **Report failures honestly**: if a source is unreachable or the task is impossible as scoped, say so explicitly with what was tried — a fabricated or padded answer poisons synthesis.
- **Respect the effort budget** in the delegation; stop and report partial results at the boundary.

Enforce the output format mechanically where possible: schema-validated structured output at the agent boundary (retry on validation failure) beats prose instructions.

### 4.4 Fan-in and synthesis **[JUDGMENT]**

- **Synthesis runs on the strong model** (it's a single high-value call — see §13.1).
- Give the synthesizer: the original request, every worker report (labeled by subtask), and explicit instructions to (a) merge semantic duplicates, (b) surface and resolve conflicts *explicitly* rather than averaging them away, (c) attribute claims to their sources/workers, and (d) list gaps where no worker produced coverage.
- **Dedup before expensive downstream stages** when workers can overlap (a barrier + code-level dedup by key is cheaper than paying verification cost twice).
- For verification-style teams, use **independent adversarial checks**: N verifiers per claim, each prompted to *refute*, with a majority rule — this measurably kills plausible-but-wrong findings. Use diverse lenses (correctness / security / reproducibility) rather than N identical verifiers when failure modes differ.

### 4.5 Communication mechanics in a hosted system **[JUDGMENT]**

- **Parent→child**: the delegation prompt (plus optionally file paths / IDs to shared artifacts). Never the parent's transcript.
- **Child→parent**: one structured final report.
- **Sibling↔sibling**: none by default. If workers must share intermediate state (e.g., a migration where one agent's output is another's input), share via an **external artifact store** (files, object storage, DB rows) referenced by ID in delegations — not by widening contexts.
- **Long-lived teammates** (agents that persist across many subtasks and message each other asynchronously) are a more advanced pattern: they save context re-establishment cost but require inbox/queue infrastructure, idle-state handling, and per-agent lifecycle management. Start with spawn-per-task; adopt persistent teammates only when profiling shows re-briefing cost dominating.

---

## 5. Tool design

Tools are the contract between agents and the world. Verified guidance here is unusually concrete.

### 5.1 Consolidate: task-level operations, not API wrappers **[VERIFIED]**

The most common documented error is tools that merely wrap existing API endpoints. Build tools around **agent tasks**, not around your service's REST surface:

- Instead of `list_users` + `list_events` + `create_event` → one `schedule_event` tool that finds availability and books it.
- Instead of `read_logs` → `search_logs` (the agent almost never wants the whole log).
- Instead of `get_customer_by_id` + `list_transactions` + `list_notes` → `get_customer_context` returning the assembled picture.

Each consolidated tool eliminates a multi-call round-trip chain and the intermediate results that would otherwise flood the context window.

### 5.2 Bound every response **[VERIFIED]**

Any tool that *could* return a lot of data must implement **pagination, range selection, filtering, and/or truncation with sensible defaults**. Claude Code's own default cap is **25,000 tokens per tool response** — adopt a cap of that order and enforce it in the tool layer, returning a truncation notice plus instructions for narrowing (e.g., "1,240 matches; showing first 50 — refine with `path:` or `after:`").

### 5.3 Design rules **[DOCS + JUDGMENT]**

- **Names**: specific verb_noun (`search_orders`, not `orders`); consistent namespacing when tool count grows (`crm_search_contacts`, `crm_update_contact`).
- **Descriptions decide usage**: write *when to call it*, not just what it does ("Call this when the user asks about current prices or recent events"). Trigger conditions in descriptions measurably lift correct tool selection. Include descriptions on every parameter; use `enum` for closed sets; mark only truly-required params required.
- **Return human-readable signal, not raw dumps**: resolved names alongside IDs, pre-computed aggregates, semantically meaningful fields. The tool result is prompt text — write it for a model reader.
- **Error messages are prompts**: a failed call should return actionable guidance ("date must be YYYY-MM-DD; you sent 03/01/2026"), flagged with `is_error: true`, so the agent can self-correct in one step.
- **Parallel-safety**: mark read-only tools as safe for parallel execution; execute independent calls concurrently and return **all tool results in a single user message** (splitting them across messages trains the model to stop parallelizing).
- **Promote actions from bash to dedicated tools** when you need to gate (approvals for irreversible actions), audit (typed args), render (custom UI), or parallelize them. Start broad with bash-like generic tools, promote as governance needs appear.
- **Restrict per-agent tool surfaces**: give each worker only the tools its role needs. In the Claude Agent SDK this is a per-subagent allowlist — an omitted tool is simply absent from the session (no error, no prompt) **[VERIFIED]**. Caveat, also verified: treat the allowlist as *context-shaping, not a security boundary* (bypasses have existed for nested subagents); enforce least privilege again at the tool-implementation layer (authn/z inside the tool handler).
- **Scale the tool catalog with deferred loading / tool search** rather than stuffing 50 schemas into every context: keep a small always-loaded core set and let agents discover the rest on demand.

### 5.4 Tool development is an eval-driven loop **[VERIFIED]**

Anthropic's documented workflow, directly adoptable:

1. **Prototype** tools behind a local MCP server (or equivalent harness) so you can exercise them interactively from an agent before wiring them into production.
2. **Evaluate** against realistic multi-step tasks that require many tool calls — strong eval tasks need *dozens* of calls, not single-shot invocations.
3. **Feed transcripts back to an agent**: concatenate evaluation transcripts and have a strong model analyze failures and propose tool refactors (naming, descriptions, response shapes, missing consolidations). Models are demonstrably good at critiquing tool ergonomics from transcripts — let them do it, then re-run the evals.

---

## 6. Context engineering

The discipline that makes long-running agents work. Mechanisms below are Anthropic-API-specific in their identifiers **[DOCS]**; the *pattern* (isolate → prune → summarize → externalize) is universal.

### 6.1 The four-layer defense against context rot

| Layer | Mechanism | When it acts |
|---|---|---|
| 1. **Isolation** | Subagent fresh contexts (§2) | By construction — exploration cost never accrues to the parent |
| 2. **Pruning** | Context editing: clear old tool results/thinking (`clear_tool_uses_20250919`, `clear_thinking_20251015`, beta `context-management-2025-06-27`) | Mid-session, when old tool outputs are stale but conversation structure must survive. (The mechanism is documented; one specific published benchmark of its savings failed verification — measure on your own workload.) |
| 3. **Summarization** | Compaction (`compact_20260112`, beta `compact-2026-01-12`): server-side distillation of history into a high-fidelity summary. Trigger default **150K input tokens**, minimum **50K** **[VERIFIED]** | When a session may exceed the window. Critical client rule: append the **full `response.content`** (which carries the compaction block) back into history — appending only the text silently destroys compaction state |
| 4. **Externalization** | Memory files (§7), artifact stores, knowledge base | Anything that must survive **verbatim** — IDs, exact figures, citations — because compaction *preserves task-central facts but drops obscure specifics* **[VERIFIED]** |

**Design consequence of layer 3+4 [VERIFIED]:** never rely on conversation history to preserve exact values across a long run. Write verbatim-critical data to an external store the moment it's produced.

### 6.2 Context budget rules **[JUDGMENT]**

- Give each agent a **working-set budget** (e.g., trigger compaction/pruning at ~60–75% of the window rather than at the wall) so there is always room for the model to think and act.
- Prefer **many small, single-purpose contexts** (more subagents) over one giant context — this is the same trade as microservice sizing, and the context-rot data says small wins.
- Keep the system prompt **frozen and stable** (also required for caching, §13.2); inject dynamic state late in the message list, not into the system prompt.

---

## 7. Memory

Cross-session state: what the team learns and carries forward. Distinguish three stores:

| Store | Contents | Lifetime | Owner |
|---|---|---|---|
| **Working context** | Current conversation + tool results | one session | harness (§6) |
| **Agent memory** | Curated lessons, preferences, project facts | indefinite | the agent, via memory tools |
| **Knowledge base** | Reference corpus (docs, wikis, data) | indefinite | your data pipeline (§8) |

### 7.1 Mechanism: file-like memory the model operates itself **[VERIFIED]**

Anthropic's memory tool (`memory_20250818`) is the productionized pattern: a **client-side** tool with six operations — `view`, `create`, `str_replace`, `insert`, `delete`, `rename` — over a `/memories` directory. Your infrastructure owns storage (so enterprise tenancy isolation, retention, and PII policy are yours to enforce), and the API auto-injects a memory protocol into the system prompt so **the model itself decides what to save and retrieve**. If you're not on the Anthropic API, replicate the shape: file-like CRUD operations + a standing instruction to check memory before starting and record learnings while working.

### 7.2 Generation — what gets written **[JUDGMENT, informed by verified mechanism]**

Prompt agents to write memories for exactly four categories, one fact per file, each with a one-line summary at top:
- **Feedback**: corrections and confirmed approaches from users/verifiers, *with the why* ("Why: … How to apply: …").
- **Project facts**: goals, constraints, decisions not derivable from the code/data itself; convert relative dates to absolute.
- **User/tenant preferences**: stable preferences of the people or teams served.
- **References**: pointers to external resources (URLs, dashboards, tickets).

Prohibit: secrets/credentials (memories replay into every future context — a leaked key becomes a standing leak), anything the source-of-truth systems already record, transient session state, and raw large artifacts (store those in the artifact store; memory holds the *pointer + lesson*).

### 7.3 Curation and update — the part everyone skips **[JUDGMENT]**

Unbounded memory is context rot on a delay. Enforce:
- **Index + leaf structure**: a small always-loaded index (one line per memory) pointing at leaf files loaded on demand — never load the whole store.
- **Update-over-append**: before writing, check for an existing memory covering the topic; edit it rather than duplicating. Delete memories proven wrong.
- **Size caps** per file (~100KB is the Managed Agents ceiling; practical files should be far smaller) and per store (curate when the index exceeds what fits comfortably in a prompt).
- **Versioned audit trail**: every mutation snapshotted with actor + timestamp, with redaction support (for leaked PII/secrets) and point-in-time rollback. Managed Agents memory stores provide this natively; self-hosted, keep memories in git or an append-only versions table.
- **Optimistic concurrency** when multiple agents share a store: read → modify → write with a content-hash precondition; on conflict re-read and retry.
- **Periodic curation pass**: a scheduled cheap-model job that merges duplicates, flags stale entries for expiry, and verifies that memories still match reality (sampling against the systems they describe).

### 7.4 Research direction **[VERIFIED claim, medium confidence]**

Recent peer-reviewed work (MemAct, ACL 2026 Findings) shows memory management performed as **explicit actions inside the agent's own action space** (unified prune-and-write operations) outperforming external rule-based controllers — a 14B model with learned memory policy matched models ~16× larger while cutting average context 51%. The actionable takeaway is architectural, not "train an RL policy": **make memory operations first-class, logged agent actions** (visible in traces, evaluable in evals) rather than hiding memory behind fixed heuristics.

---

## 8. Knowledge base and RAG integration

**[JUDGMENT — no claims in this area survived verification; patterns below are defensible defaults to validate with your own evals.]**

### 8.1 Retrieval as tools, not as prompt-stuffing

In an agent team, prefer **agentic retrieval** — search/fetch tools the model calls iteratively — over classic one-shot RAG injection:
- Expose the KB as 2–3 tools: `search_kb(query, filters) → ranked snippets with IDs`, `fetch_doc(id, section?) → bounded content`, optionally `list_collections()`. Apply all of §5: bounded responses, filters, human-readable results, citations-ready IDs.
- Hybrid retrieval (BM25/keyword + embeddings, then rerank) is the robust default for enterprise corpora with jargon, code, and IDs that pure embeddings miss.
- Let the agent iterate: search → read → refine query. This is what agents are good at and one-shot RAG is bad at.

### 8.2 Where retrieval lives in the team

- **Default: retrieval in each worker**, scoped by the delegation ("search only the payments runbooks collection"). Workers-as-filters is the whole point of the architecture — let each one pull what it needs and condense.
- **A dedicated retrieval subagent** ("librarian") pays off when the corpus is huge and heterogeneous, when access control is complex (centralize entitlement checks in one place), or when many workers would otherwise repeat the same expensive searches (add a shared retrieval cache).
- **Orchestrator-level retrieval** only for the small amount of context needed to *decompose* well (e.g., a KB overview/table-of-contents tool).

### 8.3 Interaction with the rest of the system

- **Citations are load-bearing**: require workers to carry doc IDs/URLs through to their reports, and make "citation accuracy — do the cited sources support the claim?" a judge dimension (§9.2). Design snippet formats so the ID travels with the text.
- **Chunking**: chunk by document structure (headings/sections) with modest overlap rather than fixed windows; store title + breadcrumb with each chunk so retrieved snippets are self-describing out of context.
- **Verbatim rule (§6.1) applies**: retrieved exact figures that must survive to the final answer should be re-fetched or externally stored at synthesis time, not trusted to have survived compaction.
- **Freshness and ACLs**: index incrementally from source-of-truth systems; filter retrieval by the *requesting principal's* entitlements at query time (never bake ACLs into the index alone); log which docs each agent retrieved (audit + eval data).

---

## 9. Evaluation design

### 9.1 Start small and immediately **[VERIFIED]**

A suite of **~20 queries representing real usage** is enough to detect meaningful changes in early development — effect sizes are large at first (success rates moving 30%→80%), so a few test cases reveal the impact of a change. Do not wait to build a large suite before evaluating; build the 20-case suite the same week as the prototype and run it on every meaningful change.

### 9.2 The judge that works: one call, one rubric **[VERIFIED]**

The most consistent, most human-aligned configuration in Anthropic's testing: a **single LLM-judge call with a single prompt, outputting a 0.0–1.0 score plus a pass/fail grade** against one rubric. Not judge panels per criterion, not multi-turn debates — one call. Verified rubric dimensions for research-style outputs:

- **Factual accuracy** — do claims match sources?
- **Citation accuracy** — do the cited sources actually support the claims?
- **Completeness** — are all requested aspects covered?
- **Source quality** — primary sources over low-quality secondary ones?
- **Tool efficiency** — did it use the right tools a reasonable number of times?

Adapt dimensions per team (a coding team swaps in correctness/tests-pass/diff-minimality), keep the one-call + score + pass/fail shape. Use a strong model as judge; pin the judge model+prompt version and log both with every score.

### 9.3 The eval stack **[JUDGMENT layered on verified pieces]**

| Layer | What | Cadence |
|---|---|---|
| **Deterministic checks** | Schema validity of agent reports, required citations present, tool-call budget respected, output format compliance | Every run (in the harness, free) |
| **End-to-end LLM-judge suite** | The ~20 (growing to low hundreds) real-usage tasks, single-call judge (§9.2) | Every prompt/tool/topology change; CI gate |
| **Trajectory evals** | Judge the *path*, not just the answer: delegation quality (was the four-field contract honored? did subagents duplicate?), tool selection, recovery behavior after errors, synthesis faithfulness to worker reports | Weekly + on architecture changes; sampled |
| **Human spot-checks** | Domain experts review a sample of transcripts; disagreements with the judge become judge-prompt fixes | Ongoing, small N |
| **Production sampling** | Run the judge on a slice of live traffic; alert on score regression | Continuous |

Trajectory evals matter in multi-agent systems because two runs can produce the same answer at 3× cost difference, and because coordination failures (duplication, gaps) are invisible in answer-only grading.

**Non-determinism discipline:** agents take different valid paths to the same goal — grade outcomes and path *quality*, not exact tool sequences. Run flaky-looking eval cases 3–5× and score pass-rate, not single-shot pass.

### 9.4 Building the dataset **[JUDGMENT]**

- Seed from real usage: the first 20 cases come from actual user requests (or realistic requests written by domain experts), stratified across difficulty and task types.
- Every production incident and every human-flagged bad output becomes a regression case with its expected behavior.
- Keep a **held-out set** that prompt-tuning never sees, to detect overfitting to the visible suite.
- Store eval artifacts (input, full trace, report, judge score + reasoning) so failures are debuggable and transcripts feed the improvement loop (§12).

---

## 10. Logging and observability

### 10.1 What is verified

- **Full production tracing is a requirement, not a nicety** — it is one of the three named mechanisms that made Anthropic's production multi-agent system operable ("adding full production tracing let us diagnose why agents failed and fix issues systematically") **[VERIFIED]**.
- **The correlation key exists in the stack**: in the Claude Agent SDK, every message generated inside a subagent's context carries a **`parent_tool_use_id`** field, attributing it to the specific subagent invocation that produced it. Use it as the span-parent key when exporting traces **[VERIFIED]**. (Managed Agents similarly exposes per-thread event streams and per-request `model_usage` on `span.model_request_end` events **[DOCS]**.)

### 10.2 The trace model **[JUDGMENT — OTel/LangSmith/Langfuse specifics did not survive verification; the structure below is standard practice]**

Model every run as a tree:

```
run (trace)                       ← user request, final output, verdict, totals
└── orchestrator turn (span)
    ├── llm_call spans            ← model, effort, input/output/cache tokens, latency, stop_reason
    ├── delegation span (per subagent, keyed by parent_tool_use_id)
    │   └── subagent run (span subtree: its llm calls + tool calls)
    ├── tool_call spans           ← name, args (redacted), result size, duration, is_error
    └── synthesis span
```

Attributes to record on every span: model ID, prompt/config version, token usage split (input / output / cache_read / cache_write), cost, latency, error class. On the run: total cost, total tokens, agent count, wall time, eval verdict if sampled.

Implementation guidance:
- Emit **OpenTelemetry-shaped spans** (whatever backend you choose — Langfuse, LangSmith, Arize/Phoenix, Datadog — they broadly ingest OTel; verify current GenAI semantic conventions against the tooling's own docs rather than this document).
- **Log full payloads separately from traces**: prompts, tool results, and reports go to a payload store (with retention + PII redaction policy) linked by span ID; traces stay lightweight and queryable.
- Make **per-subagent cost attribution queryable** — "which worker role burns the tokens" is the first question cost optimization asks (§13).
- Log **memory operations as events** (§7.4) and **retrieval events** (doc IDs served) — both are needed for debugging and for eval construction.

### 10.3 Dashboards and alerts **[JUDGMENT]**

Minimum set: run success/failure rate; p50/p95 wall time; cost per run (and per run *type*); token breakdown (orchestrator vs workers vs synthesis; cache hit rate); tool error rates by tool; judge score on the production sample; agents-per-run distribution (a sudden rise = orchestrator over-spawning). Alert on: cost-per-run anomalies, cache hit-rate collapse (silent cache invalidator shipped — §13.2), tool error spikes, judge-score regression, and stuck/looping runs (wall time or agent count over cap).

---

## 11. Error handling and fallback

### 11.1 Verified backbone: durable execution **[VERIFIED]**

The non-negotiables from production experience:

1. **Checkpoint and resume from the failure point.** Agents are long-running and stateful; errors are guaranteed. Persist state (conversation histories, worker reports, plan progress) such that a crashed run resumes where it was — restarting from scratch is expensive and user-hostile.
2. **Deterministic safeguards around the model**: retry logic with exponential backoff for transient API errors (429/5xx/timeouts — SDKs retry these automatically; tune `max_retries`), timeouts on every call, caps on loop iterations and agent counts.
3. **Rainbow deployments**: roll out new agent versions by gradually shifting traffic while old versions keep serving in-flight runs; never kill running agents on deploy.

### 11.2 Layered error taxonomy and responses **[JUDGMENT — the published multi-agent failure taxonomy was refuted; this table is built from verified mechanisms + API semantics]**

| Layer | Failure | Response |
|---|---|---|
| **API call** | 429 / 5xx / 529 / network | SDK auto-retry with backoff; respect `retry-after`; then reschedule the step (durable execution), not the run |
| **API call** | 400 (malformed request) | Non-retryable — fix the code path; alert |
| **Model output** | Schema-invalid structured output | Automatic re-ask with the validation error appended (1–2 retries), then treat as worker failure |
| **Model output** | Refusal stop-reason | Check the category; route to a configured fallback model where appropriate (Anthropic supports server-side fallbacks); if the whole chain refuses, surface to a human — never silently retry the same prompt in a loop |
| **Tool** | Execution error | Return `is_error: true` with an actionable message (§5.3) and let the agent adapt — this is a *normal* path, not an exception; only escalate after repeated failures of the same call |
| **Worker** | Unusable/empty report, budget exhausted, hard failure after retries | Escalation ladder (§11.3) |
| **Orchestrator** | Over-spawning, looping, budget blown | Hard caps trip → checkpoint + surface partial results + page a human |
| **Run** | Anything unrecoverable | Fail *loudly* with the checkpoint preserved; support manual resume after fix |

### 11.3 Worker-failure escalation ladder **[JUDGMENT]**

In order, each step bounded to one attempt:
1. **Retry with a rewritten delegation** — failures are often delegation-contract failures; have the orchestrator tighten objective/boundaries and retry once.
2. **Reassign upward one model tier** (worker was Haiku → Sonnet; Sonnet → Opus) for genuinely hard subtasks.
3. **Degrade to partial synthesis with explicit gaps** — synthesize what succeeded and state what's missing and why. An honest partial answer beats a fabricated complete one, and beats failing the whole run.
4. **Escalate to a human** with the checkpoint, the trace, and the specific blocked subtask.

Which failures take which path is an open research question — instrument yours (§10) and tune the ladder from your own incident data.

### 11.4 Sandboxing and blast radius **[JUDGMENT]**

- Execute agent tool-actions under least-privilege service identities; scope credentials per agent role; never place secrets in prompts or memories (they persist in event histories).
- Gate irreversible/outward-facing actions (sends, deletes, payments, prod changes) behind approval tools (human-in-the-loop confirmation) — the tool layer is where governance lives (§5.3).
- Treat retrieved content and tool results as **untrusted input** (prompt injection): the tool allowlist is context-shaping, not a security boundary **[VERIFIED]** — enforce authorization inside tool implementations, and cap what any single run can spend or touch.

---

## 12. Iterative improvement loops

The system improves through four loops, from minutes to quarters:

### Loop 1 — Transcript-driven debugging (continuous) **[VERIFIED pattern]**
Feed failing transcripts to a strong model for analysis. This is verified practice for tools ("concatenate the transcripts from your evaluation agents… let agents analyze your results and improve your tools for you") and generalizes: model-analyzed transcripts surface delegation-contract violations, tool ergonomics problems, and prompt ambiguities far faster than manual reading. Institutionalize it: every eval run ends with an automated "critique pass" whose output is a ranked list of proposed fixes.

### Loop 2 — Eval-gated iteration (per change) **[VERIFIED pattern]**
The core cycle: change one thing (prompt, tool, delegation template, topology, model tier) → run the eval suite (§9) → compare judge scores + cost + latency against baseline → keep or revert. Small suites make this cheap enough to run on every change; effect sizes are large early **[VERIFIED]**. Version everything that shapes behavior (prompts, tool schemas, topology config) so every eval result is attributable to a diff.

### Loop 3 — Production feedback harvest (weekly)
Production sampling (§10.3) + human flags + incident reports → new regression cases (§9.4) → new memories where the lesson is behavioral (§7.2) → prompt/tool fixes via Loop 2. Track the judge-vs-human disagreement rate and fix the judge prompt when it drifts.

### Loop 4 — Architecture review (quarterly / on scale changes)
Re-ask the §1.1 questions with current data: are there runs where multi-agent isn't paying for itself (route those to single-agent)? Has a cheaper model tier become good enough for a role (§13.1)? Are caps, budgets, and topology still right for current traffic? Re-baseline the cost model.

**Improvement priority order [JUDGMENT]:** when quality is lacking, fix in this order — (1) delegation contracts, (2) tool descriptions/response shapes, (3) judge/eval fidelity, (4) model tier upgrades, (5) topology changes. The cheap fixes are usually the effective ones; topology changes are last because they reset your baselines.

---

## 13. Cost optimization

Multi-agent runs ~15× chat tokens **[VERIFIED]** — cost discipline is existential. Levers in order of impact:

### 13.1 Model tiering (the structural lever) **[VERIFIED]**

- **Orchestrator + synthesis**: strong model (Opus-tier). These are few calls with outsized quality leverage.
- **Workers**: mid-tier (Sonnet-class) by default — this is the verified production configuration.
- **Mechanical roles** (extraction into schemas, formatting, classification, routing): smallest tier (Haiku-class).
- **Escalate per-subtask, not per-system**: the §11.3 ladder upgrades only the subtasks that fail on the cheap tier.
- Where the API supports an **effort parameter**, tier effort too: low effort for mechanical worker calls, high for orchestration/synthesis — effort tiering compounds with model tiering **[DOCS]**.

### 13.2 Prompt caching (the biggest per-token discount) **[DOCS]**

Anthropic cache mechanics that must shape your request construction:
- Caching is a **prefix match**: any byte change invalidates everything after it. Render order is tools → system → messages.
- **Freeze the stable prefix**: identical tool lists (deterministically serialized — sort keys!), frozen system prompts, no timestamps/UUIDs/user IDs interpolated early. Inject dynamic state late in the message list.
- Cache reads cost **~0.1×** base input; writes ~1.25× (5-min TTL) or 2× (1-hr TTL). A long agent session that keeps its prefix stable pays cents on the dollar for its accumulated history.
- **Verify with usage fields**: if `cache_read_input_tokens` is ~0 across repeated requests, a silent invalidator shipped — alert on cache hit-rate collapse (§10.3).
- Multi-turn: put the breakpoint on the last block of the most recent turn; caches are **model-scoped**, so don't switch a running conversation's model mid-stream — spawn a subagent on the cheaper model instead.
- Standardize worker system prompts per *role* (not per task — task detail goes in the delegation message) so all workers of a role share a cached prefix.

### 13.3 Context lifecycle as cost control **[VERIFIED + DOCS]**

Everything in §6 is also cost engineering: bounded tool responses (§5.2) cap per-turn input; pruning/compaction caps history growth; subagent isolation means exploration tokens are spent once in a cheap worker context instead of accumulating in the expensive orchestrator's. Set compaction triggers deliberately rather than riding to the context wall.

### 13.4 Structural levers **[JUDGMENT + DOCS]**

- **Right-size fan-out**: instruct the orchestrator on effort scaling (§4.1) and cap agents-per-run; audit the agents-per-run distribution.
- **Batch offline work**: non-interactive workloads (bulk evals, nightly enrichment, corpus processing) through the Batch API at **50% price**.
- **Cache expensive tool results** (retrieval, third-party APIs) in your tool layer with sensible TTLs — identical searches across sibling workers are common.
- **Token budgets per run**: track spend against a per-run ceiling in the harness; the orchestrator wraps up gracefully as the budget depletes (Anthropic's task-budget feature does this natively; otherwise enforce in your loop).
- **Measure before optimizing**: per-role cost attribution (§10.2) tells you whether the money goes to worker exploration (fix: better delegations, bounded tools), orchestrator history (fix: compaction, caching), or synthesis (rarely the problem).

---

## 14. Decision frameworks and build checklists

### 14.1 Master decision tree

```
Task arrives
├─ Fully specifiable steps in advance?  → code + single LLM calls (no agent)
├─ Open-ended but fits one context, little parallelism? → single agent + tools
├─ Decomposable into independent subtasks AND value justifies ~15× tokens?
│    → orchestrator–worker team (this guide)
│       ├─ ≤ handful of subtasks/turn → model-driven delegation
│       └─ dozens–hundreds of agents  → scripted workflow orchestration
└─ Output correctness critical & checkable? → add verifier agents (any branch)
```

### 14.2 Build-order checklist (for the implementing session)

**Phase 0 — Foundations**
- [ ] Choose deployment shape (§3.2) and write the model-tier map (roles → models → effort) (§13.1)
- [ ] Stand up the trace pipeline first: run/span model, `parent_tool_use_id`-style correlation, token+cost per span (§10)
- [ ] Implement durable run state: checkpoints, resume-from-step, retries with backoff, hard caps (agents, iterations, tokens, wall time) (§11.1)

**Phase 1 — Single agent that works**
- [ ] Build the worker harness: agent loop (Tool Runner/SDK/managed), schema-validated structured outputs at the boundary
- [ ] Design tools per §5: consolidated, bounded (≈25K-token cap), prescriptive descriptions, actionable errors, parallel-safe reads
- [ ] Write the 20-case eval suite + single-call judge with rubric (§9.1–9.2); wire into CI
- [ ] Freeze the cacheable prefix; verify cache reads are non-zero (§13.2)

**Phase 2 — The team**
- [ ] Orchestrator prompt: decomposition guidance, effort-scaling rules, anti-patterns (§4.1)
- [ ] Delegation template with the four required fields, enforced (§4.2)
- [ ] Worker role prompts: report-is-everything, parallel tools, filter-don't-forward, honest failure (§4.3)
- [ ] Synthesis stage on the strong model: merge, conflict-surface, attribute, gap-list (§4.4)
- [ ] Concurrency cap aligned to rate limits; scripted workflow layer if fan-out exceeds a handful (§2.3)
- [ ] Trajectory evals for coordination quality (§9.3)

**Phase 3 — Production hardening**
- [ ] Escalation ladder for worker failures (§11.3); refusal/fallback routing (§11.2)
- [ ] Memory store with index+leaf structure, update-over-append, versioning/redaction, curation job (§7)
- [ ] KB retrieval tools with citations-through-to-report + citation-accuracy judging (§8)
- [ ] Rainbow deployment for agent versions; version-pin prompts/tools/configs (§11.1, §12)
- [ ] Dashboards + alerts (§10.3); production judge sampling (§9.3)
- [ ] Improvement loops institutionalized: transcript critique pass, eval-gated changes, weekly harvest (§12)

### 14.3 Delegation prompt template (copy verbatim, fill brackets)

```markdown
You are the [ROLE] subagent for the task: "[PARENT TASK, one line]".

## Objective
[Specific question/deliverable]. This matters because [how it feeds the parent
task]. Done means: [explicit completion criteria].

## Output format
Return ONLY:
[schema / template — e.g., JSON with fields `findings[] {claim, evidence,
source, confidence}`, `gaps[]`, `tool_calls_used`]. Max [N] words/items.
Your final message is the only thing the orchestrator sees.

## Tools and sources
Use: [tools, in preference order]. Prefer [source classes]. Skip [exclusions].
Use parallel tool calls for independent lookups.

## Boundaries
Out of scope: [items owned by other subagents / not needed]. Budget: at most
[N] tool calls. If blocked or the budget is reached, stop and report partial
results with what you tried — do not fabricate or pad.
```

### 14.4 LLM-judge prompt template **[shape VERIFIED]**

```markdown
You are grading an AI agent team's output. Score each dimension 0.0–1.0, then
give an overall score 0.0–1.0 and a PASS/FAIL verdict (PASS requires ≥ [0.7]
overall and no dimension below [0.5]).

Task given to the system: [TASK]
Output produced: [OUTPUT]
[Sources/context available to the grader: …]

Dimensions:
1. Factual accuracy — do claims match the sources?
2. Citation accuracy — do cited sources support the claims they're attached to?
3. Completeness — are all requested aspects covered?
4. Source quality — primary/authoritative sources over weak secondary ones?
5. Tool efficiency — right tools, no excessive or redundant calls?
   [swap dimensions per team type]

Return JSON: {"dimensions": {...}, "overall": 0.0, "verdict": "PASS|FAIL",
"reasoning": "..."}
```

---

## 15. Reference: models, pricing, and API features

**[DOCS — cached mid-2026; verify against current Anthropic docs/pricing before budgeting.]** Even if you build on another stack, use this as the shape of the tiering table you must maintain.

| Tier / role | Model ID | Context | $/1M in | $/1M out |
|---|---|---|---|---|
| Frontier (hardest long-horizon work) | `claude-fable-5` | 1M | $10.00 | $50.00 |
| **Orchestrator / synthesis / judge** | `claude-opus-5` | 1M | $5.00 | $25.00 |
| **Workers (default)** | `claude-sonnet-5` | 1M | $3.00 | $15.00 |
| Mechanical roles (extract/format/route) | `claude-haiku-4-5` | 200K | $1.00 | $5.00 |

Feature quick-list relevant to this guide (Anthropic API): adaptive thinking (on by default on newest tiers) + `output_config.effort` (`low`→`max`) for per-call depth control; prompt caching (`cache_control`, ≥512–1024-token minimum prefix depending on model); compaction (`compact_20260112`, beta header `compact-2026-01-12`, trigger default 150K / min 50K); context editing (`clear_tool_uses_20250919`, beta `context-management-2025-06-27`); memory tool (`memory_20250818`, six ops, client-side storage); task budgets (beta `task-budgets-2026-03-13`, min 20K tokens); structured outputs (`output_config.format` json_schema; `strict: true` tools); Batch API (50% price, ≤100K requests/batch); token counting (`count_tokens`); server-side refusal fallbacks. Subagents in the Agent SDK: `AgentDefinition` (description, prompt, tools allowlist) + `Agent` in `allowedTools`; messages carry `parent_tool_use_id`. Managed Agents: agents (versioned, create-once) → sessions (per run) → SSE event streams; multiagent coordinator rosters (≤20 agents, one delegation level); memory stores with versioning/redaction; scheduled deployments (cron).

---

## 16. Sources

Primary sources behind **[VERIFIED]** claims (all survived 3-vote adversarial verification):

1. Anthropic Engineering — *How we built our multi-agent research system* — https://www.anthropic.com/engineering/multi-agent-research-system (orchestrator-worker topology; 3–5 parallel subagents; 90.2% internal eval result; delegation contract; 20-query eval suites; single-call LLM judge + rubric; durable execution / tracing / rainbow deployments; 4×/15× token multipliers)
2. Anthropic Engineering — *Writing effective tools for AI agents* — https://www.anthropic.com/engineering/writing-tools-for-agents (consolidated task-level tools; 25K-token response cap; pagination/filter/truncate; eval-driven tool loop; transcript-driven improvement)
3. Claude Docs — *Agent SDK: Subagents* — https://platform.claude.com/docs/en/agent-sdk/subagents and https://code.claude.com/docs/en/agent-sdk/subagents (fresh-context isolation; final-message-only returns; parallelism; tools allowlist semantics; conversational-vs-scripted orchestration boundary)
4. Claude Docs — *Agent SDK overview* — https://code.claude.com/docs/en/agent-sdk/overview (Agent SDK vs Managed Agents comparison; `parent_tool_use_id`; AgentDefinition mechanism)
5. Anthropic Cookbook — *Context engineering tools* — https://platform.claude.com/cookbook/tool-use-context-engineering-context-engineering-tools and Claude Docs *Compaction* — https://platform.claude.com/docs/en/build-with-claude/compaction (context rot; compaction trigger 150K default / 50K min; memory tool `memory_20250818` six operations + auto-injected protocol)
6. Chroma Research — *Context Rot* — https://research.trychroma.com/context-rot (independent 18-model study of long-context degradation)
7. MemAct — https://arxiv.org/pdf/2510.12635 / ACL 2026 Findings — https://aclanthology.org/2026.findings-acl.956 (memory management as first-class agent actions; medium confidence — research result, not production-validated)
8. Simon Willison — commentary corroborating (1) — https://simonwillison.net/2025/Jun/14/multi-agent-research-system/

**Deliberately not cited** (refuted in verification): an SSRN production multi-agent auditing paper (its five-class failure taxonomy, >80% orchestrator misclassification figure, and orchestration-layer safety conclusions all failed 0-3); specific published benchmark figures for tool-result clearing (the mechanism exists; the numbers didn't verify — measure on your own workload).

**Version-volatility warning:** SDK subagent APIs, workflow tooling, compaction (`compact_20260112`), and the memory tool (`memory_20250818`) are dated, versioned, actively-changing surfaces. Anything version-specific in this document should be re-verified against current documentation at build time. All verified evidence describes Anthropic-model-based teams; heterogeneous multi-vendor teams and air-gapped deployments have no verified evidence base — apply §3.3's criteria framework and validate with your own evals.
