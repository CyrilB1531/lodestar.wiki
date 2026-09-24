> **Lodestar.Text 0.7.0.** This page is frozen at that release. Read [the current documentation](Text) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home) › [Vectorization](Text-0.7.0-vectorizers)

# CountVectorizer.Load

Read a fitted vectorizer back.

<!-- docs-declaration -->

```csharp
public static CountVectorizer Load(Stream source, ArtifactLoadOptions options = null)
public static CountVectorizer Load(string path, ArtifactLoadOptions options = null)
```

**Parameters** — `source` is a readable stream, left open; `path` is a file to read.
`options` bounds what will be accepted — sizes, counts and depths — and defaults to
[`ArtifactLoadOptions`](Text-0.7.0-artifactloadoptions)'s own defaults.

**Returns** — `CountVectorizer`, fitted and ready to
[`Transform`](Text-0.7.0-countvectorizer-transform).

**Exceptions** — `ArgumentNullException` for a null source. `InvalidDataException` when the
content is not a saved vectorizer, holds options the vectorizer refuses — a token pattern no regex
parses — or exceeds a bound in `options`.

**Example** — restoring, and counting with the vocabulary that was saved.

```csharp
using Lodestar.Text.Vectorization;

var original = new CountVectorizer();
original.Fit(["the cat eats", "the dog eats"]);

using var buffer = new MemoryStream();
original.Save(buffer);
buffer.Position = 0;

CountVectorizer restored = CountVectorizer.Load(buffer);
IReadOnlyList<string> names = restored.GetFeatureNames();

string first = names[0];  // => cat
```

**Remarks** — `options` is the reason this is not a one-line deserialization. A saved vectorizer is
a file, a file can come from anywhere, and a vocabulary declaring a hundred million entries would
otherwise be allocated before anything noticed. The bounds are refused rather than truncated, so a
file that exceeds one is an error rather than a quietly smaller model.

The vocabulary comes back in the order it was saved, so a matrix produced after loading has the
same column meanings as one produced before.

**Applies to** — net10.0, netstandard2.0.

**See also** — [`CountVectorizer.Save`](Text-0.7.0-countvectorizer-save),
[`CountVectorizer.LoadAsync`](Text-0.7.0-countvectorizer-loadasync),
[`ArtifactLoadOptions`](Text-0.7.0-artifactloadoptions).
