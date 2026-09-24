> **Lodestar.Embeddings 0.8.0.** This page is frozen at that release. Read [the current documentation](Embeddings) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home) › [Tokenization](Embeddings-0.8.0-tokenization)

# TokenizationResult

Tokens and ids, from encoding one string.

<!-- docs-declaration -->

```csharp
public sealed record TokenizationResult
```

**Properties** — `Tokens` are the token strings and `Ids` their ids. They are the **same length**
and in the same order, so `Tokens[i]` is what `Ids[i]` stands for.

**Example** — the two halves of one encoding.

```csharp
using Lodestar.Embeddings.Tokenization;

var vocab = new Dictionary<string, int>(StringComparer.Ordinal)
{
    ["[UNK]"] = 0, ["token"] = 1, ["##ize"] = 2, ["text"] = 3,
};
var tokenizer = new WordPieceTokenizer(
    vocab, unkToken: "[UNK]", continuationPrefix: "##", maxCharsPerWord: 100, lowercase: true);

TokenizationResult encoded = tokenizer.Encode("tokenize text");

int tokens = encoded.Tokens.Count;  // => 3
int firstId = encoded.Ids[0];  // => 1
```

**Remarks** — the tokens are carried alongside the ids because they are what makes a tokenizer
debuggable. When a model behaves oddly, reading the tokens is how you find that the text was cut
where you did not expect, or that half of it became unknown tokens; the ids alone say nothing a
human can check.

Only the ids go to the model. The tokens cost the encoding a list of strings, and that is the
deliberate trade — the alternative is [`WordPieceTokenizer.EncodeToIds`](Embeddings-0.8.0-wordpiecetokenizer-encodetoids),
which skips them.

Being a `record`, two results with the same tokens and ids are equal.

**Applies to** — net10.0, netstandard2.0.

**See also** — [`ISubwordTokenizer.Encode`](Embeddings-0.8.0-isubwordtokenizer-encode),
[`EncodedBatch`](Embeddings-0.8.0-encodedbatch).

## Members

| Member | What it does |
| --- | --- |
| [`TokenizationResult.Equals`](Embeddings-0.8.0-tokenizationresult-equals) | Value equality over the tokens and ids. |
| [`TokenizationResult.GetHashCode`](Embeddings-0.8.0-tokenizationresult-gethashcode) | A hash consistent with it. |
