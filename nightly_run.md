# Nightly benchmark run

<!-- nightly-baseline: 1cdec9f1eccc530c49b20f73615db7f4338cfd7f -->
<!-- nightly-owed: BitParallelEditDistanceBenchmarks Bm25Benchmarks ChainedProductBenchmarks CoxBenchmarks DistributionTailBenchmarks GlmBenchmarks GlmOffsetBenchmarks GlmPoissonBenchmarks GlsBenchmarks HacClusterBenchmarks MultinomialLogitBenchmarks OlsBenchmarks PersistenceBenchmarks QuantileBenchmarks RankTestBenchmarks RobustCovarianceBenchmarks SerialCorrelationBenchmarks SimilaritySketchBenchmarks SplitterIncumbentBenchmarks StationarityBenchmarks StatsBenchmarks StopWordBenchmarks SurvivalBenchmarks TiledCosineTopKBenchmarks TiledMinHashSignaturesBenchmarks TiledSparseDenseProductBenchmarks VectorAutoregressionBenchmarks VectorMathBenchmarks VectorizerBenchmarks WeightedLeastSquaresBenchmarks -->

> **Generated. Do not edit.** Produced by `.github/workflows/bench-nightly.yml`; every edit is
> overwritten by the next run. The curated figures, measured on a named machine, are in
> [performance](performance). The last known reading for a method quiet tonight is in
> [benchmark_latest](benchmark_latest).

**Read the ratios, not the means.** These run on a GitHub hosted runner: a shared VM whose
hardware differs from night to night and whose neighbours are unknown. An absolute figure here
is not comparable to the performance page, and not reliably comparable to yesterday's. A ratio
against a baseline measured in the same run, on the same VM, in the same minute, is.

## This run

- Commit: `1cdec9f1eccc530c49b20f73615db7f4338cfd7f`
- Previous run: `1cdec9f1eccc530c49b20f73615db7f4338cfd7f`
- Runner: Linux / X64 (GitHub hosted)

## Classes re-run

Selected by `tools/select_benchmarks.py` from the sources that changed since the previous run:

- `BatchEmbeddingBenchmarks`
- `BkTreeBenchmarks`
- `BlockedTableBenchmarks`
- `BpeBenchmarks`
- `BpeScalingBenchmarks`
- `BpeWordCacheBenchmarks`
- `BucketRouteDiagnostics`
- `DecompositionBenchmarks`
- `KMeansFitIncumbentBenchmarks`
- `KMeansLloydIncumbentBenchmarks`
- `PrincipalComponentVarianceBenchmarks`
- `FuzzBenchmarks`
- `FuzzIncumbentBenchmarks`
- `MetricsIncumbentBenchmarks`
- `TokenizerIncumbentBenchmarks`
- `VectorizerIncumbentBenchmarks`
- `IndelBenchmarks`
- `IndelCodePointBenchmarks`
- `LcsGateBenchmarks`
- `LevenshteinBenchmarks`
- `LevenshteinIncumbentBenchmarks`
- `LevenshteinCodePointBenchmarks`
- `MetricsBenchmarks`
- `RegressionMetricsBenchmarks`
- `MyersGateBenchmarks`
- `PartialRatioLongNeedleBenchmarks`
- `PersistenceBenchmarks`
- `StopWordBenchmarks`
- `VectorMathBenchmarks`
- `VectorizerBenchmarks`
- `SimilaritySketchBenchmarks`
- `Bm25Benchmarks`
- `CoxBenchmarks`
- `SurvivalBenchmarks`
- `TiledCosineTopKBenchmarks`
- `TiledSparseDenseProductBenchmarks`
- `BitParallelEditDistanceBenchmarks`
- `ChainedProductBenchmarks`
- `TiledMinHashSignaturesBenchmarks`
- `StatsBenchmarks`
- `RankTestBenchmarks`
- `DistributionTailBenchmarks`
- `SplitterIncumbentBenchmarks`
- `StationarityBenchmarks`
- `SerialCorrelationBenchmarks`
- `QuantileBenchmarks`
- `OlsBenchmarks`
- `GlsBenchmarks`
- `WeightedLeastSquaresBenchmarks`
- `RobustCovarianceBenchmarks`
- `HacClusterBenchmarks`
- `GlmBenchmarks`
- `GlmPoissonBenchmarks`
- `GlmOffsetBenchmarks`
- `MultinomialLogitBenchmarks`
- `VectorAutoregressionBenchmarks`

### Lodestar.Text.Benchmarks.BatchEmbeddingBenchmarks-report-github

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.5 LTS (Noble Numbat)
AMD EPYC 9V74, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.401
  [Host]   : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX-512F+CD+BW+DQ+VL+VBMI
  ShortRun : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX-512F+CD+BW+DQ+VL+VBMI

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method             | CorpusSize | Mean       | Error      | StdDev    | Ratio | RatioSD | Gen0    | Gen1   | Allocated | Alloc Ratio |
|------------------- |----------- |-----------:|-----------:|----------:|------:|--------:|--------:|-------:|----------:|------------:|
| **UnitLoop**           | **1**          |   **4.425 μs** |  **0.1866 μs** | **0.0102 μs** |  **1.00** |    **0.00** |  **0.1297** |      **-** |   **2.23 KB** |        **1.00** |
| EmbedBatch         | 1          |   4.697 μs |  0.8066 μs | 0.0442 μs |  1.06 |    0.01 |  0.1602 |      - |   2.63 KB |        1.18 |
| EmbedBatchBucketed | 1          |   4.665 μs |  0.6779 μs | 0.0372 μs |  1.05 |    0.01 |  0.1602 |      - |   2.63 KB |        1.18 |
|                    |            |            |            |           |       |         |         |        |           |             |
| **UnitLoop**           | **8**          |  **56.209 μs** |  **5.2533 μs** | **0.2880 μs** |  **1.00** |    **0.01** |  **1.7700** |      **-** |  **29.16 KB** |        **1.00** |
| EmbedBatch         | 8          |  28.514 μs |  1.7320 μs | 0.0949 μs |  0.51 |    0.00 |  1.3428 | 0.0305 |  22.19 KB |        0.76 |
| EmbedBatchBucketed | 8          |  29.404 μs |  1.2250 μs | 0.0671 μs |  0.52 |    0.00 |  1.3428 | 0.0305 |  22.19 KB |        0.76 |
|                    |            |            |            |           |       |         |         |        |           |             |
| **UnitLoop**           | **32**         | **209.818 μs** | **49.2849 μs** | **2.7015 μs** |  **1.00** |    **0.02** |  **6.5918** |      **-** | **109.74 KB** |        **1.00** |
| EmbedBatch         | 32         | 103.743 μs |  6.4426 μs | 0.3531 μs |  0.49 |    0.01 |  5.0049 | 0.1221 |  82.35 KB |        0.75 |
| EmbedBatchBucketed | 32         |  93.664 μs |  8.4348 μs | 0.4623 μs |  0.45 |    0.01 |  4.1504 | 0.1221 |  68.84 KB |        0.63 |
|                    |            |            |            |           |       |         |         |        |           |             |
| **UnitLoop**           | **128**        | **848.912 μs** | **43.4298 μs** | **2.3805 μs** |  **1.00** |    **0.00** | **26.3672** |      **-** |  **438.9 KB** |        **1.00** |
| EmbedBatch         | 128        | 411.201 μs | 34.3166 μs | 1.8810 μs |  0.48 |    0.00 | 20.0195 | 2.4414 | 328.54 KB |        0.75 |
| EmbedBatchBucketed | 128        | 363.962 μs | 12.8980 μs | 0.7070 μs |  0.43 |    0.00 | 15.6250 | 1.9531 | 261.02 KB |        0.59 |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.BkTreeBenchmarks-report-github

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.5 LTS (Noble Numbat)
AMD EPYC 9V74, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.401
  [Host]   : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX-512F+CD+BW+DQ+VL+VBMI
  ShortRun : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX-512F+CD+BW+DQ+VL+VBMI

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method             | Radius | Shape     | Mean      | Error      | StdDev   | Ratio | RatioSD | Allocated  | Alloc Ratio |
|------------------- |------- |---------- |----------:|-----------:|---------:|------:|--------:|-----------:|------------:|
| **LengthFilteredScan** | **1**      | **clustered** | **113.24 ms** |   **3.433 ms** | **0.188 ms** |  **1.00** |    **0.00** |   **27.17 KB** |        **1.00** |
| TreeWithinDistance | 1      | clustered |  58.37 ms |  11.550 ms | 0.633 ms |  0.52 |    0.00 |  103.66 KB |        3.82 |
|                    |        |           |           |            |          |       |         |            |             |
| **LengthFilteredScan** | **1**      | **uniform**   | **123.04 ms** |   **5.817 ms** | **0.319 ms** |  **1.00** |    **0.00** |   **23.78 KB** |        **1.00** |
| TreeWithinDistance | 1      | uniform   |  53.95 ms |  14.689 ms | 0.805 ms |  0.44 |    0.01 |  116.45 KB |        4.90 |
|                    |        |           |           |            |          |       |         |            |             |
| **LengthFilteredScan** | **2**      | **clustered** | **173.32 ms** |   **8.542 ms** | **0.468 ms** |  **1.00** |    **0.00** |  **103.44 KB** |        **1.00** |
| TreeWithinDistance | 2      | clustered | 217.73 ms |  18.859 ms | 1.034 ms |  1.26 |    0.01 |     259 KB |        2.50 |
|                    |        |           |           |            |          |       |         |            |             |
| **LengthFilteredScan** | **2**      | **uniform**   | **174.79 ms** |   **3.403 ms** | **0.187 ms** |  **1.00** |    **0.00** |   **54.65 KB** |        **1.00** |
| TreeWithinDistance | 2      | uniform   | 186.48 ms |   7.864 ms | 0.431 ms |  1.07 |    0.00 |   192.8 KB |        3.53 |
|                    |        |           |           |            |          |       |         |            |             |
| **LengthFilteredScan** | **3**      | **clustered** | **215.26 ms** |   **3.610 ms** | **0.198 ms** |  **1.00** |    **0.00** |  **949.61 KB** |        **1.00** |
| TreeWithinDistance | 3      | clustered | 298.01 ms |  38.542 ms | 2.113 ms |  1.38 |    0.01 | 1365.78 KB |        1.44 |
|                    |        |           |           |            |          |       |         |            |             |
| **LengthFilteredScan** | **3**      | **uniform**   | **219.32 ms** |   **2.343 ms** | **0.128 ms** |  **1.00** |    **0.00** |  **741.28 KB** |        **1.00** |
| TreeWithinDistance | 3      | uniform   | 278.07 ms |  26.541 ms | 1.455 ms |  1.27 |    0.01 | 1152.95 KB |        1.56 |
|                    |        |           |           |            |          |       |         |            |             |
| **LengthFilteredScan** | **4**      | **clustered** | **250.76 ms** |   **1.861 ms** | **0.102 ms** |  **1.00** |    **0.00** | **5113.56 KB** |        **1.00** |
| TreeWithinDistance | 4      | clustered | 349.81 ms |  33.674 ms | 1.846 ms |  1.39 |    0.01 |  7216.2 KB |        1.41 |
|                    |        |           |           |            |          |       |         |            |             |
| **LengthFilteredScan** | **4**      | **uniform**   | **260.13 ms** |  **16.814 ms** | **0.922 ms** |  **1.00** |    **0.00** | **5514.13 KB** |        **1.00** |
| TreeWithinDistance | 4      | uniform   | 350.62 ms | 120.636 ms | 6.612 ms |  1.35 |    0.02 |  7964.5 KB |        1.44 |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.BlockedTableBenchmarks-report-github

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.5 LTS (Noble Numbat)
AMD EPYC 9V74, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.401
  [Host]   : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX-512F+CD+BW+DQ+VL+VBMI
  ShortRun : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX-512F+CD+BW+DQ+VL+VBMI

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method | length | Mean          | Error         | StdDev       | Allocated |
|------- |------- |--------------:|--------------:|-------------:|----------:|
| **Latin**  | **1000**   |      **38.49 μs** |      **0.646 μs** |     **0.035 μs** |         **-** |
| Cjk    | 1000   |      50.01 μs |      0.987 μs |     0.054 μs |         - |
| **Latin**  | **10000**  |   **3,577.21 μs** |    **615.956 μs** |    **33.763 μs** |         **-** |
| Cjk    | 10000  |   5,504.44 μs |    962.340 μs |    52.749 μs |         - |
| **Latin**  | **65536**  | **162,002.77 μs** | **22,782.624 μs** | **1,248.793 μs** |         **-** |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.BpeBenchmarks-report-github

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.5 LTS (Noble Numbat)
AMD EPYC 9V74, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.401
  [Host]   : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX-512F+CD+BW+DQ+VL+VBMI
  ShortRun : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX-512F+CD+BW+DQ+VL+VBMI

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method  | Mean     | Error     | StdDev   | Ratio | RatioSD | Gen0      | Allocated | Alloc Ratio |
|-------- |---------:|----------:|---------:|------:|--------:|----------:|----------:|------------:|
| Unigram | 25.16 ms |  4.229 ms | 0.232 ms |  1.00 |    0.01 |  312.5000 |   5.43 MB |        1.00 |
| Bpe     | 66.41 ms | 11.409 ms | 0.625 ms |  2.64 |    0.03 | 1750.0000 |  28.47 MB |        5.24 |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.BpeScalingBenchmarks-report-github

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.5 LTS (Noble Numbat)
AMD EPYC 9V74, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.401
  [Host]   : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX-512F+CD+BW+DQ+VL+VBMI
  ShortRun : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX-512F+CD+BW+DQ+VL+VBMI

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method                    | Length | Mean      | Error     | StdDev   | Gen0   | Allocated |
|-------------------------- |------- |----------:|----------:|---------:|-------:|----------:|
| **BpeOnOnePathologicalToken** | **512**    |  **15.53 μs** |  **2.313 μs** | **0.127 μs** | **0.4578** |   **7.48 KB** |
| **BpeOnOnePathologicalToken** | **1024**   |  **32.21 μs** |  **2.957 μs** | **0.162 μs** | **0.8545** |  **14.53 KB** |
| **BpeOnOnePathologicalToken** | **2048**   |  **63.01 μs** |  **1.301 μs** | **0.071 μs** | **1.7090** |  **28.58 KB** |
| **BpeOnOnePathologicalToken** | **4096**   | **241.32 μs** | **81.754 μs** | **4.481 μs** | **3.4180** |  **56.63 KB** |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.BpeWordCacheBenchmarks-report-github

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.5 LTS (Noble Numbat)
AMD EPYC 9V74, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.401
  [Host]   : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX-512F+CD+BW+DQ+VL+VBMI
  ShortRun : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX-512F+CD+BW+DQ+VL+VBMI

