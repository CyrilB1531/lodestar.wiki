> **Development build.** This page describes `main`, not a released package.
> The latest published Lodestar.Text is **0.7.0** — read [its documentation](Text-0.7.0-quickstart).

[Home](Home) › [Text](Text) › [Vectorization](Text-vectorizers)

# HashingVectorizer.FitTransform

The same as [`Transform`](Text-hashingvectorizer-transform) — there is nothing to fit.

<!-- docs-declaration -->

```csharp

public CsrMatrix FitTransform(IEnumerable<string> documents)
```

**Parameters** — `documents` is the corpus to vectorize.

**Returns** — [`CsrMatrix`](Abstractions-csrmatrix), identical to what
[`Transform`](Text-hashingvectorizer-transform) returns for the same input.

**Exceptions** — `ArgumentNullException` when `documents` is null. `ArgumentException` when `documents` holds a null document.

**Example** — the two calls agree, which is the whole content of this member.

```csharp
using Lodestar.Abstractions;
using Lodestar.Text.Vectorization;

string[] docs = ["the cat eats", "the dog eats"];
var hv = new HashingVectorizer(new HashingVectorizerOptions { NumFeatures = 16 });

CsrMatrix fitted = hv.FitTransform(docs);
CsrMatrix transformed = hv.Transform(docs);

bool same = fitted.NonZeroCount == transformed.NonZeroCount;  // => True
```

**Remarks** — it exists so that the three vectorizers can be swapped for one another without the
calling code changing shape. Code written against `FitTransform` works with all three; code that
also calls `Fit` does not, because this type has none.

scikit-learn's `HashingVectorizer` carries a `fit` for the same reason — its pipeline API requires
one — and it likewise does nothing.

**Applies to** — net10.0, netstandard2.0.

**See also** — [`HashingVectorizer.Transform`](Text-hashingvectorizer-transform),
[`CountVectorizer.FitTransform`](Text-countvectorizer-fittransform).
