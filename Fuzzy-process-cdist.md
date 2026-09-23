> **Development build.** This page describes `main`, not a released package.
> The latest published Lodestar.Fuzzy is **0.4.0** — read [its documentation](Fuzzy-0.4.0-migrating-from-rapidfuzz).

[Home](Home) › [Fuzzy](Fuzzy) › [Fuzzy matching](Fuzzy-matching)

# Process.Cdist

Scores every query against every choice, at `rapidfuzz.process.cdist` parity.

<!-- docs-declaration -->

```csharp
public static ScoreMatrix Cdist(IReadOnlyList<string> queries, IReadOnlyList<string> choices, Func<string, string, double> scorer = null, double scoreCutoff = 0)
```

**Parameters** — `queries` are the rows and `choices` the columns. `scorer` returns a similarity
in `[0, 100]`; `null` takes [`Fuzz.Ratio`](Fuzzy-fuzz-ratio). `scoreCutoff` is the minimum score
reported — a cell below it reads `0` rather than being dropped.

**Returns** — a [`ScoreMatrix`](Fuzzy-scorematrix) of `queries.Count` rows by `choices.Count` columns.

**Exceptions** — `ArgumentNullException` when either list is null. `ArgumentOutOfRangeException`
when the matrix would hold more than `int.MaxValue` scores.

**Example** — three queries against four choices, read by the pair that matters.

```csharp
using Lodestar.Fuzzy;

string[] queries = ["new york", "boston", "atlanta falcons"];
string[] choices = ["new york mets", "boston red sox", "atlanta braves", "brooklyn nets"];

ScoreMatrix scores = Process.Cdist(queries, choices);

int rows = scores.Rows;                              // => 3
int columns = scores.Columns;                        // => 4
double bostonAgainstItsOwn = Math.Round(scores[1, 1], 4);   // => 60
```

**Remarks — the default scorer is [`Fuzz.Ratio`](Fuzzy-fuzz-ratio), and
[`Process.Extract`](Fuzzy-process-extract)'s is [`Fuzz.WRatio`](Fuzzy-fuzz-wratio).** That
inconsistency is deliberate: `rapidfuzz.process.cdist` defaults to `fuzz.ratio` where
`rapidfuzz.process.extract` defaults to `WRatio`, and a caller porting a `cdist` call is the
caller this member exists for. **Pass the scorer explicitly** if you want the two members of this
package to agree, and read the
[Python equivalence table](equivalence) for the other two spellings that differ.

**The cutoff zeroes rather than filters**, which is again the reference's meaning and the opposite
of [`Extract`](Fuzzy-process-extract)'s. A matrix has a cell for every pair whatever it scores, so
there is nothing to drop; what a cutoff can do is refuse to report a score, and `0` is how both
sides say that.

**Every pair is scored**, so the cutoff buys no time here. `Extract` can stop caring about a
candidate once it is out of the running; a matrix cannot, because every cell is an answer
somebody asked for.

**It is not the reference's speed on the cheap scorers, and the shape of the gap is worth
knowing.** `cdist` builds each query's bit-parallel equality table once and scans every choice
against it; [`Fuzz.Ratio`](Fuzzy-fuzz-ratio) takes two strings and rebuilds that table per pair.
Measured over a 200 × 200 matrix on a Ryzen 7 8700G: with `Ratio` this is **0.15×** the reference
(1.575 ms against 0.229), and with [`WRatio`](Fuzzy-fuzz-wratio) it is **1.02×** — level. The deficit
is the per-pair fixed cost, which an expensive scorer amortises away and a cheap one does not.
[Issue #1130](https://github.com/CyrilB1531/lodestar/issues/1130) carries the reusable pattern
that would close it, and the release order it needs.

**Against .NET, there is nothing to lose to**: the maintained incumbent publishes no matrix call,
and calling its `ExtractAll` once per query is 2.3× slower than this at 200 × 200, allocating 15×
as much.

**Applies to** — net10.0, netstandard2.0.

**See also** — [`ScoreMatrix`](Fuzzy-scorematrix), [`Process.Extract`](Fuzzy-process-extract),
[`Fuzz`](Fuzzy-fuzz), the [matching index](Fuzzy-matching), the
[Python equivalence table](equivalence).
