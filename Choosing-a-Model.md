# Choosing a model

Dimension drives memory and speed. Pick the smallest model that clears your
quality bar, and decide before you index, because changing later means
re-embedding everything.

## The registry

Five models are registered in `localrag/config.py`. Each `ModelSpec` carries
its dimension, token budget and prefixes together, so they cannot drift apart.

| Model | Dim | Max tokens | Disk | Use it when |
|---|---|---|---|---|
| `all-MiniLM-L6-v2` | 384 | **256** | 90 MB | fastest baseline; short chunks only |
| `bge-small-en-v1.5` | 384 | 512 | 133 MB | best quality per megabyte. The default. |
| `e5-base-v2` | 768 | 512 | 438 MB | noticeably better recall, twice the memory |
| `bge-large-en-v1.5` | 1024 | 512 | 1.34 GB | quality matters more than latency |
| `multilingual-e5-small` | 384 | 512 | 471 MB | the corpus is not only English |

Note the 256-token ceiling on MiniLM. It is half of everything else, and if you
chunk at 256 tokens with any overlap you will exceed it. `assert_chunks_fit`
will stop you, which is the point.

## Dimension is a memory contract

`chunks × dimensions × 4 bytes`, for float32:

| Chunks | 384d | 768d | 1024d |
|---|---|---|---|
| 50,000 | 73 MB | 146 MB | 195 MB |
| 1,000,000 | 1.47 GB | 2.93 GB | 3.91 GB |
| 20,000,000 | 29 GB | 59 GB | 78 GB |

The cheapest optimisation available to you is choosing 384 dimensions at the
start, before the corpus is embedded.

## Speed

Indicative CPU throughput, eight cores, batch 64, 256-token chunks. Measure on
your own hardware before committing.

| Model | Chunks/second | 50,000 chunks takes |
|---|---|---|
| `all-MiniLM-L6-v2` | ~480 | ~2 minutes |
| `bge-small-en-v1.5` | ~305 | ~3 minutes |
| `e5-base-v2` | ~118 | ~7 minutes |
| `bge-large-en-v1.5` | ~38 | ~22 minutes |

**Indexing time is a one-off. Query time barely differs.** A query is a single
short string: 2 to 15 ms on any of these. Model size dominates the indexing
run, not the search.

## Prefixes are not optional

This is gotcha 4, and it is the most expensive mistake in the list because it
has no symptom other than mediocrity.

| Family | Passage prefix | Query prefix |
|---|---|---|
| `bge-*-en-v1.5` | none | `Represent this sentence for searching relevant passages: ` |
| `e5-*`, `multilingual-e5` | `passage: ` | `query: ` |
| `nomic-embed-text` | `search_document: ` | `search_query: ` |
| `all-MiniLM-L6-v2` | none | none — it is symmetric |

These models were trained with markers distinguishing a question from a
passage. Omit them and everything still runs, results still come back ranked,
nothing errors. Recall@10 just sits ten to fifteen points lower than it should,
and without a baseline you will never know.

In this repository the prefixes live in the `ModelSpec` next to the dimension,
so using the wrong prefix requires editing the registry rather than forgetting
a string at a call site.

## Adding a model that is not registered

```python
# localrag/config.py
MODELS["your-model"] = ModelSpec(
    name="your-model",
    dimension=768,
    max_tokens=512,
    query_prefix="query: ",  # check the model card. Guessing costs recall.
    passage_prefix="passage: ",
)
```

Then add it to `REPOS` in `scripts/fetch_model.py` and fetch it.

An unregistered name still works: `get_model_spec` returns conservative
defaults with no prefixes, and the `note` field says what you gave up. The
dimension is discovered at load time from the weights themselves.

## Deciding

1. Start with `bge-small-en-v1.5`.
2. Build a gold set of 20 to 50 queries. See [Evaluation](Evaluation).
3. Measure recall@10.
4. If it is good enough, stop. You are done, and you have the smallest index.
5. If not, try `e5-base-v2` and measure again. Now you know what the extra
   300 MB and the doubled memory actually bought, in points of recall, on your
   own corpus.

Do not skip step 3. Choosing a bigger model because it sounds better is how
people end up with a 4 GB index that performs no better than a 1.5 GB one.
