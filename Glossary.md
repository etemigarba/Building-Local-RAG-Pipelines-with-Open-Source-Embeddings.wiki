# Glossary

Every term this repository uses, defined once.

**Approximate nearest neighbour (ANN)** — search that trades exactness for
speed by examining a fraction of the vectors. HNSW is the ANN method used here.

**Bi-encoder** — a model that embeds query and passage separately, so passage
vectors can be computed once in advance. Fast enough to search a million
chunks. Contrast with cross-encoder.

**BM25** — a keyword ranking function weighing term frequency against document
length. Provided by SQLite FTS5 as `bm25()`, which returns lower-is-better
scores.

**Chunk** — a passage of a document small enough to embed as one vector.
Default 256 tokens with 50 tokens of overlap.

**Chunk store** — the SQLite database holding chunk text, metadata, the FTS5
keyword index and the manifest. The vector index holds none of this.

**Content hash** — SHA-256 of the model name and the chunk text, used to skip
re-embedding chunks that have not changed.

**Cosine similarity** — the cosine of the angle between two vectors. Runs 1
down to −1, higher is better. For unit vectors it equals the dot product.

**Cross-encoder** — a model that reads query and passage together and scores
the pair. More accurate than a bi-encoder and far slower, so it is used only to
rerank a shortlist. Its outputs are raw logits, not probabilities.

**Dense retrieval** — search by embedding similarity. Contrast with lexical
retrieval.

**Distance** — lower-is-better. Cosine distance is `1 − cosine similarity`.
Chroma and sqlite-vec return distance; FAISS `IndexFlatIP` returns similarity.

**efConstruction** — HNSW build-time thoroughness. Raises graph quality, costs
build time, fixed once the index exists.

**efSearch** — HNSW query-time thoroughness. Raises recall, costs latency, and
is the only HNSW parameter changeable after building.

**Embedding** — a vector positioning a passage in a space where distance
corresponds to difference in meaning. No individual dimension has a meaning.

**FTS5** — SQLite's full-text search extension, shipped inside Python's
standard library. Provides the BM25 keyword arm with no dependency.

**Gold set** — labelled queries with their correct answers, used to measure
retrieval quality. `tests/gold.jsonl`.

**Hashing encoder** — the deterministic standard-library encoder in this
repository. Hashes character 3-grams into a fixed space. No semantics; used so
the test suite runs without model weights.

**Hit** — one search result: chunk id, score, text, source and page.

**HNSW** — hierarchical navigable small world. A layered graph index giving
approximate nearest neighbour search.

**Hybrid search** — combining dense and lexical retrieval, here with RRF.

**IndexFlatIP** — FAISS exact index using inner product. For unit vectors,
inner product is cosine similarity.

**IndexIDMap2** — FAISS wrapper letting you attach your own integer ids.
Required for HNSW, which rejects `add_with_ids` on its own.

**Lexical retrieval** — keyword search. Finds rare exact tokens, misses
paraphrases.

**Manifest** — the table recording which model, dimension, chunk size and
overlap built an index. Verified on every open.

**max_seq_length** — the model's token ceiling. Text beyond it is discarded
silently.

**MRR** — mean reciprocal rank. The average of `1 / position of the first
correct hit`. Measures how near the top.

**nDCG** — normalised discounted cumulative gain. Position-weighted retrieval
quality across the whole result list.

**Normalisation** — scaling vectors to length 1, so cosine similarity becomes
a plain dot product.

**Offset mapping** — the character start and end of each token in the source
string. Lets the chunker slice the original text rather than decoding tokens.

**Overlap** — tokens shared between neighbouring chunks, so an idea split
across a boundary survives in at least one chunk whole.

**Prefix** — a marker some models require on queries or passages. Omitting it
costs recall silently. See [Choosing a Model](Choosing-a-Model).

**Recall@k** — the share of relevant items appearing in the top k. Measures
whether you found it at all.

**Reranking** — reordering a retrieved shortlist with a more accurate and
slower model. Cannot improve recall, only position.

**RRF (reciprocal rank fusion)** — combining ranked lists by
`Σ 1 / (k + rank)`, using positions rather than scores so incompatible scales
do not matter. `k = 60`.

**Score floor** — the cosine similarity below which the honest answer is that
nothing matched. Default 0.40. Does not apply to fused RRF scores.

**Semantic search** — retrieval by meaning rather than by shared words.

**Token** — a word piece as counted by the model's tokenizer. Not a word and
not a character; roughly 190 English words fit in 256 tokens.

**Vector store** — the index holding vectors and integer ids. Holds no text.
