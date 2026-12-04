> **Lodestar.Text 1.0.0.** This page is frozen at that release. Read [the current documentation](Text) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home)

# Persistence — `Lodestar.Text.Persistence`

A fitted vectorizer is worth saving: the vocabulary and the document frequencies came from a
training corpus, and that corpus may not be around later. `Lodestar.Text.Persistence` holds the
one type that governs reading such a file back —
[`ArtifactLoadOptions`](Text-1.0.0-artifactloadoptions), the bounds a load is held to.

## Why a load needs bounds at all

A saved artifact is a file, and a file can come from anywhere. Deserializing one that declares a
hundred million vocabulary entries would allocate them before anything noticed, which is a denial
of service written as a document. Every `Load` and `LoadAsync` in this package takes these bounds,
and the defaults are generous enough that a legitimate model never meets one.

That is the deliberate difference from Python's `pickle.load`, which this package's format
replaces: `pickle` executes arbitrary code by design, so bounding it is not possible.
[`decisions/0001`](0001-the-foundations-target-frameworks-comparison-unit-persistence-and-versioning) has that comparison and why the
format is JSON.

An artifact that exceeds a bound is **refused**, not truncated. A model that silently loaded
smaller than it was saved would score differently and say nothing.

## Types

| Type | What it is |
| --- | --- |
| [`ArtifactLoadOptions`](Text-1.0.0-artifactloadoptions) | The five bounds a load is held to. |

## See also

- [`CountVectorizer.Load`](Text-1.0.0-countvectorizer-load) and
  [`TfidfVectorizer.Load`](Text-1.0.0-tfidfvectorizer-load) — the members that take these.
- [From string to vector](Text-1.0.0-vectorization) — "Reading a file you did not write".
