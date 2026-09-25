> **Development build.** This page describes `main`, not a released package.
> The latest published Lodestar.Preprocessing is **0.2.0** — read [its documentation](Preprocessing-0.2.0-binencoding).

[Home](Home) › [Preprocessing](Preprocessing) › [Encoding and imputation](Preprocessing-encoding)

# OneHotEncoderOptions

Which category [`OneHotEncoder`](Preprocessing-onehotencoder) drops, and what it does with an unseen value.

<!-- docs-declaration -->

```csharp
public sealed record OneHotEncoderOptions
```

**Properties** — `Drop` chooses which category loses its column, and `Unknown` what happens to a
value the fit never saw — `sklearn.preprocessing.OneHotEncoder`'s `drop` and `handle_unknown`, same
defaults.

**Example** — `IfBinary` drops the first category only where the feature has exactly two.

```csharp
using Lodestar.Preprocessing;

var options = new OneHotEncoderOptions { Drop = CategoryDrop.IfBinary };

OneHotEncoder<string> binary = Encoders.OneHot(["y", "n", "y"], 1, options);
OneHotEncoder<string> three = Encoders.OneHot(["a", "b", "c"], 1, options);

int binaryColumns = binary.EncodedFeatureCount;  // => 1
int threeColumns = three.EncodedFeatureCount;    // => 3
```

**Remarks** — the two settings interact: an ignored unknown encodes to all zeros, and so does a
dropped first category, so a row of zeros means either. [`Transform`](Preprocessing-onehotencoder-transform)
says so with the example.

**Applies to** — net10.0, netstandard2.0.

**See also** — [`CategoryDrop`](Preprocessing-categorydrop), [`UnknownCategory`](Preprocessing-unknowncategory).
