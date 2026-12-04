> **Lodestar.Abstractions 1.0.0.** This page is frozen at that release. Read [the current documentation](Abstractions) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home) › [The shared sparse primitive](Abstractions-1.0.0-sparse)

# CsrMatrix

The compressed-sparse-row matrix every vectorizer returns: one row per document, one column per
feature, and only the non-zero entries stored.

A corpus of ten thousand documents over fifty thousand terms has five hundred million cells and
perhaps a million non-zero ones. Storing the zeros is what this layout exists to avoid, and it is
the same layout `scipy.sparse.csr_matrix` uses, so a reader who knows one knows the other.

<!-- docs-declaration -->

```csharp

public sealed class CsrMatrix
```

**Properties** — `RowCount` and `ColumnCount` are the logical shape, zeros included.
`NonZeroCount` is how many cells are actually stored. `Values` holds those cells, `ColumnIndices`
the column each one sits in, and `RowPointers` where each row starts and ends: row `i` occupies
`Values[RowPointers[i]..RowPointers[i + 1]]`. `RowPointers` therefore has `RowCount + 1` entries,
and its last is `NonZeroCount`.

**Example** — three documents, five terms, and the three arrays that describe them.

```csharp
using Lodestar.Abstractions;
using Lodestar.Text.Vectorization;

string[] docs = ["the cat eats", "the dog eats", "the cat and the dog"];
CsrMatrix counts = new CountVectorizer().FitTransform(docs);

int rows = counts.RowCount;          // => 3
int columns = counts.ColumnCount;    // => 5
int stored = counts.NonZeroCount;    // => 10

// Row 2 runs from RowPointers[2] to RowPointers[3].
int start = counts.RowPointers[2];   // => 6
int end = counts.RowPointers[3];     // => 10
```

**Remarks** — fifteen cells, ten of them stored. The five absent are `and` and `dog` from the first
document, `and` and `cat` from the second, and `eats` from the third.

The three arrays are exposed rather than hidden because reading them is often the point — feeding
another library, writing a file format, or checking what a vectorizer produced. They are the
matrix's **own** `double[]` and `int[]`, handed out without copying, so writing to one changes the
matrix. Treat them as read-only unless that is precisely what you mean.

Within a row, `ColumnIndices` is ascending in every matrix this repository builds, but the constructor
does not require it. A column stored twice in one row counts as the sum of
its entries in [`CsrMatrix.ToDense`](Abstractions-1.0.0-csrmatrix-todense), [`CsrMatrix.Multiply`](Abstractions-1.0.0-csrmatrix-multiply) and
[`CsrMatrix.TransposeMultiply`](Abstractions-1.0.0-csrmatrix-transposemultiply), which is how `scipy.sparse.csr_matrix` reads it. `Lodestar.Preprocessing`'s three sparse fits sum them too,
since `sklearn.utils.sparsefuncs` reduces through scipy.
[`CsrMatrix.RowL1Norm`](Abstractions-1.0.0-csrmatrix-rowl1norm), [`CsrMatrix.RowL2Norm`](Abstractions-1.0.0-csrmatrix-rowl2norm) and
[`CsrMatrix.NormalizeRows`](Abstractions-1.0.0-csrmatrix-normalizerows) do not: they treat each stored entry on its own, as
`sklearn.preprocessing.normalize` does, so a row storing `1` and `2` in one column has an L2 norm of `√5`, not `3`,
where `scipy.sparse.linalg.norm` would sum them first.

**Applies to** — net10.0, netstandard2.0.

**See also** — [`CountVectorizer`](Text-countvectorizer), [`SparseNorm`](Abstractions-1.0.0-sparsenorm), the
[vectorization guide](Text-vectorization), the
[Python equivalence table](equivalence).

## Members

| Member | What it does |
| --- | --- |
| [`CsrMatrix(rowCount, columnCount, values, columnIndices, rowPointers)`](Abstractions-1.0.0-csrmatrix-constructor) | Builds a matrix from its three arrays, refusing any that do not describe one. |
| [`CsrMatrix.CreateUnchecked`](Abstractions-1.0.0-csrmatrix-createunchecked) | Builds a matrix without the structural pass, for arrays valid by construction. |
| [`CsrMatrix.Multiply`](Abstractions-1.0.0-csrmatrix-multiply) | The matrix times a dense vector, or times a dense block. |
| [`CsrMatrix.TransposeMultiply`](Abstractions-1.0.0-csrmatrix-transposemultiply) | The transposed matrix times a dense block, without building the transpose. |
| [`CsrMatrix.NormalizeRows`](Abstractions-1.0.0-csrmatrix-normalizerows) | Divide every row by its own norm, in place. |
| [`CsrMatrix.RowL1Norm`](Abstractions-1.0.0-csrmatrix-rowl1norm) | The sum of one row's absolute values. |
| [`CsrMatrix.RowL2Norm`](Abstractions-1.0.0-csrmatrix-rowl2norm) | The Euclidean length of one row. |
| [`CsrMatrix.ToDense`](Abstractions-1.0.0-csrmatrix-todense) | The same matrix with its zeros written out. |
