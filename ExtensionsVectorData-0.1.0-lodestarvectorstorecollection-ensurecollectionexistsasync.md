> **Lodestar.Extensions.VectorData 0.1.0.** This page is frozen at that release. Read [the current documentation](ExtensionsVectorData) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home) › [Vector store](ExtensionsVectorData-0.1.0-store)

# LodestarVectorStoreCollection.EnsureCollectionExistsAsync

Marks the collection as existing.

<!-- docs-declaration -->

```csharp
public Task EnsureCollectionExistsAsync(CancellationToken cancellationToken = default)
```

**Parameters** — `cancellationToken` is accepted for the abstraction's sake and not observed.

**Returns** — a completed `Task`.

**Example** — an empty collection that exists, and is listed.

```csharp
using Lodestar.Extensions.VectorData;
using Microsoft.Extensions.VectorData;

static async Task<string> EnsureAsync()
{
    using var store = new LodestarVectorStore();
    VectorStoreCollection<string, Note> notes = store.GetCollection<string, Note>("notes");

    await notes.EnsureCollectionExistsAsync();
    await notes.EnsureCollectionExistsAsync();

    List<string> names = await store.ListCollectionNamesAsync().ToListAsync();
    return string.Join(",", names);
}

string listed = EnsureAsync().GetAwaiter().GetResult();  // => notes
```

**Remarks** — calling it on a collection that already exists does nothing, and it never touches the
records: ensuring a collection that holds records keeps every one of them. A consumer written
against the abstraction calls this before its first write, because a server-backed store needs the
table created; here it only sets the flag
[`LodestarVectorStoreCollection.CollectionExistsAsync`](ExtensionsVectorData-0.1.0-lodestarvectorstorecollection-collectionexistsasync)
reads, and an upsert would have set it anyway.

**Applies to** — net10.0, netstandard2.0.

**See also** — [`LodestarVectorStoreCollection.EnsureCollectionDeletedAsync`](ExtensionsVectorData-0.1.0-lodestarvectorstorecollection-ensurecollectiondeletedasync),
[`LodestarVectorStoreCollection`](ExtensionsVectorData-0.1.0-lodestarvectorstorecollection).
