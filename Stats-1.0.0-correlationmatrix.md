> **Lodestar.Stats 1.0.0.** This page is frozen at that release. Read [the current documentation](Stats) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home) › [Hypothesis tests](Stats-1.0.0-tests)

# CorrelationMatrix

A correlation between every pair of variables, and the p-value of each.

<!-- docs-declaration -->

```csharp
public sealed record CorrelationMatrix(int VariableCount, double[] Statistics, double[] PValues)
```

**Properties** — `VariableCount` is the side of both matrices. `Statistics` and `PValues` are
row-major: entry `i × VariableCount + j` relates variable `i` to variable `j`, and the diagonal is
each variable against itself.

**Example** — reading one entry, and its mirror.

```csharp
using Lodestar.Stats;

// Six observations of three variables, row by row.
double[] data =
[
    1.2, 3.4, 10.0,
    2.3, 3.1, 8.0,
    3.1, 4.8, 9.5,
    4.0, 4.2, 6.1,
    5.5, 6.9, 4.0,
    6.1, 6.0, 3.3,
];

CorrelationMatrix matrix = Spearman.Matrix(data, 3);
int k = matrix.VariableCount;

double firstThird = Math.Round(matrix.Statistics[(0 * k) + 2], 6);   // => -0.942857
double thirdFirst = Math.Round(matrix.Statistics[(2 * k) + 0], 6);   // => -0.942857
```

**Remarks** — what `scipy.stats.spearmanr` returns for a 2-D array, as two square matrices here
flattened. Equality compares the matrices value by value, as [`AndersonResult`](Stats-1.0.0-andersonresult)
compares its tables.

`Statistics` and `PValues` are taken and exposed as they are, not copied: writing
to one changes this record and what it equals, and every holder of the same array, a `with` copy
included ([#1305](https://github.com/CyrilB1531/lodestar/issues/1305)).

**Applies to** — net10.0, netstandard2.0.

**See also** — [`Spearman.Matrix`](Stats-1.0.0-spearman-matrix).

## Members

| Member | What it does |
| --- | --- |
| [`CorrelationMatrix.Equals`](Stats-1.0.0-correlationmatrix-equals) | Compares the size and both matrices, value by value. |
| [`CorrelationMatrix.GetHashCode`](Stats-1.0.0-correlationmatrix-gethashcode) | Hashes the size. |
