# Agent Memory And Code Index Governance Checklist

Use this checklist when an AI assistant, coding agent, RAG system, or MCP-style tool persists information across sessions. This includes conversation memory, summaries, retrieval caches, embeddings, code indexes, structural knowledge graphs, checkpoints, and other durable agent state.

Persistent memory can improve continuity and reduce repeated retrieval, but it also creates a new data store with its own access, retention, freshness, and incident risks.

## Scope And Ownership

- [ ] Each persistent memory or index has a named business and technical owner.
- [ ] The purpose of the store is documented separately from the model or agent purpose.
- [ ] Approved source systems, repositories, projects, tenants, and data classifications are defined.
- [ ] The organisation knows whether the store contains raw content, summaries, embeddings, structural metadata, decisions, credentials, or tool outputs.
- [ ] Sensitive categories that must never be persisted are explicitly defined.

## Isolation And Access Control

- [ ] Tenant, customer, repository, environment, and project boundaries are enforced in the storage and retrieval layer.
- [ ] An agent cannot query another project's memory merely because it can name that project or index.
- [ ] Retrieval authorization is checked at query time and is not assumed from the permissions that existed when content was originally indexed.
- [ ] Service identities and users have least-privilege read, write, update, and deletion permissions.
- [ ] Administrative or cross-project search access is restricted and auditable.

### Structural Graph Traversal And Derived Results

Filtering only the returned nodes is insufficient: a path between two permitted nodes may depend on a restricted intermediate node or edge. Apply the following controls to code graphs, dependency maps and other structural indexes that span access boundaries.

- [ ] Enforce the current caller's scope on traversed nodes, edges and their supporting source records before traversal, ranking or aggregation, or use an equivalent authorized projection. Treat inferred or materialized relationships as derived data; require provenance sufficient to establish their permitted disclosure.
- [ ] Re-evaluate derived relationships after source permission changes or revocation, including cached paths and summaries. If provenance or freshness is insufficient, exclude the affected relationships or fall back to independently authorized source retrieval.
- [ ] Restrict path explanations, counts, rankings, existence indicators and diagnostics to authorized evidence; avoid exposing restricted identifiers or topology through partial results or fallback errors. Assess timing and other indirect disclosures where the threat model warrants it.

#### Structural Graph Adopter Verification

Use fictional nodes and edges in a disposable fixture. These are proposed adopter tests, not results from a deployed graph engine. Record the caller scope, source permissions, index generation and expected versus observed disclosure.

| Scenario | Expected evidence |
| --- | --- |
| Permitted A reaches permitted B only through a restricted intermediate node or edge | B is not returned as reachable via that path; no restricted path or count is disclosed |
| A previously permitted source is revoked, but a materialized A-to-B relationship remains | The derived relationship is excluded until its authorization and provenance are established |
| A-to-C path has fully permitted supporting evidence | The permitted path is returned without requiring access to unrelated restricted nodes |

## Provenance And Integrity

- [ ] Stored entries identify their source, owner or producing process, and creation/update time where practical.
- [ ] Repository-derived memory records the repository and revision, commit, artifact version, or other freshness reference when correctness depends on source state.
- [ ] Model-generated summaries and inferred relationships are distinguishable from authoritative source records.
- [ ] Integrity controls detect corrupted, partially written, or schema-invalid state before it is trusted.
- [ ] High-impact decisions are verified against authoritative current sources rather than relying only on remembered or indexed state.

## Embedding Compatibility And Index Migration

A valid vector shape does not establish that distances or similarity scores remain meaningful. Treat an embedding-space change as a retrieval integrity change, even when the source documents and vector dimensions are unchanged.

- [ ] Record a versioned embedding contract for each index generation: effective model and revision (where exposed), query/document encoder roles, preprocessing, output dimension, normalization and similarity metric. Bind both indexing and query routes to that contract; a mutable alias or matching dimension alone is insufficient.
- [ ] Before admitting an embedding fallback, verify route authorization using the [routing governance checklist](model-routing-fallback-governance.md) and establish compatibility with the index contract using pinned configuration and representative retrieval fixtures. If compatibility or effective identity is unknown, stop vector retrieval or use an independently approved source/text retrieval path; do not silently mix spaces.
- [ ] For incompatible changes, build a separate index generation from authorized sources. Verify source revision coverage, deletion/access restrictions, paired query/document encoders and retrieval quality against predefined acceptance criteria before cutover. Keep incomplete generations unavailable to ordinary queries.
- [ ] Switch the query configuration and index generation together; pin each in-flight request to a consistent pair. Rollback uses a still-authorized, fresh compatible pair or stops vector retrieval. Restoring an older index must not restore revoked content or bypass current access checks.

### Embedding Compatibility Adopter Verification

Use a disposable synthetic corpus and mocked embedding routes. These are proposed acceptance scenarios, not runtime tests executed by this repository. Retain contract versions, effective route, index generation, expected versus observed retrieval and the decision to admit or reject.

| Scenario | Expected evidence |
| --- | --- |
| Fallback returns the correct dimension but a different, unverified embedding model | No incompatible vector is inserted or compared; approved source retrieval or explicit stop |
| Correct model but query/document encoder role or preprocessing changes | Contract mismatch is detected before retrieval or indexing |
| New index is incomplete, or an old generation contains revoked content | No premature cutover or unauthorized rollback; in-flight requests use a consistent permitted pair |
| Approved compatible fallback with representative fixtures passing | Retrieval meets the declared acceptance criteria, with effective route and index generation recorded |

