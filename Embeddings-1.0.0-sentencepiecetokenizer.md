> **Lodestar.Embeddings 1.0.0.** This page is frozen at that release. Read [the current documentation](Embeddings) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home) › [Tokenization](Embeddings-1.0.0-tokenization)

# SentencePieceTokenizer

Unigram encoding over a SentencePiece vocabulary — T5, ALBERT, XLM-R, camemBERT.

<!-- docs-declaration -->

```csharp
public sealed class SentencePieceTokenizer : ISubwordTokenizer
```

**Constructor** — takes a [`SentencePieceVocabulary`](Embeddings-1.0.0-sentencepiecevocabulary). It throws
`ArgumentNullException` when the vocabulary is null; `ArgumentException` when its pieces and types
disagree in length, a piece's id is not its position, its pieces or types are missing, its unknown
id is out of range, a piece has no string, or a matchable piece's score is not finite; and
`InvalidOperationException` when its keys need more trie slots than one array holds
([#1393](https://github.com/CyrilB1531/lodestar/issues/1393)).

**Example** — two words, each one piece, each carrying its space.

```csharp
using Lodestar.Embeddings.Tokenization;

SentencePiece[] pieces =
[
    new SentencePiece("<unk>", 0.0, 0),
    new SentencePiece("<s>", 0.0, 1),
    new SentencePiece("▁alpha", -1.5, 2),
    new SentencePiece("▁beta", -2.5, 3),
];
SentencePieceType[] types =
[
    SentencePieceType.Unknown,
    SentencePieceType.Control,
    SentencePieceType.Normal,
    SentencePieceType.Normal,
];
var vocabulary = new SentencePieceVocabulary(pieces, types, UnkId: 0, BosId: 1, EosId: -1, PadId: -1);

var tokenizer = new SentencePieceTokenizer(vocabulary);
TokenizationResult encoded = tokenizer.Encode("alpha beta");

int count = encoded.Tokens.Count;  // => 2
string first = encoded.Tokens[0];  // => ▁alpha
```

**Remarks** — no pre-tokenizer runs. The text is a stream, the space is encoded as `▁` inside the
pieces, and the segmentation is whichever one maximises the sum of the scores. That is the whole
difference from WordPiece, which splits on whitespace first and then matches greedily inside each
word.

The practical consequence: leading spaces matter. `"alpha"` and `" alpha"` can tokenize
differently, because one begins a word and the other continues the stream — and a model trained on
sentences expects the `▁`.

Where the vocabulary carries a [`PrecompiledNormalizer`](Embeddings-1.0.0-precompilednormalizer), it runs first.

**Applies to** — net10.0, netstandard2.0.

**See also** — [`SentencePieceVocabulary`](Embeddings-1.0.0-sentencepiecevocabulary),
[`ISubwordTokenizer`](Embeddings-1.0.0-isubwordtokenizer).

## Members

| Member | What it does |
| --- | --- |
| [`SentencePieceTokenizer.Encode`](Embeddings-1.0.0-sentencepiecetokenizer-encode) | Tokens and ids for one string. |
| [`SentencePieceTokenizer.TryGetId`](Embeddings-1.0.0-sentencepiecetokenizer-trygetid) | The id of a piece, if the vocabulary holds it. |
