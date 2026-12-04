> **Lodestar.Embeddings 1.0.0.** This page is frozen at that release. Read [the current documentation](Embeddings) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home) › [Tokenization](Embeddings-1.0.0-tokenization)

# BatchEncoder.EncodeAll

Every text as its own row of ids, unpadded.

<!-- docs-declaration -->

```csharp
public IReadOnlyList<long[]> EncodeAll(IEnumerable<string> texts, CancellationToken cancellationToken = default)
```

**Parameters** — `texts` are the strings to encode. `cancellationToken` is observed between texts,
because tokenizing a large corpus is not instant.

**Returns** — one `long[]` per text, in the order given, each already carrying its template tokens
and already truncated. No padding and no rectangle.

**Exceptions** — `InvalidDataException` when a SentencePiece model's charsmap points at a replacement it lacks, found only when a text walks the map ([#1502](https://github.com/CyrilB1531/lodestar/issues/1502)).
`OperationCanceledException` when cancelled. `ArgumentNullException` when `texts`
is null. `ArgumentException`, naming `texts` and the text's position, when a text is refused as
[`Encode`](Embeddings-1.0.0-batchencoder-encode) refuses it — past `MaxLength` without truncation, or a lone
surrogate under a SentencePiece model ([#1324](https://github.com/CyrilB1531/lodestar/issues/1324)).

**Example** — two texts of different lengths stay different lengths.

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

IReadOnlyList<long[]> sequences = encoder.EncodeAll(["text", "tokenize text"]);

int shorter = sequences[0].Length;   // => 3
int longer = sequences[1].Length;    // => 5
```

**Remarks** — this is the front half of [`EncodeBatch`](Embeddings-1.0.0-batchencoder-encodebatch), and
[`Pad`](Embeddings-1.0.0-batchencoder-pad) is the back half. `EncodeBatch` is the two of them in one call, over
the whole corpus at once; the pair exists for a caller that has to decide how to group the rows
before they are laid out — running a corpus through an inference session a few rows at a time, say,
where the widest row in a group is what the group costs.

Knowing the lengths *before* padding is the point. A group of similar lengths wastes little; a
group that mixes 3 and 512 pays 512 for every row in it.

**Applies to** — net10.0, netstandard2.0.

**See also** — [`BatchEncoder.Pad`](Embeddings-1.0.0-batchencoder-pad),
[`BatchEncoder.EncodeBatch`](Embeddings-1.0.0-batchencoder-encodebatch), [`EncodedBatch`](Embeddings-1.0.0-encodedbatch).
