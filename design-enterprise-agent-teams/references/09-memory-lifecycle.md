# 9. Memory: generation, curation, update, and deletion
<!-- BEGIN GENERATED CONTENTS -->
## Contents

- 9.1 Memory authority model
- 9.2 Memory lifecycle
- 9.3 Memory record schema
- 9.4 Contradiction handling
- 9.5 Procedural memory is a release artifact
- 9.6 Memory poisoning defenses
- 9.7 Memory evaluation
<!-- END GENERATED CONTENTS -->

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

