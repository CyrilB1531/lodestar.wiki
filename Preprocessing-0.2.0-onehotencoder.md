> **Lodestar.Preprocessing 0.2.0.** This page is frozen at that release. Read [the current documentation](Preprocessing) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home) › [Encoding and imputation](Preprocessing-0.2.0-encoding)

# OneHotEncoder

One column per category, at `sklearn.preprocessing.OneHotEncoder` parity.

<!-- docs-declaration -->

```csharp
public sealed class OneHotEncoder<T> where T : IComparable<T>, IEquatable<T>
```

**Type parameters** — `T` is the category type; `string` and `int` are the two the reference takes.

**Properties** — `FeatureCount` and `SampleCount` are the shape it was fitted on.
`EncodedFeatureCount` is how many columns [`Transform`](Preprocessing-0.2.0-onehotencoder-transform) produces, which
is fewer than the total number of categories when one is dropped. `Categories` is each feature's
categories, sorted — the reference's `categories_`.

**Example** — a fitted encoder reports what it will produce before it produces it.

```csharp
using Lodestar.Preprocessing;

OneHotEncoder<string> encoder = Encoders.OneHot(["a", "b", "c", "a"], featureCount: 1);

int rows = encoder.SampleCount;          // => 4
int columns = encoder.EncodedFeatureCount; // => 3
```

**Remarks** — fitted through [`Encoders.OneHot`](Preprocessing-0.2.0-encoders-onehot) rather than a static `Fit`
here: a public static on a generic type is what CA1000 refuses, and the factory infers `T`.

**Applies to** — net10.0, netstandard2.0.

**See also** — [`OneHotEncoderOptions`](Preprocessing-0.2.0-onehotencoderoptions), [`OrdinalEncoder`](Preprocessing-0.2.0-ordinalencoder).

## Members

| Member | What it does |
| --- | --- |
| [`OneHotEncoder.Transform`](Preprocessing-0.2.0-onehotencoder-transform) | Encodes a matrix as one column per category. |
