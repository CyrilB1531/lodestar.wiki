> **Lodestar.Embeddings 1.0.0.** This page is frozen at that release. Read [the current documentation](Embeddings) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home) › [Tokenization](Embeddings-1.0.0-tokenization)

# BatchEncoder

Strings in, a padded rectangular batch with an attention mask out — what a model actually wants.

<!-- docs-declaration -->

```csharp
public sealed class BatchEncoder
```

**Constructor** — `BatchEncoder(ISubwordTokenizer tokenizer, EncodingOptions? options = null)`.
The template's special tokens are resolved against the tokenizer's vocabulary **here**, so a
mismatch is refused at construction rather than encoded into something the model misreads. It
throws `ArgumentNullException` when `tokenizer` is null, and `ArgumentException` when the
vocabulary lacks one of the template's tokens, the template or one of its members is null,
`BatchSize` or `MaxLength` is below `1`, `Truncation` is not a declared strategy, or `MaxLength`
leaves no room for the template's tokens.

**Properties** — `Options` is the [`EncodingOptions`](Embeddings-1.0.0-encodingoptions) it was built with.

**Example** — two texts of different lengths, padded to one rectangle.

```csharp
using Lodestar.Embeddings.Tokenization;

var vocab = new Dictionary<string, int>(StringComparer.Ordinal)
{
    ["[UNK]"] = 0, ["token"] = 1, ["##ize"] = 2, ["text"] = 3,
    ["[CLS]"] = 4, ["[SEP]"] = 5, ["[PAD]"] = 6,
};
var tokenizer = new WordPieceTokenizer(
    vocab, unkToken: "[UNK]", continuationPrefix: "##", maxCharsPerWord: 100, lowercase: true);

var encoder = new BatchEncoder(tokenizer, new EncodingOptions
{
    Template = SpecialTokenTemplate.Bert,
    MaxLength = 8,
});

EncodedBatch batch = encoder.EncodeBatch(["text", "tokenize text"]);

int rows = batch.Count;             // => 2
int width = batch.SequenceLength;   // => 5
```

**Remarks** — the batch is as wide as its **longest** sequence, and the shorter ones are padded to
match. That is what makes it a rectangle a model can consume, and it is why
[`EncodedBatch.Lengths`](Embeddings-1.0.0-encodedbatch) exists: the padding has to be ignored downstream, and the
attention mask is how the model is told to.

Asking for a template the vocabulary cannot satisfy throws at construction:

> The tokenizer's vocabulary has no token '[CLS]', which the special-token template requires.

That is deliberate. The alternative — encoding without the token, or with the unknown token in its
place — produces a batch the model accepts and misinterprets, which is the failure that costs a
day.

**Applies to** — net10.0, netstandard2.0.

**See also** — [`EncodingOptions`](Embeddings-1.0.0-encodingoptions),
[`SpecialTokenTemplate`](Embeddings-1.0.0-specialtokentemplate), [`EncodedBatch`](Embeddings-1.0.0-encodedbatch).

## Members

| Member | What it does |
| --- | --- |
| [`BatchEncoder.Encode`](Embeddings-1.0.0-batchencoder-encode) | One string to ids, template applied. |
| [`BatchEncoder.EncodeBatch`](Embeddings-1.0.0-batchencoder-encodebatch) | Many strings to one padded rectangle. |
| [`BatchEncoder.EncodeAll`](Embeddings-1.0.0-batchencoder-encodeall) | Every text as its own row of ids, unpadded. |
| [`BatchEncoder.WithDefaultMaxLength`](Embeddings-1.0.0-batchencoder-withdefaultmaxlength) | The same encoder, capped where it sets no `MaxLength` of its own. |
| [`BatchEncoder.Pad`](Embeddings-1.0.0-batchencoder-pad) | A window of encoded rows, laid out as one rectangle. |
