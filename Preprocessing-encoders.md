> **Development build.** This page describes `main`, not a released package.
> The latest published Lodestar.Preprocessing is **1.0.0** — read [its documentation](Preprocessing-1.0.0-Lodestar.Preprocessing).

[Home](Home) › [Preprocessing](Preprocessing) › [Encoding and imputation](Preprocessing-encoding)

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
[`Splitters`](Preprocessing-splitters) already has in this package.

**One element type per call**, which is what a 2-D array carries in the reference too: a caller with
a string column and an integer column makes two calls and concatenates the results. The type decides
the category order — strings sort by code point, integers as numbers — and that order decides the
columns.

**Applies to** — net10.0, netstandard2.0.

**See also** — [`OneHotEncoder`](Preprocessing-onehotencoder), [`OrdinalEncoder`](Preprocessing-ordinalencoder),
[`LabelEncoder`](Preprocessing-labelencoder), [`SimpleImputer`](Preprocessing-simpleimputer), the
[encoding index](Preprocessing-encoding).

## Members

| Member | What it does |
| --- | --- |
| [`Encoders.OneHot`](Preprocessing-encoders-onehot) | Fits a one-hot encoder on a row-major matrix of categories. |
| [`Encoders.Ordinal`](Preprocessing-encoders-ordinal) | Fits an ordinal encoder on the same. |
| [`Encoders.Label`](Preprocessing-encoders-label) | Fits a label encoder on one column of labels. |
