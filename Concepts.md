# Concepts

Four ideas carry the whole system. None of them require a machine learning
background.

## 1. An embedding is a position, not a description

An embedding model turns a passage of text into a list of numbers:

```python
>>> v = encoder.encode(["The bursary deadline is 30 June."])[0]
>>> v.shape
(384,)
>>> v[:5]
array([-0.031, 0.075, 0.012, -0.049, 0.088], dtype=float32)
```

**No dimension has a name.** Position 17 is not "formality" or "topic". The
axes are learned and individually meaningless. Only *relative* position carries
information: two passages about the same thing land near each other, and that
is the entire trick.

This is why "fee waiver" and "tuition exemption" retrieve each other despite
sharing no words, and why keyword search cannot do that no matter how the query
is spelled.

## 2. Cosine similarity, and why we normalise once

Cosine similarity measures the angle between two vectors:

```
cosine(a, b) = (a · b) / (|a| × |b|)
```

If every vector already has length 1, both denominators are 1 and the formula
collapses to a plain dot product. So we normalise at indexing time and never
divide again:

```python
>>> np.linalg.norm(vectors, axis=1)[:3]
array([1.0, 1.0, 1.0], dtype=float32)
>>> float(query_vector @ chunk_vectors[0])
0.7913                                    # already a cosine similarity
```

For unit vectors, ranking by inner product, by cosine similarity and by
Euclidean distance all give the same order, because squared L2 equals
`2 − 2·cos`.

**Similarity or distance, read the sign.** Similarity is higher-is-better and
runs 1 down to −1. Distance is lower-is-better and runs 0 upward. FAISS
`IndexFlatIP` returns similarity; Chroma and sqlite-vec return distance.
Sorting a distance descending puts your worst result first, and nothing will
complain.

## 3. Chunking, and why the size matters

Three constraints force you to split documents.

**The model has a ceiling.** `bge-small` reads 512 tokens. Give it a 40-page
report and it embeds the first two paragraphs and discards the rest, silently.

**One vector, one topic.** An embedding is an average of meaning. A whole
chapter averages out to a vague point near the centre of the space, close to
everything and useful for nothing.

**Results must be readable.** A hit should be a paragraph a person can read in
ten seconds.

The working defaults are 256 tokens per chunk with 50 tokens of overlap, about
20%. Overlap exists because ideas fall on seams:

```
chunk 0:  ... "The penalty for late payment is"
chunk 1:  "five per cent of the outstanding balance" ...
```

Without overlap neither chunk answers the question. With 50 tokens of overlap,
the boundary sentence appears in both.

Too much overlap is also a mistake: at 50% you double your storage and
embedding time, and fill the top five results with near-duplicates of one
paragraph.

## 4. Exact and approximate search

Exact search compares the query to every vector. For a million 384-dimensional
vectors that is 384 million multiplications per query, which is genuinely fast
in NumPy and faster still in FAISS.

**HNSW** builds a layered graph where each vector links to its neighbours. A
search enters at a sparse top layer, walks greedily toward the query, then
descends into denser layers to refine. It visits a few hundred vectors rather
than a million.

The cost is that it is approximate. At the default `efSearch` of 64 it misses
roughly one hit in twenty-five. Three parameters control it:

| Parameter | Raises | Costs | Changeable later? |
|---|---|---|---|
| `M` (32) | recall, connectivity | memory, permanently | no |
| `efConstruction` (200) | graph quality | build time, once | no |
| `efSearch` (64) | recall on this query | latency, every query | **yes** |

Only `efSearch` can be tuned after the index is built, and it should be tuned
against measured recall rather than intuition. `tests/test_store.py` measures
HNSW against `NumpyStore`, which is exact and is therefore the ground truth.

Below roughly 500,000 vectors, use `flat`. It is exact, needs no tuning, and is
fast enough.

## Where each idea lives in the code

| Idea | Module |
|---|---|
| Embeddings and normalisation | `localrag/embedder.py` |
| Chunking and overlap | `localrag/chunker.py` |
| Exact and approximate search | `localrag/store.py` |
| Combining retrieval arms | `localrag/search.py` |
