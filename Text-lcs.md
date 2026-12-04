> **Development build.** This page describes `main`, not a released package.
> The latest published Lodestar.Text is **1.0.0** — read [its documentation](Text-1.0.0-quickstart).

[Home](Home) › [Text](Text) › [Distances](Text-distances)

# Lcs

Not a score at all: the raw length of the longest run two strings have in common, which is the
building block several of the measures above are made of.

The longest run the two have in common, in two senses that answer different questions:
`SubstringLength` requires it to be contiguous, `SubsequenceLength` only that it keeps its order.
The second is what `Indel` is built on, so a subsequence length and an indel distance are the same
measurement seen twice.

## Members

| Member | What it does |
| --- | --- |
| [`Lcs.SubsequenceLength`](Text-lcs-subsequencelength) | Returns the length of the longest sequence of characters that appears in both inputs in the same |
| [`Lcs.SubstringLength`](Text-lcs-substringlength) | Returns the length of the longest **contiguous** run of characters that appears in both inputs. |
