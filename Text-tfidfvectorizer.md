> **Development build.** This page describes `main`, not a released package.
> The latest published Lodestar.Text is **0.7.0** — read [its documentation](Text-0.7.0-quickstart).

[Home](Home) › [Text](Text) › [Vectorization](Text-vectorizers)

# TfidfVectorizer

[`CountVectorizer`](Text-countvectorizer) and [`TfidfTransformer`](Text-tfidftransformer) in one pass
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
an [`AnalyzerKind`](Text-analyzerkind) member. The token pattern is checked after the
document-frequency bounds and the n-gram range, where 0.7.0 compiled it, whatever the analyzer: a
null one throws `ArgumentNullException` with the parameter named `pattern`, and one .NET refuses as
written its `RegexParseException`, a leading `(?u)` included,
ahead of the analyzer check — a plain `ArgumentException` on a runtime without that type, as 0.7.0
raised there ([#1645](https://github.com/CyrilB1531/lodestar/issues/1645),
[#1656](https://github.com/CyrilB1531/lodestar/issues/1656)).

**Properties** — `Idf` is the inverse document frequency per column, available after fitting, as a
read-only view of the fitted weights ([#1627](https://github.com/CyrilB1531/lodestar/issues/1627)).

**Example** — the same corpus as [`CountVectorizer`](Text-countvectorizer), weighted.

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
counts already exist, [`TfidfTransformer`](Text-tfidftransformer) weights them without re-reading
text. Where the vocabulary must not be held in memory,
[`HashingVectorizer`](Text-hashingvectorizer) gives that up instead.

`the` appears in all three documents above and still has a non-zero weight, which surprises
readers: with `SmoothIdf` on, the IDF of a ubiquitous term is `log(1) + 1`, not `0`. See
[`TfidfOptions`](Text-tfidfoptions).

**Applies to** — net10.0, netstandard2.0.

**See also** — [`TfidfVectorizerOptions`](Text-tfidfvectorizeroptions),
[`TfidfTransformer`](Text-tfidftransformer), [`CountVectorizer`](Text-countvectorizer), the
[vectorization guide](Text-vectorization).

## Members

| Member | What it does |
| --- | --- |
| [`TfidfVectorizer.Fit`](Text-tfidfvectorizer-fit) | Learn the vocabulary and the document frequencies. |
| [`TfidfVectorizer.FitTransform`](Text-tfidfvectorizer-fittransform) | Learn them and weight the same corpus. |
| [`TfidfVectorizer.GetFeatureNames`](Text-tfidfvectorizer-getfeaturenames) | The term each column stands for. |
| [`TfidfVectorizer.Load`](Text-tfidfvectorizer-load) | Read a fitted vectorizer back. |
| [`TfidfVectorizer.LoadAsync`](Text-tfidfvectorizer-loadasync) | The same, without blocking. |
| [`TfidfVectorizer.Save`](Text-tfidfvectorizer-save) | Write a fitted vectorizer out. |
| [`TfidfVectorizer.SaveAsync`](Text-tfidfvectorizer-saveasync) | The same, without blocking. |
| [`TfidfVectorizer.Transform`](Text-tfidfvectorizer-transform) | Weight a corpus against what was learned. |
