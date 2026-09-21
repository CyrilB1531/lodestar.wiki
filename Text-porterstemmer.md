> **Development build.** This page describes `main`, not a released package.
> The latest published Lodestar.Text is **0.6.0** — read [its documentation](Text-0.6.0-quickstart).

[Home](Home) › [Text](Text) › [Stemming](Text-stemming)

# PorterStemmer

English stemming by Martin Porter's original 1980 algorithm.

<!-- docs-declaration -->

```csharp
public static class PorterStemmer
```

**Example** — the textbook plural.

```csharp
using Lodestar.Text.Stemming;

string stem = PorterStemmer.Stem("caresses");  // => caress
```

**Remarks** — reach for this **only to match an index that already exists**. Porter himself
replaced it with Porter2, published as Snowball and available here as
[`EnglishSnowballStemmer`](Text-englishsnowballstemmer), which is his own correction of it.
[The index page](Text-stemming) lists all six words the two disagree about.

The algorithm is five steps of suffix rules, gated on a measure of vowel-consonant alternation
rather than on named regions — the mechanism Porter2 replaced with R1 and R2. It knows only ASCII
letters, so an accented word is not something it was built to receive.

Reference behaviour is `nltk.stem.porter.PorterStemmer(mode=ORIGINAL_ALGORITHM)`, matched over
86 words.

**Applies to** — net10.0, netstandard2.0.

**See also** — [`EnglishSnowballStemmer`](Text-englishsnowballstemmer),
[the stemming index](Text-stemming).

## Members

| Member | What it does |
| --- | --- |
| [`PorterStemmer.Stem`](Text-porterstemmer-stem) | The Porter stem of one English word. |
