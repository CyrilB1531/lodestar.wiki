> **Lodestar.Text 1.0.0.** This page is frozen at that release. Read [the current documentation](Text) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home) › [Vectorization](Text-1.0.0-vectorizers)

# CountVectorizer.FitTransform

Learn the vocabulary and count the same corpus, in one pass.

<!-- docs-declaration -->

```csharp

public CsrMatrix FitTransform(IEnumerable<string> documents)
```

**Parameters** — `documents` is the corpus, both learned from and counted.

**Returns** — [`CsrMatrix`](Abstractions-csrmatrix), one row per document and one column per learned term.

**Exceptions** — `ArgumentNullException` when `documents` is null. `ArgumentException` when `documents` holds a null document. `InvalidOperationException` when the corpus yields no term at all — every document empty or
made only of stop words — when [`MinDf`](Text-1.0.0-countvectorizeroptions) and
[`MaxDf`](Text-1.0.0-countvectorizeroptions) leave no term, or when `MaxDf` corresponds to fewer
documents than `MinDf`: scikit-learn raises `ValueError` for each, and so there is no model of
zero columns.

**Example** — the whole corpus at once.

```csharp
using Lodestar.Abstractions;
using Lodestar.Text.Vectorization;

string[] docs = ["the cat eats", "the dog eats", "the cat and the dog"];

CsrMatrix counts = new CountVectorizer().FitTransform(docs);

int rows = counts.RowCount;         // => 3
int stored = counts.NonZeroCount;   // => 10
```

**Remarks** — equivalent to [`Fit`](Text-1.0.0-countvectorizer-fit) then
[`Transform`](Text-1.0.0-countvectorizer-transform) **on the same corpus**, and not equivalent to fitting
one corpus and transforming another. It exists because that is the common case and because doing
it in one pass avoids enumerating the corpus twice — which matters when the corpus is a lazy
sequence read from disk.

The fit is kept, so the vectorizer can go on to transform further corpora afterwards.

**Applies to** — net10.0, netstandard2.0.

**See also** — [`CountVectorizer.Fit`](Text-1.0.0-countvectorizer-fit),
[`CountVectorizer.Transform`](Text-1.0.0-countvectorizer-transform), [`CsrMatrix`](Abstractions-csrmatrix).
