> **Lodestar.Extensions.VectorData 0.1.0.** This page is frozen at that release. Read [the current documentation](ExtensionsVectorData) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home) › [Vector store](ExtensionsVectorData-0.1.0-store)

# LodestarVectorStoreCollection

One collection: records in a dictionary, a vector index and a BM25 index derived from them.

<!-- docs-declaration -->

```csharp
public sealed class LodestarVectorStoreCollection<TKey, TRecord> : VectorStoreCollection<TKey, TRecord>, IKeywordHybridSearchable<TRecord> where TKey : notnull where TRecord : class
```

**Constructor** — `LodestarVectorStoreCollection(string name, LodestarVectorStoreOptions options = null, VectorStoreCollectionDefinition definition = null)`.
`name` is what `Name` reports. `options` configures the keyword half and the fusion; `null` takes the
defaults. `definition` is an explicit schema; `null` reads `TRecord`'s `VectorStoreKey`,
`VectorStoreVector` and `VectorStoreData` attributes. It throws `ArgumentNullException` when `name`
is null; `ArgumentException` when the schema has no key property, a key property whose type is not
`TKey` (or its nullable), no vector property, a vector property that does not hold
`ReadOnlyMemory<float>`, a full-text indexed property that is not a `string`, or a definition naming
a property `TRecord` lacks; and `NotSupportedException` when the vector property declares a `DistanceFunction` other than
`CosineSimilarity`. A collection constructed directly belongs to no
store; one from [`LodestarVectorStore.GetCollection`](ExtensionsVectorData-0.1.0-lodestarvectorstore-getcollection) is the
same type, held by name.

**Properties** — `Name` is the name the collection was constructed with.

**Example** — a collection on its own, written, searched, and read back.

```csharp
using Lodestar.Extensions.VectorData;
using Microsoft.Extensions.VectorData;

static async Task<string> RoundTripAsync()
{
    using var notes = new LodestarVectorStoreCollection<string, Note>("notes");
    await notes.UpsertAsync([
        new Note { Id = "a", Text = "the cat sat on the mat", Embedding = new float[] { 1f, 0f, 0f } },
        new Note { Id = "b", Text = "the dog ran in the park", Embedding = new float[] { 0f, 1f, 0f } },
    ]);

    List<VectorSearchResult<Note>> nearest = await notes
        .SearchAsync(new float[] { 0.2f, 0.9f, 0f }, 1)
        .ToListAsync();
    Note byKey = await notes.GetAsync("a");

    return $"{notes.Name}: {nearest[0].Record.Id}, {byKey.Text}";
}

string seen = RoundTripAsync().GetAwaiter().GetResult();  // => notes: b, the cat sat on the mat
```

**Remarks** — **the records are the state, and the indexes are caches.** A write changes the
dictionary and marks the caches stale; the next search rebuilds an `EmbeddingIndex` over every
vector, a `CountVectorizer` vocabulary and `Bm25Index` over every full-text value, and the table that
maps an index position back to a key. A batch of writes therefore costs one rebuild, and an upserted
record's previous vector is gone rather than filtered out of results.

That is the trade to know before choosing this collection. **A search after a write is `O(n)` in the
records held**, before any scoring — which is right for a collection written in batches and searched
many times, and wrong for one that interleaves single writes with searches at scale. Reads by key
never rebuild.

**Scores are cosine similarities.** The vector index normalizes each vector and the query, so a
vector's length never moves its rank — see [`EmbeddingIndex`](Embeddings-embeddingindex).
A vector property that declares any other `DistanceFunction` — Euclidean, dot product, a distance of
any kind — is **refused at construction** rather than answered with cosine: a caller who declared a
distance would read a similarity as the wrong measure, and would also set `ScoreThreshold` in the
wrong direction, since a distance keeps what lies below it. Declaring `CosineSimilarity`, or nothing,
is accepted. `IndexKind` is not read: every search here is exact, which any index kind approximates.

**The collection hands back the records it holds, not copies.** Changing a record returned by
[`LodestarVectorStoreCollection.GetAsync`](ExtensionsVectorData-0.1.0-lodestarvectorstorecollection-getasync) or a search
changes the stored one without marking the caches stale, so its old vector and text keep scoring
until the next write. Upsert the changed record to have it indexed.

**Every asynchronous member completes synchronously.** The work is done in memory before the task or
the first element comes back, and nothing pretends otherwise with a `Task.Yield`. Because an
enumerating member's results are complete before the first is yielded, a write made while a caller
enumerates them changes nothing already answered, and never throws out of the enumeration. A `Task` returned
here is already completed; an `IAsyncEnumerable` does its work when enumeration begins, which is
also when its arguments are checked.

**Thread safety** — not safe for concurrent writes, or for a search concurrent with a write. An
in-memory collection built for one process is not a database.

**Applies to** — net10.0, netstandard2.0.

**See also** — [`LodestarVectorStore`](ExtensionsVectorData-0.1.0-lodestarvectorstore),
[`LodestarVectorStoreOptions`](ExtensionsVectorData-0.1.0-lodestarvectorstoreoptions), the
[Python equivalence table](equivalence).

## Members

| Member | What it does |
| --- | --- |
| [`LodestarVectorStoreCollection.CollectionExistsAsync`](ExtensionsVectorData-0.1.0-lodestarvectorstorecollection-collectionexistsasync) | Whether the collection has been ensured or written to. |
| [`LodestarVectorStoreCollection.DeleteAsync`](ExtensionsVectorData-0.1.0-lodestarvectorstorecollection-deleteasync) | Removes records by key. |
| [`LodestarVectorStoreCollection.EnsureCollectionDeletedAsync`](ExtensionsVectorData-0.1.0-lodestarvectorstorecollection-ensurecollectiondeletedasync) | Drops every record and marks the collection as not existing. |
| [`LodestarVectorStoreCollection.EnsureCollectionExistsAsync`](ExtensionsVectorData-0.1.0-lodestarvectorstorecollection-ensurecollectionexistsasync) | Marks the collection as existing. |
| [`LodestarVectorStoreCollection.GetAsync`](ExtensionsVectorData-0.1.0-lodestarvectorstorecollection-getasync) | Reads records by key, by keys, or by filter. |
| [`LodestarVectorStoreCollection.GetService`](ExtensionsVectorData-0.1.0-lodestarvectorstorecollection-getservice) | Answers for the collection's metadata. |
| [`LodestarVectorStoreCollection.HybridSearchAsync`](ExtensionsVectorData-0.1.0-lodestarvectorstorecollection-hybridsearchasync) | Fuses the vector ranking with a BM25 ranking over keywords. |
| [`LodestarVectorStoreCollection.SearchAsync`](ExtensionsVectorData-0.1.0-lodestarvectorstorecollection-searchasync) | The records nearest a query vector, exactly, with or without a filter. |
| [`LodestarVectorStoreCollection.UpsertAsync`](ExtensionsVectorData-0.1.0-lodestarvectorstorecollection-upsertasync) | Inserts records, or replaces them by key. |
