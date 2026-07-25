# 8. Context engineering
<!-- BEGIN GENERATED CONTENTS -->
## Contents

- 8.1 Per-call context layers
- 8.2 Context assembly policy
- 8.3 Context manifest
- 8.4 Tool discovery
- 8.5 Compaction and structured run notes
- 8.6 Shared context policy
- 8.7 Context quality metrics
<!-- END GENERATED CONTENTS -->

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