Job=ShortRun  InvocationCount=1  IterationCount=3  
LaunchCount=1  UnrollFactor=1  WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method            | Mean     | Error    | StdDev   | Allocated |
|------------------ |---------:|---------:|---------:|----------:|
| EncodeUnseenProse | 16.83 ms | 3.767 ms | 0.207 ms |    7.5 MB |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.BucketRouteDiagnostics-report-github

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.5 LTS (Noble Numbat)
AMD EPYC 9V74, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.401
  [Host]   : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX-512F+CD+BW+DQ+VL+VBMI
  ShortRun : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX-512F+CD+BW+DQ+VL+VBMI

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method     | Alphabet | Mean       | Error     | StdDev    | Allocated |
|----------- |--------- |-----------:|----------:|----------:|----------:|
| **DpGroup**    | **cjk**      |  **15.390 μs** | **0.4129 μs** | **0.0226 μs** |         **-** |
| MyersGroup | cjk      | 130.473 μs | 1.7220 μs | 0.0944 μs |         - |
| **DpGroup**    | **latin**    |   **8.043 μs** | **0.0704 μs** | **0.0039 μs** |         **-** |
| MyersGroup | latin    |  87.756 μs | 5.3565 μs | 0.2936 μs |         - |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.DecompositionBenchmarks-report-github

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.5 LTS (Noble Numbat)
AMD EPYC 9V74, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.401
  [Host]   : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX-512F+CD+BW+DQ+VL+VBMI
  ShortRun : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX-512F+CD+BW+DQ+VL+VBMI

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method                                    | Mean      | Error     | StdDev   | Ratio | RatioSD |
|------------------------------------------ |----------:|----------:|---------:|------:|--------:|
| TruncatedSvd_Rank20                       |  22.91 ms |  2.684 ms | 0.147 ms |  1.00 |    0.01 |
| Nmf_Rank20                                | 162.21 ms | 35.053 ms | 1.921 ms |  7.08 |    0.08 |
| MlNet_ProjectToPrincipalComponents_Rank20 |  19.25 ms |  2.273 ms | 0.125 ms |  0.84 |    0.01 |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.FuzzBenchmarks-report-github

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.5 LTS (Noble Numbat)
AMD EPYC 9V74, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.401
  [Host]   : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX-512F+CD+BW+DQ+VL+VBMI
  ShortRun : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX-512F+CD+BW+DQ+VL+VBMI

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method         | Mean        | Error        | StdDev    | Ratio | RatioSD | Gen0   | Allocated | Alloc Ratio |
|--------------- |------------:|-------------:|----------:|------:|--------:|-------:|----------:|------------:|
| Ratio          |    84.18 ns |     0.476 ns |  0.026 ns |  1.00 |    0.00 |      - |         - |          NA |
| PartialRatio   |   592.19 ns |     2.753 ns |  0.151 ns |  7.04 |    0.00 |      - |         - |          NA |
| TokenSortRatio |   792.04 ns |    62.085 ns |  3.403 ns |  9.41 |    0.04 | 0.0782 |    1312 B |          NA |
| TokenSetRatio  |   900.55 ns |    64.932 ns |  3.559 ns | 10.70 |    0.04 | 0.0858 |    1448 B |          NA |
| WRatio         | 1,725.01 ns | 1,031.592 ns | 56.545 ns | 20.49 |    0.58 | 0.1640 |    2760 B |          NA |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.FuzzIncumbentBenchmarks-report-github

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.5 LTS (Noble Numbat)
AMD EPYC 9V74, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.401
  [Host]   : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX-512F+CD+BW+DQ+VL+VBMI
  ShortRun : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX-512F+CD+BW+DQ+VL+VBMI

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method     | Operation     | Mean        | Error      | StdDev    | Ratio | RatioSD | Gen0   | Allocated | Alloc Ratio |
|----------- |-------------- |------------:|-----------:|----------:|------:|--------:|-------:|----------:|------------:|
| **Lodestar**   | **Ratio**         |    **84.64 ns** |   **1.335 ns** |  **0.073 ns** |  **1.00** |    **0.00** |      **-** |         **-** |          **NA** |
| FuzzySharp | Ratio         |   182.54 ns |  12.706 ns |  0.696 ns |  2.16 |    0.01 | 0.0048 |      80 B |          NA |
|            |               |             |            |           |       |         |        |           |             |
| **Lodestar**   | **PartialRatio**  |   **595.00 ns** |  **81.382 ns** |  **4.461 ns** |  **1.00** |    **0.01** |      **-** |         **-** |          **NA** |
| FuzzySharp | PartialRatio  | 7,830.12 ns | 456.088 ns | 25.000 ns | 13.16 |    0.09 |      - |     160 B |          NA |
|            |               |             |            |           |       |         |        |           |             |
| **Lodestar**   | **TokenSetRatio** |   **934.65 ns** | **346.638 ns** | **19.000 ns** |  **1.00** |    **0.02** | **0.0858** |    **1448 B** |        **1.00** |
| FuzzySharp | TokenSetRatio | 1,589.08 ns |   7.988 ns |  0.438 ns |  1.70 |    0.03 | 0.1144 |    1944 B |        1.34 |
|            |               |             |            |           |       |         |        |           |             |
| **Lodestar**   | **WRatio**        | **1,861.56 ns** | **924.523 ns** | **50.676 ns** |  **1.00** |    **0.03** | **0.1640** |    **2760 B** |        **1.00** |
| FuzzySharp | WRatio        | 3,950.21 ns | 146.076 ns |  8.007 ns |  2.12 |    0.05 | 0.1831 |    3128 B |        1.13 |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.IndelBenchmarks-report-github

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.5 LTS (Noble Numbat)
AMD EPYC 9V74, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.401
  [Host]   : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX-512F+CD+BW+DQ+VL+VBMI
  ShortRun : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX-512F+CD+BW+DQ+VL+VBMI

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method                     | Length | Mean        | Error      | StdDev    | Ratio | RatioSD | Allocated | Alloc Ratio |
|--------------------------- |------- |------------:|-----------:|----------:|------:|--------:|----------:|------------:|
| **Distance_Utf16**             | **8**      |    **23.02 ns** |   **5.688 ns** |  **0.312 ns** |  **1.00** |    **0.02** |         **-** |          **NA** |
| Distance_CodePoint         | 8      |    27.88 ns |   1.063 ns |  0.058 ns |  1.21 |    0.01 |         - |          NA |
| NormalizedSimilarity_Utf16 | 8      |    24.26 ns |   0.300 ns |  0.016 ns |  1.05 |    0.01 |         - |          NA |
| SubsequenceLength_Utf16    | 8      |    24.24 ns |   0.429 ns |  0.023 ns |  1.05 |    0.01 |         - |          NA |
|                            |        |             |            |           |       |         |           |             |
| **Distance_Utf16**             | **12**     |    **23.94 ns** |   **0.045 ns** |  **0.002 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Distance_CodePoint         | 12     |    29.24 ns |   0.385 ns |  0.021 ns |  1.22 |    0.00 |         - |          NA |
| NormalizedSimilarity_Utf16 | 12     |    24.17 ns |   1.178 ns |  0.065 ns |  1.01 |    0.00 |         - |          NA |
| SubsequenceLength_Utf16    | 12     |    25.39 ns |   0.494 ns |  0.027 ns |  1.06 |    0.00 |         - |          NA |
|                            |        |             |            |           |       |         |           |             |
| **Distance_Utf16**             | **16**     |    **26.37 ns** |   **3.138 ns** |  **0.172 ns** |  **1.00** |    **0.01** |         **-** |          **NA** |
| Distance_CodePoint         | 16     |    30.76 ns |   1.575 ns |  0.086 ns |  1.17 |    0.01 |         - |          NA |
| NormalizedSimilarity_Utf16 | 16     |    27.44 ns |   1.193 ns |  0.065 ns |  1.04 |    0.01 |         - |          NA |
| SubsequenceLength_Utf16    | 16     |    26.66 ns |   0.253 ns |  0.014 ns |  1.01 |    0.01 |         - |          NA |
|                            |        |             |            |           |       |         |           |             |
| **Distance_Utf16**             | **20**     |    **30.20 ns** |   **2.955 ns** |  **0.162 ns** |  **1.00** |    **0.01** |         **-** |          **NA** |
| Distance_CodePoint         | 20     |    34.61 ns |   0.465 ns |  0.025 ns |  1.15 |    0.01 |         - |          NA |
| NormalizedSimilarity_Utf16 | 20     |    30.26 ns |   0.140 ns |  0.008 ns |  1.00 |    0.00 |         - |          NA |
| SubsequenceLength_Utf16    | 20     |    27.10 ns |   0.818 ns |  0.045 ns |  0.90 |    0.00 |         - |          NA |
|                            |        |             |            |           |       |         |           |             |
| **Distance_Utf16**             | **24**     |    **50.68 ns** |   **1.603 ns** |  **0.088 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Distance_CodePoint         | 24     |    57.07 ns |   3.755 ns |  0.206 ns |  1.13 |    0.00 |         - |          NA |
| NormalizedSimilarity_Utf16 | 24     |    48.70 ns |   3.047 ns |  0.167 ns |  0.96 |    0.00 |         - |          NA |
| SubsequenceLength_Utf16    | 24     |    43.89 ns |   1.983 ns |  0.109 ns |  0.87 |    0.00 |         - |          NA |
|                            |        |             |            |           |       |         |           |             |
| **Distance_Utf16**             | **32**     |    **53.67 ns** |   **0.194 ns** |  **0.011 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Distance_CodePoint         | 32     |    58.05 ns |   2.309 ns |  0.127 ns |  1.08 |    0.00 |         - |          NA |
| NormalizedSimilarity_Utf16 | 32     |    57.53 ns |  21.584 ns |  1.183 ns |  1.07 |    0.02 |         - |          NA |
| SubsequenceLength_Utf16    | 32     |    51.35 ns |   1.178 ns |  0.065 ns |  0.96 |    0.00 |         - |          NA |
|                            |        |             |            |           |       |         |           |             |
| **Distance_Utf16**             | **128**    |   **312.38 ns** |   **4.350 ns** |  **0.238 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Distance_CodePoint         | 128    |   326.86 ns |   0.708 ns |  0.039 ns |  1.05 |    0.00 |         - |          NA |
| NormalizedSimilarity_Utf16 | 128    |   314.25 ns |   9.479 ns |  0.520 ns |  1.01 |    0.00 |         - |          NA |
| SubsequenceLength_Utf16    | 128    |   311.67 ns |   8.816 ns |  0.483 ns |  1.00 |    0.00 |         - |          NA |
|                            |        |             |            |           |       |         |           |             |
| **Distance_Utf16**             | **512**    | **3,873.19 ns** |  **84.269 ns** |  **4.619 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Distance_CodePoint         | 512    | 4,180.03 ns | 155.964 ns |  8.549 ns |  1.08 |    0.00 |         - |          NA |
| NormalizedSimilarity_Utf16 | 512    | 3,936.23 ns | 344.791 ns | 18.899 ns |  1.02 |    0.00 |         - |          NA |
| SubsequenceLength_Utf16    | 512    | 4,102.57 ns | 704.154 ns | 38.597 ns |  1.06 |    0.01 |         - |          NA |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.IndelCodePointBenchmarks-report-github

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.5 LTS (Noble Numbat)
AMD EPYC 9V74, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.401
  [Host]   : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX-512F+CD+BW+DQ+VL+VBMI
  ShortRun : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX-512F+CD+BW+DQ+VL+VBMI

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method             | Length | Mean        | Error       | StdDev    | Ratio | RatioSD | Allocated | Alloc Ratio |
|------------------- |------- |------------:|------------:|----------:|------:|--------:|----------:|------------:|
| **Distance_CodePoint** | **20**     |    **358.1 ns** |     **4.92 ns** |   **0.27 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Distance_Utf16     | 20     |    156.4 ns |     1.73 ns |   0.09 ns |  0.44 |    0.00 |         - |          NA |
|                    |        |             |             |           |       |         |           |             |
| **Distance_CodePoint** | **128**    |  **1,955.7 ns** |    **21.32 ns** |   **1.17 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Distance_Utf16     | 128    |  4,029.1 ns |   178.66 ns |   9.79 ns |  2.06 |    0.00 |         - |          NA |
|                    |        |             |             |           |       |         |           |             |
| **Distance_CodePoint** | **512**    | **11,173.3 ns** |   **378.09 ns** |  **20.72 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Distance_Utf16     | 512    | 30,349.9 ns | 5,953.67 ns | 326.34 ns |  2.72 |    0.03 |         - |          NA |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.KMeansFitIncumbentBenchmarks-report-github

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.5 LTS (Noble Numbat)
AMD EPYC 9V74, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.401
  [Host]   : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX-512F+CD+BW+DQ+VL+VBMI
  ShortRun : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX-512F+CD+BW+DQ+VL+VBMI

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method           | Shape       | Mean         | Error        | StdDev      | Ratio | RatioSD | Gen0   | Gen1   | Allocated | Alloc Ratio |
|----------------- |------------ |-------------:|-------------:|------------:|------:|--------:|-------:|-------:|----------:|------------:|
| **Lodestar_Fit**     | **10000x16x16** |   **5,248.3 μs** |    **121.89 μs** |     **6.68 μs** |  **1.00** |    **0.00** | **7.8125** |      **-** | **162.63 KB** |        **1.00** |
| NumFlat_Fit      | 10000x16x16 |  28,876.0 μs |  9,042.89 μs |   495.67 μs |  5.50 |    0.08 |      - |      - |  10.33 KB |        0.06 |
| MetaNumerics_Fit | 10000x16x16 |  72,813.5 μs | 34,233.60 μs | 1,876.46 μs | 13.87 |    0.31 |      - |      - |   43.4 KB |        0.27 |
|                  |             |              |              |             |       |         |        |        |           |             |
| **Lodestar_Fit**     | **10000x2x8**   |     **567.0 μs** |     **33.37 μs** |     **1.83 μs** |  **1.00** |    **0.00** | **8.7891** | **0.9766** | **156.73 KB** |        **1.00** |
| NumFlat_Fit      | 10000x2x8   |   4,307.4 μs |  1,431.19 μs |    78.45 μs |  7.60 |    0.12 |      - |      - |      3 KB |        0.02 |
| MetaNumerics_Fit | 10000x2x8   |   2,285.1 μs |    575.49 μs |    31.54 μs |  4.03 |    0.05 |      - |      - |  39.57 KB |        0.25 |
|                  |             |              |              |             |       |         |        |        |           |             |
| **Lodestar_Fit**     | **50000x8x32**  |  **26,924.5 μs** |  **1,487.89 μs** |    **81.56 μs** |  **1.00** |    **0.00** |      **-** |      **-** | **787.79 KB** |        **1.00** |
| NumFlat_Fit      | 50000x8x32  | 351,869.1 μs | 40,019.40 μs | 2,193.60 μs | 13.07 |    0.08 |      - |      - |  16.29 KB |        0.02 |
| MetaNumerics_Fit | 50000x8x32  | 552,275.2 μs | 92,922.13 μs | 5,093.38 μs | 20.51 |    0.17 |      - |      - | 199.91 KB |        0.25 |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.KMeansLloydIncumbentBenchmarks-report-github

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.5 LTS (Noble Numbat)
AMD EPYC 9V74, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.401
  [Host]   : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX-512F+CD+BW+DQ+VL+VBMI
  ShortRun : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX-512F+CD+BW+DQ+VL+VBMI

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method         | Shape       | Mean       | Error       | StdDev    | Ratio | RatioSD | Allocated | Alloc Ratio |
|--------------- |------------ |-----------:|------------:|----------:|------:|--------:|----------:|------------:|
| **Lodestar_Lloyd** | **10000x16x16** |   **8.686 ms** |   **0.8629 ms** | **0.0473 ms** |  **1.00** |    **0.01** |   **88.7 KB** |        **1.00** |
| NumFlat_Lloyd  | 10000x16x16 |  13.175 ms |   3.2773 ms | 0.1796 ms |  1.52 |    0.02 |  13.58 KB |        0.15 |
|                |             |            |             |           |       |         |           |             |
| **Lodestar_Lloyd** | **10000x2x8**   |  **25.760 ms** |   **4.5466 ms** | **0.2492 ms** |  **1.00** |    **0.01** |  **98.92 KB** |        **1.00** |
| NumFlat_Lloyd  | 10000x2x8   |  99.959 ms |  40.4424 ms | 2.2168 ms |  3.88 |    0.08 |  96.44 KB |        0.97 |
|                |             |            |             |           |       |         |           |             |
| **Lodestar_Lloyd** | **50000x8x32**  |  **81.352 ms** | **137.3548 ms** | **7.5289 ms** |  **1.01** |    **0.11** | **410.27 KB** |        **1.00** |
| NumFlat_Lloyd  | 50000x8x32  | 171.009 ms |  12.8198 ms | 0.7027 ms |  2.11 |    0.16 |  36.47 KB |        0.09 |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.LcsGateBenchmarks-report-github

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.5 LTS (Noble Numbat)
AMD EPYC 9V74, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.401
  [Host]   : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX-512F+CD+BW+DQ+VL+VBMI
  ShortRun : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX-512F+CD+BW+DQ+VL+VBMI

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method     | Band | Mean        | Error        | StdDev     | Ratio | RatioSD | Allocated | Alloc Ratio |
|----------- |----- |------------:|-------------:|-----------:|------:|--------:|----------:|------------:|
| **Dp**         | **8**    |   **101.37 ns** |     **3.515 ns** |   **0.193 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Kernel     | 8    |    48.37 ns |     2.058 ns |   0.113 ns |  0.48 |    0.00 |         - |          NA |
| Dp_Cjk     | 8    |   101.13 ns |    10.250 ns |   0.562 ns |  1.00 |    0.01 |         - |          NA |
| Kernel_Cjk | 8    |    83.47 ns |     3.803 ns |   0.208 ns |  0.82 |    0.00 |         - |          NA |
|            |      |             |              |            |       |         |           |             |
| **Dp**         | **12**   |   **173.00 ns** |    **47.362 ns** |   **2.596 ns** |  **1.00** |    **0.02** |         **-** |          **NA** |
| Kernel     | 12   |    53.69 ns |     2.277 ns |   0.125 ns |  0.31 |    0.00 |         - |          NA |
| Dp_Cjk     | 12   |   171.39 ns |     4.580 ns |   0.251 ns |  0.99 |    0.01 |         - |          NA |
| Kernel_Cjk | 12   |    96.45 ns |     2.162 ns |   0.118 ns |  0.56 |    0.01 |         - |          NA |
|            |      |             |              |            |       |         |           |             |
| **Dp**         | **14**   |   **225.26 ns** |   **287.437 ns** |  **15.755 ns** |  **1.00** |    **0.08** |         **-** |          **NA** |
| Kernel     | 14   |    69.84 ns |     6.879 ns |   0.377 ns |  0.31 |    0.02 |         - |          NA |
| Dp_Cjk     | 14   |   215.28 ns |    40.226 ns |   2.205 ns |  0.96 |    0.06 |         - |          NA |
| Kernel_Cjk | 14   |    96.90 ns |     0.827 ns |   0.045 ns |  0.43 |    0.03 |         - |          NA |
|            |      |             |              |            |       |         |           |             |
| **Dp**         | **16**   |   **267.57 ns** |     **7.145 ns** |   **0.392 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Kernel     | 16   |    60.38 ns |     1.428 ns |   0.078 ns |  0.23 |    0.00 |         - |          NA |
| Dp_Cjk     | 16   |   268.41 ns |     3.269 ns |   0.179 ns |  1.00 |    0.00 |         - |          NA |
| Kernel_Cjk | 16   |   103.19 ns |     1.957 ns |   0.107 ns |  0.39 |    0.00 |         - |          NA |
|            |      |             |              |            |       |         |           |             |
| **Dp**         | **18**   |   **509.96 ns** |   **437.708 ns** |  **23.992 ns** |  **1.00** |    **0.06** |         **-** |          **NA** |
| Kernel     | 18   |    65.77 ns |     0.514 ns |   0.028 ns |  0.13 |    0.01 |         - |          NA |
| Dp_Cjk     | 18   |   495.61 ns |   245.521 ns |  13.458 ns |  0.97 |    0.04 |         - |          NA |
| Kernel_Cjk | 18   |   107.32 ns |    44.819 ns |   2.457 ns |  0.21 |    0.01 |         - |          NA |
|            |      |             |              |            |       |         |           |             |
| **Dp**         | **20**   |   **621.88 ns** |    **59.406 ns** |   **3.256 ns** |  **1.00** |    **0.01** |         **-** |          **NA** |
| Kernel     | 20   |    68.06 ns |     1.259 ns |   0.069 ns |  0.11 |    0.00 |         - |          NA |
| Dp_Cjk     | 20   |   620.05 ns |    26.823 ns |   1.470 ns |  1.00 |    0.00 |         - |          NA |
| Kernel_Cjk | 20   |   109.49 ns |     2.754 ns |   0.151 ns |  0.18 |    0.00 |         - |          NA |
|            |      |             |              |            |       |         |           |             |
| **Dp**         | **24**   |   **767.78 ns** |    **16.911 ns** |   **0.927 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Kernel     | 24   |    76.08 ns |    22.971 ns |   1.259 ns |  0.10 |    0.00 |         - |          NA |
| Dp_Cjk     | 24   |   775.71 ns |   229.038 ns |  12.554 ns |  1.01 |    0.01 |         - |          NA |
| Kernel_Cjk | 24   |   122.62 ns |    45.735 ns |   2.507 ns |  0.16 |    0.00 |         - |          NA |
|            |      |             |              |            |       |         |           |             |
| **Dp**         | **32**   | **1,255.66 ns** |   **601.509 ns** |  **32.971 ns** |  **1.00** |    **0.03** |         **-** |          **NA** |
| Kernel     | 32   |    90.36 ns |     0.592 ns |   0.032 ns |  0.07 |    0.00 |         - |          NA |
| Dp_Cjk     | 32   | 1,266.19 ns |   967.130 ns |  53.012 ns |  1.01 |    0.04 |         - |          NA |
| Kernel_Cjk | 32   |   141.45 ns |    53.008 ns |   2.906 ns |  0.11 |    0.00 |         - |          NA |
|            |      |             |              |            |       |         |           |             |
| **Dp**         | **48**   | **2,509.60 ns** |    **49.724 ns** |   **2.726 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Kernel     | 48   |   112.00 ns |     8.288 ns |   0.454 ns |  0.04 |    0.00 |         - |          NA |
| Dp_Cjk     | 48   | 2,530.31 ns | 2,790.631 ns | 152.964 ns |  1.01 |    0.05 |         - |          NA |
| Kernel_Cjk | 48   |   201.15 ns |     5.717 ns |   0.313 ns |  0.08 |    0.00 |         - |          NA |
|            |      |             |              |            |       |         |           |             |
| **Dp**         | **64**   | **4,139.14 ns** |    **30.131 ns** |   **1.652 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Kernel     | 64   |   133.46 ns |     1.231 ns |   0.067 ns |  0.03 |    0.00 |         - |          NA |
| Dp_Cjk     | 64   | 4,224.55 ns |   656.857 ns |  36.005 ns |  1.02 |    0.01 |         - |          NA |
| Kernel_Cjk | 64   |   242.44 ns |    41.464 ns |   2.273 ns |  0.06 |    0.00 |         - |          NA |
|            |      |             |              |            |       |         |           |             |
| **Dp**         | **96**   | **8,869.72 ns** | **1,742.320 ns** |  **95.502 ns** |  **1.00** |    **0.01** |         **-** |          **NA** |
| Kernel     | 96   |   284.68 ns |     3.937 ns |   0.216 ns |  0.03 |    0.00 |         - |          NA |
| Dp_Cjk     | 96   | 8,702.94 ns | 5,048.275 ns | 276.713 ns |  0.98 |    0.03 |         - |          NA |
| Kernel_Cjk | 96   |   746.33 ns |     8.091 ns |   0.444 ns |  0.08 |    0.00 |         - |          NA |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.LevenshteinBenchmarks-report-github

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.5 LTS (Noble Numbat)
AMD EPYC 9V74, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.401
  [Host]   : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX-512F+CD+BW+DQ+VL+VBMI
  ShortRun : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX-512F+CD+BW+DQ+VL+VBMI

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method                     | Length | Mean         | Error        | StdDev     | Ratio | RatioSD | Allocated | Alloc Ratio |
|--------------------------- |------- |-------------:|-------------:|-----------:|------:|--------:|----------:|------------:|
| **Distance_Utf16**             | **8**      |     **21.93 ns** |     **5.822 ns** |   **0.319 ns** |  **1.00** |    **0.02** |         **-** |          **NA** |
| Distance_Utf16_Cjk         | 8      |     21.37 ns |     1.044 ns |   0.057 ns |  0.97 |    0.01 |         - |          NA |
| Distance_CodePoint         | 8      |     99.56 ns |     3.470 ns |   0.190 ns |  4.54 |    0.06 |         - |          NA |
| NormalizedSimilarity_Utf16 | 8      |     21.81 ns |     0.399 ns |   0.022 ns |  0.99 |    0.01 |         - |          NA |
|                            |        |              |              |            |       |         |           |             |
| **Distance_Utf16**             | **64**     |    **242.93 ns** |     **4.001 ns** |   **0.219 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Distance_Utf16_Cjk         | 64     |    312.32 ns |     2.613 ns |   0.143 ns |  1.29 |    0.00 |         - |          NA |
| Distance_CodePoint         | 64     |    555.55 ns |    30.365 ns |   1.664 ns |  2.29 |    0.01 |         - |          NA |
| NormalizedSimilarity_Utf16 | 64     |    244.11 ns |    66.879 ns |   3.666 ns |  1.00 |    0.01 |         - |          NA |
|                            |        |              |              |            |       |         |           |             |
| **Distance_Utf16**             | **128**    |    **777.96 ns** |    **13.300 ns** |   **0.729 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Distance_Utf16_Cjk         | 128    |  1,509.36 ns |   344.150 ns |  18.864 ns |  1.94 |    0.02 |         - |          NA |
| Distance_CodePoint         | 128    |  1,338.62 ns |    38.524 ns |   2.112 ns |  1.72 |    0.00 |         - |          NA |
| NormalizedSimilarity_Utf16 | 128    |    776.38 ns |     8.733 ns |   0.479 ns |  1.00 |    0.00 |         - |          NA |
|                            |        |              |              |            |       |         |           |             |
| **Distance_Utf16**             | **512**    |  **9,698.64 ns** |   **197.903 ns** |  **10.848 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Distance_Utf16_Cjk         | 512    | 14,115.79 ns |   661.894 ns |  36.281 ns |  1.46 |    0.00 |         - |          NA |
| Distance_CodePoint         | 512    | 11,664.14 ns | 5,212.244 ns | 285.701 ns |  1.20 |    0.03 |         - |          NA |
| NormalizedSimilarity_Utf16 | 512    |  9,799.02 ns | 2,995.913 ns | 164.216 ns |  1.01 |    0.01 |         - |          NA |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.LevenshteinCodePointBenchmarks-report-github

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.5 LTS (Noble Numbat)
AMD EPYC 9V74, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.401
  [Host]   : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX-512F+CD+BW+DQ+VL+VBMI
  ShortRun : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX-512F+CD+BW+DQ+VL+VBMI

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method             | Length | Distinct | Mean         | Error        | StdDev    | Ratio | RatioSD | Allocated | Alloc Ratio |
|------------------- |------- |--------- |-------------:|-------------:|----------:|------:|--------:|----------:|------------:|
| **Distance_CodePoint** | **16**     | **32**       |     **279.3 ns** |     **80.84 ns** |   **4.43 ns** |  **1.00** |    **0.02** |         **-** |          **NA** |
| Distance_Utf16     | 16     | 32       |     198.6 ns |      0.03 ns |   0.00 ns |  0.71 |    0.01 |         - |          NA |
|                    |        |          |              |              |           |       |         |           |             |
| **Distance_CodePoint** | **16**     | **512**      |     **303.3 ns** |    **116.26 ns** |   **6.37 ns** |  **1.00** |    **0.03** |         **-** |          **NA** |
| Distance_Utf16     | 16     | 512      |     199.3 ns |      4.74 ns |   0.26 ns |  0.66 |    0.01 |         - |          NA |
|                    |        |          |              |              |           |       |         |           |             |
| **Distance_CodePoint** | **24**     | **32**       |     **352.6 ns** |     **13.96 ns** |   **0.77 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Distance_Utf16     | 24     | 32       |     270.1 ns |      0.51 ns |   0.03 ns |  0.77 |    0.00 |         - |          NA |
|                    |        |          |              |              |           |       |         |           |             |
| **Distance_CodePoint** | **24**     | **512**      |     **342.3 ns** |     **35.30 ns** |   **1.94 ns** |  **1.00** |    **0.01** |         **-** |          **NA** |
| Distance_Utf16     | 24     | 512      |     270.2 ns |      2.66 ns |   0.15 ns |  0.79 |    0.00 |         - |          NA |
|                    |        |          |              |              |           |       |         |           |             |
| **Distance_CodePoint** | **32**     | **32**       |     **417.2 ns** |     **12.71 ns** |   **0.70 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Distance_Utf16     | 32     | 32       |     344.3 ns |      4.97 ns |   0.27 ns |  0.83 |    0.00 |         - |          NA |
|                    |        |          |              |              |           |       |         |           |             |
| **Distance_CodePoint** | **32**     | **512**      |     **415.4 ns** |     **34.21 ns** |   **1.88 ns** |  **1.00** |    **0.01** |         **-** |          **NA** |
| Distance_Utf16     | 32     | 512      |     343.1 ns |      2.76 ns |   0.15 ns |  0.83 |    0.00 |         - |          NA |
|                    |        |          |              |              |           |       |         |           |             |
| **Distance_CodePoint** | **40**     | **32**       |     **488.8 ns** |    **167.99 ns** |   **9.21 ns** |  **1.00** |    **0.02** |         **-** |          **NA** |
| Distance_Utf16     | 40     | 32       |   1,042.7 ns |    350.90 ns |  19.23 ns |  2.13 |    0.05 |         - |          NA |
|                    |        |          |              |              |           |       |         |           |             |
| **Distance_CodePoint** | **40**     | **512**      |     **492.8 ns** |      **1.98 ns** |   **0.11 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Distance_Utf16     | 40     | 512      |   1,011.1 ns |     80.11 ns |   4.39 ns |  2.05 |    0.01 |         - |          NA |
|                    |        |          |              |              |           |       |         |           |             |
| **Distance_CodePoint** | **128**    | **32**       |   **1,546.2 ns** |     **15.95 ns** |   **0.87 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Distance_Utf16     | 128    | 32       |   4,468.6 ns |    177.50 ns |   9.73 ns |  2.89 |    0.01 |         - |          NA |
|                    |        |          |              |              |           |       |         |           |             |
| **Distance_CodePoint** | **128**    | **512**      |   **1,604.9 ns** |     **11.16 ns** |   **0.61 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Distance_Utf16     | 128    | 512      |   4,447.3 ns |    248.53 ns |  13.62 ns |  2.77 |    0.01 |         - |          NA |
|                    |        |          |              |              |           |       |         |           |             |
| **Distance_CodePoint** | **512**    | **32**       |  **12,723.0 ns** |     **47.97 ns** |   **2.63 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Distance_Utf16     | 512    | 32       |  53,665.6 ns |  1,375.66 ns |  75.40 ns |  4.22 |    0.01 |         - |          NA |
|                    |        |          |              |              |           |       |         |           |             |
| **Distance_CodePoint** | **512**    | **512**      | **335,881.0 ns** | **16,313.44 ns** | **894.19 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Distance_Utf16     | 512    | 512      |  51,650.0 ns |    320.08 ns |  17.54 ns |  0.15 |    0.00 |         - |          NA |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.LevenshteinIncumbentBenchmarks-report-github

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.5 LTS (Noble Numbat)
AMD EPYC 9V74, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.401
  [Host]   : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX-512F+CD+BW+DQ+VL+VBMI
  ShortRun : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX-512F+CD+BW+DQ+VL+VBMI

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method               | Length | Mean          | Error          | StdDev       | Ratio | RatioSD | Gen0   | Allocated | Alloc Ratio |
|--------------------- |------- |--------------:|---------------:|-------------:|------:|--------:|-------:|----------:|------------:|
| **Lodestar**             | **8**      |      **21.45 ns** |       **0.929 ns** |     **0.051 ns** |  **1.00** |    **0.00** |      **-** |         **-** |          **NA** |
| Fastenshtein         | 8      |      64.22 ns |       5.001 ns |     0.274 ns |  2.99 |    0.01 | 0.0033 |      56 B |          NA |
| Quickenshtein        | 8      |      63.25 ns |       0.962 ns |     0.053 ns |  2.95 |    0.01 |      - |         - |          NA |
| F23_StringSimilarity | 8      |     135.94 ns |      21.982 ns |     1.205 ns |  6.34 |    0.05 | 0.0076 |     128 B |          NA |
|                      |        |               |                |              |       |         |        |           |             |
| **Lodestar**             | **64**     |     **244.75 ns** |      **24.697 ns** |     **1.354 ns** |  **1.00** |    **0.01** |      **-** |         **-** |          **NA** |
| Fastenshtein         | 64     |   4,524.91 ns |     256.919 ns |    14.083 ns | 18.49 |    0.10 | 0.0153 |     280 B |          NA |
| Quickenshtein        | 64     |     989.05 ns |      79.714 ns |     4.369 ns |  4.04 |    0.02 |      - |         - |          NA |
| F23_StringSimilarity | 64     |   7,103.78 ns |     360.907 ns |    19.783 ns | 29.03 |    0.16 | 0.0305 |     576 B |          NA |
|                      |        |               |                |              |       |         |        |           |             |
| **Lodestar**             | **512**    |   **9,645.64 ns** |      **93.733 ns** |     **5.138 ns** |  **1.00** |    **0.00** |      **-** |         **-** |          **NA** |
| Fastenshtein         | 512    | 296,163.17 ns | 166,878.945 ns | 9,147.198 ns | 30.70 |    0.82 |      - |    2072 B |          NA |
| Quickenshtein        | 512    |  28,112.18 ns |   5,146.076 ns |   282.074 ns |  2.91 |    0.03 |      - |         - |          NA |
| F23_StringSimilarity | 512    | 580,889.67 ns | 160,871.760 ns | 8,817.924 ns | 60.22 |    0.79 |      - |    4161 B |          NA |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.MetricsBenchmarks-report-github

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.5 LTS (Noble Numbat)
AMD EPYC 9V74, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.401
  [Host]   : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX-512F+CD+BW+DQ+VL+VBMI
  ShortRun : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX-512F+CD+BW+DQ+VL+VBMI

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method         | Samples | Classes | Mean           | Error          | StdDev       | Gen0   | Allocated |
|--------------- |-------- |-------- |---------------:|---------------:|-------------:|-------:|----------:|
| **Matrix**         | **1000**    | **2**       |     **5,636.0 ns** |       **228.7 ns** |     **12.54 ns** | **0.0153** |     **312 B** |
| MatrixWeighted | 1000    | 2       |     5,519.5 ns |       119.9 ns |      6.57 ns | 0.0153 |     312 B |
| AccuracyScore  | 1000    | 2       |       812.0 ns |       175.9 ns |      9.64 ns |      - |         - |
| F1Macro        | 1000    | 2       |     5,614.1 ns |       162.8 ns |      8.93 ns | 0.0229 |     472 B |
| Report         | 1000    | 2       |     7,938.9 ns |       846.5 ns |     46.40 ns | 0.3815 |    6520 B |
| **Matrix**         | **1000**    | **10**      |     **5,959.1 ns** |       **352.9 ns** |     **19.34 ns** | **0.0687** |    **1248 B** |
| MatrixWeighted | 1000    | 10      |     5,850.4 ns |       835.6 ns |     45.80 ns | 0.0687 |    1248 B |
| AccuracyScore  | 1000    | 10      |       820.5 ns |       156.7 ns |      8.59 ns |      - |         - |
| F1Macro        | 1000    | 10      |     6,123.3 ns |     1,676.9 ns |     91.92 ns | 0.0992 |    1664 B |
| Report         | 1000    | 10      |    11,311.3 ns |     2,392.8 ns |    131.16 ns | 0.9155 |   15496 B |
| **Matrix**         | **100000**  | **2**       |   **650,351.9 ns** |     **3,228.8 ns** |    **176.98 ns** |      **-** |     **313 B** |
| MatrixWeighted | 100000  | 2       |   651,543.8 ns |    22,407.8 ns |  1,228.25 ns |      - |     313 B |
| AccuracyScore  | 100000  | 2       |   143,860.8 ns |     4,224.3 ns |    231.55 ns |      - |         - |
| F1Macro        | 100000  | 2       |   676,941.6 ns |    58,417.5 ns |  3,202.06 ns |      - |     473 B |
| Report         | 100000  | 2       |   667,874.0 ns |    87,562.1 ns |  4,799.58 ns |      - |    6545 B |
| **Matrix**         | **100000**  | **10**      |   **758,552.7 ns** |    **93,472.4 ns** |  **5,123.54 ns** |      **-** |    **1249 B** |
| MatrixWeighted | 100000  | 10      |   749,553.6 ns |     2,846.5 ns |    156.02 ns |      - |    1249 B |
| AccuracyScore  | 100000  | 10      |   200,634.8 ns |   256,250.7 ns | 14,045.96 ns |      - |         - |
| F1Macro        | 100000  | 10      |   763,104.3 ns |   183,114.3 ns | 10,037.12 ns |      - |    1665 B |
| Report         | 100000  | 10      |   804,025.4 ns |    44,761.0 ns |  2,453.50 ns |      - |   15841 B |
| **Matrix**         | **1000000** | **2**       | **6,625,629.3 ns** |   **383,676.0 ns** | **21,030.58 ns** |      **-** |     **318 B** |
| MatrixWeighted | 1000000 | 2       | 6,803,358.3 ns |   333,375.8 ns | 18,273.45 ns |      - |     318 B |
| AccuracyScore  | 1000000 | 2       | 1,581,549.2 ns |   418,617.6 ns | 22,945.84 ns |      - |         - |
| F1Macro        | 1000000 | 2       | 6,663,204.0 ns |   720,080.9 ns | 39,470.06 ns |      - |     478 B |
| Report         | 1000000 | 2       | 7,191,967.0 ns |   741,537.3 ns | 40,646.16 ns |      - |    6566 B |
| **Matrix**         | **1000000** | **10**      | **8,149,284.3 ns** | **1,768,766.5 ns** | **96,952.06 ns** |      **-** |    **1260 B** |
| MatrixWeighted | 1000000 | 10      | 7,890,450.0 ns | 1,712,458.9 ns | 93,865.65 ns |      - |    1260 B |
| AccuracyScore  | 1000000 | 10      | 2,421,074.4 ns |    47,677.0 ns |  2,613.34 ns |      - |         - |
| F1Macro        | 1000000 | 10      | 8,038,664.1 ns |   418,023.2 ns | 22,913.26 ns |      - |    1676 B |
| Report         | 1000000 | 10      | 8,121,015.9 ns |   173,370.2 ns |  9,503.01 ns |      - |   15892 B |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.MetricsIncumbentBenchmarks-report-github

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.5 LTS (Noble Numbat)
AMD EPYC 9V74, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.401
  [Host]   : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX-512F+CD+BW+DQ+VL+VBMI
  ShortRun : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX-512F+CD+BW+DQ+VL+VBMI

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method   | Samples | Request       | Mean          | Error         | StdDev       | Ratio  | RatioSD | Gen0     | Gen1     | Gen2     | Allocated  | Alloc Ratio |
|--------- |-------- |-------------- |--------------:|--------------:|-------------:|-------:|--------:|---------:|---------:|---------:|-----------:|------------:|
| **Lodestar** | **100000**  | **Bundle**        |   **6,247.65 μs** |  **3,078.181 μs** |   **168.726 μs** |   **1.00** |    **0.03** |        **-** |        **-** |        **-** |     **1000 B** |        **1.00** |
| MlNet    | 100000  | Bundle        |  30,803.28 μs |  6,679.501 μs |   366.126 μs |   4.93 |    0.13 | 562.5000 | 562.5000 | 562.5000 |  5089870 B |    5,089.87 |
|          |         |               |               |               |              |        |         |          |          |          |            |             |
| **Lodestar** | **100000**  | **AccuracyAlone** |      **90.31 μs** |      **8.378 μs** |     **0.459 μs** |   **1.00** |    **0.01** |        **-** |        **-** |        **-** |          **-** |          **NA** |
| MlNet    | 100000  | AccuracyAlone |  29,757.43 μs |  2,436.531 μs |   133.554 μs | 329.50 |    1.93 | 593.7500 | 593.7500 | 593.7500 |  5090172 B |          NA |
|          |         |               |               |               |              |        |         |          |          |          |            |             |
| **Lodestar** | **1000000** | **Bundle**        |  **92,376.17 μs** | **77,581.368 μs** | **4,252.497 μs** |   **1.00** |    **0.06** |        **-** |        **-** |        **-** |          **-** |          **NA** |
| MlNet    | 1000000 | Bundle        | 198,944.96 μs |  6,699.184 μs |   367.205 μs |   2.16 |    0.09 |        - |        - |        - | 23228948 B |          NA |
|          |         |               |               |               |              |        |         |          |          |          |            |             |
| **Lodestar** | **1000000** | **AccuracyAlone** |   **2,254.37 μs** |    **824.035 μs** |    **45.168 μs** |   **1.00** |    **0.02** |        **-** |        **-** |        **-** |          **-** |          **NA** |
| MlNet    | 1000000 | AccuracyAlone | 197,980.04 μs | 16,533.673 μs |   906.266 μs |  87.84 |    1.55 |        - |        - |        - | 23228008 B |          NA |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.MyersGateBenchmarks-report-github

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.5 LTS (Noble Numbat)
AMD EPYC 9V74, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.401
  [Host]   : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX-512F+CD+BW+DQ+VL+VBMI
  ShortRun : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX-512F+CD+BW+DQ+VL+VBMI

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method     | Band | Mean        | Error      | StdDev    | Ratio | RatioSD | Allocated | Alloc Ratio |
|----------- |----- |------------:|-----------:|----------:|------:|--------:|----------:|------------:|
| **Dp**         | **4**    |    **64.99 ns** |   **0.863 ns** |  **0.047 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Kernel     | 4    |    62.20 ns |   0.483 ns |  0.026 ns |  0.96 |    0.00 |         - |          NA |
| Dp_Cjk     | 4    |    64.31 ns |   1.098 ns |  0.060 ns |  0.99 |    0.00 |         - |          NA |
| Kernel_Cjk | 4    |    63.13 ns |   9.104 ns |  0.499 ns |  0.97 |    0.01 |         - |          NA |
|            |      |             |            |           |       |         |           |             |
| **Dp**         | **6**    |    **91.58 ns** |  **10.416 ns** |  **0.571 ns** |  **1.00** |    **0.01** |         **-** |          **NA** |
| Kernel     | 6    |    67.39 ns |   0.611 ns |  0.033 ns |  0.74 |    0.00 |         - |          NA |
| Dp_Cjk     | 6    |    94.10 ns |   2.951 ns |  0.162 ns |  1.03 |    0.01 |         - |          NA |
| Kernel_Cjk | 6    |   111.65 ns |  13.453 ns |  0.737 ns |  1.22 |    0.01 |         - |          NA |
|            |      |             |            |           |       |         |           |             |
| **Dp**         | **8**    |   **138.34 ns** |   **8.421 ns** |  **0.462 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Kernel     | 8    |    77.82 ns |   0.491 ns |  0.027 ns |  0.56 |    0.00 |         - |          NA |
| Dp_Cjk     | 8    |   122.05 ns |   4.493 ns |  0.246 ns |  0.88 |    0.00 |         - |          NA |
| Kernel_Cjk | 8    |   143.43 ns |   1.266 ns |  0.069 ns |  1.04 |    0.00 |         - |          NA |
|            |      |             |            |           |       |         |           |             |
| **Dp**         | **10**   |   **157.10 ns** |   **5.587 ns** |  **0.306 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Kernel     | 10   |    85.19 ns |   2.033 ns |  0.111 ns |  0.54 |    0.00 |         - |          NA |
| Dp_Cjk     | 10   |   156.53 ns |   7.001 ns |  0.384 ns |  1.00 |    0.00 |         - |          NA |
| Kernel_Cjk | 10   |   133.41 ns |  76.613 ns |  4.199 ns |  0.85 |    0.02 |         - |          NA |
|            |      |             |            |           |       |         |           |             |
| **Dp**         | **12**   |   **209.25 ns** |  **11.127 ns** |  **0.610 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Kernel     | 12   |    92.78 ns |   2.129 ns |  0.117 ns |  0.44 |    0.00 |         - |          NA |
| Dp_Cjk     | 12   |   209.51 ns |   2.007 ns |  0.110 ns |  1.00 |    0.00 |         - |          NA |
| Kernel_Cjk | 12   |   139.11 ns |   0.293 ns |  0.016 ns |  0.66 |    0.00 |         - |          NA |
|            |      |             |            |           |       |         |           |             |
| **Dp**         | **16**   |   **333.89 ns** |  **94.416 ns** |  **5.175 ns** |  **1.00** |    **0.02** |         **-** |          **NA** |
| Kernel     | 16   |   107.68 ns |   4.687 ns |  0.257 ns |  0.32 |    0.00 |         - |          NA |
| Dp_Cjk     | 16   |   335.54 ns | 138.743 ns |  7.605 ns |  1.01 |    0.02 |         - |          NA |
| Kernel_Cjk | 16   |   154.17 ns |   2.717 ns |  0.149 ns |  0.46 |    0.01 |         - |          NA |
|            |      |             |            |           |       |         |           |             |
| **Dp**         | **24**   |   **675.88 ns** | **189.466 ns** | **10.385 ns** |  **1.00** |    **0.02** |         **-** |          **NA** |
| Kernel     | 24   |   138.66 ns |   7.802 ns |  0.428 ns |  0.21 |    0.00 |         - |          NA |
| Dp_Cjk     | 24   |   674.25 ns |  13.759 ns |  0.754 ns |  1.00 |    0.01 |         - |          NA |
| Kernel_Cjk | 24   |   192.80 ns |   4.811 ns |  0.264 ns |  0.29 |    0.00 |         - |          NA |
|            |      |             |            |           |       |         |           |             |
| **Dp**         | **32**   | **1,148.88 ns** |   **1.808 ns** |  **0.099 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Kernel     | 32   |   170.00 ns |  24.987 ns |  1.370 ns |  0.15 |    0.00 |         - |          NA |
| Dp_Cjk     | 32   | 1,256.99 ns |  29.914 ns |  1.640 ns |  1.09 |    0.00 |         - |          NA |
| Kernel_Cjk | 32   |   228.53 ns |   1.015 ns |  0.056 ns |  0.20 |    0.00 |         - |          NA |
|            |      |             |            |           |       |         |           |             |
| **Dp**         | **48**   | **2,507.33 ns** |  **84.463 ns** |  **4.630 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Kernel     | 48   |   233.76 ns |   2.622 ns |  0.144 ns |  0.09 |    0.00 |         - |          NA |
| Dp_Cjk     | 48   | 2,526.29 ns | 172.719 ns |  9.467 ns |  1.01 |    0.00 |         - |          NA |
| Kernel_Cjk | 48   |   299.99 ns |   3.870 ns |  0.212 ns |  0.12 |    0.00 |         - |          NA |
|            |      |             |            |           |       |         |           |             |
| **Dp**         | **64**   | **4,425.44 ns** | **338.149 ns** | **18.535 ns** |  **1.00** |    **0.01** |         **-** |          **NA** |
| Kernel     | 64   |   297.45 ns |  26.778 ns |  1.468 ns |  0.07 |    0.00 |         - |          NA |
| Dp_Cjk     | 64   | 4,388.98 ns |  81.695 ns |  4.478 ns |  0.99 |    0.00 |         - |          NA |
| Kernel_Cjk | 64   |   379.74 ns |  64.377 ns |  3.529 ns |  0.09 |    0.00 |         - |          NA |
|            |      |             |            |           |       |         |           |             |
| **Dp**         | **96**   | **9,733.06 ns** | **384.955 ns** | **21.101 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Kernel     | 96   |   632.73 ns |  43.765 ns |  2.399 ns |  0.07 |    0.00 |         - |          NA |
| Dp_Cjk     | 96   | 9,759.07 ns | 834.243 ns | 45.728 ns |  1.00 |    0.00 |         - |          NA |
| Kernel_Cjk | 96   | 1,251.66 ns | 310.069 ns | 16.996 ns |  0.13 |    0.00 |         - |          NA |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.PartialRatioLongNeedleBenchmarks-report-github

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.5 LTS (Noble Numbat)
AMD EPYC 9V74, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.401
  [Host]   : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX-512F+CD+BW+DQ+VL+VBMI
  ShortRun : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX-512F+CD+BW+DQ+VL+VBMI

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method      | NeedleLength | Mean         | Error       | StdDev     | Allocated |
|------------ |------------- |-------------:|------------:|-----------:|----------:|
| **Embedded**    | **65**           |     **7.739 μs** |   **2.1402 μs** |  **0.1173 μs** |         **-** |
| EqualLength | 65           |     2.275 μs |   0.2441 μs |  0.0134 μs |         - |
| **Embedded**    | **128**          |    **28.460 μs** |   **0.3782 μs** |  **0.0207 μs** |         **-** |
| EqualLength | 128          |     4.261 μs |   0.3259 μs |  0.0179 μs |         - |
| **Embedded**    | **512**          | **1,120.635 μs** | **336.2386 μs** | **18.4304 μs** |         **-** |
| EqualLength | 512          |    36.964 μs |   2.8149 μs |  0.1543 μs |         - |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.PrincipalComponentVarianceBenchmarks-report-github

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.5 LTS (Noble Numbat)
AMD EPYC 9V74, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.401
  [Host]   : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX-512F+CD+BW+DQ+VL+VBMI
  ShortRun : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX-512F+CD+BW+DQ+VL+VBMI

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method                     | Shape   | Mean         | Error        | StdDev     | Ratio | RatioSD | Gen0     | Gen1     | Gen2     | Allocated | Alloc Ratio |
|--------------------------- |-------- |-------------:|-------------:|-----------:|------:|--------:|---------:|---------:|---------:|----------:|------------:|
| **Lodestar_ExplainedVariance** | **100x200** | **10,844.32 μs** |   **326.703 μs** |  **17.908 μs** |  **1.00** |    **0.00** |  **46.8750** |  **46.8750** |  **46.8750** | **318.27 KB** |        **1.00** |
| NumFlat_Pca                | 100x200 | 12,799.60 μs | 3,393.943 μs | 186.033 μs |  1.18 |    0.01 | 187.5000 | 187.5000 | 187.5000 | 628.54 KB |        1.97 |
|                            |         |              |              |            |       |         |          |          |          |           |             |
| **Lodestar_ExplainedVariance** | **2000x10** |    **113.19 μs** |     **4.924 μs** |   **0.270 μs** |  **1.00** |    **0.00** |   **0.1221** |        **-** |        **-** |   **2.38 KB** |        **1.00** |
| NumFlat_Pca                | 2000x10 |    154.73 μs |    43.321 μs |   2.375 μs |  1.37 |    0.02 |        - |        - |        - |   1.94 KB |        0.82 |
|                            |         |              |              |            |       |         |          |          |          |           |             |
| **Lodestar_ExplainedVariance** | **2000x50** |  **2,697.08 μs** |   **109.994 μs** |   **6.029 μs** |  **1.00** |    **0.00** |        **-** |        **-** |        **-** |  **42.07 KB** |        **1.00** |
| NumFlat_Pca                | 2000x50 |  2,208.81 μs |   136.470 μs |   7.480 μs |  0.82 |    0.00 |        - |        - |        - |  40.07 KB |        0.95 |
|                            |         |              |              |            |       |         |          |          |          |           |             |
| **Lodestar_ExplainedVariance** | **200x10**  |     **20.43 μs** |     **0.451 μs** |   **0.025 μs** |  **1.00** |    **0.00** |   **0.1221** |        **-** |        **-** |   **2.38 KB** |        **1.00** |
| NumFlat_Pca                | 200x10  |     21.34 μs |     7.818 μs |   0.429 μs |  1.04 |    0.02 |   0.0916 |        - |        - |   1.94 KB |        0.82 |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.RegressionMetricsBenchmarks-report-github

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.5 LTS (Noble Numbat)
AMD EPYC 9V74, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.401
  [Host]   : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX-512F+CD+BW+DQ+VL+VBMI
  ShortRun : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX-512F+CD+BW+DQ+VL+VBMI

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method   | Samples | Mean        | Error        | StdDev    | Gen0     | Gen1     | Gen2     | Allocated |
|--------- |-------- |------------:|-------------:|----------:|---------:|---------:|---------:|----------:|
| **Mse**      | **100000**  |    **37.05 μs** |     **1.165 μs** |  **0.064 μs** |        **-** |        **-** |        **-** |         **-** |
| Mae      | 100000  |    36.51 μs |     1.178 μs |  0.065 μs |        - |        - |        - |         - |
| R2Score  | 100000  |    95.06 μs |     0.495 μs |  0.027 μs |        - |        - |        - |      64 B |
| MedianAe | 100000  |   408.42 μs |   187.018 μs | 10.251 μs | 199.7070 | 199.7070 | 199.7070 |  800186 B |
| **Mse**      | **1000000** |   **369.87 μs** |     **4.581 μs** |  **0.251 μs** |        **-** |        **-** |        **-** |         **-** |
| Mae      | 1000000 |   366.30 μs |    90.226 μs |  4.946 μs |        - |        - |        - |         - |
| R2Score  | 1000000 |   950.62 μs |    15.399 μs |  0.844 μs |        - |        - |        - |      64 B |
| MedianAe | 1000000 | 4,571.70 μs | 1,549.296 μs | 84.922 μs | 320.3125 | 320.3125 | 320.3125 | 8000269 B |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.TokenizerIncumbentBenchmarks-report-github

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.5 LTS (Noble Numbat)
AMD EPYC 9V74, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.401
  [Host]   : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX-512F+CD+BW+DQ+VL+VBMI
  ShortRun : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX-512F+CD+BW+DQ+VL+VBMI

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method       | Model         | Mean      | Error     | StdDev   | Ratio | RatioSD | Gen0      | Allocated | Alloc Ratio |
|------------- |-------------- |----------:|----------:|---------:|------:|--------:|----------:|----------:|------------:|
| **Lodestar**     | **WordPiece**     |  **28.35 ms** |  **3.251 ms** | **0.178 ms** |  **1.00** |    **0.01** |  **531.2500** |   **8.71 MB** |        **1.00** |
| MlTokenizers | WordPiece     |  42.44 ms |  2.479 ms | 0.136 ms |  1.50 |    0.01 |  166.6667 |   3.55 MB |        0.41 |
|              |               |           |           |          |       |         |           |           |             |
| **Lodestar**     | **SentencePiece** |  **36.98 ms** |  **5.115 ms** | **0.280 ms** |  **1.00** |    **0.01** |  **307.6923** |   **5.44 MB** |        **1.00** |
| MlTokenizers | SentencePiece |  45.39 ms |  6.857 ms | 0.376 ms |  1.23 |    0.01 |  166.6667 |   3.09 MB |        0.57 |
|              |               |           |           |          |       |         |           |           |             |
| **Lodestar**     | **ByteLevelBpe**  |  **67.04 ms** |  **9.919 ms** | **0.544 ms** |  **1.00** |    **0.01** | **1750.0000** |  **28.47 MB** |        **1.00** |
| MlTokenizers | ByteLevelBpe  | 208.68 ms | 68.280 ms | 3.743 ms |  3.11 |    0.05 | 3666.6667 |  59.08 MB |        2.08 |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.VectorizerIncumbentBenchmarks-report-github

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.5 LTS (Noble Numbat)
AMD EPYC 9V74, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.401
  [Host]   : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX-512F+CD+BW+DQ+VL+VBMI
  ShortRun : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX-512F+CD+BW+DQ+VL+VBMI

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method   | Documents | Mean       | Error      | StdDev    | Ratio | RatioSD | Gen0       | Gen1       | Gen2       | Allocated | Alloc Ratio |
|--------- |---------- |-----------:|-----------:|----------:|------:|--------:|-----------:|-----------:|-----------:|----------:|------------:|
| **Lodestar** | **200**       |   **5.920 ms** |  **0.9427 ms** | **0.0517 ms** |  **1.00** |    **0.01** |   **296.8750** |   **218.7500** |   **140.6250** |   **5.13 MB** |        **1.00** |
| MlNet    | 200       |  45.721 ms | 89.6699 ms | 4.9151 ms |  7.72 |    0.72 |  7600.0000 |  7600.0000 |  7600.0000 |  28.27 MB |        5.52 |
|          |           |            |            |           |       |         |            |            |            |           |             |
| **Lodestar** | **1000**      |  **24.745 ms** |  **5.1815 ms** | **0.2840 ms** |  **1.00** |    **0.01** |  **2687.5000** |  **2468.7500** |  **1500.0000** |  **24.92 MB** |        **1.00** |
| MlNet    | 1000      | 318.719 ms | 29.1627 ms | 1.5985 ms | 12.88 |    0.14 | 76000.0000 | 76000.0000 | 76000.0000 |  324.5 MB |       13.02 |

