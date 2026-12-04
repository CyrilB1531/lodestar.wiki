> **Lodestar.Text 1.0.0.** This page is frozen at that release. Read [the current documentation](Text) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home)

# Core — `Lodestar.Text`

The `Lodestar.Text` namespace itself holds one type, and it is one every other namespace in the
package takes as a parameter: [`TextElement`](Text-1.0.0-textelement), which says what counts as **one
character**.

That question has two answers in .NET and they disagree wherever text leaves the Basic
Multilingual Plane — an emoji, an ancient script, a rare CJK ideograph. A `string` is a sequence of
UTF-16 code units, and such a character occupies **two** of them. Treating those two as separate
characters is fast and is what .NET does by default; treating them as one is what Python does, and
what a user comparing two names would expect.

Every distance in [`Lodestar.Text.Distances`](Text-1.0.0-distances) takes this as its last parameter, so
the choice is made per call rather than per process.

## Types

| Type | What it is |
| --- | --- |
| [`TextElement`](Text-1.0.0-textelement) | Whether one character means a UTF-16 unit or a code point. |

## See also

- [Distances](Text-1.0.0-distances) — every member that takes a `TextElement`.
- [Python → C# equivalence](equivalence) — where the code-point mode is what matches.
