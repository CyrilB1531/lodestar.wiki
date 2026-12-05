> **Lodestar.Fuzzy 1.0.0.** This page is frozen at that release. Read [the current documentation](Fuzzy) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home) › [Fuzzy matching](Fuzzy-1.0.0-matching)

# Process

One query against many candidates.

<!-- docs-declaration -->

```csharp
public static class Process
```

**Example** — the two best of four.

```csharp
using Lodestar.Fuzzy;

string[] choices = ["apple pie", "apple tart", "banana bread", "cherry pie"];

IReadOnlyList<ExtractResult> best = Process.Extract("apple pie", choices, limit: 2);

int returned = best.Count;  // => 2
double top = best[0].Score;  // => 100
```

**Remarks** — the equivalent of rapidfuzz's `process.extract` and `process.extractOne`, scoring
with [`Fuzz.WRatio`](Fuzzy-1.0.0-fuzz-wratio) unless a scorer is passed. Which scorer is the decision that
matters most, and [the matching index](Fuzzy-1.0.0-matching) is where that decision is laid out.

Both members take a `scoreCutoff`, and it is not merely a filter: candidates below it are dropped,
so `ExtractOne` can return **nothing**.

**Applies to** — net10.0, netstandard2.0.

**See also** — [`Fuzz`](Fuzzy-1.0.0-fuzz), [`ExtractResult`](Fuzzy-1.0.0-extractresult),
[`Deduplicator`](Fuzzy-1.0.0-deduplicator).

## Members

| Member | What it does |
| --- | --- |
| [`Process.Extract`](Fuzzy-1.0.0-process-extract) | The best candidates, ranked. |
| [`Process.Cdist`](Fuzzy-1.0.0-process-cdist) | Every query against every choice. |
| [`Process.ExtractOne`](Fuzzy-1.0.0-process-extractone) | The single best, or nothing. |
