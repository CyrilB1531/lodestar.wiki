> **Lodestar.Embeddings 0.8.0.** This page is frozen at that release. Read [the current documentation](Embeddings) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home) › [Tokenization](Embeddings-0.8.0-tokenization)

# WordPieceVocabulary

The vocabulary and the settings that decide how it is read.

<!-- docs-declaration -->

```csharp
public sealed record WordPieceVocabulary
```

**Properties** — `Vocab` maps token to id. `UnkToken` is the token a word that cannot be covered
becomes. `ContinuationPrefix` marks a piece that continues a word, `##` in BERT. `Lowercase` says
whether text is folded before matching. `AddedTokens` are the literal matches applied first. `BasicTokenization` runs BERT's BasicTokenizer
ahead of WordPiece; [`VocabTxtLoader`](Embeddings-0.8.0-vocabtxtloader) sets it, and off, text is split
as `pre_tokenizers.Whitespace()` splits it.
`Count` is how many entries the vocabulary holds.

**Example** — loading one from the `vocab.txt` a model ships.

```csharp
using System.Text;
using Lodestar.Embeddings.Persistence;
using Lodestar.Embeddings.Tokenization;

var bounds = new ArtifactLoadOptions();
byte[] file = Encoding.UTF8.GetBytes("[UNK]\ntoken\n##ize\ntext");

WordPieceVocabulary vocabulary = VocabTxtLoader.Load(
    new MemoryStream(file), bounds, unkToken: "[UNK]", continuationPrefix: "##", lowercase: true);

int count = vocabulary.Count;  // => 4
```

**Remarks** — a `vocab.txt` is one token per line and the id is the **line number**, which is why
loading it needs no ids and why editing such a file by inserting a line renumbers everything after
it. That is a real way to break a model quietly.

The settings travel with the vocabulary rather than with the tokenizer because they are properties
of the file: a vocabulary trained lowercase cannot be read case-sensitively, and pairing it with
the wrong `ContinuationPrefix` produces tokens that exist nowhere in it.

**Applies to** — net10.0, netstandard2.0.

**See also** — [`WordPieceTokenizer`](Embeddings-0.8.0-wordpiecetokenizer), [`AddedToken`](Embeddings-0.8.0-addedtoken).

## Members

| Member | What it does |
| --- | --- |
| [`WordPieceVocabulary.Equals`](Embeddings-0.8.0-wordpiecevocabulary-equals) | Value equality over the entries and settings. |
| [`WordPieceVocabulary.GetHashCode`](Embeddings-0.8.0-wordpiecevocabulary-gethashcode) | A hash consistent with it. |
