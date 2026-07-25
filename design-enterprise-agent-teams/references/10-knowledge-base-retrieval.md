# 10. Enterprise knowledge base and retrieval
<!-- BEGIN GENERATED CONTENTS -->
## Contents

- 10.1 Reference data path
- 10.2 Source catalog
- 10.3 Knowledge chunk schema
- 10.4 Chunking and enrichment
- 10.5 Authorization-aware retrieval
- 10.6 Retrieval strategy
- 10.7 Evidence pack
- 10.8 Knowledge freshness, correction, and deletion
- 10.9 RAG evaluation
<!-- END GENERATED CONTENTS -->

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

