> **Lodestar.Text 0.7.0.** This page is frozen at that release. Read [the current documentation](Text) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home) › [Vectorization](Text-0.7.0-vectorizers)

# TfidfVectorizer.FitTransform

Learn the vocabulary and frequencies, and weight the same corpus.

<!-- docs-declaration -->

```csharp

public CsrMatrix FitTransform(IEnumerable<string> documents)
```

**Parameters** — `documents` is the corpus, both learned from and weighted.

**Returns** — [`CsrMatrix`](Abstractions-csrmatrix), one row per document, weighted and normalized by
[`TfidfOptions.Norm`](Text-0.7.0-tfidfoptions).

**Exceptions** — `ArgumentNullException` when `documents` is null. `ArgumentException` when `documents` holds a null document. `InvalidOperationException` when [`MaxDf`](Text-0.7.0-countvectorizeroptions) corresponds to fewer documents than
[`MinDf`](Text-0.7.0-countvectorizeroptions) over this corpus, as scikit-learn refuses. A corpus that leaves no terms does **not**
throw: it yields a model of zero columns, which every later transform will produce empty
rows against.

**Example** — the whole corpus in one call, which is the usual way in.

```csharp
using Lodestar.Abstractions;
using Lodestar.Text.Vectorization;

string[] docs = ["the cat eats", "the dog eats", "the cat and the dog"];

CsrMatrix weighted = new TfidfVectorizer().FitTransform(docs);

int rows = weighted.RowCount;         // => 3
int columns = weighted.ColumnCount;   // => 5
```

**Remarks** — equivalent to [`Fit`](Text-0.7.0-tfidfvectorizer-fit) then
[`Transform`](Text-0.7.0-tfidfvectorizer-transform) on the same corpus, in one enumeration rather than
two. It is not equivalent to fitting one corpus and transforming another, and the difference is
not cosmetic here: the document frequencies would come from the wrong corpus.

**Applies to** — net10.0, netstandard2.0.

**See also** — [`TfidfVectorizer.Fit`](Text-0.7.0-tfidfvectorizer-fit),
[`TfidfTransformer.FitTransform`](Text-0.7.0-tfidftransformer-fittransform), [`CsrMatrix`](Abstractions-csrmatrix).
