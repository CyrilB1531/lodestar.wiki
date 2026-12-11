> **Development build.** This page describes `main`, not a released package.
> The latest published Lodestar.Embeddings is **1.0.1** — read [its documentation](Embeddings-1.0.1-embeddings).

[Home](Home) › [Embeddings](Embeddings) › [Vector search](Embeddings-search)

# EmbeddingIndex.LoadAsync

Reads an index back, asynchronously.

<!-- docs-declaration -->

```csharp
public static Task<EmbeddingIndex> LoadAsync(Stream source, ArtifactLoadOptions options = null, CancellationToken cancellationToken = default)
```

**Parameters** — `source` is a readable stream, never disposed by this method. `options` bounds
what will be accepted and defaults to
[`ArtifactLoadOptions`](Embeddings-artifactloadoptions)'s own defaults.
`cancellationToken` cancels the read.

**Returns** — `Task<EmbeddingIndex>`, completing with an index ready to
[`Search`](Embeddings-embeddingindex-search).

**Exceptions** — `ArgumentNullException` when `source` is null. `InvalidDataException` for the same reasons as
[`Load`](Embeddings-embeddingindex-load). `OperationCanceledException` when `cancellationToken` is
signalled.

**Example** — the asynchronous round trip.

```csharp
using Lodestar.Embeddings.Search;

static async Task<int> ReloadAsync()
{
    var original = new EmbeddingIndex(dimension: 2);
    original.Add(new float[] { 1f, 0f });
    original.Add(new float[] { 0f, 1f });

    using var buffer = new MemoryStream();
    await original.SaveAsync(buffer);
    buffer.Position = 0;

    EmbeddingIndex reloaded = await EmbeddingIndex.LoadAsync(buffer);
    return reloaded.Count;
}

int count = ReloadAsync().GetAwaiter().GetResult();  // => 2
```

The `GetAwaiter().GetResult()` is only what lets a synchronous example drive an async one; in
async code the call is simply `await`.

**Remarks** — only the read is asynchronous; the bounds, the consistency checks and the
bit-exact restoration are identical to [`Load`](Embeddings-embeddingindex-load), and so is the fact that
the normalization flag comes from the file rather than from the caller.

There is no `string` overload here for the same reason
[`SaveAsync`](Embeddings-embeddingindex-saveasync) has none: opening the file is the synchronous part, and
a caller who wants it can open the stream and pass it.

**Bounds are applied while reading, not afterwards.** A file that would exceed `MaxTotalBytes` is
refused before its bytes are ever held, which is the whole point of bounding a load — checking
afterwards would mean having already allocated whatever the file asked for.

An artifact past one array, about 2 GB, which a raised `MaxTotalBytes` lets through, is read in
segments from any stream rather than refused, so whatever a save wrote, a load reads back
([#1618](https://github.com/CyrilB1531/lodestar/issues/1618)).

**Applies to** — net10.0, netstandard2.0.

**See also** — [`EmbeddingIndex.Load`](Embeddings-embeddingindex-load),
[`EmbeddingIndex.SaveAsync`](Embeddings-embeddingindex-saveasync), [`EmbeddingIndex`](Embeddings-embeddingindex).
