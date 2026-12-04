> **Lodestar.Embeddings 1.0.0.** This page is frozen at that release. Read [the current documentation](Embeddings) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home) › [Vector search](Embeddings-1.0.0-search)

# EmbeddingIndex.Search

The `k` most similar vectors to a query, best first.

<!-- docs-declaration -->

```csharp
public IReadOnlyList<SearchResult> Search(ReadOnlySpan<float> query, int k)
```

**Parameters** — `query` is the query embedding and must have length `Dimension`. `k` is how many
hits to return and must be at least `1`.

**Returns** — `IReadOnlyList<SearchResult>`, sorted by score descending. It holds
`min(k, Count)` entries: asking for more than the index contains is **not** an error, it simply
returns everything.

**Exceptions** — `ArgumentException` when `query.Length` differs from `Dimension`, or `query` holds a
`NaN` or an infinity, which would score every item `NaN` and rank them as a tie
([#1434](https://github.com/CyrilB1531/lodestar/issues/1434)).
`ArgumentOutOfRangeException` when `k` is less than `1`.

**Example** — the query is scaled and the score is still a cosine, and `k` past the end is
harmless.

```csharp
using Lodestar.Embeddings.Search;

var index = new EmbeddingIndex(dimension: 2);
index.Add(new float[] { 1f, 0f });
index.Add(new float[] { 0f, 1f });

IReadOnlyList<SearchResult> hits = index.Search(new float[] { 5f, 0f }, k: 10);
int returned = hits.Count;  // => 2
float top = hits[0].Score;  // => 1
float second = hits[1].Score;  // => 0
```

**Remarks** — the query is normalized on a normalizing index, so its length never affects the
ranking. `(5, 0)` and `(1, 0)` are the same query.

**Ties break on position, ascending.** Two vectors with an identical score come back in insertion
order, which makes the result reproducible across runs rather than dependent on the sort. That
matters more than it sounds: duplicate documents in a corpus produce exact ties routinely.

Every stored vector is scored on every call — that is what exhaustive means, and it is why the
result is exact with no recall parameter to tune. The cost is the scoring, linear in
`Count × Dimension` with a small constant from [`VectorMath.Dot`](Embeddings-1.0.0-vectormath-dot), plus the
selection: `O(Count log k)` through a bounded heap while `k` is at most half of `Count`, and a full
`O(Count log Count)` sort past that.

Concurrent calls are safe on an index nobody is adding to. Adding while searching is not.

The hits carry positions, not documents — [`GetId`](Embeddings-1.0.0-embeddingindex-getid) is the step from one
to the other, and [`SearchResult`](Embeddings-1.0.0-searchresult) explains why it is a separate step.

**Applies to** — net10.0, netstandard2.0.

**See also** — [`EmbeddingIndex.Add`](Embeddings-1.0.0-embeddingindex-add), [`SearchResult`](Embeddings-1.0.0-searchresult),
[`EmbeddingIndex`](Embeddings-1.0.0-embeddingindex).