<!-- markdownlint-enable MD060 -->

## Against rapidfuzz, in this same run

Both sides on this VM in these minutes, which is what makes the ratio readable where the absolutes are not.

- `levenshtein`
- `indel`
- `metrics`
- `persistence`
- `stats`
- `splitters`
- `glm`
- `var`
- `ols`

### compare-glm

```text
Python: {'scipy': '1.18.1', 'statsmodels': '0.15.0', 'numpy': '2.5.3'} (py 3.12.14)
C#:     Lodestar on .NET 10.0.12
```

<!-- markdownlint-disable MD060 -->

| operation | C# ms | Py ms | wall | C# cpu | Py cpu | cpu |
|:---|---:|---:|---:|---:|---:|---:|
| glm_negative_binomial_n1000 | 0.573 | 2.270 | 3.96x | 0.573 | 2.269 | 3.96x |
| glm_gamma_n1000 | 0.529 | 2.992 | 5.66x | 0.529 | 2.992 | 5.66x |
| glm_poisson_exposure_n1000 | 0.391 | 2.635 | 6.73x | 0.391 | 2.634 | 6.73x |
| mnlogit_n1000 | 0.734 | 10.727 | 14.61x | 0.734 | 10.725 | 14.61x |
| glm_negative_binomial_n10000 | 5.507 | 8.418 | 1.53x | 5.731 | 8.417 | 1.47x |
| glm_gamma_n10000 | 4.701 | 9.851 | 2.10x | 5.007 | 9.849 | 1.97x |
| glm_poisson_exposure_n10000 | 4.281 | 9.537 | 2.23x | 4.474 | 9.536 | 2.13x |
| mnlogit_n10000 | 7.588 | 57.191 | 7.54x | 7.597 | 57.184 | 7.53x |
| glm_negative_binomial_n100000 | 57.336 | 92.452 | 1.61x | 58.763 | 369.397 | 6.29x |
| glm_gamma_n100000 | 48.478 | 93.726 | 1.93x | 49.684 | 373.847 | 7.52x |
| glm_poisson_exposure_n100000 | 57.211 | 85.548 | 1.50x | 59.460 | 341.506 | 5.74x |
| mnlogit_n100000 | 76.476 | 536.956 | 7.02x | 76.509 | 1133.721 | 14.82x |

