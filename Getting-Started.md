# Getting started

## Five minutes, no model download

```bash
git clone https://github.com/etemigarba/local-rag-offline-semantic-search
cd local-rag-offline-semantic-search
python -m venv .venv && source .venv/bin/activate

make install     # core + PDF + FAISS + dev tools. No PyTorch.
make corpus      # generate the sample corpus PDFs
make test        # 113 tests, none of which need a model
```

Now index the sample corpus and search it:

```bash
python -m localrag.cli --allow-fallback index corpus/ --rebuild
python -m localrag.cli --allow-fallback search "penalty for late payment" --hybrid
```

`--allow-fallback` substitutes a deterministic hashing encoder for the real
model. It matches on shared substrings, so exact terms work and paraphrases do
not. It exists so you can see the pipeline work before committing to a
download, and it warns you on every invocation that it is not semantic search.

## Twenty minutes, with real embeddings

```bash
pip install -e ".[embed]"                    # this pulls PyTorch. It is large.
make fetch-model MODEL=bge-small-en-v1.5     # the only networked step, ever
make index
make search Q="how do I appeal a grade"
```

Try that last query both ways. With the hashing encoder it finds nothing useful
because no word of the query appears in the answer. With real embeddings it
finds "Students may contest a mark within twenty one days", which shares no
keywords with the question at all. That difference is the entire reason
embeddings exist.

## Then prove it is offline

```bash
make verify-offline
```

Or, more convincingly, disable your network adapter and run `make index` and
`make search` again. Everything works. See
[`docs/offline-verification.md`](../docs/offline-verification.md).

## Using your own documents

```bash
mkdir -p ~/my-corpus            # put PDFs, .md and .txt files here
make index CORPUS=~/my-corpus
make search Q="whatever you need to find"
```

Supported formats are `.pdf`, `.txt`, `.md`, `.markdown` and `.rst`.
Directories beginning with `.` or `_` are skipped.

Two things to check on a new corpus. First, the index run reports any page with
no text layer; if that list is long, your PDFs are scans and need OCR before
this pipeline can see them. Second, build a small gold set early — twenty
queries is enough to tell you whether the thing works. See
[Evaluation](Evaluation).

## The three commands

```bash
localrag index <corpus> [--rebuild] [--store flat|hnsw|numpy|sqlite-vec]
localrag search "<query>" [-k 5] [--hybrid] [--rerank] [--floor 0.4]
localrag evaluate [--gold tests/gold.jsonl] [--hybrid] [-k 10]
```

`make help` lists every target with a one-line description.

## Common first-run problems

| Symptom | Cause | Fix |
|---|---|---|
| `ModelNotAvailableError` | no weights on disk | `make fetch-model`, or add `--allow-fallback` |
| `IndexNotBuiltError` | searching before indexing | `make index` |
| `IndexModelMismatchError` | model or chunk size changed | `make index` (it passes `--rebuild`) |
| `BackendNotAvailableError` | FAISS not installed | `pip install -e ".[faiss]"` or `--store numpy` |
| `EmptyCorpusError` | no readable files | check the path and the file extensions |
| PDF import error | pypdf not installed | `pip install -e ".[pdf]"` |

Everything else is in [Troubleshooting](Troubleshooting).
