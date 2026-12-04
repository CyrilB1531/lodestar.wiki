> **Lodestar.Embeddings 1.0.0.** This page is frozen at that release. Read [the current documentation](Embeddings) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home) › [Loading vocabularies](Embeddings-1.0.0-persistence)

# VocabTxtLoader.LoadAsync

Reads a `vocab.txt` into a WordPiece vocabulary, asynchronously.

<!-- docs-declaration -->

```csharp
public static Task<WordPieceVocabulary> LoadAsync(Stream source, ArtifactLoadOptions options = null, string unkToken = "[UNK]", string continuationPrefix = "##", bool lowercase = false, CancellationToken cancellationToken = default)
```

**Parameters** — `source` is a readable stream, never disposed here; `path` is the file to read. `options` bounds what will be accepted and defaults to
[`ArtifactLoadOptions`](Embeddings-1.0.0-artifactloadoptions)'s own defaults.
`unkToken` is the piece an unknown word maps to, `continuationPrefix` marks a word-internal
piece, and `lowercase` says whether the model was trained on lowercased text.
`cancellationToken` cancels the read.

**Returns** — `Task<WordPieceVocabulary>`, completing with the loaded vocabulary.

**Exceptions** — `ArgumentNullException` for a null source, path, `unkToken` or
`continuationPrefix`, the names refused before a byte is read ([#1439](https://github.com/CyrilB1531/lodestar/issues/1439)). `InvalidDataException`
when the content is not the format expected, declares a model this loader does not read, or
exceeds a bound in `options` — the message names both the limit and the value. `OperationCanceledException` when `cancellationToken` is signalled.

**Example** — the same load, awaited.

<!-- docs-run: skip - the file is a model artifact, and model artifacts are never committed (CONTRIBUTING.md) -->

```csharp
using Lodestar.Embeddings.Persistence;
using Lodestar.Embeddings.Tokenization;

static async Task<WordPieceVocabulary> LoadAsync() =>
    await VocabTxtLoader.LoadAsync(File.OpenRead("vocab.txt"), lowercase: true);

WordPieceVocabulary vocab = LoadAsync().GetAwaiter().GetResult();
```

**Remarks** — Same format, same parameters and same refusals as [`Load`](Embeddings-1.0.0-vocabtxtloader-load); only the I/O
is asynchronous, and there is no `string` overload because opening the file is the synchronous
part.

`lowercase` matters exactly as much here — see [`Load`](Embeddings-1.0.0-vocabtxtloader-load) for why getting it
wrong is silent.

**Applies to** — net10.0, netstandard2.0.

**See also** — [`VocabTxtLoader.Load`](Embeddings-1.0.0-vocabtxtloader-load), [`VocabTxtLoader`](Embeddings-1.0.0-vocabtxtloader),
[the persistence index](Embeddings-1.0.0-persistence).
