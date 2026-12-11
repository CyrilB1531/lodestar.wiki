> **Lodestar.Embeddings 1.0.1.** This page is frozen at that release. Read [the current documentation](Embeddings) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home) › [Loading vocabularies](Embeddings-1.0.1-persistence)

# TokenizerJsonLoader.LoadWordPiece

Reads the WordPiece model a `tokenizer.json` declares.

<!-- docs-declaration -->

```csharp
public static WordPieceVocabulary LoadWordPiece(Stream source, ArtifactLoadOptions options = null)
public static WordPieceVocabulary LoadWordPiece(string path, ArtifactLoadOptions options = null)
```

**Parameters** — `source` is a readable stream, never disposed here; `path` is the file to read. `options` bounds what will be accepted and defaults to
[`ArtifactLoadOptions`](Embeddings-1.0.1-artifactloadoptions)'s own defaults.

**Returns** — `WordPieceVocabulary`, with the continuation prefix and the unknown piece read from the file.

**Exceptions** — `FileNotFoundException` or `IOException` from the path overload, when the file is missing or cannot be read ([#1504](https://github.com/CyrilB1531/lodestar/issues/1504)).
`ArgumentNullException` for a null source or path. `InvalidDataException`
when the file declares a different model, declares a pipeline this package does not
reproduce, or exceeds a bound in `options` — the message names what was refused and why.

**Example** — a stock BERT `tokenizer.json`, all-MiniLM-L6-v2's for one.

<!-- docs-run: skip - the file is a model artifact, and model artifacts are never committed (CONTRIBUTING.md) -->

```csharp
using Lodestar.Embeddings.Persistence;
using Lodestar.Embeddings.Tokenization;

WordPieceVocabulary vocab = TokenizerJsonLoader.LoadWordPiece("tokenizer.json");
var template = new SpecialTokenTemplate(vocab.PrefixTokens, vocab.SuffixTokens, "[PAD]");
```

**Remarks** — **A stock HuggingFace BERT `tokenizer.json` loads as BERT's BasicTokenizer.** Its
default `BertNormalizer` — text cleaned, CJK padded, accents stripped exactly when lowercasing —
followed by a `BertPreTokenizer` sets `BasicTokenization`, the pipeline
[`VocabTxtLoader.Load`](Embeddings-1.0.1-vocabtxtloader-load) gives a `vocab.txt`. A `BertPreTokenizer` after any
other normalizer is refused, and so is a `BertNormalizer` doing more than lowercasing ahead of a
`Whitespace` pre-tokenizer: those steps are reproduced as one unit or not at all.

The `post_processor` — `TemplateProcessing`'s `single` template, or `BertProcessing` and
`RobertaProcessing` as `cls $A sep` — lands in `PrefixTokens` and `SuffixTokens`. The file's
`truncation` and `padding` are accepted and not read: they are call settings, and
[`EncodingOptions`](Embeddings-1.0.1-encodingoptions) carries the length and the template instead,
with a pad token the vocabulary does not.

Unlike [`VocabTxtLoader.Load`](Embeddings-1.0.1-vocabtxtloader-load), there is no `lowercase` parameter: the
file says.

**Applies to** — net10.0, netstandard2.0.

**See also** — [`VocabTxtLoader.Load`](Embeddings-1.0.1-vocabtxtloader-load),
[`TokenizerJsonLoader.LoadWordPieceAsync`](Embeddings-1.0.1-tokenizerjsonloader-loadwordpieceasync),
[`TokenizerJsonLoader`](Embeddings-1.0.1-tokenizerjsonloader).
