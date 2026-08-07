# Memory

Memory is a bounded projection of durable completed history.

## Index

After a Run completes or merges, Zinc indexes its request and final Zinc response. Each eligible Slice is indexed in `store`:

- an FTS5 entry;
- a 1024-dimensional `sqlite-vec` embedding from the configured `Qwen3-Embedding-0.6B` model served via `llama-server`.

Vector rows carry actor and Slice snapshot metadata. Those boundaries are applied inside KNN search, before the nearest-neighbor limit.

## Retrieval

Hop zero uses the complete active Run as its frontier. After a nonterminal provider response or tool result, Zinc reruns retrieval from the updated Run, so generated source and exact errors can retrieve relevant history.

Semantic, lexical, and recency signals contribute weighted reciprocal rank by distinct Slice. Repeated matching passages from one Slice cannot consume distinct-Slice rank positions. The strongest matched passage represents that Slice for an optional later hop.

Candidates from KNN search and recency queues are reranked using the configured `Qwen3-Reranker-0.6B` model through `/v1/rerank`.

Final candidates are ordered by score, encoded size, and recency. Zinc greedily retains whole Slices only while the complete provider request fits `context_bytes`, then restores chronological order.

`store_bytes` bounds the total historical Store JSON scanned backward from the tail; `context_bytes` bounds the total retrieved-memory JSON placed in a Run.