ratio > 1 means Lodestar is faster. cpu is the honest one on both sides:
elapsed time hides .NET's background GC threads, and numpy's BLAS
threads too -- statsmodels at 100 000 rows spends ~10x more cpu than wall.

<!-- markdownlint-enable MD060 -->

### compare-indel

```text
Python: rapidfuzz 3.14.6 (py 3.12.14)
C#:     Lodestar.Text on .NET 10.0.12 (mode Utf16Unit)
```

<!-- markdownlint-disable MD060 -->

| alphabet | length | Python ns/pair | C# ns/pair | speedup (py/C#) |
|---|---:|---:|---:|:---|
| latin | 8 | 84.8 | 18.4 | 4.60x C# faster |
| latin | 32 | 123.2 | 53.3 | 2.31x C# faster |
| latin | 128 | 371.4 | 320.0 | 1.16x C# faster |
| latin | 512 | 3784.6 | 4135.4 | 1.09x Py faster |
| cjk | 8 | 99.3 | 18.4 | 5.38x C# faster |
| cjk | 32 | 182.3 | 112.7 | 1.62x C# faster |
| cjk | 128 | 1582.5 | 1091.1 | 1.45x C# faster |
| cjk | 512 | 13132.0 | 7288.0 | 1.80x C# faster |

