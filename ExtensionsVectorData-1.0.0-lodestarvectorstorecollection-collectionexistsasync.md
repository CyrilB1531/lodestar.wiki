> **Lodestar.Extensions.VectorData 1.0.0.** This page is frozen at that release. Read [the current documentation](ExtensionsVectorData) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home) › [Vector store](ExtensionsVectorData-1.0.0-store)

# LodestarVectorStoreCollection.CollectionExistsAsync

Whether the collection has been ensured or written to.

<!-- docs-declaration -->

```csharp
public Task<bool> CollectionExistsAsync(CancellationToken cancellationToken = default)
```

**Parameters** — `cancellationToken` is checked on entry: one already cancelled returns a cancelled
task ([#1354](https://github.com/CyrilB1531/lodestar/issues/1354)).

**Returns** — a completed `Task<bool>`: `true` once
[`LodestarVectorStoreCollection.EnsureCollectionExistsAsync`](ExtensionsVectorData-1.0.0-lodestarvectorstorecollection-ensurecollectionexistsasync)
or an upsert has run, and `false` again after
[`LodestarVectorStoreCollection.EnsureCollectionDeletedAsync`](ExtensionsVectorData-1.0.0-lodestarvectorstorecollection-ensurecollectiondeletedasync).

**Example** — an upsert is enough to make a collection exist.

```csharp
using Lodestar.Extensions.VectorData;
using Microsoft.Extensions.VectorData;

static async Task<string> ExistAsync()
{
    using var notes = new LodestarVectorStoreCollection<string, Note>("notes");
    bool constructed = await notes.CollectionExistsAsync();

    await notes.UpsertAsync(new Note { Id = "a", Text = "a note", Embedding = new float[] { 1f, 0f, 0f } });
    bool written = await notes.CollectionExistsAsync();

    return $"{constructed} {written}";
}

string states = ExistAsync().GetAwaiter().GetResult();  // => False True
```

**Remarks** — a server-backed provider answers this by asking the server whether a table or an index
is there. An in-process collection has nothing to ask, so existence is a flag the collection keeps,
set and cleared exactly where the abstraction says a server's would be. That is what lets code
written against the abstraction run unchanged against this store.

Deleting every record does **not** clear it; only deleting the collection does.

**Applies to** — net10.0, netstandard2.0.

**See also** — [`LodestarVectorStore.CollectionExistsAsync`](ExtensionsVectorData-1.0.0-lodestarvectorstore-collectionexistsasync),
[`LodestarVectorStoreCollection`](ExtensionsVectorData-1.0.0-lodestarvectorstorecollection).
