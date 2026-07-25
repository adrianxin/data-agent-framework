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

