> **Lodestar.Text 1.0.1.** This page is frozen at that release. Read [the current documentation](Text) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home) › [Phonetic encoding](Text-1.0.1-phonetics)

# Nysiis

NYSIIS — the New York State Identification and Intelligence System encoding, built for names.

<!-- docs-declaration -->

```csharp
public static class Nysiis
```

**Example** — the pair Soundex cannot separate, separated.

```csharp
using Lodestar.Text.Phonetics;

string robert = Nysiis.Encode("Robert");  // => RABAD
string rupert = Nysiis.Encode("Rupert");  // => RAPAD
```

**Remarks** — the finest of the three. Over the 402-word corpus all three are pinned to, only
[13 words share a code](Text-1.0.1-phonetics) with another — against 101 under
[`Soundex`](Text-1.0.1-soundex). It keeps letters rather than digits and keeps most of the word, so two
names have to be genuinely close before it calls them equal.

That makes it the right default when a **wrong** match costs more than a missed one: deduplicating
a customer list, say, where merging two real people is worse than leaving a duplicate.

This is the **modern, non-truncated variant** — the original NYSIIS capped the code at six
characters, and that cap is not applied here, which is why a code can run to eleven.

Reference behaviour is `jellyfish.nysiis` 1.2.1, rule for rule on any input,
[decision 0005](0005-the-proof-standard-and-the-oracle-each-family-is-frozen-from).

**Applies to** — net10.0, netstandard2.0.

**See also** — [`Soundex`](Text-1.0.1-soundex), [`Metaphone`](Text-1.0.1-metaphone),
[the phonetics index](Text-1.0.1-phonetics).

## Members

| Member | What it does |
| --- | --- |
| [`Nysiis.Encode`](Text-1.0.1-nysiis-encode) | The NYSIIS code of one name. |
