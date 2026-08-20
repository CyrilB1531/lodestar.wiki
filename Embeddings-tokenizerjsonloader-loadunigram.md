> **Development build.** This page describes `main`, not a released package.
> The latest published Lodestar.Embeddings is **0.3.1** — read [its documentation](Embeddings-0.3.1-embeddings).

# TokenizerJsonLoader.LoadUnigram

Reads the Unigram model a `tokenizer.json` declares.

<!-- docs-declaration -->

```csharp
public static SentencePieceVocabulary LoadUnigram(Stream source, ArtifactLoadOptions options = null)
public static SentencePieceVocabulary LoadUnigram(string path, ArtifactLoadOptions options = null)
```

**Parameters** — `source` is a readable stream, never disposed here; `path` is the file to read. `options` bounds what will be accepted and defaults to
[`ArtifactLoadOptions`](Embeddings-artifactloadoptions)'s own defaults.

**Returns** — `SentencePieceVocabulary`, the same type [`SentencePieceModelLoader.Load`](Embeddings-sentencepiecemodelloader-load)
produces.

**Exceptions** — `ArgumentNullException` for a null source or path. `InvalidDataException`
when the file declares a different model, declares a pipeline this package does not
reproduce, or exceeds a bound in `options` — the message names what was refused and why.

**Example** — the `tokenizer.json` route to a Unigram model.

<!-- docs-run: skip - the file is a model artifact, and model artifacts are never committed (CONTRIBUTING.md) -->

```csharp
using Lodestar.Embeddings.Persistence;
using Lodestar.Embeddings.Tokenization;

SentencePieceVocabulary vocab = TokenizerJsonLoader.LoadUnigram("tokenizer.json");
```

**Remarks** — This is the alternative to [`SentencePieceModelLoader.Load`](Embeddings-sentencepiecemodelloader-load)
for a checkpoint that ships `tokenizer.json` rather than `spiece.model`. Both produce the same
type, so the tokenizer built afterwards does not care which was used.

**It refuses a file that declares a `BPE` model.** A plain BPE checkpoint is refused for
declaring the wrong model kind, pointing at [`LoadBpe`](Embeddings-tokenizerjsonloader-loadbpe) instead.
A Llama-2 or Mistral v0.1 `tokenizer.json` is a `BPE` model that also declares `byte_fallback` —
for that shape the message names `byte_fallback` directly, since `LoadBpe` would refuse the same
file for the same reason: neither call loads it, and the model-kind mismatch alone would have sent
the reader on a round trip to find that out.

**Applies to** — net10.0, netstandard2.0.

**See also** — [`SentencePieceModelLoader.Load`](Embeddings-sentencepiecemodelloader-load),
[`TokenizerJsonLoader.LoadBpe`](Embeddings-tokenizerjsonloader-loadbpe),
[`TokenizerJsonLoader`](Embeddings-tokenizerjsonloader).
