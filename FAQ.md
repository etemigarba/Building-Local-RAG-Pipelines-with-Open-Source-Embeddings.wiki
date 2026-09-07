# FAQ

**Do I need permission to use this?**

No. The MIT licence grants it, and the author has said so explicitly in
`LICENSE` because people keep asking. Fork it, change it, rename it, teach it,
sell something built on it. You do not need to write and ask.

**Why is there no LLM?**

Because most document questions are answered better by the original paragraph
than by a paraphrase of it. Retrieval has no hallucination risk, runs in
milliseconds on a CPU, costs nothing per query, and produces evidence rather
than assertions. See [`docs/adding-an-llm.md`](../docs/adding-an-llm.md) if you
decide you want one after all.

**Is this "real" RAG?**

It is stages 1 to 5 of the seven. The two it omits are augmentation and
generation. Whether that counts as RAG is a naming argument; the useful
question is whether your task needs synthesis or location, and most tasks need
location.

**Will it work on a laptop?**

Yes, that is the design target. No GPU. A million chunks at 384 dimensions is
about 1.5 GB of vectors, which is comfortable in 16 GB of RAM.

**Why SQLite for keyword search instead of Elasticsearch?**

Elasticsearch is a server. SQLite is a file that ships inside Python, and its
FTS5 extension provides `bm25()`. For a single-machine, single-user retrieval
system that is the whole feature set required, with no process to run and no
version to pin.

**Can I use it on non-English documents?**

Yes, with `multilingual-e5-small`. Remember its `query: ` and `passage: `
prefixes. The cleaning step is language-agnostic; the tokenizer comes from the
model.

**How big a corpus can it handle?**

See the capacity table in the README. Roughly: a laptop handles a million
chunks comfortably; twenty million wants a server or quantisation.

**Does it need Docker?**

No. Nothing here needs a container, and the test suite deliberately runs
without one.

**Why does `make test` pass without a model installed?**

Because a test suite that needs a 133 MB download is a test suite people skip.
A deterministic hashing encoder provides every structural property the pipeline
depends on, so chunking, storage, fusion, ranking, persistence and the metrics
are all testable. The seven tests that genuinely need weights are marked and
skip cleanly. See [`docs/architecture.md`](../docs/architecture.md).

**The README's evaluation numbers look too good. Are they real?**

They are real measurements, and the README says twice what they are
measurements *of*: the hashing encoder on a 16-chunk corpus, with
document-level gold labels. They demonstrate the pipeline works end to end.
They are not evidence of semantic retrieval quality, and should not be quoted
as such.

**Can I use my own embedding model?**

Yes. Add a `ModelSpec` to the registry in `localrag/config.py`, or implement
the `Encoder` protocol directly if your model is not a sentence-transformer at
all. The protocol is four members.

**Why is the sample corpus about a Nigerian university?**

Because the author teaches at one, and because generic sample data teaches
generic lessons. The documents are original and MIT licensed like everything
else.

**Is it safe to expose the API?**

No, and do not. `serve.py` binds to `127.0.0.1` and has no authentication
because it is not intended to be reachable from another machine. See
`SECURITY.md`.

**How do I cite it?**

`CITATION.cff`, or the BibTeX block in the README. Citation is appreciated and
not required.

**I found a mistake in the lecture slides.**

Three are already recorded in `docs/slide-to-code-map.md`, all found by running
the FAISS API rather than trusting it. Open an issue if you find a fourth.
