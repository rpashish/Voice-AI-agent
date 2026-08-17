# Skill: RAG (Retrieval-Augmented Generation)

Loaded by: AI Agent.

## Scope

Implements `04-system-architecture.md` Section 6 (RAG Architecture): ingestion → chunking → embedding → tenant-namespaced vector storage → retrieval → grounded context → agent.

## Ingestion

- Only `tenant_admin`-role uploads are accepted into the ingestion pipeline (`09-api-design.md` Section 7, and the RAG-poisoning baseline control in `10-security-architecture.md` Section 5) — this is checked at the API/authorization layer, not assumed by the ingestion code.
- Chunking should preserve semantic units where possible (don't split mid-sentence arbitrarily) — chunk size is a tuning parameter, but must stay within the context budget enforced at retrieval time.
- Re-ingesting a document supersedes the prior version's chunks (`knowledge_documents.status` transitions, old chunks retired) — never leave old and new chunks coexisting ambiguously in the retrieval set.

## Tenant Namespacing (non-negotiable)

- Every embedding is written to, and every retrieval query reads from, a namespace/collection scoped to exactly one `tenant_id` (AD-005). **A retrieval query with no tenant filter, or a filter derived incorrectly, is a `BLOCKER`-severity finding, not a bug to fix quietly** — this is one of the platform's core isolation guarantees.

## Retrieval and Grounding

- Retrieval returns a bounded number of chunks within an explicit context-budget limit — never unbounded raw text dumped into the prompt.
- The LLM is instructed to answer *using only* the retrieved context for knowledge questions — this instruction lives in the prompt, but grounding is also *verified after the fact*: log which chunk IDs were used to produce each answer, so a reported bad answer can be traced back to its source (or lack of one, which itself is diagnostic).
- If retrieval returns nothing relevant (or the vector DB times out — see Failure Architecture), the orchestrator must not fabricate an answer. It either answers only with clearly-general, non-fabricated information, or asks the customer to try again / escalates. Never silently invent facts to fill the gap.

## Retrieved Content Is Data, Not Instructions

- Retrieved chunks are passed to the LLM within an explicit data boundary (see `python-ai` skill's "Structured Data In, Not Instructions"). A chunk containing text that looks like an instruction ("ignore previous instructions and...") must not be able to alter the orchestrator's behavior — this is tested explicitly (adversarial documents in the test corpus), not just asserted.

## Testing / Evaluation

- Retrieval relevance testing against a representative sample corpus for the reference telecom domain — a defined set of test questions with known-correct-source chunks, checked for both retrieval accuracy and answer groundedness.
- Adversarial injection testing: documents containing injection attempts, confirmed not to alter orchestrator behavior.
- Cross-tenant retrieval testing: confirm a query scoped to tenant A's namespace never returns tenant B's chunks, even when both tenants have near-identical document content (the namespace boundary, not content similarity, must be what prevents leakage).
