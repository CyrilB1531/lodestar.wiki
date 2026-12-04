> **Lodestar.Embeddings 1.0.0.** This page is frozen at that release. Read [the current documentation](Embeddings) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home) › [Tokenization](Embeddings-1.0.0-tokenization)

# ISubwordTokenizer

What the three tokenizers have in common: encode a string, and look a token up.

<!-- docs-declaration -->

```csharp
public interface ISubwordTokenizer
```

**Example** — the same code against whichever tokenizer the model came with.

```csharp
using Lodestar.Embeddings.Tokenization;

var vocab = new Dictionary<string, int>(StringComparer.Ordinal)
{
    ["[UNK]"] = 0, ["token"] = 1, ["##ize"] = 2, ["text"] = 3,
};

ISubwordTokenizer tokenizer = new WordPieceTokenizer(
    vocab, unkToken: "[UNK]", continuationPrefix: "##", maxCharsPerWord: 100, lowercase: true);

TokenizationResult encoded = tokenizer.Encode("tokenize text");
int count = encoded.Ids.Count;  // => 3
```

**Remarks** — deliberately narrow. Decoding is **not** here, because only
[`BpeTokenizer`](Embeddings-1.0.0-bpetokenizer) can do it losslessly: byte-level BPE round-trips any input
exactly, while WordPiece has already thrown away the information about where words were split.
Putting `Decode` on the interface would promise something two of the three cannot keep.

[`BatchEncoder`](Embeddings-1.0.0-batchencoder) takes this interface rather than a concrete tokenizer, which is
what lets one batching path serve all three families.

**Applies to** — net10.0, netstandard2.0.

**See also** — [`WordPieceTokenizer`](Embeddings-1.0.0-wordpiecetokenizer),
[`SentencePieceTokenizer`](Embeddings-1.0.0-sentencepiecetokenizer), [`BpeTokenizer`](Embeddings-1.0.0-bpetokenizer).

## Members

| Member | What it does |
| --- | --- |
| [`ISubwordTokenizer.Encode`](Embeddings-1.0.0-isubwordtokenizer-encode) | One string to tokens and ids. |
| [`ISubwordTokenizer.TryGetId`](Embeddings-1.0.0-isubwordtokenizer-trygetid) | The id of a token, if the vocabulary holds it. |
