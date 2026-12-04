> **Development build.** This page describes `main`, not a released package.
> The latest published Lodestar.Text is **0.7.0** — read [its documentation](Text-0.7.0-quickstart).

[Home](Home) › [Text](Text) › [Phonetic encoding](Text-phonetics)

# MatchRatingApproach

The Match Rating Approach (Western Airlines, 1977) — a codex like the other three, plus the rule
for deciding whether two codices name a match.

<!-- docs-declaration -->

```csharp
public static class MatchRatingApproach
```

**Example** — the pair from the 1977 description itself, encoded and then compared.

```csharp
using Lodestar.Text.Phonetics;

string byrne = MatchRatingApproach.Codex("Byrne");   // => BYRN
string boern = MatchRatingApproach.Codex("Boern");   // => BRN
bool? match = MatchRatingApproach.Compare("Byrne", "Boern");   // => True
```

**Remarks** — the odd one out in this namespace on two counts. First, `Compare` answers a question
the other three do not: not "what does this sound like" but "do these two sound alike", and its
answer depends on **both** codices at once — their combined length picks a stricter or looser
threshold from a fixed table, so a caller holding two codices already still needs `Compare` rather
than comparing them by hand. Second, its accepted alphabet is narrower and stricter: any alphabetic
character plus a space is accepted, and anything else — a digit, an apostrophe, a hyphen — is
**refused**: `Codex` throws `ArgumentException` and `Compare` answers `null`, where
[`Soundex`](Text-soundex), [`Metaphone`](Text-metaphone) and [`Nysiis`](Text-nysiis) accept it. The
published algorithm has no rule for what a digit sounds like, and refusing says so rather than
guessing.

Reference behaviour is `jellyfish.match_rating_codex` and `jellyfish.match_rating_comparison`
1.2.1, rule for rule — codex length included, which jellyfish measures in UTF-8 bytes —
[decision 0005](0005-the-proof-standard-and-the-oracle-each-family-is-frozen-from).

**Applies to** — net10.0, netstandard2.0.

**See also** — [`Soundex`](Text-soundex), [`Metaphone`](Text-metaphone), [`Nysiis`](Text-nysiis),
[the phonetics index](Text-phonetics).

## Members

| Member | What it does |
| --- | --- |
| [`MatchRatingApproach.Codex`](Text-matchratingapproach-codex) | The Match Rating codex of one name. |
| [`MatchRatingApproach.Compare`](Text-matchratingapproach-compare) | Whether two names' codices rate as a match. |
