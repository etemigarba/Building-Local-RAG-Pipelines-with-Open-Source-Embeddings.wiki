# Local RAG wiki

Offline semantic search over your own documents. No LLM, no API keys, no
network. MIT licensed, and no permission is required to use, change or teach
from any of it.

## Start where you are

**Absolute beginner** — you have written Python but not touched search or
machine learning.

1. [Getting Started](Getting-Started) — clone, install, first query in five minutes
2. [Concepts](Concepts) — what an embedding is, why cosine measures meaning
3. [Glossary](Glossary) — every term used in this repository, defined once

**Intermediate** — you have the pipeline running and want it to work well.

1. [Choosing a Model](Choosing-a-Model) — dimension, token budget, prefixes
2. [Choosing a Vector Store](Choosing-a-Vector-Store) — NumPy, FAISS, sqlite-vec, Chroma
3. [Hybrid Search and Fusion](Hybrid-Search-and-Fusion) — why one arm is never enough
4. [Evaluation](Evaluation) — the three numbers and how to earn them

**Advanced** — you are tuning, scaling or teaching from it.

1. [Troubleshooting](Troubleshooting) — the seven gotchas as symptom, cause, fix
2. [`docs/architecture.md`](../docs/architecture.md) — the Encoder protocol and why it exists
3. [`docs/slide-to-code-map.md`](../docs/slide-to-code-map.md) — every deviation from the lecture deck, declared
4. [`docs/coursework.md`](../docs/coursework.md) — the assessed brief, 20/20/20/40

## The one-paragraph summary

The classic RAG pipeline has seven stages. This repository implements the first
five and stops. What remains is a search engine that returns ranked passages
from your documents, verbatim, with the file and page attached. It runs on a
laptop CPU in milliseconds, costs nothing per query, cannot hallucinate, and
never opens a socket.

## Frequently reached pages

- Something is not working → [Troubleshooting](Troubleshooting)
- My results are mediocre and I do not know why → [Troubleshooting](Troubleshooting), gotcha 4
- Which model should I use → [Choosing a Model](Choosing-a-Model)
- How do I know if it is any good → [Evaluation](Evaluation)
- I want to add an LLM after all → [`docs/adding-an-llm.md`](../docs/adding-an-llm.md)
- What does that word mean → [Glossary](Glossary)
