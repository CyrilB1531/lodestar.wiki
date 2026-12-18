# Lodestar

Lodestar brings to C#/.NET the parts of Python's data-science stack that have no maintained .NET
equivalent at the reference's parity, with no Python at runtime. Every algorithm replays values
captured from the Python library it follows, and the [equivalence table](equivalence) maps
each Python call to its C# counterpart.

These pages describe `main`. Each package's released versions are frozen under their own names on
the [wiki](https://github.com/CyrilB1531/lodestar/wiki).

## What do you want to do?

| Task | Start here |
| --- | --- |
| Compare two strings: edit distance, Jaro-Winkler, longest common subsequence | [Distances](Text-distances) |
| Compare two bags of words: Jaccard, Dice, cosine | [Set similarity](Text-similarity) |
| Find the best match for a string among candidates, as rapidfuzz does | [Migrating from rapidfuzz](Fuzzy-migrating-from-rapidfuzz) |
| Find every entry of a large dictionary within a distance of a query | [Indexing strings for fast lookup](Text-dictionary-lookup) |
| Match names that sound alike | [Phonetic encoding](Text-phonetics) |
| Reduce words to their stem | [Stemming](Text-stemming) |
| Turn documents into count, TF-IDF or hashed vectors | [From string to vector](Text-vectorization) |
| Rank documents against a query with BM25 | [Keyword search](Text-keyword-search) |
| Pull the keywords out of a document | [Keyword extraction](Text-keyword-extraction) |
| Tokenize for a transformer: WordPiece, SentencePiece, BPE | [Tokenization](Embeddings-tokenization) |
| Embed sentences and search them by meaning | [Semantic search with embeddings](Embeddings-embeddings) |
| Run a sentence-transformer exported to ONNX | [ONNX](Onnx-onnx) |
| Serve those embeddings through `Microsoft.Extensions.AI` | [Embedding generation](ExtensionsAI-generation) |
| Store vectors in process, with hybrid keyword and vector search | [Vector store](ExtensionsVectorData-store) |
| Score a classifier, a regressor, a clustering or a ranking | [Which metric?](Metrics-metrics) |
| Scale, encode or impute features | [Feature scaling](Preprocessing-scaling), [encoding and imputation](Preprocessing-encoding) |
| Reshape a feature: bins, polynomials, quantiles, powers | [Feature transforming](Preprocessing-transforming) |
| Split rows into cross-validation folds | [Splitting](Preprocessing-splitting) |
| Group samples into clusters | [Partitioning](Cluster-partitioning) |
| Reduce a sparse matrix: truncated SVD, NMF | [Decomposition](Decomposition-decomposition) |
| Turn a prediction into an interval with guaranteed coverage | [Conformal prediction](Conformal-conformal) |
| Run a classical hypothesis test | [Hypothesis testing](Stats-hypothesis-testing) |
| Fit a regression and read its inference table | [Regression inference](Stats-Regression-regression-inference) |
| Diagnose a time series: autocorrelation, unit roots, seasonality | [Time-series diagnostics](Stats-TimeSeries-time-series-diagnostics) |
| Estimate survival under censoring | [Survival analysis](Survival-survival-analysis) |
| Run the heavy kernels on a GPU | [GPU kernels](Gpu-gpu-kernels) |
| Hand a sparse matrix to Math.NET and back | [Matrix conversion](ExtensionsMathNet-conversion) |

## Install

Each package installs on its own and brings the packages it depends on. The entry points:

```bash
dotnet add package Lodestar.Text              # distances, phonetics, stemmers, vectorizers, BM25
dotnet add package Lodestar.Fuzzy             # rapidfuzz's fuzz.* and process.extract
dotnet add package Lodestar.Embeddings        # Hugging Face tokenizers, pooling, kNN search
dotnet add package Lodestar.Onnx              # an ONNX sentence encoder, in process
dotnet add package Lodestar.Metrics           # scikit-learn's metrics
dotnet add package Lodestar.Preprocessing     # scalers, encoders, imputers, CV splitters
dotnet add package Lodestar.Cluster           # k-means, DBSCAN, agglomerative clustering
dotnet add package Lodestar.Decomposition     # truncated SVD and NMF over a sparse matrix
dotnet add package Lodestar.Conformal         # conformal intervals and prediction sets
dotnet add package Lodestar.Stats             # scipy.stats hypothesis tests
dotnet add package Lodestar.Stats.Regression  # statsmodels' regression inference table
dotnet add package Lodestar.Stats.TimeSeries  # ACF, ADF, KPSS, seasonal decomposition
dotnet add package Lodestar.Survival          # lifelines: Kaplan-Meier, Cox, AFT
```

`Lodestar.Gpu`, `Lodestar.Extensions.AI`, `Lodestar.Extensions.MathNet` and
`Lodestar.Extensions.VectorData` install the same way, and `Lodestar.Abstractions` arrives with
any of them. [nuget.org](https://www.nuget.org/packages?q=owner%3ACyrilB1531+Lodestar) lists them all.

## Coming from Python

- [From Python to .NET](migration) — which .NET library covers each Python package
  Lodestar does not rewrite.
- [Performance](performance) — each capability measured against the .NET library it
  replaces.
- [Decisions](decisions) — why the project is shaped as it is, and where a result
  deliberately differs from the Python reference.

## Packages

| Package | Latest released | Documentation |
| --- | --- | --- |
| `Lodestar.Abstractions` | unreleased | [Abstractions](Abstractions) |
| `Lodestar.Text` | unreleased | [Text](Text) |
| `Lodestar.Embeddings` | unreleased | [Embeddings](Embeddings) |
| `Lodestar.Onnx` | unreleased | [Onnx](Onnx) |
| `Lodestar.Extensions.AI` | unreleased | [ExtensionsAI](ExtensionsAI) |
| `Lodestar.Extensions.VectorData` | unreleased | [ExtensionsVectorData](ExtensionsVectorData) |
| `Lodestar.Extensions.MathNet` | unreleased | [ExtensionsMathNet](ExtensionsMathNet) |
| `Lodestar.Fuzzy` | unreleased | [Fuzzy](Fuzzy) |
| `Lodestar.Metrics` | unreleased | [Metrics](Metrics) |
| `Lodestar.Preprocessing` | unreleased | [Preprocessing](Preprocessing) |
| `Lodestar.Cluster` | unreleased | [Cluster](Cluster) |
| `Lodestar.Conformal` | unreleased | [Conformal](Conformal) |
| `Lodestar.Decomposition` | unreleased | [Decomposition](Decomposition) |
| `Lodestar.Stats` | unreleased | [Stats](Stats) |
| `Lodestar.Stats.Regression` | unreleased | [Stats-Regression](Stats-Regression) |
| `Lodestar.Stats.TimeSeries` | unreleased | [Stats-TimeSeries](Stats-TimeSeries) |
| `Lodestar.Survival` | unreleased | [Survival](Survival) |
| `Lodestar.Gpu` | unreleased | [Gpu](Gpu) |
