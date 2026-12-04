> **Lodestar.Text 1.0.0.** This page is frozen at that release. Read [the current documentation](Text) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home) › [Vectorization](Text-1.0.0-vectorizers)

# TfidfVectorizer

[`CountVectorizer`](Text-1.0.0-countvectorizer) and [`TfidfTransformer`](Text-1.0.0-tfidftransformer) in one pass
— the equivalent of `sklearn.feature_extraction.text.TfidfVectorizer`.

Counts the terms, then weights each count by how rare the term is across the corpus, so that
words appearing everywhere stop dominating the vectors.

<!-- docs-declaration -->

```csharp
public sealed class TfidfVectorizer
```

**Constructor** — `TfidfVectorizer(TfidfVectorizerOptions? options = null)`, whose two halves
default to scikit-learn's defaults. It throws `ArgumentOutOfRangeException` when `Count.MinDf` or
`Count.MaxDf` is negative, not finite or a fraction above `1`, and `ArgumentException` when
`Count.NgramRange` descends, the one range scikit-learn refuses too, or when `Count.Analyzer` is not
an [`AnalyzerKind`](Text-1.0.0-analyzerkind) member. The token pattern is checked after the
document-frequency bounds and the n-gram range, whatever the analyzer: a
null one throws `ArgumentNullException` with the parameter named `pattern`, and one .NET refuses as
written its `RegexParseException`, a leading `(?u)` included,
ahead of the analyzer check — a plain `ArgumentException` on a runtime without that type ([#1645](https://github.com/CyrilB1531/lodestar/issues/1645),
[#1656](https://github.com/CyrilB1531/lodestar/issues/1656)).

**Properties** — `Idf` is the inverse document frequency per column, available after fitting, as a
read-only view of the fitted weights ([#1627](https://github.com/CyrilB1531/lodestar/issues/1627)).

**Example** — the same corpus as [`CountVectorizer`](Text-1.0.0-countvectorizer), weighted.

```csharp
using Lodestar.Abstractions;
using Lodestar.Text.Vectorization;

string[] docs = ["the cat eats", "the dog eats", "the cat and the dog"];

CsrMatrix weighted = new TfidfVectorizer().FitTransform(docs);

// Rows come out L2-normalized, so every row's length is 1.
double rowLength = weighted.RowL2Norm(0);  // => 1
```

**Remarks** — this is the vectorizer to reach for by default. Raw counts make long documents look
important and common words look meaningful; TF-IDF fixes both, and the L2 normalization that
follows is what makes two documents of different lengths comparable.

It is exactly the two other types composed, and the composition is the only difference. Where
counts already exist, [`TfidfTransformer`](Text-1.0.0-tfidftransformer) weights them without re-reading
text. Where the vocabulary must not be held in memory,
[`HashingVectorizer`](Text-1.0.0-hashingvectorizer) gives that up instead.

`the` appears in all three documents above and still has a non-zero weight, which surprises
readers: with `SmoothIdf` on, the IDF of a ubiquitous term is `log(1) + 1`, not `0`. See
[`TfidfOptions`](Text-1.0.0-tfidfoptions).

**Applies to** — net10.0, netstandard2.0.

**See also** — [`TfidfVectorizerOptions`](Text-1.0.0-tfidfvectorizeroptions),
[`TfidfTransformer`](Text-1.0.0-tfidftransformer), [`CountVectorizer`](Text-1.0.0-countvectorizer), the
[vectorization guide](Text-1.0.0-vectorization).

## Members

| Member | What it does |
| --- | --- |
| [`TfidfVectorizer.Fit`](Text-1.0.0-tfidfvectorizer-fit) | Learn the vocabulary and the document frequencies. |
| [`TfidfVectorizer.FitTransform`](Text-1.0.0-tfidfvectorizer-fittransform) | Learn them and weight the same corpus. |
| [`TfidfVectorizer.GetFeatureNames`](Text-1.0.0-tfidfvectorizer-getfeaturenames) | The term each column stands for. |
| [`TfidfVectorizer.Load`](Text-1.0.0-tfidfvectorizer-load) | Read a fitted vectorizer back. |
| [`TfidfVectorizer.LoadAsync`](Text-1.0.0-tfidfvectorizer-loadasync) | The same, without blocking. |
| [`TfidfVectorizer.Save`](Text-1.0.0-tfidfvectorizer-save) | Write a fitted vectorizer out. |
| [`TfidfVectorizer.SaveAsync`](Text-1.0.0-tfidfvectorizer-saveasync) | The same, without blocking. |
| [`TfidfVectorizer.Transform`](Text-1.0.0-tfidfvectorizer-transform) | Weight a corpus against what was learned. |
