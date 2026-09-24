> **Lodestar.Text 0.7.0.** This page is frozen at that release. Read [the current documentation](Text) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home) › [Stemming](Text-0.7.0-stemming)

# PorterStemmer.Stem

The Porter stem of one English word.

<!-- docs-declaration -->

```csharp
public static string Stem(string word)
```

**Parameters** — `word` is a single word, not a sentence. It is lowercased before the first step
runs.

**Returns** — `string`, the stem, always lowercase.

**Exceptions** — `ArgumentNullException` when `word` is `null`. An empty string is returned
unchanged, as is any word of two characters or fewer.

**Example** — the same word under both English stemmers, which is the only reason to prefer this
one.

```csharp
using Lodestar.Text.Stemming;

string original = PorterStemmer.Stem("ties");  // => ti
string revised = EnglishSnowballStemmer.Stem("ties");  // => tie
```

**Remarks** — `ti` is not a mistake in this implementation; it is what the 1980 algorithm
specifies, and `nltk` returns it too. Preserving that is the point of shipping the original at
all. If the answer looks wrong, the fix is
[`EnglishSnowballStemmer.Stem`](Text-0.7.0-englishsnowballstemmer-stem), not a patch here.

Only ASCII letters are treated as letters. Accented input is neither rejected nor folded — it is
simply not what the rules were written for, and another language's stemmer is the right answer for
another language's text.

**Applies to** — net10.0, netstandard2.0.

**See also** — [`PorterStemmer`](Text-0.7.0-porterstemmer),
[`EnglishSnowballStemmer.Stem`](Text-0.7.0-englishsnowballstemmer-stem),
[the stemming index](Text-0.7.0-stemming).
