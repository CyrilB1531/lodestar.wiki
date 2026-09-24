> **Lodestar.Text 0.7.0.** This page is frozen at that release. Read [the current documentation](Text) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home) › [Phonetic encoding](Text-0.7.0-phonetics)

# DoubleMetaphoneCode

A word's two Double Metaphone codes.

<!-- docs-declaration -->

```csharp
public readonly record struct DoubleMetaphoneCode
```

**Example** — the two codes, and what an empty alternate means.

```csharp
using Lodestar.Text.Phonetics;

DoubleMetaphoneCode smyth = DoubleMetaphone.Encode("Smyth");
string primary = smyth.Primary;  // => SM0
string secondary = smyth.Secondary;  // => XMT

DoubleMetaphoneCode wright = DoubleMetaphone.Encode("Wright");
string one = wright.Primary;  // => RT
string alternate = wright.Secondary;  // =>
```

**Remarks** — `Secondary` is empty when the word has one reading, which is most words. The
reference repeats the primary there; empty is the convention `jellyfish`, `metaphone` and
`phonetics` share, and
[decision 0005](0005-the-proof-standard-and-the-oracle-each-family-is-frozen-from)
takes it for this API so that "has an alternate" is a property a caller can test rather than a
comparison it has to make.

Being a `record struct`, two codes compare equal by value, which makes the pair usable as a
dictionary key when grouping a corpus by sound. That is not the same as a phonetic match: equality
here is *both* codes agreeing, while two words are candidates when **any** of their codes agree.

**Applies to** — net10.0, netstandard2.0.

**See also** — [`DoubleMetaphone.Encode`](Text-0.7.0-doublemetaphone-encode),
[`DoubleMetaphone`](Text-0.7.0-doublemetaphone), [the phonetics index](Text-0.7.0-phonetics).
