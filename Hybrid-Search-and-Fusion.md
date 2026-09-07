# Hybrid search and fusion

## Neither arm is enough alone

**Dense search misses rare exact tokens.** Product codes, statute numbers,
surnames, form references like `EXM-07`, error strings, `CSC 508`. An embedding
model has seen these few times or never, so it has no useful position for them
in the space.

**Keyword search misses every paraphrase.** "fee waiver" will not retrieve
"tuition exemption" no matter how the query is spelled, because they share no
tokens.

These failure modes are complementary, which is why combining the two arms
works so reliably. It is usually the largest single improvement available after
you have chosen a sensible model.

## The lexical arm is free

SQLite ships inside Python, FTS5 ships inside SQLite, and FTS5 provides
`bm25()`. No package to install, no second index process, no version to pin.

```sql
CREATE VIRTUAL TABLE chunks_fts
    USING fts5(text, content='chunks', content_rowid='rowid');
INSERT INTO chunks_fts(chunks_fts) VALUES('rebuild');
```

Two details matter in the query:

```sql
SELECT c.chunk_id, bm25(chunks_fts) AS rank
FROM chunks_fts JOIN chunks c ON c.rowid = chunks_fts.rowid
WHERE chunks_fts MATCH ? ORDER BY rank LIMIT ?
```

`bm25()` is **lower-is-better**, so `ChunkStore.lexical_search` negates it on
the way out to match the higher-is-better convention used everywhere else.

And a raw user query cannot go straight into `MATCH`, because FTS5 has its own
operator syntax and a question mark or a quote will produce a syntax error.
The query is reduced to word characters, each term is quoted, and the terms are
joined with `OR` so the arm behaves as a recall arm rather than requiring every
term.

## Reciprocal rank fusion

The problem with combining the two arms is that their scores are incompatible.
Cosine runs 0 to 1. BM25 is unbounded and depends on corpus statistics.
Normalising one against the other needs constants that break the moment your
corpus changes.

RRF sidesteps this by ignoring scores entirely and using only positions:

```
score(d) = Σ over lists of  1 / (k + rank(d))
```

with ranks starting at 1 and `k = 60`.

```python
def rrf(*ranked_lists, k=60, top=10):
    scores = {}
    for ranked in ranked_lists:
        for rank, (chunk_id, _score) in enumerate(ranked, start=1):
            scores[chunk_id] = scores.get(chunk_id, 0.0) + 1.0 / (k + rank)
    return sorted(scores.items(), key=lambda kv: -kv[1])[:top]
```

Ranks need no calibration, so the same constant works on any corpus in any
domain.

### Worked example, k = 60

| Chunk | Dense rank | BM25 rank | RRF score | Fused |
|---|---|---|---|---|
| `c-104` | 1 | not found | 1/61 = 0.0164 | 2nd |
| `c-231` | 3 | 2 | 1/63 + 1/62 = 0.0320 | **1st** |
| `c-087` | not found | 1 | 1/61 = 0.0164 | 3rd |

The chunk both arms agree on wins, even though neither ranked it first. That is
the behaviour you want: agreement across independent methods is evidence.

Ties break toward whichever list you pass first, because dictionary insertion
order is preserved and Python's sort is stable.

## Retrieve wide, rerank narrow

```python
dense = store.search(qvec, candidates)  # 50
sparse = chunks.lexical_search(query, candidates)  # 50
fused = rrf(dense, sparse, top=candidates)
hits = reranker.rerank(query, hydrate(fused), top=5)
```

Widening the candidate pool is nearly free and helps recall. The expensive
stage is reranking, which runs only on the shortlist.

## Reranking is still not a language model

A **bi-encoder** embeds query and passage separately, so passage vectors can be
precomputed and the index searched in milliseconds. A **cross-encoder** reads
the pair together, which is far more accurate and far too slow to run over a
whole corpus: roughly 30 ms for 50 pairs, which is fine on a shortlist and
impossible on a million chunks.

```python
reranker = CrossEncoder("models/ms-marco-MiniLM-L-6-v2", device="cpu")
scores = reranker.predict([(query, h.text) for h in hits])
```

**Its scores are raw logits.** Not probabilities, not cosines, possibly
negative, and not comparable across queries. Use them to sort. Never display
them and never threshold on them.

**Reranking cannot improve recall.** It only reorders what retrieval already
found. If recall@50 is 0.6, no reranker will get you past 0.6. It moves MRR and
nDCG, which is worth having, but fix recall first.

## Reading the fused score

A fused score is around 0.03 and means nothing on the cosine scale. The CLI
prints `cos=` or `rrf=` precisely so nobody reads 0.03 as three per cent
confidence.

The `SCORE_FLOOR` of 0.40 applies to **cosine similarities only**. Applying it
to a fused score would discard every result.

| Cosine band | Usually means | Do |
|---|---|---|
| 0.80 – 1.00 | near-paraphrase of the query | show first, highlighted |
| 0.60 – 0.80 | same topic, useful context | show it |
| 0.40 – 0.60 | loosely related | show below a divider |
| below 0.40 | the corpus has no answer | say so, rather than showing noise |

Calibrate these on your own corpus. They are typical for `bge-small` on English
prose, not a law of nature.
