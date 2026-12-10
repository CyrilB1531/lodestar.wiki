> **Development build.** This page describes `main`, not a released package.
> The latest published Lodestar.Text is **1.0.0** — read [its documentation](Text-1.0.0-quickstart).

# Text

## Start here

- [Quickstart](Text-quickstart)
- [From string to vector — bag of words, TF-IDF, hashing](Text-vectorization)
- [Indexing strings for fast lookup — `Lodestar.Text.Indexing`](Text-dictionary-lookup)
- [Keyword extraction](Text-keyword-extraction)
- [Keyword search](Text-keyword-search)
- [Lodestar.Text](Text-Lodestar.Text)
- [Performance — Lodestar.Text](Text-performance)

## Namespaces

- [Core — `Lodestar.Text`](Text-core) — The `Lodestar.Text` namespace itself holds one type, and it is one every other namespace in the package takes as a parameter: [`TextElement`](Text-textelement), which says what counts as **one character**.
- [Distances — `Lodestar.Text.Distances`](Text-distances) — How different are two pieces of text?
- [String indexing — `Lodestar.Text.Indexing`](Text-indexing) — Comparing a query against every entry in a dictionary is `O(n)` per lookup, and that cost is paid again for every query.
- [Keyword extraction — `Lodestar.Text.Keywords`](Text-keywords) — Two ways to pull the words that matter out of a document, and neither reads the document twice to do it — the score comes out of the same graph or the same run table that finds the candidates in the first place.
- [Persistence — `Lodestar.Text.Persistence`](Text-persistence) — A fitted vectorizer is worth saving: the vocabulary and the document frequencies came from a training corpus, and that corpus may not be around later.
- [Phonetic encoding — `Lodestar.Text.Phonetics`](Text-phonetics) — `Smith` and `Smyth` are the same name.
- [Keyword search — `Lodestar.Text.Search`](Text-search) — BM25 over a document-term matrix, and a way to fuse the ranking it produces with another.
- [Set similarity — `Lodestar.Text.Similarity`](Text-similarity) — How much do two pieces of text have **in common**, when where it appears does not matter?
- [Stemming — `Lodestar.Text.Stemming`](Text-stemming) — `ran`, `running` and `runs` are three spellings of one idea, and an index that stores them as three terms cannot match a query that uses the fourth.
- [Vectorization — `Lodestar.Text.Vectorization`](Text-vectorizers) — You have a corpus of documents and you need numbers.