Note: Indel is len(a)+len(b)-2*LCS on both sides, so this compares the subsequence kernels. Lodestar's is Hyyro's bit-parallel LLCS above a pattern of 8 and a rolling-row dynamic program below it (#273).

<!-- markdownlint-enable MD060 -->

### compare-levenshtein

```text
Python: rapidfuzz 3.14.6 (py 3.12.14)
C#:     Lodestar.Text on .NET 10.0.12 (mode Utf16Unit)
```

<!-- markdownlint-disable MD060 -->

| alphabet | length | Python ns/pair | C# ns/pair | speedup (py/C#) |
|---|---:|---:|---:|:---|
| latin | 8 | 103.9 | 14.1 | 7.38x C# faster |
| latin | 32 | 194.4 | 98.0 | 1.98x C# faster |
| latin | 128 | 1401.8 | 747.6 | 1.88x C# faster |
| latin | 512 | 12083.4 | 10483.0 | 1.15x C# faster |
| cjk | 8 | 107.1 | 14.1 | 7.59x C# faster |
| cjk | 32 | 223.7 | 146.9 | 1.52x C# faster |
| cjk | 128 | 2346.4 | 1653.7 | 1.42x C# faster |
| cjk | 512 | 20399.0 | 14770.6 | 1.38x C# faster |

Note: Python times the realistic per-call loop; rapidfuzz's C core uses the bit-parallel Myers algorithm, so it scales better on long strings.

<!-- markdownlint-enable MD060 -->

### compare-metrics

```text
Python: {'scikit-learn': '1.9.0', 'numpy': '2.5.3'} (py 3.12.14)
C#:     Lodestar on .NET 10.0.12
```

<!-- markdownlint-disable MD060 -->

| operation | C# ms | Py ms | wall | C# cpu | Py cpu | cpu |
|:---|---:|---:|---:|---:|---:|---:|
| confusion_matrix_n1000_k2 | 0.007 | 0.591 | 87.16x | 0.007 | 0.591 | 87.16x |
| accuracy_n1000_k2 | 0.001 | 0.308 | 377.70x | 0.001 | 0.308 | 377.67x |
| precision_recall_f1_macro_n1000_k2 | 0.006 | 1.077 | 193.32x | 0.006 | 1.077 | 193.32x |
| classification_report_n1000_k2 | 0.008 | 4.106 | 529.59x | 0.008 | 4.105 | 529.57x |
| roc_auc_binary_n1000_k2 | 0.013 | 1.205 | 95.14x | 0.013 | 1.205 | 95.15x |
| balanced_accuracy_n1000_k2 | 0.006 | 0.636 | 112.74x | 0.006 | 0.636 | 112.70x |
| matthews_n1000_k2 | 0.005 | 1.205 | 220.52x | 0.005 | 1.205 | 220.52x |
| cohen_kappa_n1000_k2 | 0.005 | 0.676 | 123.06x | 0.005 | 0.676 | 123.06x |
| mse_n1000_k2 | 0.000 | 0.166 | 411.35x | 0.000 | 0.166 | 411.34x |
| mae_n1000_k2 | 0.000 | 0.168 | 423.56x | 0.000 | 0.168 | 423.58x |
| median_ae_n1000_k2 | 0.004 | 0.181 | 47.35x | 0.004 | 0.181 | 47.35x |
| r2_n1000_k2 | 0.001 | 0.213 | 206.34x | 0.001 | 0.213 | 206.35x |
| confusion_matrix_n1000_k10 | 0.007 | 0.593 | 83.56x | 0.007 | 0.593 | 83.57x |
| accuracy_n1000_k10 | 0.001 | 0.309 | 380.39x | 0.001 | 0.309 | 380.38x |
| precision_recall_f1_macro_n1000_k10 | 0.006 | 1.100 | 181.02x | 0.006 | 1.100 | 181.03x |
| classification_report_n1000_k10 | 0.011 | 4.244 | 384.39x | 0.011 | 4.244 | 384.40x |
| roc_auc_ovr_macro_n1000_k10 | 0.422 | 6.294 | 14.93x | 0.422 | 6.294 | 14.93x |
| balanced_accuracy_n1000_k10 | 0.006 | 0.642 | 103.15x | 0.006 | 0.642 | 103.15x |
| matthews_n1000_k10 | 0.006 | 1.238 | 200.23x | 0.006 | 1.238 | 200.22x |
| cohen_kappa_n1000_k10 | 0.006 | 0.683 | 107.11x | 0.006 | 0.683 | 107.10x |
| mse_n1000_k10 | 0.000 | 0.167 | 411.46x | 0.000 | 0.167 | 411.43x |
| mae_n1000_k10 | 0.000 | 0.167 | 421.57x | 0.000 | 0.167 | 421.57x |
| median_ae_n1000_k10 | 0.004 | 0.179 | 46.70x | 0.004 | 0.179 | 46.70x |
| r2_n1000_k10 | 0.001 | 0.209 | 202.42x | 0.001 | 0.209 | 202.41x |
| confusion_matrix_n100000_k2 | 0.776 | 8.518 | 10.98x | 0.776 | 8.517 | 10.98x |
| accuracy_n100000_k2 | 0.082 | 2.935 | 35.75x | 0.082 | 2.935 | 35.75x |
| precision_recall_f1_macro_n100000_k2 | 0.655 | 9.758 | 14.89x | 0.655 | 9.756 | 14.89x |
| classification_report_n100000_k2 | 0.669 | 21.001 | 31.38x | 0.669 | 20.999 | 31.38x |
| roc_auc_binary_n100000_k2 | 2.294 | 22.524 | 9.82x | 2.294 | 22.522 | 9.82x |
| balanced_accuracy_n100000_k2 | 0.671 | 8.655 | 12.90x | 0.671 | 8.653 | 12.90x |
| matthews_n100000_k2 | 0.672 | 17.610 | 26.19x | 0.672 | 17.607 | 26.19x |
| cohen_kappa_n100000_k2 | 0.674 | 8.741 | 12.98x | 0.674 | 8.739 | 12.98x |
| mse_n100000_k2 | 0.037 | 0.287 | 7.79x | 0.037 | 0.287 | 7.79x |
| mae_n100000_k2 | 0.036 | 0.285 | 7.87x | 0.036 | 0.285 | 7.86x |
| median_ae_n100000_k2 | 0.452 | 1.469 | 3.25x | 0.465 | 1.469 | 3.16x |
| r2_n100000_k2 | 0.095 | 0.457 | 4.81x | 0.095 | 0.457 | 4.81x |
| confusion_matrix_n100000_k10 | 0.748 | 8.510 | 11.38x | 0.748 | 8.508 | 11.37x |
| accuracy_n100000_k10 | 0.082 | 2.936 | 35.75x | 0.082 | 2.935 | 35.75x |
| precision_recall_f1_macro_n100000_k10 | 0.761 | 10.289 | 13.52x | 0.761 | 10.287 | 13.52x |
| classification_report_n100000_k10 | 0.815 | 23.152 | 28.41x | 0.815 | 23.146 | 28.41x |
| roc_auc_ovr_macro_n100000_k10 | 25.896 | 184.466 | 7.12x | 25.891 | 184.448 | 7.12x |
| balanced_accuracy_n100000_k10 | 0.803 | 8.575 | 10.68x | 0.803 | 8.574 | 10.68x |
| matthews_n100000_k10 | 0.749 | 17.801 | 23.78x | 0.748 | 17.797 | 23.78x |
| cohen_kappa_n100000_k10 | 0.876 | 8.597 | 9.82x | 0.875 | 8.596 | 9.82x |
| mse_n100000_k10 | 0.037 | 0.285 | 7.74x | 0.037 | 0.285 | 7.74x |
| mae_n100000_k10 | 0.036 | 0.282 | 7.78x | 0.036 | 0.282 | 7.78x |
| median_ae_n100000_k10 | 0.500 | 1.463 | 2.93x | 0.546 | 1.463 | 2.68x |
| r2_n100000_k10 | 0.095 | 0.452 | 4.75x | 0.095 | 0.452 | 4.75x |
| confusion_matrix_n1000000_k2 | 6.811 | 81.323 | 11.94x | 6.810 | 81.275 | 11.93x |
| accuracy_n1000000_k2 | 1.593 | 27.283 | 17.12x | 1.593 | 27.274 | 17.12x |
| precision_recall_f1_macro_n1000000_k2 | 6.880 | 88.839 | 12.91x | 6.878 | 88.825 | 12.91x |
| classification_report_n1000000_k2 | 6.872 | 173.421 | 25.23x | 6.871 | 173.403 | 25.24x |
| roc_auc_binary_n1000000_k2 | 42.207 | 250.697 | 5.94x | 42.193 | 250.675 | 5.94x |
| balanced_accuracy_n1000000_k2 | 6.895 | 81.343 | 11.80x | 6.894 | 81.322 | 11.80x |
| matthews_n1000000_k2 | 6.887 | 164.869 | 23.94x | 6.886 | 164.851 | 23.94x |
| cohen_kappa_n1000000_k2 | 6.887 | 81.926 | 11.90x | 6.886 | 81.923 | 11.90x |
| mse_n1000000_k2 | 0.369 | 1.892 | 5.12x | 0.369 | 1.892 | 5.12x |
| mae_n1000000_k2 | 0.363 | 1.678 | 4.62x | 0.363 | 1.678 | 4.62x |
| median_ae_n1000000_k2 | 4.286 | 12.600 | 2.94x | 4.324 | 12.599 | 2.91x |
| r2_n1000000_k2 | 0.950 | 3.217 | 3.39x | 0.950 | 3.217 | 3.39x |
| confusion_matrix_n1000000_k10 | 7.879 | 82.100 | 10.42x | 7.878 | 82.065 | 10.42x |
| accuracy_n1000000_k10 | 2.400 | 27.100 | 11.29x | 2.400 | 27.095 | 11.29x |
| precision_recall_f1_macro_n1000000_k10 | 8.175 | 94.246 | 11.53x | 8.175 | 94.237 | 11.53x |
| classification_report_n1000000_k10 | 8.243 | 195.184 | 23.68x | 8.242 | 195.153 | 23.68x |
| balanced_accuracy_n1000000_k10 | 8.215 | 81.347 | 9.90x | 8.213 | 81.336 | 9.90x |
| matthews_n1000000_k10 | 8.230 | 170.758 | 20.75x | 8.229 | 170.746 | 20.75x |
| cohen_kappa_n1000000_k10 | 8.254 | 81.124 | 9.83x | 8.253 | 81.114 | 9.83x |
| mse_n1000000_k10 | 0.370 | 1.820 | 4.91x | 0.370 | 1.820 | 4.91x |
| mae_n1000000_k10 | 0.364 | 1.773 | 4.87x | 0.364 | 1.772 | 4.87x |
| median_ae_n1000000_k10 | 4.140 | 12.578 | 3.04x | 4.173 | 12.576 | 3.01x |
| r2_n1000000_k10 | 0.957 | 3.195 | 3.34x | 0.957 | 3.195 | 3.34x |

ratio > 1 means Lodestar is faster. cpu is the merge gate for this branch
(docs/guides/performance.md): every operation, every size, must be >= 1x.

<!-- markdownlint-enable MD060 -->

### compare-ols

```text
Python: {'scipy': '1.18.1', 'statsmodels': '0.15.0', 'numpy': '2.5.3'} (py 3.12.14)
C#:     Lodestar on .NET 10.0.12
```

<!-- markdownlint-disable MD060 -->

| operation | C# ms | Py ms | wall | C# cpu | Py cpu | cpu |
|:---|---:|---:|---:|---:|---:|---:|
| ols_summary_n1000 | 0.039 | 1.946 | 50.36x | 0.039 | 1.946 | 50.37x |
| ols_hac_n1000 | 0.135 | 2.364 | 17.48x | 0.135 | 2.364 | 17.48x |
| ols_cluster_n1000 | 0.052 | 2.420 | 46.97x | 0.052 | 2.420 | 46.97x |
| ols_summary_n10000 | 0.370 | 8.802 | 23.78x | 0.370 | 8.800 | 23.78x |
| ols_hac_n10000 | 1.424 | 9.862 | 6.92x | 1.431 | 9.860 | 6.89x |
| ols_cluster_n10000 | 0.508 | 10.429 | 20.53x | 0.511 | 10.428 | 20.40x |
| ols_summary_n100000 | 3.655 | 84.061 | 23.00x | 3.676 | 334.489 | 90.99x |
| ols_hac_n100000 | 14.057 | 94.177 | 6.70x | 14.312 | 375.783 | 26.26x |
| ols_cluster_n100000 | 5.596 | 97.941 | 17.50x | 5.797 | 390.943 | 67.43x |

ratio > 1 means Lodestar is faster. cpu is the honest one on both sides:
elapsed time hides .NET's background GC threads, and numpy's BLAS
threads too -- statsmodels at 100 000 rows spends ~10x more cpu than wall.

<!-- markdownlint-enable MD060 -->

### compare-persistence

```text
Python: {'tokenizers': '0.23.2', 'sentencepiece': '0.2.2', 'scikit-learn': '1.9.0', 'numpy': '2.5.3'} (py 3.12.14)
C#:     Lodestar on .NET 10.0.12
```

<!-- markdownlint-disable MD060 -->

| operation | C# ms | Py ms | wall | C# cpu | Py cpu | cpu | C# bytes | Py bytes |
|:---|---:|---:|---:|---:|---:|---:|---:|---:|
| vocab_txt | 4.007 | 7.849 | 1.96x | 4.470 | 7.848 | 1.76x | 228,891 | 228,891 |
| tokenizer_json_wordpiece | 9.435 | 13.883 | 1.47x | 9.785 | 13.881 | 1.42x | 706,526 | 706,526 |
| tokenizer_json_unigram | 9.668 | 37.586 | 3.89x | 9.972 | 37.582 | 3.77x | 1,990,038 | 1,990,038 |
| spiece_model | 4.153 | 24.085 | 5.80x | 4.343 | 24.081 | 5.54x | 533,084 | 533,084 |
| tfidf_save | 1.295 | 2.009 | 1.55x | 1.318 | 2.009 | 1.52x | 581,787 | 591,922 |
| tfidf_load | 4.377 | 3.248 | 0.74x | 5.433 | 3.247 | 0.60x | 581,787 | 591,922 |
| embedding_index_save | 2.954 | 1.312 | 0.44x | 3.157 | 1.311 | 0.42x | 20,589,007 | 15,360,128 |
| embedding_index_save_file | 74.948 | 74.965 | 1.00x | 8.455 | 3.962 | 0.47x | 20,589,007 | 15,360,128 |
| embedding_index_load | 3.471 | 1.347 | 0.39x | 3.727 | 1.347 | 0.36x | 20,589,007 | 15,360,128 |
| embedding_index_load_file | 4.151 | 0.807 | 0.19x | 4.500 | 0.807 | 0.18x | 20,589,007 | 15,360,128 |
| embedding_index_load_memory | 2.584 | 1.305 | 0.51x | 2.794 | 1.305 | 0.47x | 20,589,007 | 15,360,128 |
| embedding_index_ingest_npy | 0.990 | 1.271 | 1.28x | 1.209 | 1.271 | 1.05x | 15,360,128 | 15,360,128 |
| embedding_index_view_floor | 0.000 | 0.000 | 82.13x | 0.000 | 0.000 | 82.13x | 20,589,007 | 15,360,128 |
| embedding_index_save_gzip | 351.860 | 497.205 | 1.41x | 353.734 | 497.116 | 1.41x | 15,250,490 | 14,022,374 |
| embedding_index_load_gzip | 57.816 | 56.480 | 0.98x | 58.227 | 56.476 | 0.97x | 15,250,490 | 14,022,374 |

ratio > 1 means Lodestar is faster. cpu is the honest one: elapsed time
hides work .NET does on background GC threads; CPython is single-threaded.
bytes is what the row wrote or read; a results file from before #378
carries none, and the two columns then disappear rather than read zero.

<!-- markdownlint-enable MD060 -->

### compare-splitters

```text
Python: {'scikit-learn': '1.9.0', 'numpy': '2.5.3'} (py 3.12.14)
C#:     Lodestar on .NET 10.0.12
```

<!-- markdownlint-disable MD060 -->

| operation | C# ms | Py ms | wall | C# cpu | Py cpu | cpu |
|:---|---:|---:|---:|---:|---:|---:|
| kfold_n10000 | 0.072 | 0.084 | 1.17x | 0.072 | 0.084 | 1.17x |
| stratified_n10000 | 0.187 | 0.653 | 3.49x | 0.187 | 0.653 | 3.49x |
| traintest_n10000 | 0.004 | 0.136 | 34.31x | 0.004 | 0.136 | 34.32x |
| kfold_n100000 | 0.955 | 2.365 | 2.48x | 1.063 | 2.364 | 2.22x |
| stratified_n100000 | 2.126 | 7.044 | 3.31x | 2.233 | 7.043 | 3.15x |
| traintest_n100000 | 0.163 | 0.295 | 1.81x | 0.164 | 0.295 | 1.80x |
| kfold_n1000000 | 8.775 | 17.458 | 1.99x | 9.233 | 17.456 | 1.89x |
| stratified_n1000000 | 23.639 | 59.042 | 2.50x | 24.664 | 59.030 | 2.39x |
| traintest_n1000000 | 0.594 | 1.814 | 3.06x | 0.699 | 1.814 | 2.60x |

ratio > 1 means Lodestar is faster. cpu is the honest one on both sides:
elapsed time hides .NET's background GC threads, and numpy's BLAS
threads too -- statsmodels at 100 000 rows spends ~10x more cpu than wall.

<!-- markdownlint-enable MD060 -->

### compare-stats

```text
Python: {'scipy': '1.18.1', 'statsmodels': '0.15.0', 'numpy': '2.5.3'} (py 3.12.14)
C#:     Lodestar on .NET 10.0.12
```

<!-- markdownlint-disable MD060 -->

| operation | C# ms | Py ms | wall | C# cpu | Py cpu | cpu |
|:---|---:|---:|---:|---:|---:|---:|
| welch_t_n1000 | 0.003 | 0.481 | 138.09x | 0.003 | 0.481 | 138.05x |
| mann_whitney_n1000 | 0.024 | 0.428 | 17.72x | 0.024 | 0.428 | 17.72x |
| chi_square_n1000 | 0.000 | 0.194 | 1387.56x | 0.000 | 0.194 | 1387.74x |
| welch_t_n10000 | 0.033 | 0.518 | 15.75x | 0.033 | 0.518 | 15.75x |
| mann_whitney_n10000 | 0.365 | 2.249 | 6.16x | 0.365 | 2.249 | 6.16x |
| chi_square_n10000 | 0.001 | 0.197 | 196.53x | 0.001 | 0.197 | 196.54x |
| welch_t_n100000 | 0.328 | 0.842 | 2.56x | 0.328 | 0.841 | 2.56x |
| mann_whitney_n100000 | 4.719 | 23.798 | 5.04x | 4.719 | 23.795 | 5.04x |
| chi_square_n100000 | 0.011 | 0.211 | 18.65x | 0.011 | 0.211 | 18.65x |

ratio > 1 means Lodestar is faster. cpu is the honest one on both sides:
elapsed time hides .NET's background GC threads, and numpy's BLAS
threads too -- statsmodels at 100 000 rows spends ~10x more cpu than wall.

<!-- markdownlint-enable MD060 -->

### compare-var

```text
Python: {'scipy': '1.18.1', 'statsmodels': '0.15.0', 'numpy': '2.5.3'} (py 3.12.14)
C#:     Lodestar on .NET 10.0.12
```

<!-- markdownlint-disable MD060 -->

| operation | C# ms | Py ms | wall | C# cpu | Py cpu | cpu |
|:---|---:|---:|---:|---:|---:|---:|
| var_n1000 | 0.055 | 1.958 | 35.44x | 0.055 | 1.958 | 35.44x |
| var_n10000 | 0.621 | 12.732 | 20.52x | 0.624 | 12.731 | 20.41x |
| var_n100000 | 6.243 | 122.199 | 19.57x | 6.577 | 122.184 | 18.58x |

ratio > 1 means Lodestar is faster. cpu is the honest one on both sides:
elapsed time hides .NET's background GC threads, and numpy's BLAS
threads too -- statsmodels at 100 000 rows spends ~10x more cpu than wall.

<!-- markdownlint-enable MD060 -->

## Selected, and not reached tonight

The run stops starting classes when the budget left cannot hold one, so these were carried to the next run rather than measured badly or killed mid-flight. They are selected again tomorrow whether or not anything else changes.

- `BitParallelEditDistanceBenchmarks`
- `Bm25Benchmarks`
- `ChainedProductBenchmarks`
- `CoxBenchmarks`
- `DistributionTailBenchmarks`
- `GlmBenchmarks`
- `GlmOffsetBenchmarks`
- `GlmPoissonBenchmarks`
- `GlsBenchmarks`
- `HacClusterBenchmarks`
- `MultinomialLogitBenchmarks`
- `OlsBenchmarks`
- `PersistenceBenchmarks`
- `QuantileBenchmarks`
- `RankTestBenchmarks`
- `RobustCovarianceBenchmarks`
- `SerialCorrelationBenchmarks`
- `SimilaritySketchBenchmarks`
- `SplitterIncumbentBenchmarks`
- `StationarityBenchmarks`
- `StatsBenchmarks`
- `StopWordBenchmarks`
- `SurvivalBenchmarks`
- `TiledCosineTopKBenchmarks`
- `TiledMinHashSignaturesBenchmarks`
- `TiledSparseDenseProductBenchmarks`
- `VectorAutoregressionBenchmarks`
- `VectorMathBenchmarks`
- `VectorizerBenchmarks`
- `WeightedLeastSquaresBenchmarks`

## Ratios that moved

Read against `bench/nightly/ratios.csv` by `tools/nightly_series.py`, under the thresholds of [decision 0126](0126-the-nightly-reports-a-ratio-that-steps-past-its-noise-or-drifts-over-ten-days). A ratio moves when either side of it does: read its baseline before calling a movement a regression.

**New tonight: 3.** Each of these had not moved on its previous reading.

| class | parameters | method | kind | tonight | against | change | threshold |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: |
| `MyersGateBenchmarks` | Band=96 | `Kernel` | drift | 0.07 | 0.1 | -30% | 20% |
| `LevenshteinCodePointBenchmarks` | Length=512, Distinct=32 | `Distance_Utf16` | drift | 4.22 | 3.41 | +23% | 20% |
| `LevenshteinIncumbentBenchmarks` | Length=64 | `F23_StringSimilarity` | drift | 29.03 | 37.22 | -21% | 20% |

**Still away from their median: 21.** These moved on an earlier run, and their median has not caught up yet.

| class | parameters | method | kind | tonight | against | change | threshold |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: |
| `FuzzIncumbentBenchmarks` | Operation=PartialRatio | `FuzzySharp` | drift | 13.16 | 0.85 | +1449% | 20% |
| `TokenizerIncumbentBenchmarks` | Model=SentencePiece | `MlTokenizers` | step | 1.23 | 0.16 | +669% | 30% |
| `MetricsIncumbentBenchmarks` | Samples=100000, Request=AccuracyAlone | `MlNet` | step | 329.5 | 133.83 | +146% | 41% |
| `IndelBenchmarks` | Length=512 | `Distance_CodePoint` | step | 1.08 | 44.42 | -98% | 60% |
| `IndelBenchmarks` | Length=128 | `Distance_CodePoint` | step | 1.05 | 22.68 | -95% | 37% |
| `FuzzBenchmarks` | — | `PartialRatio` | step | 7.04 | 115.27 | -94% | 82% |
| `IndelBenchmarks` | Length=32 | `Distance_CodePoint` | step | 1.08 | 15.24 | -93% | 44% |
| `IndelBenchmarks` | Length=24 | `Distance_CodePoint` | step | 1.13 | 12.86 | -91% | 66% |
| `IndelBenchmarks` | Length=16 | `Distance_CodePoint` | step | 1.17 | 5.3 | -78% | 48% |
| `IndelBenchmarks` | Length=20 | `Distance_CodePoint` | step | 1.15 | 4.98 | -77% | 30% |
| `IndelBenchmarks` | Length=12 | `Distance_CodePoint` | step | 1.22 | 4.86 | -75% | 43% |
| `IndelBenchmarks` | Length=8 | `Distance_CodePoint` | step | 1.21 | 4.82 | -75% | 34% |
| `TokenizerIncumbentBenchmarks` | Model=WordPiece | `MlTokenizers` | step | 1.5 | 0.87 | +72% | 30% |
| `BpeBenchmarks` | — | `Bpe` | step | 2.64 | 1.74 | +52% | 30% |
| `LcsGateBenchmarks` | Band=96 | `Kernel` | drift | 0.03 | 0.06 | -50% | 20% |
| `LevenshteinCodePointBenchmarks` | Length=128, Distinct=32 | `Distance_Utf16` | drift | 2.89 | 2.14 | +34% | 20% |
| `LcsGateBenchmarks` | Band=18 | `Kernel_Cjk` | drift | 0.21 | 0.28 | -32% | 20% |
| `LevenshteinCodePointBenchmarks` | Length=128, Distinct=512 | `Distance_Utf16` | step | 2.77 | 2.11 | +31% | 30% |
| `LcsGateBenchmarks` | Band=18 | `Kernel` | drift | 0.13 | 0.17 | -29% | 20% |
| `MyersGateBenchmarks` | Band=64 | `Kernel_Cjk` | drift | 0.09 | 0.07 | +29% | 20% |
| `LcsGateBenchmarks` | Band=48 | `Kernel` | drift | 0.04 | 0.04 | +25% | 20% |
