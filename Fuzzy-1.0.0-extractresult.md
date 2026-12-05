> **Lodestar.Fuzzy 1.0.0.** This page is frozen at that release. Read [the current documentation](Fuzzy) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home) › [Fuzzy matching](Fuzzy-1.0.0-matching)

# ExtractResult

One candidate's choice, score and index.

<!-- docs-declaration -->

```csharp
public readonly record struct ExtractResult
```

**Properties** — `Choice` is the candidate string, `Score` its similarity in `[0, 100]`, and
`Index` its position in the list that was searched.

**Example** — the best of several candidates, traced back to its row.

```csharp
using Lodestar.Fuzzy;

string[] choices = ["apple pie", "apple tart", "banana bread", "cherry pie"];

ExtractResult? best = Process.ExtractOne("appel pie", choices);

string choice = best?.Choice;  // => apple pie
int index = best?.Index ?? -1;  // => 0
```

**Remarks** — `Index` is what makes the result usable. Candidates usually come from a list of
records rather than a list of strings, and the score alone cannot say **which record** matched —
matching the string back by value fails the moment two records share one.

A `readonly record struct`, so it is copied rather than referenced and compares by value.

**Applies to** — net10.0, netstandard2.0.

**See also** — [`Process.Extract`](Fuzzy-1.0.0-process-extract),
[`Process.ExtractOne`](Fuzzy-1.0.0-process-extractone).

## Members

| Member | What it does |
| --- | --- |
| [`ExtractResult.GetHashCode`](Fuzzy-1.0.0-extractresult-gethashcode) | A hash consistent with the equality, every `NaN` alike. |
| [`ExtractResult.GetHashCode`](Fuzzy-1.0.0-extractresult-gethashcode) | A hash consistent with the equality, every `NaN` alike. |
