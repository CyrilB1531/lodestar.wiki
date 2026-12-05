> **Development build.** This page describes `main`, not a released package.
> The latest published Lodestar.Fuzzy is **1.0.0** — read [its documentation](Fuzzy-1.0.0-migrating-from-rapidfuzz).

[Home](Home) › [Fuzzy](Fuzzy) › [Fuzzy matching](Fuzzy-matching)

# ExtractResult.GetHashCode

A hash consistent with the generated equality, with every `NaN` hashed alike.

<!-- docs-declaration -->

```csharp
public int GetHashCode()
```

**Returns** — a hash over every member, each `double` through one rule that sends every `NaN` to
the same value.

**Example** — a `NaN` and its negation are different bit patterns, and still equal and hash alike.

```csharp
using Lodestar.Fuzzy;

ExtractResult left = new("apple", double.NaN, 0);
ExtractResult right = new("apple", -double.NaN, 0);

bool equal = left.Equals(right);                          // => True
bool alike = left.GetHashCode() == right.GetHashCode();  // => True
```

**Remarks** — the equality stays the one the compiler generates, under which every `NaN` equals
every other. .NET Framework, Mono and Unity hash a `NaN`'s sign and payload bits, so without this
override two equal values could hash apart there and miss each other in a `Dictionary` or a
`HashSet` ([#1285](https://github.com/CyrilB1531/lodestar/issues/1285)).

**Applies to** — net10.0, netstandard2.0.

**See also** — [`ExtractResult`](Fuzzy-extractresult).
