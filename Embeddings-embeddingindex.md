> **Development build.** This page describes `main`, not a released package.
> The latest published Lodestar.Embeddings is **1.0.0** — read [its documentation](Embeddings-1.0.0-embeddings).

[Home](Home) › [Embeddings](Embeddings) › [Vector search](Embeddings-search)

# EmbeddingIndex

An exhaustive cosine-similarity index: add vectors, query for the nearest, save and reload.

<!-- docs-declaration -->

```csharp
public sealed class EmbeddingIndex
```

**Example** — build, query, and read the hit back.

```csharp
using Lodestar.Embeddings.Search;

var index = new EmbeddingIndex(dimension: 2);
index.Add(new float[] { 1f, 0f }, "east");
index.Add(new float[] { 0f, 1f }, "north");

int size = index.Count;  // => 2
SearchResult best = index.Search(new float[] { 3f, 0f }, k: 1)[0];
string label = index.GetId(best.Index)!;  // => east
```

**Remarks** — the constructor is `EmbeddingIndex(int dimension, bool normalize = true)`.
`dimension` is the length every vector must have and must be at least `1`, or the constructor
throws `ArgumentOutOfRangeException`; `normalize` L2-normalizes vectors on insertion and queries
on search, which is what makes a dot product a cosine.
Leave it on unless the vectors are already unit length or you deliberately want a raw dot product.

Three properties describe an index without touching its contents:

| Property | What it is |
| --- | --- |
| `Count` | How many vectors have been added. |
| `Dimension` | The length every vector must have — what the constructor was given. |
| `HasIds` | Whether this index keeps an id list — from an `Add` given an id, or from a list a factory was handed or a file declared, even one holding only nulls. |

Vectors are stored contiguously in one `float[]` that grows by doubling, so an index of *n*
vectors of dimension *d* is one allocation of about *n·d* floats rather than *n* small ones. That
layout is what the SIMD scan in [`VectorMath.Dot`](Embeddings-vectormath-dot) needs.

**Adding is not thread-safe; searching is.** Concurrent [`Search`](Embeddings-embeddingindex-search) calls
are fine on an index nobody is writing to — build it on one thread, then query it from many. There
is no internal lock, because paying for one on every query to protect a phase that is over would
be the wrong trade.

**Applies to** — net10.0, netstandard2.0.

**See also** — [`SearchResult`](Embeddings-searchresult), [`VectorMath`](Embeddings-vectormath),
[the search index](Embeddings-search), [the embeddings guide](Embeddings-embeddings).

## Members

| Member | What it does |
| --- | --- |
| [`EmbeddingIndex.Add`](Embeddings-embeddingindex-add) | Adds one vector, optionally with an id. |
| [`EmbeddingIndex.FromBlock`](Embeddings-embeddingindex-fromblock) | Builds an index from a contiguous block of vectors, in one copy. |
| [`EmbeddingIndex.FromOwnedBlock`](Embeddings-embeddingindex-fromownedblock) | Builds an index that takes the block, without copying it. |
| [`EmbeddingIndex.GetId`](Embeddings-embeddingindex-getid) | The id stored at a position, or `null`. |
| [`EmbeddingIndex.Load`](Embeddings-embeddingindex-load) | Reads a saved index back. |
| [`EmbeddingIndex.LoadAsync`](Embeddings-embeddingindex-loadasync) | Reads a saved index back, asynchronously. |
| [`EmbeddingIndex.Save`](Embeddings-embeddingindex-save) | Writes the index out. |
| [`EmbeddingIndex.SaveAsync`](Embeddings-embeddingindex-saveasync) | Writes the index out, asynchronously. |
| [`EmbeddingIndex.Search`](Embeddings-embeddingindex-search) | The `k` most similar vectors to a query. |
