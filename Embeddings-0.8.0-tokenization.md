> **Lodestar.Embeddings 0.8.0.** This page is frozen at that release. Read [the current documentation](Embeddings) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home)

# Tokenization — `Lodestar.Embeddings.Tokenization`

A transformer does not read text; it reads token ids. This namespace turns one into the other,
for the three sub-word algorithms the models in use are built on, and it reproduces HuggingFace
`tokenizers` and `sentencepiece` closely enough that the ids match theirs.

Getting them to match matters more than it sounds: a model fed ids from the wrong tokenizer
returns vectors that are confidently wrong rather than an error.

## Which tokenizer?

The answer is **whichever the model was trained with** — this is not a choice you get to make. The
model's own files say which, and which loader reads them:

```mermaid
flowchart TD
    A["What did the model ship?"] --> B["vocab.txt"]
    A --> C["spiece.model"]
    A --> D["tokenizer.json"]
    A --> E["vocab.json + merges.txt"]

    B --> W["WordPieceTokenizer<br/>VocabTxtLoader"]
    C --> C1{"Trained with<br/>byte_fallback?"}
    C1 -->|no| S["SentencePieceTokenizer<br/>SentencePieceModelLoader"]
    C1 -->|yes| X["Refused at load, by design<br/>(the Unigram pipeline does not reproduce it)"]

    D --> D1{"What does<br/>model.type say?"}
    D1 -->|WordPiece| W2["WordPieceTokenizer<br/>TokenizerJsonLoader.LoadWordPiece"]
    D1 -->|Unigram, byte_fallback set| X
    D1 -->|Unigram, no byte_fallback| S2["SentencePieceTokenizer<br/>TokenizerJsonLoader.LoadUnigram"]
    D1 -->|BPE| P["BpeTokenizer<br/>TokenizerJsonLoader.LoadBpe"]

    E --> P2["BpeTokenizer<br/>BpeFilesLoader"]
```

**A `tokenizer.json` does not say which loader to call — its `model.type` does.** The three
`Load…` methods each assert it and refuse a file declaring another, so reaching for the wrong one
fails with a message naming the mismatch rather than producing ids that look plausible.

