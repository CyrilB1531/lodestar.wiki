> **Lodestar.Text 0.7.0.** This page is frozen at that release. Read [the current documentation](Text) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home) › [Stemming](Text-0.7.0-stemming)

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
[`EnglishSnowballStemmer`](Text-0.7.0-englishsnowballstemmer), which is his own correction of it.
[The index page](Text-0.7.0-stemming) lists all six words the two disagree about.

The algorithm is five steps of suffix rules, gated on a measure of vowel-consonant alternation
rather than on named regions — the mechanism Porter2 replaced with R1 and R2. It knows only ASCII
letters, so an accented word is not something it was built to receive.

Reference behaviour is `nltk.stem.porter.PorterStemmer(mode=ORIGINAL_ALGORITHM)`, matched over
86 words.

**Applies to** — net10.0, netstandard2.0.

**See also** — [`EnglishSnowballStemmer`](Text-0.7.0-englishsnowballstemmer),
[the stemming index](Text-0.7.0-stemming).

## Members

| Member | What it does |
| --- | --- |
| [`PorterStemmer.Stem`](Text-0.7.0-porterstemmer-stem) | The Porter stem of one English word. |
