> **Lodestar.Text 0.4.0.** This page is frozen at that release. Read [the current documentation](Text) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

# CsrMatrix.NormalizeRows

Divide every row by its own norm, in place.

<!-- docs-declaration -->

```csharp
public void NormalizeRows(SparseNorm norm)
```

**Parameters** — `norm` is which norm to divide by: [`SparseNorm.L1`](Text-0.4.0-sparsenorm) for a row
that sums to `1`, or `SparseNorm.L2` for a row of unit Euclidean length.

**Returns** — nothing. **The matrix is modified in place**, which is what makes it cheap and what
makes it a trap: a caller holding another reference to the same matrix sees the change.

**Example** — after normalizing, every row's norm is `1`.

```csharp
using Lodestar.Text.Vectorization;

string[] docs = ["the cat eats", "the dog eats", "the cat and the dog"];

CsrMatrix unit = new CountVectorizer().FitTransform(docs);
unit.NormalizeRows(SparseNorm.L2);
double length = unit.RowL2Norm(0);  // => 1

CsrMatrix shares = new CountVectorizer().FitTransform(docs);
shares.NormalizeRows(SparseNorm.L1);
double mass = shares.RowL1Norm(2);  // => 1
```

**Remarks** — in place rather than returning a copy, because the matrix is the large object in
this namespace and copying it to change every value would double the memory for no benefit. Where
a copy is wanted, transform the corpus again — vectorizing is cheaper than it looks, and the
alternative is a copy nobody asked for on the common path.

A row that is entirely zero has no norm to divide by and is **left alone** rather than producing
`NaN`. That is scikit-learn's choice too, and it is the reason an empty document does not poison a
matrix.

[`TfidfVectorizer`](Text-0.4.0-tfidfvectorizer) already normalizes, by
[`TfidfOptions.Norm`](Text-0.4.0-tfidfoptions); calling this on its output normalizes twice, which for L2
is a no-op and for L1 is not.

**Applies to** — net10.0, netstandard2.0.

**See also** — [`SparseNorm`](Text-0.4.0-sparsenorm), [`CsrMatrix.RowL2Norm`](Text-0.4.0-csrmatrix-rowl2norm),
[`TfidfOptions`](Text-0.4.0-tfidfoptions).
