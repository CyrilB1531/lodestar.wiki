> **Lodestar.Text 0.7.0.** This page is frozen at that release. Read [the current documentation](Text) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home) › [Vectorization](Text-0.7.0-vectorizers)

# CountVectorizer.FitTransform

Learn the vocabulary and count the same corpus, in one pass.

<!-- docs-declaration -->

```csharp

public CsrMatrix FitTransform(IEnumerable<string> documents)
```

**Parameters** — `documents` is the corpus, both learned from and counted.

**Returns** — [`CsrMatrix`](Abstractions-csrmatrix), one row per document and one column per learned term.

**Exceptions** — `ArgumentNullException` when `documents` is null. `ArgumentException` when `documents` holds a null document. `InvalidOperationException` when [`MaxDf`](Text-0.7.0-countvectorizeroptions) corresponds to fewer documents than
[`MinDf`](Text-0.7.0-countvectorizeroptions) over this corpus, as scikit-learn refuses. A corpus that leaves no terms does **not**
throw: it yields a model of zero columns, which every later transform will produce empty
rows against.

**Example** — the whole corpus at once.

```csharp
using Lodestar.Abstractions;
using Lodestar.Text.Vectorization;

string[] docs = ["the cat eats", "the dog eats", "the cat and the dog"];

CsrMatrix counts = new CountVectorizer().FitTransform(docs);

int rows = counts.RowCount;         // => 3
int stored = counts.NonZeroCount;   // => 10
```

**Remarks** — equivalent to [`Fit`](Text-0.7.0-countvectorizer-fit) then
[`Transform`](Text-0.7.0-countvectorizer-transform) **on the same corpus**, and not equivalent to fitting
one corpus and transforming another. It exists because that is the common case and because doing
it in one pass avoids enumerating the corpus twice — which matters when the corpus is a lazy
sequence read from disk.

The fit is kept, so the vectorizer can go on to transform further corpora afterwards.

**Applies to** — net10.0, netstandard2.0.

**See also** — [`CountVectorizer.Fit`](Text-0.7.0-countvectorizer-fit),
[`CountVectorizer.Transform`](Text-0.7.0-countvectorizer-transform), [`CsrMatrix`](Abstractions-csrmatrix).
