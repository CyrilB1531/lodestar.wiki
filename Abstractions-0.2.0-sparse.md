> **Lodestar.Abstractions 0.2.0.** This page is frozen at that release. Read [the current documentation](Abstractions) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home)

# The shared sparse primitive — `Lodestar.Abstractions`

Text vectorization produces a matrix that is almost entirely zeros: a thousand documents over a
twenty-thousand-word vocabulary is twenty million cells of which perhaps forty thousand are not
zero. [`CsrMatrix`](Abstractions-0.2.0-csrmatrix) stores the forty thousand.

It lives in a package of its own because more than one package needs it and they do not need each
other. `Lodestar.Text`'s vectorizers produce one; a decomposition consumes one; neither should
oblige a caller to take the other's distances, stemmers, tokenizers and JSON.
[Decision 0003](0003-the-package-layout-tiers-boundaries-and-edges) records that
move and what it cost.

The package is deliberately small and has no dependencies. It holds one class and one enum, no I/O,
and nothing to configure.

## Compressed sparse row, in one paragraph

Three arrays. `Values` holds the non-zero cells, row by row. `ColumnIndices` holds the column each
one sits in, ascending within a row. `RowPointers` has `RowCount + 1` entries and delimits the
rows: row `i` occupies the values from `RowPointers[i]` up to `RowPointers[i + 1]`. Reading a row
is a slice; reading a column is not, which is what makes the two products below the operations
worth having.

| Member | What it does |
| --- | --- |
| [`CsrMatrix`](Abstractions-0.2.0-csrmatrix) | The matrix: three arrays, and what the layout guarantees. |
| [`CsrMatrix.Multiply`](Abstractions-0.2.0-csrmatrix-multiply) | The matrix times a dense vector, or times a dense block. |
| [`CsrMatrix.TransposeMultiply`](Abstractions-0.2.0-csrmatrix-transposemultiply) | The transposed matrix times a dense block, without building the transpose. |
| [`CsrMatrix.NormalizeRows`](Abstractions-0.2.0-csrmatrix-normalizerows) | Divide every row by its own norm, in place. |
| [`CsrMatrix.RowL1Norm`](Abstractions-0.2.0-csrmatrix-rowl1norm) | The sum of one row's absolute values. |
| [`CsrMatrix.RowL2Norm`](Abstractions-0.2.0-csrmatrix-rowl2norm) | The Euclidean length of one row. |
| [`CsrMatrix.ToDense`](Abstractions-0.2.0-csrmatrix-todense) | The same matrix with its zeros written out. |
| [`SparseNorm`](Abstractions-0.2.0-sparsenorm) | Which norm `CsrMatrix.NormalizeRows` divides each row by. |
