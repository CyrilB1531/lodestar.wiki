> **Lodestar.Preprocessing 0.2.0.** This page is frozen at that release. Read [the current documentation](Preprocessing) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home) › [Encoding and imputation](Preprocessing-0.2.0-encoding)

# Encoders

Fits the categorical encoders.

<!-- docs-declaration -->

```csharp
public static class Encoders
```

**Example** — one feature of three categories, one column each.

```csharp
using Lodestar.Preprocessing;

string[] values = ["b", "a", "c", "a"];

OneHotEncoder<string> encoder = Encoders.OneHot(values, featureCount: 1);

string categories = string.Join(",", encoder.Categories[0]);  // => a,b,c
string first = string.Join(",", encoder.Transform(["b"]));    // => 0,1,0
```

**Remarks** — a static factory rather than a `Fit` on each encoder, for two reasons. A public static
member on a generic type is what CA1000 refuses; and inference reads better —
`Encoders.OneHot(values, 1)` against `OneHotEncoder<string>.Fit(values, 1)`. It is the shape
[`Splitters`](Preprocessing-0.2.0-splitters) already has in this package.

**One element type per call**, which is what a 2-D array carries in the reference too: a caller with
a string column and an integer column makes two calls and concatenates the results. The type decides
the category order — strings sort by code point, integers as numbers — and that order decides the
columns.

**Applies to** — net10.0, netstandard2.0.

**See also** — [`OneHotEncoder`](Preprocessing-0.2.0-onehotencoder), [`OrdinalEncoder`](Preprocessing-0.2.0-ordinalencoder),
[`LabelEncoder`](Preprocessing-0.2.0-labelencoder), [`SimpleImputer`](Preprocessing-0.2.0-simpleimputer), the
[encoding index](Preprocessing-0.2.0-encoding).

## Members

| Member | What it does |
| --- | --- |
| [`Encoders.OneHot`](Preprocessing-0.2.0-encoders-onehot) | Fits a one-hot encoder on a row-major matrix of categories. |
| [`Encoders.Ordinal`](Preprocessing-0.2.0-encoders-ordinal) | Fits an ordinal encoder on the same. |
| [`Encoders.Label`](Preprocessing-0.2.0-encoders-label) | Fits a label encoder on one column of labels. |
