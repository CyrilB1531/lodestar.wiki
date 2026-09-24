> **Lodestar.Text 0.7.0.** This page is frozen at that release. Read [the current documentation](Text) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home) › [Vectorization](Text-0.7.0-vectorizers)

# CountVectorizer.SaveAsync

Write a fitted vectorizer out without blocking the caller.

<!-- docs-declaration -->

```csharp
public Task SaveAsync(Stream destination, CancellationToken cancellationToken = default)
```

**Parameters** — `destination` is a writable stream, left open. `cancellationToken` cancels the
write.

**Returns** — `Task`, completing when the vectorizer has been written.

**Exceptions** — `InvalidOperationException` when nothing has been fitted yet.
`ArgumentNullException` for a null stream. `OperationCanceledException` when cancelled.

**Example** — the same round trip as [`Save`](Text-0.7.0-countvectorizer-save), asynchronously.

```csharp
using Lodestar.Text.Vectorization;

static async Task<int> RoundTripAsync()
{
    var cv = new CountVectorizer();
    cv.Fit(["the cat eats", "the dog eats"]);

    using var buffer = new MemoryStream();
    await cv.SaveAsync(buffer);
    buffer.Position = 0;

    CountVectorizer restored = await CountVectorizer.LoadAsync(buffer);
    return restored.Transform(["the cat"]).ColumnCount;
}

int columns = RoundTripAsync().GetAwaiter().GetResult();  // => 4
```

The `GetAwaiter().GetResult()` is only what lets a synchronous example drive an async one; in
async code the call is simply `await`.

**Remarks** — there is no `SaveAsync(string path)` overload to match
[`Save`](Text-0.7.0-countvectorizer-save)'s: opening the file is the caller's, and a `FileStream` created
with `useAsync: true` is what makes the asynchrony reach the disk rather than stopping at a
buffer.

Worth using when the destination is a network stream or a large file, and not otherwise — a
vocabulary is small, and the synchronous overload avoids the machinery.

**Applies to** — net10.0, netstandard2.0.

**See also** — [`CountVectorizer.Save`](Text-0.7.0-countvectorizer-save),
[`CountVectorizer.LoadAsync`](Text-0.7.0-countvectorizer-loadasync).
