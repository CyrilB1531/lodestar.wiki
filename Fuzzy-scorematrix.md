> **Development build.** This page describes `main`, not a released package.
> The latest published Lodestar.Fuzzy is **0.4.0** — read [its documentation](Fuzzy-0.4.0-migrating-from-rapidfuzz).

[Home](Home) › [Fuzzy](Fuzzy) › [Fuzzy matching](Fuzzy-matching)

# ScoreMatrix

A score for every pair of two collections — what [`Process.Cdist`](Fuzzy-process-cdist) answers with.

<!-- docs-declaration -->

```csharp
public readonly struct ScoreMatrix
```

**Properties** — `Rows` is how many queries were scored, `Columns` how many choices each was
scored against.

**Example** — the shape, one cell, and one row.

```csharp
using Lodestar.Fuzzy;

string[] queries = ["new york", "boston"];
string[] choices = ["new york mets", "boston red sox", "atlanta braves"];

ScoreMatrix scores = Process.Cdist(queries, choices);

int cells = scores.Rows * scores.Columns;              // => 6
double first = Math.Round(scores[0, 0], 4);            // => 76.1905

ReadOnlySpan<double> boston = scores.Row(1);
double bostonBest = Math.Round(boston[1], 4);          // => 60
```

**Remarks — a type rather than a bare `double[]`, because the shape is not an input here.** Every
bulk member of `Lodestar.Preprocessing` takes a `featureCount` beside its span, so a caller
already holds the width; `Cdist` derives it from the two lists, and handing back an array alone
would make the caller carry the column count next to it.

**The storage is row-major**, the layout every bulk member in this repository uses: cell
`[row, column]` lives at `row * Columns + column`, and [`ToArray`](Fuzzy-scorematrix-toarray) hands
it over in that order. [`Row`](Fuzzy-scorematrix-row) is a window onto it and copies nothing.

**Equality is on the storage, not the cells.** Two matrices are equal when they are the same
matrix; comparing two sets of scores element-wise is what `Row` is for. That keeps `Equals` `O(1)`
on a type whose whole point is to be large.

**Applies to** — net10.0, netstandard2.0.

**See also** — [`Process.Cdist`](Fuzzy-process-cdist), the [matching index](Fuzzy-matching).

## Members

| Member | What it does |
| --- | --- |
| [`ScoreMatrix.Equals`](Fuzzy-scorematrix-equals) | Whether two handles are the same matrix. |
| [`ScoreMatrix.GetHashCode`](Fuzzy-scorematrix-gethashcode) | The shape's hash. |
| [`ScoreMatrix.Row`](Fuzzy-scorematrix-row) | One query's scores, without copying. |
| [`ScoreMatrix.ToArray`](Fuzzy-scorematrix-toarray) | The whole matrix, row-major. |
