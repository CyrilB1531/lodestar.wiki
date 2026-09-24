> **Lodestar.Preprocessing 0.2.0.** This page is frozen at that release. Read [the current documentation](Preprocessing) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home) › [Splitting](Preprocessing-0.2.0-splitting)

# TrainTestSplit

A single train and test split of the rows.

<!-- docs-declaration -->

```csharp
public sealed class TrainTestSplit
```

**Properties** — `TrainIndices` is the rows to fit on and `TestIndices` the rows held out, both
ascending and both `IReadOnlyList<int>`. The two are disjoint and cover every row.

**Example** — a fifth of twenty rows.

```csharp
using Lodestar.Preprocessing;

TrainTestSplit split = Splitters.TrainTest(sampleCount: 20, testFraction: 0.2);

int fitted = split.TrainIndices.Count;             // => 16
string held = string.Join(",", split.TestIndices); // => 16,17,18,19
```

**Remarks** — the same shape as [`FoldSplit`](Preprocessing-0.2.0-foldsplit) and a different type on purpose: a
train/test split is one split, not the first of several, and returning a one-element fold list would
invite a loop that runs once.

There is no constructor: a `TrainTestSplit` comes from
[`Splitters.TrainTest`](Preprocessing-0.2.0-splitters-traintest).

**Applies to** — net10.0, netstandard2.0.

**See also** — [`Splitters.TrainTest`](Preprocessing-0.2.0-splitters-traintest), [`FoldSplit`](Preprocessing-0.2.0-foldsplit).
