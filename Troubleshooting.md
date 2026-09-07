# Troubleshooting

Symptom, cause, fix. The seven numbered gotchas from the lecture deck come
first, then three that are guarded inline, then ordinary operational problems.

The reason these deserve a page of their own is that **every one of them fails
silently**. Nothing errors. Results come back. They are simply wrong, or worse,
slightly worse than they should be, which is undetectable without a baseline.

---

## Gotcha 1 — Hidden model download

**Symptom.** The pipeline works on your laptop and fails on the air-gapped
machine. Or the first run is inexplicably slow.

**Cause.** `SentenceTransformer("BAAI/bge-small-en-v1.5")` treats its argument
as a HuggingFace repository id and downloads it. Your "local" pipeline is a
networked one.

**Fix.** Load from a directory path, and set the offline variables before any
HuggingFace import:

```bash
export HF_HUB_OFFLINE=1 TRANSFORMERS_OFFLINE=1
```

This repository does both. `enforce_offline()` runs at import time in
`localrag/embedder.py`, and `SentenceTransformerEncoder` raises
`ModelNotAvailableError` rather than accepting a model id.

**Test it.** `make verify-offline`, or disable your network adapter and run the
indexer end to end.

---

## Gotcha 2 — PDFs with no text layer

**Symptom.** A document is in the corpus, the index run succeeded, and nothing
from that document is ever retrieved.

**Cause.** The page is a scan. `extract_text()` returns an empty string. There
is no error, because from `pypdf`'s point of view nothing went wrong.

**Fix.** Every index run reports it:

```
WARNING 12 pages have no text layer: scan.pdf#p1, scan.pdf#p2, ...
```

Route those files through OCR, or exclude them and tell your users. Two-column
layouts are the related problem: text extracts as interleaved lines that read
as nonsense, and no warning fires because the page is not empty.

---

## Gotcha 3 — Silent truncation

**Symptom.** An entire section of a long document is invisible to search.

**Cause.** The chunk exceeded `max_seq_length` and the tail was dropped. No
warning, no exception, no log line. `all-MiniLM-L6-v2` reads **256** tokens,
which is half of everything else and roughly 190 English words.

**Fix.** `assert_chunks_fit` runs on every indexing pass and raises
`ChunkTooLongError` naming the offending chunk. Set the chunk size to about 90%
of the model's limit; special tokens count toward it too.

---

## Gotcha 4 — Missing query or passage prefix

**Symptom.** None. That is what makes this the most expensive item on the page.
Everything runs, results come back ranked, nothing errors. Recall@10 just sits
ten to fifteen points lower than it should.

**Cause.** `bge`, `e5` and `nomic` were trained with markers distinguishing a
query from a passage. See [Choosing a Model](Choosing-a-Model) for the table.

**Fix.** Prefixes live in the `ModelSpec` beside the dimension, so they cannot
drift from the model they belong to. If you add a model, check its model card
rather than guessing.

**Detect it.** Only with a gold set. This is the argument for
[Evaluation](Evaluation) in one line.

---

## Gotcha 5 — The index stores no text

**Symptom.** You have `index.faiss` but no way to display a result.

**Cause.** FAISS holds vectors and integers. That is all.

**Fix.** The SQLite chunk store is not optional in this repository, and
`save()` writes the id list alongside the index so the chain from vector to
integer to `chunk_id` to text cannot break. Back up `data/chunks.sqlite3` with
the same care as the index.

---

## Gotcha 6 — Approximate recall

**Symptom.** A document you know exists does not appear, intermittently.

**Cause.** HNSW at `efSearch=64` misses roughly one hit in twenty-five.

**Fix.** Decide whether that is acceptable. For document search it is usually
invisible. For compliance or legal discovery it may not be, in which case use
`--store flat` and accept the slower query.

**Measure it, do not assume it.** `tests/test_store.py` compares HNSW against
`NumpyStore`, which is exact. Raise `efSearch` if you need more recall; it is
the only one of the three HNSW parameters you can change after building.

---

## Gotcha 7 — Model swap

**Symptom.** Search returns confident nonsense. Every result is wrong, but
plausibly formatted.

**Cause.** The index was built by one model and queried with another.
`bge-small-en-v1.5` and `all-MiniLM-L6-v2` are **both 384-dimensional**, so
nothing raises. The vectors are simply in a different space.

**Fix.** `verify_manifest` compares the model name, dimension, chunk size and
overlap on every open and raises `IndexModelMismatchError`:

```
Index was built with model=bge-small-en-v1.5 dim=384 chunk_size=256 overlap=50,
but you loaded model=all-MiniLM-L6-v2 ... Rebuild with: localrag index corpus/ --rebuild
```

There is no incremental path after a model change. Rebuild.

---

## Three more, guarded inline

**FAISS pads with `-1`.** Asking for `k=5` from an index holding 2 vectors
returns three phantom ids of `-1` with a score of `-FLT_MAX`. The lecture deck
says `-inf`; measured against FAISS 1.15 it is not, so a filter testing for
`-inf` never fires. Filter on the id.

**Distance read as a score.** Chroma and sqlite-vec return *distance*, which is
lower-is-better. Sorting it descending puts your worst result first, and
nothing complains. Cosine distance is `1 − similarity`.

**SQL reorders your results.** A `WHERE chunk_id IN (...)` clause returns rows
in whatever order SQLite finds cheapest. Build a dictionary and re-emit in the
index's order, or your best match appears somewhere in the middle.

---

## Ordinary problems

| Error | Cause | Fix |
|---|---|---|
| `ModelNotAvailableError` | no weights on disk | `make fetch-model`, or `--allow-fallback` |
| `IndexNotBuiltError` | searching before indexing | `make index` |
| `IndexModelMismatchError` | model or chunk size changed | `make index` |
| `BackendNotAvailableError` | FAISS or sqlite-vec missing | install the extra, or `--store numpy` |
| `EmptyCorpusError` | wrong path, or unsupported extensions | check both |
| `RemovalNotSupportedError` | deleting from an HNSW index | rebuild; HNSW cannot delete |
| `ChunkTooLongError` | chunk size above the model limit | lower `--chunk-size` |
| `DimensionMismatchError` | encoder and store disagree | rebuild the index |

## Results are poor and nothing errors

Work through this in order.

1. **Do you have a gold set?** If not, build one first. You cannot debug
   quality you are not measuring.
2. **Are you using the fallback encoder?** It prints a warning on every run.
   It has no semantics.
3. **Is the prefix right for your model family?** Gotcha 4.
4. **Are chunks the right size?** Try 128 and 512 and measure both.
5. **Have you enabled `--hybrid`?** It is usually the largest single gain.
6. **Are any documents missing a text layer?** Check the index run's warning.
7. **Is `efSearch` too low?** Only if you are on HNSW.

## Getting help

Open an issue using the bug template. Include the exact command, the full
error, and whether `make test` passes on a clean clone. That last one separates
an environment problem from a code problem in a single line.
