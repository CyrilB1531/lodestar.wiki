> **Lodestar.Text 1.0.0.** This page is frozen at that release. Read [the current documentation](Text) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home) › [Vectorization](Text-1.0.0-vectorizers)

# HashingVectorizer.LoadAsync

Read the options back without blocking the caller.

<!-- docs-declaration -->

```csharp
public static Task<HashingVectorizer> LoadAsync(Stream source, ArtifactLoadOptions options = null, CancellationToken cancellationToken = default)
```

**Parameters** — `source` is a readable stream, left open. `options` bounds what will be accepted.
`cancellationToken` cancels the read.

**Returns** — `Task<HashingVectorizer>`, completing with a vectorizer ready to transform.

**Exceptions** — `ArgumentNullException` for a null source. `InvalidDataException` for content that
is not a saved vectorizer, holds options the vectorizer refuses, or exceeds a bound. `OperationCanceledException` when cancelled.

**Example** — restored asynchronously, hashing as before.

```csharp
using Lodestar.Text.Vectorization;

static async Task<bool> RestoreAsync()
{
    var original = new HashingVectorizer(new HashingVectorizerOptions { NumFeatures = 16 });

    using var buffer = new MemoryStream();
    await original.SaveAsync(buffer);
    buffer.Position = 0;

    HashingVectorizer restored = await HashingVectorizer.LoadAsync(buffer);
    return restored.NumFeatures == original.NumFeatures;
}

bool identical = RestoreAsync().GetAwaiter().GetResult();  // => True
```

The `GetAwaiter().GetResult()` is only what lets a synchronous example drive an async one; in
async code the call is simply `await`.

**Remarks** — the bounds in `options` are checked as the content is read. They matter less here
than for the vectorizers that carry a vocabulary, since the content is a few settings, and they
are applied anyway so that one loading path behaves the same everywhere.

An artifact past one array, about 2 GB, which a raised `MaxTotalBytes` lets through, is read in
segments from any stream rather than refused, so whatever a save wrote, a load reads back
([#1618](https://github.com/CyrilB1531/lodestar/issues/1618)).

**Applies to** — net10.0, netstandard2.0.

**See also** — [`HashingVectorizer.Load`](Text-1.0.0-hashingvectorizer-load),
[`HashingVectorizer.SaveAsync`](Text-1.0.0-hashingvectorizer-saveasync),
[`ArtifactLoadOptions`](Text-1.0.0-artifactloadoptions).
