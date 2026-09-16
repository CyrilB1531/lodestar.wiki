> **Development build.** This page describes `main`, not a released package.
> The latest published Lodestar.Embeddings is **0.7.0** — read [its documentation](Embeddings-0.7.0-embeddings).

# VocabTxtLoader

Reads a BERT-style `vocab.txt`: one token per line, the id being the line number.

<!-- docs-declaration -->

```csharp
public static class VocabTxtLoader
```

**Example** — the route for a stock BERT checkpoint.

<!-- docs-run: skip - the file is a model artifact, and model artifacts are never committed (CONTRIBUTING.md) -->

```csharp
using Lodestar.Embeddings.Persistence;
using Lodestar.Embeddings.Tokenization;

WordPieceVocabulary vocab = VocabTxtLoader.Load("bert-base-uncased/vocab.txt", lowercase: true);
var tokenizer = new WordPieceTokenizer(vocab);
```

**Remarks** — this is **the** route for stock BERT, not a fallback. A HuggingFace BERT
`tokenizer.json` declares a `BertPreTokenizer` and a full `BertNormalizer`, which
[`TokenizerJsonLoader.LoadWordPiece`](Embeddings-tokenizerjsonloader-loadwordpiece) refuses because this
package does not reproduce those steps. `vocab.txt` carries no pipeline to disagree about.

The format records nothing but the tokens, so everything else is a parameter —
[`Load`](Embeddings-vocabtxtloader-load) has the three that matter and why `lowercase` is the dangerous
one.

Reference behaviour is `transformers.BertTokenizer`'s vocabulary loading, including two quirks of
the Python loop it reproduces deliberately; `docs/equivalence.md`'s loader row names them.

**Applies to** — net10.0, netstandard2.0.

**See also** — [`TokenizerJsonLoader`](Embeddings-tokenizerjsonloader),
[`ArtifactLoadOptions`](Embeddings-artifactloadoptions), [the persistence index](Embeddings-persistence).

## Members

| Member | What it does |
| --- | --- |
| [`VocabTxtLoader.Load`](Embeddings-vocabtxtloader-load) | Reads a `vocab.txt` into a WordPiece vocabulary. |
| [`VocabTxtLoader.LoadAsync`](Embeddings-vocabtxtloader-loadasync) | The same, asynchronously. |
