# Retrieval

The original request remains the immutable relevance anchor. Historical records always satisfy the same actor and
`id < start`.

## Chronological lane

Zinc visits records newest first, accepts complete encoded records while they fit `max_chronological_window_bytes`,
stops at the first non-fit, and reverses the accepted prefix for chronological presentation. Store traversal stops as
soon as the lane is full.

## Literal grounding

The proposal service uses the same FTS5 `unicode61` tokenization as Store. It orders maximal request literals and
request tokens before Cygnet additions, then emits at most `max_proposal_terms`. Unknown, ambiguous, unusual, named,
recent, and technical values therefore remain useful without Cygnet. The response reports whether this ordered list was
truncated.

Cygnet only adds terms. It never gates raw FTS literals or displaces them with semantic additions.

## Cygnet attention

Request-time Cygnet does not choose a sense. The proposal service reads canonical Cygnet directly and computes a
relation-balanced stationary concept distribution `g` at startup. For language `l`, concept `c`, and normalized form
`f`, let `L_l(c)` be the number of forms for that concept in that language, `V_l` be the language vocabulary, and `Z_l`
be the structural mass of concepts lexicalized in that language. Form probability and attention are computed for
matched request forms:

```text
p_l(f) = (1/Z_l) × sum over c mapped from f of g(c)/L_l(c)
A_l(f) = -log(p_l(f) × V_l)
```

An attention of zero is uniform structural commonness. Positive values are less common and negative values are more
common. Zinc activates a language/form pair when:

```text
A_l(f) >= cygnet_attention_minimum
```

The initial default is zero. Attention filters forms, not senses. Every concept mapped from every activated form is a
seed. If a longest form is rejected, shorter forms in that span remain eligible. All raw literals remain available to
FTS regardless of attention.

## Semantic steps

Every sense concept of an activated form is in the depth-zero frontier. Same-concept lexicalizations are depth zero.
`semantic_steps = 0` emits those lexicalizations without traversing edges. For each depth from one through
`semantic_steps`, Zinc follows every enabled outgoing edge from the complete prior frontier
and emits every target lexicalization in the matched form's language. A visited concept set per activated form/language
terminates cycles.

There is no sense selection, top-k edge selection, branch cap, family quota, or corpus recursion. Domain topic/region
edges contribute to startup structural attention but do not emit vocabulary. `other`, `exemplifies`, and
`is_exemplified_by` are disabled. The pinned Nemotron reranker resolves the intentionally expanded ambiguity against
actual records.

## One-pass grounding, ranking, and packing

Zinc performs exactly:

1. one proposal request using the original request, `semantic_steps`, `cygnet_attention_minimum`, and
   `max_proposal_terms`;
2. one FTS5/BM25 Store query with `LIMIT max_retrieval_candidates`;
3. chronological-lane duplicate removal;
4. one pinned Nemotron rerank against the original request, using the largest candidate prefix whose exact JSON request
   fits `max_rerank_request_bytes`;
5. one complete-record prefix pack that stops at the first non-fit.

Ascending record ID breaks exact reranker score ties. Proposal, candidate, and reranker-prefix bounds are explicit.
Records are never chunked or silently shortened for reranking or context. There are no recursive frontiers, corpus
vectors, recency multipliers, padding, skipping, or silent model-failure replacement.
