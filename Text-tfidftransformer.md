> **Development build.** This page describes `main`, not a released package.
> The latest published Lodestar.Text is **1.0.1** — read [its documentation](Text-1.0.1-quickstart).

[Home](Home) › [Text](Text) › [Vectorization](Text-vectorizers)

# TfidfTransformer

Counts in, TF-IDF weights out — the equivalent of
`sklearn.feature_extraction.text.TfidfTransformer`.

Takes a [`CsrMatrix`](Abstractions-csrmatrix) of counts from anywhere and reweights it, so a term appearing
in every document counts for little and one appearing in a few counts for a lot.

<!-- docs-declaration -->

```csharp
public sealed class TfidfTransformer
```

**Constructor** — `TfidfTransformer(TfidfOptions? options = null)`, whose defaults are
scikit-learn's.

**Properties** — `Idf` is the inverse document frequency learned per column, computed by fitting
whether or not [`TfidfOptions.UseIdf`](Text-tfidfoptions) is set, as a read-only view of the fitted
weights ([#1627](https://github.com/CyrilB1531/lodestar/issues/1627)); reading it before fitting
throws `InvalidOperationException`.

**Example** — counts from a [`CountVectorizer`](Text-countvectorizer), weighted afterwards.

```csharp
using Lodestar.Abstractions;
using Lodestar.Text.Vectorization;

string[] docs = ["the cat eats", "the dog eats", "the cat and the dog"];
CsrMatrix counts = new CountVectorizer().FitTransform(docs);

CsrMatrix weighted = new TfidfTransformer().FitTransform(counts);

double rowLength = weighted.RowL2Norm(0);  // => 1
```

**Remarks** — this exists separately from [`TfidfVectorizer`](Text-tfidfvectorizer) because counts
do not have to come from text. A matrix built by hand, loaded from a file, or produced by another
library can be weighted here, and that is the case the combined vectorizer cannot serve.

Where the counts *do* come from text, [`TfidfVectorizer`](Text-tfidfvectorizer) is this and a
[`CountVectorizer`](Text-countvectorizer) in one pass, and is the shorter path.

**Applies to** — net10.0, netstandard2.0.

**See also** — [`TfidfOptions`](Text-tfidfoptions), [`TfidfVectorizer`](Text-tfidfvectorizer),
[`CsrMatrix`](Abstractions-csrmatrix), the [Python equivalence table](equivalence).

## Members

| Member | What it does |
| --- | --- |
| [`TfidfTransformer.Fit`](Text-tfidftransformer-fit) | Learn the document frequencies from a count matrix. |
| [`TfidfTransformer.FitTransform`](Text-tfidftransformer-fittransform) | Learn them and weight the same matrix. |
| [`TfidfTransformer.Transform`](Text-tfidftransformer-transform) | Weight a matrix using frequencies already learned. |