**`byte_fallback` means something different on each path it can appear on.** Python resolves an
uncovered character into `<0x..>` byte pieces where these tokenizers would otherwise emit the
unknown piece — silently ignoring the flag would return confidently wrong vectors, so the
Unigram lineage (`spiece.model`, or a `tokenizer.json` declaring `model.type: "Unigram"`) refuses
a checkpoint that declares it, unconditionally: that pipeline does not reproduce it. The BPE
lineage does: [`TokenizerJsonLoader.LoadBpe`](Embeddings-0.8.0-tokenizerjsonloader-loadbpe) resolves
an uncovered symbol into the `<0xXX>` byte pieces the flag promises, which is what lets Llama-2 and
Mistral v0.1 — the SentencePiece-BPE lineage tracked at
[#175](https://github.com/CyrilB1531/lodestar/issues/175) and scoped by
[decision 0005 §3](0005-the-proof-standard-and-the-oracle-each-family-is-frozen-from) — load at all, and refuses only a
vocabulary that declares the flag without carrying all 256 pieces ([decision 0007](0007-the-deliberate-divergences)).

The same routing, as a table:

| The model ships | Use | Loaded from |
| --- | --- | --- |
| `vocab.txt` | [`WordPieceTokenizer`](Embeddings-0.8.0-wordpiecetokenizer) | BERT and its descendants |
| `spiece.model` | [`SentencePieceTokenizer`](Embeddings-0.8.0-sentencepiecetokenizer) | T5, ALBERT, XLM-R, camemBERT |
| `merges.txt` or a `tokenizer.json` with merges | [`BpeTokenizer`](Embeddings-0.8.0-bpetokenizer) | GPT-2, Llama-3, Qwen2 |

All three implement [`ISubwordTokenizer`](Embeddings-0.8.0-isubwordtokenizer), so code that only
encodes can be written once against that.

## The three families, and what actually differs

**WordPiece** splits a word into the longest pieces its vocabulary holds, marking every piece
after the first with a continuation prefix — `##ize` is "ize, continuing a word". A word it cannot
cover at all becomes a single unknown token, not a sequence of partial ones.

**SentencePiece** treats the text as a stream and encodes the space itself, as `▁`. That is why
its tokens carry a leading `▁` and why it needs no pre-tokenizer: word boundaries are inside the
vocabulary rather than assumed by a regex.

**BPE** starts from characters and applies a ranked list of merges in order. Byte-level BPE — what
GPT-2 and Llama-3 use — maps bytes to printable characters first, which is what lets it round-trip
**any** input exactly, emoji and broken UTF-8 included.

## From text to a model's input

Encoding one string gives a [`TokenizationResult`](Embeddings-0.8.0-tokenizationresult). Feeding a
model wants more than that: a rectangular batch, padded, with an attention mask and the model's
own special tokens. [`BatchEncoder`](Embeddings-0.8.0-batchencoder) does that, driven by
[`EncodingOptions`](Embeddings-0.8.0-encodingoptions) and a
[`SpecialTokenTemplate`](Embeddings-0.8.0-specialtokentemplate), and hands back an
[`EncodedBatch`](Embeddings-0.8.0-encodedbatch).

The template has to match the model **and** the vocabulary: asking for
`SpecialTokenTemplate.Bert` against a vocabulary with no `[CLS]` is refused at construction rather
than encoded into something the model will misread.

## Types

| Type | What it is |
| --- | --- |
| [`AddedToken`](Embeddings-0.8.0-addedtoken) | A token matched literally, before the model sees the text. |
| [`BatchEncoder`](Embeddings-0.8.0-batchencoder) | Strings in, a padded batch with an attention mask out. |
| [`BpePatterns`](Embeddings-0.8.0-bpepatterns) | The four pre-tokenizer regexes real BPE models use. |
| [`BpeSplitStep`](Embeddings-0.8.0-bpesplitstep) | A Split step ahead of ByteLevel, as Llama-3 declares one. |
| [`BpeTokenizer`](Embeddings-0.8.0-bpetokenizer) | Byte-level and classic BPE, encoding and decoding. |
| [`BpeVocabulary`](Embeddings-0.8.0-bpevocabulary) | A BPE model: the vocabulary, the merges, and the flags. |
| [`EncodedBatch`](Embeddings-0.8.0-encodedbatch) | The rectangular result: ids, mask, and true lengths. |
| [`EncodingOptions`](Embeddings-0.8.0-encodingoptions) | Length, truncation, template, and batching. |
| [`ISubwordTokenizer`](Embeddings-0.8.0-isubwordtokenizer) | What the three tokenizers have in common. |
| [`MergePair`](Embeddings-0.8.0-mergepair) | One BPE merge rule, left and right. |
| [`PrecompiledNormalizer`](Embeddings-0.8.0-precompilednormalizer) | SentencePiece's charsmap normalization. |
| [`SentencePiece`](Embeddings-0.8.0-sentencepiece) | One piece: its text, its score, its id. |
| [`SentencePieceTokenizer`](Embeddings-0.8.0-sentencepiecetokenizer) | Unigram encoding over a SentencePiece vocabulary. |
| [`SentencePieceType`](Embeddings-0.8.0-sentencepiecetype) | What a piece is for — normal, control, unused. |
| [`SentencePieceVocabulary`](Embeddings-0.8.0-sentencepiecevocabulary) | The pieces, their types, and the four special ids. |
| [`SpecialTokenTemplate`](Embeddings-0.8.0-specialtokentemplate) | Which tokens wrap a sequence, per model family. |
| [`SplitBehavior`](Embeddings-0.8.0-splitbehavior) | What a Split step does with the text it matched. |
| [`TokenizationResult`](Embeddings-0.8.0-tokenizationresult) | Tokens and ids, from encoding one string. |
| [`TruncationStrategy`](Embeddings-0.8.0-truncationstrategy) | Which end is cut when a sequence is too long. |
| [`WordPieceTokenizer`](Embeddings-0.8.0-wordpiecetokenizer) | Longest-match sub-word encoding with a continuation prefix. |
| [`WordPieceVocabulary`](Embeddings-0.8.0-wordpiecevocabulary) | The vocabulary and the settings that read it. |

## See also

- [Semantic search with embeddings](Embeddings-0.8.0-embeddings) — the guide, end to end.
- [ONNX inference](Onnx-inference) — `Lodestar.Onnx`, what consumes the ids this namespace produces.
- [Python → C# equivalence](equivalence) — every `tokenizers` call and its counterpart.
