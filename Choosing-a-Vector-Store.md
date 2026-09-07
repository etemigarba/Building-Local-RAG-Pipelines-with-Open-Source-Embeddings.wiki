# Choosing a vector store

All the options here run in-process. No server, no Docker, no network listener.

## The four options

| Backend | Persists as | Exact? | Deletes? | Scales to | Installed by |
|---|---|---|---|---|---|
| `numpy` | `vectors.npy` | yes | yes | ~50k chunks | nothing, it is the core dep |
| `flat` | `index.faiss` | yes | yes | 10M+ chunks | `.[faiss]` |
| `hnsw` | `index.faiss` | **no** | **no** | 10M+ chunks | `.[faiss]` |
| `sqlite-vec` | one `.sqlite3` | yes | yes | ~1M chunks | `.[sqlitevec]` |

Select with `--store`:

```bash
localrag index corpus/ --store flat
```

## One interface, four implementations

```python
class BaseStore(ABC):
    def add(self, chunk_ids: list[str], vectors: np.ndarray) -> None: ...
    def search(self, vector: np.ndarray, k: int) -> list[tuple[str, float]]: ...
    def remove(self, chunk_ids) -> int: ...
    def save(self, directory: Path) -> None: ...
    def load(self, directory: Path) -> None: ...
```

Writing to an interface is why swapping a backend is a configuration change
rather than a rewrite. If you add a fifth store, this is the contract to meet.

## NumpyStore: keep it forever

Twelve lines, exact by definition, and the ground truth every faster index is
measured against. When an approximate index returns something odd, ask the
exact one what the right answer was. That is precisely what
`tests/test_store.py` does to measure HNSW recall.

It uses `argpartition`, not `sort`: finding the top 5 of a million scores takes
linear time, and only those 5 are then sorted.

## FaissStore flat: the default

`IndexIDMap2(IndexFlatIP(dim))`. Still exact, identical results to NumPy, but a
far better inner loop. No approximation, no tuning, no parameters to get wrong.

Reach past it only when you have measured that exact search is too slow, which
is unlikely below about 500,000 vectors.

**Two things it does that will surprise you.** It pads short result sets with
the id `-1` and a score of `-FLT_MAX` (the lecture slides say `-inf`; measured,
it is not). And it stores no text whatsoever, so the SQLite chunk store is not
optional.

## FaissStore hnsw: past half a million vectors

Approximate. See [Concepts](Concepts) for how the graph works and what `M`,
`efConstruction` and `efSearch` do.

**It cannot delete.** `remove_ids` on a FAISS HNSW index raises, so
`FaissStore.remove` raises `RemovalNotSupportedError` and tells you to rebuild.
This is stronger than the "tombstones" the lecture deck describes; that claim
was tested and found to be wrong.

If your corpus changes often and is large enough to want HNSW, plan a rebuild
schedule rather than incremental deletion. For most corpora a nightly full
rebuild is simpler and safer than incremental correctness.

## SqliteVecStore: one file for everything

Vectors, text and metadata in a single portable database you can copy with
`cp`. Attractive when you need to hand a whole system to someone, and joins
against the chunk table come free.

Two things to watch. It returns **distance**, not similarity; cosine distance
is `1 − similarity` and the store converts on the way out. And it calls
`enable_load_extension(True)` to load the extension, then immediately disables
it again.

## Chroma: documented, not implemented

The lecture deck shows Chroma as an alternative, and this repository does not
implement it. Two reasons: it pulls a large transitive dependency tree, and its
default embedding function fetches a model from the network, which contradicts
the premise of the project.

For reference, the shape is:

```python
import chromadb

client = chromadb.PersistentClient(path="data/chroma")
col = client.get_or_create_collection(
    name="corpus",
    metadata={"hnsw:space": "cosine"},  # set at creation, immutable
)
col.add(ids=[...], embeddings=vecs.tolist(), documents=[...], metadatas=[...])
res = col.query(query_embeddings=[qvec.tolist()], n_results=5)
```

Pass embeddings explicitly. Left to itself, Chroma downloads its own model.
And `hnsw:space` cannot be changed after creation: get it wrong and you delete
the collection and start again.

Adding Chroma behind `BaseStore` is extension exercise 1 in
[`docs/coursework.md`](../docs/coursework.md).

## Choosing

- **Learning, or fewer than 50,000 chunks** → `numpy`. Zero dependencies, exact.
- **Most real corpora** → `flat`. Exact, fast, no tuning.
- **More than 500,000 chunks and measured latency problems** → `hnsw`, after
  measuring recall against `numpy`.
- **You need one portable file** → `sqlite-vec`.