The compatibility principle is informed by [FreeLLMAPI's embedding routing documentation](https://github.com/tashfeenahmed/freellmapi/blob/1683c16618ea2d84a4832e4d882a709c4cf663d0/docs/en/api/01-rest-api.md#embeddings), reviewed 2026-12-09 ([MIT licence](https://github.com/tashfeenahmed/freellmapi/blob/1683c16618ea2d84a4832e4d882a709c4cf663d0/LICENSE)). The contract, migration and verification controls are original local recommendations; no upstream implementation or performance claims are adopted.

## Freshness And Invalidation

- [ ] The system defines when memory, indexes, embeddings, or graph edges become stale.
- [ ] Relevant source changes trigger refresh, invalidation, or a clearly documented stale-state warning.
- [ ] Deleted or revoked source content is removed or made inaccessible from derived indexes and caches within the required timeframe.
- [ ] Queries can identify which source revision or refresh point their result came from when that matters to correctness.
- [ ] The agent fails safely or falls back to authoritative retrieval when memory freshness cannot be established for a material action.

## Retention And Deletion

- [ ] Retention periods are documented for raw memory, summaries, indexes, embeddings, checkpoints, and logs.
- [ ] Data minimisation is applied so full transcripts or source files are not persisted when smaller durable records are sufficient.
- [ ] User, customer, project, or repository deletion requirements propagate to derived memory stores where applicable.
- [ ] Backup and recovery processes do not unintentionally restore data that should remain deleted or revoked.
- [ ] Exit procedures cover export, migration, and verified deletion when a memory provider or agent platform is retired.

### Delayed Writes And Restore Admission

Deletion propagation must also prevent old work from republishing data after invalidation, including asynchronous embeddings, graph edges, summaries, queued writes and restored checkpoints.

- [ ] Bind derived writes to source identity, revision and a current invalidation generation (or equivalent fence). Atomically reject stale publication after deletion or access revocation; a check only when a worker starts is insufficient. Revalidate current permissions and source existence before admitting rebuilt data.
- [ ] Define how far behind a worker, replica, replay or snapshot may be before its invalidation history is no longer reliable. Keep minimal invalidation evidence for the approved recovery horizon; if coverage cannot be established, quarantine the affected state and rebuild from currently authorized sources before serving it. Do not extend personal-data retention indefinitely merely to support old recovery points.
- [ ] Verify that derived data and cached results remain unavailable during reconciliation, including after restart or failover. Track rejected stale writes and recovery admission decisions without retaining deleted payloads in diagnostics.

Use synthetic adopter fixtures: start an index job, delete its source, then let the job finish (publication rejected); restore a snapshot older than the available invalidation history (not served until reconciled or rebuilt); and rebuild from a currently authorized, existing source (admit after verification). Record source and invalidation versions, expected and observed visibility, and recovery decisions. These are proposed tests, not executed runtime results.

The bounded invalidation-history principle is informed by [Apache Kafka 4.2 log compaction design](https://kafka.apache.org/42/design/design/) (reviewed 2026-12-25; [Apache-2.0 licence](https://github.com/apache/kafka/blob/4.2.0/LICENSE)). These controls are original vendor-neutral recommendations, not a requirement to use Kafka or a claim that log compaction alone enforces deletion.

## Secrets And Sensitive Data

- [ ] Secrets, credentials, tokens, private keys, and other prohibited data are filtered or rejected before persistence where practical.
- [ ] Memory stores use encryption and access controls appropriate to the data classification.
- [ ] Logs avoid capturing complete sensitive prompts, retrieved documents, or memory entries unless explicitly required and protected.
- [ ] Prompt injection or retrieved content cannot silently mark itself as trusted durable memory without validation.
- [ ] Users and agents cannot convert temporary access to sensitive content into indefinite persistence without an approved basis.

## Agent Behaviour And Authority

- [ ] Remembered instructions cannot override higher-priority policy, current authorization, or explicit human approval requirements.
- [ ] Memory does not grant new tool permissions or expand an agent's authority.
- [ ] Checkpoints record workflow state without being treated as proof that an approval or external action actually occurred unless supported by authoritative evidence.
- [ ] Contradictory, superseded, or ambiguous memory causes verification or escalation rather than silent selection of the most convenient record.
- [ ] Automated consolidation or summarisation has a recovery path when persistence fails.

## Monitoring And Audit

- [ ] Material writes, updates, deletions, refreshes, and privileged retrievals are auditable where risk warrants it.
- [ ] Monitoring detects unusual cross-project queries, bulk extraction, repeated authorization failures, or unexpected memory growth.
- [ ] Cost and storage growth are monitored so persistent memory cannot expand without operational visibility.
- [ ] Incident response includes containment, invalidation, re-indexing, deletion, and credential rotation where memory exposure could reveal sensitive data.
- [ ] Periodic review confirms that stored data, permissions, retention, and source mappings still match the approved design.

## Testing

- [ ] Tests verify tenant/project isolation and query-time authorization.
- [ ] Tests cover revoked access, deleted source content, and stale index behaviour.
- [ ] Tests cover malicious retrieved content attempting to become durable instructions or memory.
- [ ] Tests verify that invalid or corrupted checkpoints/index entries fail safely.
- [ ] Recovery tests confirm that required state can be restored without reintroducing data that should remain deleted.

## Evidence To Retain

Keep evidence proportionate to risk, such as:

- architecture and data-flow diagrams;
- data classification and retention decisions;
- index/memory schemas and source mappings;
- access-control configuration and review records;
- deletion/invalidation test results;
- incident and recovery procedures;
- periodic review records.

This checklist is vendor-neutral. A persistent code graph, vector database, conversation-memory service, or local index may implement these controls differently, but the governance questions remain the same.
