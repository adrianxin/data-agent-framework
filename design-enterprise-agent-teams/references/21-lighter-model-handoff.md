# 21. Handoff prompt for a lighter Claude Code session
<!-- BEGIN GENERATED CONTENTS -->
## Contents

- Suggested first prompt to the lighter session
- Suggested second prompt
- Suggested team prompt, only after baseline evidence
<!-- END GENERATED CONTENTS -->

Copy the prompt below into the later session with this skill available. Replace bracketed values. Give the session one phase or vertical slice at a time.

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
system. Activate and follow the `design-enterprise-agent-teams` skill. Read its
SKILL.md completely, then read every reference chapter routed for this
objective before proposing
changes. Treat the repository, user instructions, existing architecture
decisions, and organization policy as authoritative; use the skill references
as the design baseline where they do not conflict.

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
Activate the `design-enterprise-agent-teams` skill and follow its operating
procedure and lighter-model handoff reference.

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
