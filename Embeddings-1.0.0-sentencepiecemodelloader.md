> **Lodestar.Embeddings 1.0.0.** This page is frozen at that release. Read [the current documentation](Embeddings) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home) › [Loading vocabularies](Embeddings-1.0.0-persistence)

# SentencePieceModelLoader

Reads a SentencePiece `spiece.model` — the trained unigram vocabulary, its scores, its piece types
and the model's special-token ids.

<!-- docs-declaration -->

```csharp
public static class SentencePieceModelLoader
```

**Example** — T5, ALBERT, camemBERT and XLM-R all ship this file.

<!-- docs-run: skip - the file is a model artifact, and model artifacts are never committed (CONTRIBUTING.md) -->

```csharp
using Lodestar.Embeddings.Persistence;
using Lodestar.Embeddings.Tokenization;

SentencePieceVocabulary vocab = SentencePieceModelLoader.Load("spiece.model");
var tokenizer = new SentencePieceTokenizer(vocab);
```

**Remarks** — `spiece.model` is a protobuf, and it carries far more than a word list. It records
the **type** of every piece, so the tokenizer knows which entries are control markers instead of
guessing from their ids, and it carries the scores unigram Viterbi segmentation needs.

It also carries the **normalizer**, as a compiled character map. That map is read from the file and
never assumed to be `identity` — a stock model ships `nmt_nfkc`, and applying it is what makes
tokenization here match Python on the same text.

Because all of that is in the file, [`Load`](Embeddings-1.0.0-sentencepiecemodelloader-load) takes only bounds.
There is nothing left for a caller to get wrong.

Reference behaviour is `sentencepiece.SentencePieceProcessor(model_file=…)`.

**Applies to** — net10.0, netstandard2.0.

**See also** — [`TokenizerJsonLoader`](Embeddings-1.0.0-tokenizerjsonloader),
[`ArtifactLoadOptions`](Embeddings-1.0.0-artifactloadoptions), [the persistence index](Embeddings-1.0.0-persistence).

## Members

| Member | What it does |
| --- | --- |
| [`SentencePieceModelLoader.Load`](Embeddings-1.0.0-sentencepiecemodelloader-load) | Reads a `spiece.model`. |
| [`SentencePieceModelLoader.LoadAsync`](Embeddings-1.0.0-sentencepiecemodelloader-loadasync) | The same, asynchronously. |
