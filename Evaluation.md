# Evaluation

The short version: `make evaluate`. The long version is
[`docs/evaluation.md`](../docs/evaluation.md), which covers the label format
and its limitations in detail.

## Why this page exists

Without a language model, retrieval quality is the only quality there is. Every
tuning decision in this repository — chunk size, overlap, model, `efSearch`,
whether fusion helps — is answerable only by measurement. Ten minutes building
a gold set will save you a week of adjusting things and squinting at results.

## The three numbers

| Metric | Question it answers | Tune this against it |
|---|---|---|
| recall@k | did we find it at all | chunk size, model, `efSearch` |
| MRR | how near the top | the reranker |
| nDCG@k | quality across the whole list | everything, as a summary |

Report all three. One alone hides the trade you just made.

## A gold set in one afternoon

```json
{"query": "what is the penalty for paying fees late", "relevant": ["bursary-handbook.pdf#p1"]}
{"query": "how do I appeal a grade", "relevant": ["examination-regulations.pdf#p1"]}
```

Take real questions from a help desk log, an FAQ, or twenty minutes of asking
colleagues. Answer them by hand. Commit the file. Run it on every change.

Fifty labelled queries beat zero labelled queries by an enormous margin.
Perfection is not the point and is not achievable anyway.

## Running it

```bash
make evaluate                                             # hybrid
python -m localrag.cli evaluate --gold tests/gold.jsonl    # dense only
python -m localrag.cli evaluate --gold mine.jsonl -k 20    # your own, deeper
```

```
model=hashing-384 mode=hybrid
queries=30  recall@5=0.806  recall@10=1.000  MRR=0.917  nDCG@10=0.872  0.3 ms/query
```

The runner then lists the queries that returned nothing relevant. **Read that
list.** It is more useful than the averages, because it tells you what kind of
question your system cannot answer, which is usually a pattern rather than bad
luck.

## Making a change honestly

Change one thing. Measure. Write both numbers down.

| Change | Expect |
|---|---|
| larger chunks | recall down, snippets less readable, fewer vectors |
| more overlap | recall up slightly, storage and indexing time up |
| bigger model | recall up, indexing slower, query time unchanged |
| adding the BM25 arm | recall up on rare exact terms |
| adding reranking | MRR and nDCG up, recall **unchanged by definition** |
| raising `efSearch` | recall up toward the exact ceiling, latency up |

## About the numbers in the README

They were produced by the hashing encoder, in an environment that could not
download model weights. They show the pipeline, the fusion and the metrics
working end to end on real files. They are **not** a measurement of semantic
retrieval, because a hashing encoder has no semantics.

Run `make fetch-model` and then `make evaluate` to get figures that mean what
you want them to mean.
