> **Lodestar.Text 1.0.0.** This page is frozen at that release. Read [the current documentation](Text) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home) › [Keyword extraction](Text-1.0.0-keywords)

# RakeOptions

What `Rake` is built with.

<!-- docs-declaration -->

```csharp
public sealed record RakeOptions
```

**Properties** — `StopWords` (default `null`, which takes `StopWords.English`) is the collection
that delimits candidates; nothing is downloaded, so a caller who wants rake-nltk's own list
supplies it. `Metric` (default `RakeMetric.DegreeToFrequencyRatio`) is which per-word score
[`Rake.Extract`](Text-1.0.0-rake-extract) sums into a phrase score — see [`RakeMetric`](Text-1.0.0-rakemetric).
`MinLength` (default `1`) and `MaxLength` (default `100_000`) bound a candidate's length in words,
inclusive. `IncludeRepeatedPhrases` (default `true`) — false reports a repeated candidate once, and
removes the duplicate **before** the degree and frequency tables are built, so it changes scores
and not only the output. `TokenPattern` (default `\b\w+\b`) is what counts as a word, read as Python's `re` reads it and
taken as `re.findall` takes it — a capturing group's text is the word, while the characters the
rest of the match consumed are not a gap between two words; with two groups or more the word is the
whole match ([#1651](https://github.com/CyrilB1531/lodestar/issues/1651)). Note the
single `\w+` rather than the vectorizers' `\b\w\w+\b` — a one-letter word neighbours a run boundary
here rather than being filtered out, and dropping it would merge two candidates into one.

**Example** — turning off repeats on a document that has one.

```csharp
using Lodestar.Text.Keywords;

var rake = new Rake(new RakeOptions { IncludeRepeatedPhrases = false });
var hits = rake.Extract("linear constraints and linear constraints");

int count = hits.Count;        // => 1
string phrase = hits[0].Phrase;  // => linear constraints
```

**Remarks** — every default here is the paper's, with two exceptions: rake-nltk downloads its
stop-word list from the `nltk` corpus at run time and this does not, and `TokenPattern`'s `\b\w+\b`
is not rake-nltk's own default tokenizer either — it is what the oracle generator injects into
rake-nltk's `word_tokenizer` so the two sides can be compared at all. A caller who wants exact
parity with a specific rake-nltk run supplies that run's own list and tokenizer through `StopWords`
and `TokenPattern` ([decision 0005](0005-the-proof-standard-and-the-oracle-each-family-is-frozen-from)).

`Rake`'s constructor validates two of these fields eagerly: a `MinLength` below `1` or a
`MaxLength` below `MinLength` throws at construction, before any document is read.

`StopWords` is taken and exposed as given, not copied: writing to the caller's collection changes
what these options equal, and every holder of it, a `with` copy included
([#1305](https://github.com/CyrilB1531/lodestar/issues/1305)).

**Applies to** — net10.0, netstandard2.0.

**See also** — [`Rake`](Text-1.0.0-rake), [`RakeMetric`](Text-1.0.0-rakemetric), [`KeywordMatch`](Text-1.0.0-keywordmatch),
the [Python equivalence table](equivalence).

## Members

| member | what it does |
| --- | --- |
| [`RakeOptions.Equals`](Text-1.0.0-rakeoptions-equals) | Value equality, the stop words as a set. |
| [`RakeOptions.GetHashCode`](Text-1.0.0-rakeoptions-gethashcode) | A hash consistent with it. |
