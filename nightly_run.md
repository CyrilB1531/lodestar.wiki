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

| Method             | CorpusSize | Mean       | Error      | StdDev    | Ratio | Gen0    | Gen1   | Allocated | Alloc Ratio |
|------------------- |----------- |-----------:|-----------:|----------:|------:|--------:|-------:|----------:|------------:|
| **UnitLoop**           | **1**          |   **4.339 μs** |  **0.5990 μs** | **0.0328 μs** |  **1.00** |  **0.1297** |      **-** |   **2.23 KB** |        **1.00** |
| EmbedBatch         | 1          |   4.550 μs |  0.6730 μs | 0.0369 μs |  1.05 |  0.1602 |      - |   2.63 KB |        1.18 |
| EmbedBatchBucketed | 1          |   4.577 μs |  0.4536 μs | 0.0249 μs |  1.05 |  0.1602 |      - |   2.63 KB |        1.18 |
|                    |            |            |            |           |       |         |        |           |             |
| **UnitLoop**           | **8**          |  **53.681 μs** |  **5.6745 μs** | **0.3110 μs** |  **1.00** |  **1.7700** |      **-** |  **29.16 KB** |        **1.00** |
| EmbedBatch         | 8          |  29.975 μs |  6.9262 μs | 0.3796 μs |  0.56 |  1.3428 | 0.0305 |  22.19 KB |        0.76 |
| EmbedBatchBucketed | 8          |  28.839 μs |  3.6443 μs | 0.1998 μs |  0.54 |  1.3428 | 0.0305 |  22.19 KB |        0.76 |
|                    |            |            |            |           |       |         |        |           |             |
| **UnitLoop**           | **32**         | **206.014 μs** |  **8.2858 μs** | **0.4542 μs** |  **1.00** |  **6.5918** |      **-** | **109.74 KB** |        **1.00** |
| EmbedBatch         | 32         | 101.494 μs |  3.2760 μs | 0.1796 μs |  0.49 |  5.0049 | 0.1221 |  82.35 KB |        0.75 |
| EmbedBatchBucketed | 32         |  93.699 μs |  4.1196 μs | 0.2258 μs |  0.45 |  4.1504 | 0.1221 |  68.84 KB |        0.63 |
|                    |            |            |            |           |       |         |        |           |             |
| **UnitLoop**           | **128**        | **836.002 μs** | **62.1945 μs** | **3.4091 μs** |  **1.00** | **26.3672** |      **-** |  **438.9 KB** |        **1.00** |
| EmbedBatch         | 128        | 406.680 μs |  6.0342 μs | 0.3308 μs |  0.49 | 20.0195 | 2.4414 | 328.54 KB |        0.75 |
| EmbedBatchBucketed | 128        | 359.253 μs | 23.3753 μs | 1.2813 μs |  0.43 | 15.6250 | 1.9531 | 261.02 KB |        0.59 |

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

| Method             | Radius | Shape     | Mean      | Error     | StdDev   | Ratio | Allocated  | Alloc Ratio |
|------------------- |------- |---------- |----------:|----------:|---------:|------:|-----------:|------------:|
| **LengthFilteredScan** | **1**      | **clustered** | **113.83 ms** |  **5.076 ms** | **0.278 ms** |  **1.00** |   **27.17 KB** |        **1.00** |
| TreeWithinDistance | 1      | clustered |  57.52 ms |  2.157 ms | 0.118 ms |  0.51 |  103.66 KB |        3.82 |
|                    |        |           |           |           |          |       |            |             |
| **LengthFilteredScan** | **1**      | **uniform**   | **122.81 ms** | **15.766 ms** | **0.864 ms** |  **1.00** |   **23.78 KB** |        **1.00** |
| TreeWithinDistance | 1      | uniform   |  53.76 ms |  1.843 ms | 0.101 ms |  0.44 |  116.45 KB |        4.90 |
|                    |        |           |           |           |          |       |            |             |
| **LengthFilteredScan** | **2**      | **clustered** | **173.76 ms** | **11.257 ms** | **0.617 ms** |  **1.00** |  **103.44 KB** |        **1.00** |
| TreeWithinDistance | 2      | clustered | 212.61 ms |  6.935 ms | 0.380 ms |  1.22 |     259 KB |        2.50 |
|                    |        |           |           |           |          |       |            |             |
| **LengthFilteredScan** | **2**      | **uniform**   | **176.32 ms** |  **6.648 ms** | **0.364 ms** |  **1.00** |   **54.65 KB** |        **1.00** |
| TreeWithinDistance | 2      | uniform   | 186.58 ms |  6.577 ms | 0.361 ms |  1.06 |   192.8 KB |        3.53 |
|                    |        |           |           |           |          |       |            |             |
| **LengthFilteredScan** | **3**      | **clustered** | **215.80 ms** |  **2.116 ms** | **0.116 ms** |  **1.00** |  **949.61 KB** |        **1.00** |
| TreeWithinDistance | 3      | clustered | 306.55 ms | 50.102 ms | 2.746 ms |  1.42 | 1365.78 KB |        1.44 |
|                    |        |           |           |           |          |       |            |             |
| **LengthFilteredScan** | **3**      | **uniform**   | **220.62 ms** |  **4.091 ms** | **0.224 ms** |  **1.00** |  **741.28 KB** |        **1.00** |
| TreeWithinDistance | 3      | uniform   | 275.60 ms |  5.454 ms | 0.299 ms |  1.25 | 1152.95 KB |        1.56 |
|                    |        |           |           |           |          |       |            |             |
| **LengthFilteredScan** | **4**      | **clustered** | **254.39 ms** |  **1.825 ms** | **0.100 ms** |  **1.00** | **5113.56 KB** |        **1.00** |
| TreeWithinDistance | 4      | clustered | 348.13 ms | 21.708 ms | 1.190 ms |  1.37 |  7216.2 KB |        1.41 |
|                    |        |           |           |           |          |       |            |             |
| **LengthFilteredScan** | **4**      | **uniform**   | **258.41 ms** |  **2.251 ms** | **0.123 ms** |  **1.00** | **5514.13 KB** |        **1.00** |
| TreeWithinDistance | 4      | uniform   | 349.90 ms | 23.940 ms | 1.312 ms |  1.35 |  7964.5 KB |        1.44 |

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

| Method | length | Mean          | Error         | StdDev     | Allocated |
|------- |------- |--------------:|--------------:|-----------:|----------:|
| **Latin**  | **1000**   |      **38.43 μs** |     **11.642 μs** |   **0.638 μs** |         **-** |
| Cjk    | 1000   |      52.66 μs |      0.507 μs |   0.028 μs |         - |
| **Latin**  | **10000**  |   **3,571.89 μs** |    **102.437 μs** |   **5.615 μs** |         **-** |
| Cjk    | 10000  |   5,474.80 μs |    853.318 μs |  46.773 μs |         - |
| **Latin**  | **65536**  | **161,258.50 μs** | **15,648.596 μs** | **857.752 μs** |         **-** |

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

| Method  | Mean     | Error    | StdDev   | Ratio | Gen0      | Allocated | Alloc Ratio |
|-------- |---------:|---------:|---------:|------:|----------:|----------:|------------:|
| Unigram | 25.11 ms | 2.568 ms | 0.141 ms |  1.00 |  312.5000 |   5.43 MB |        1.00 |
| Bpe     | 67.47 ms | 1.790 ms | 0.098 ms |  2.69 | 1750.0000 |  28.47 MB |        5.24 |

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

| Method                    | Length | Mean      | Error      | StdDev   | Gen0   | Gen1   | Allocated |
|-------------------------- |------- |----------:|-----------:|---------:|-------:|-------:|----------:|
| **BpeOnOnePathologicalToken** | **512**    |  **15.70 μs** |   **1.419 μs** | **0.078 μs** | **0.4578** |      **-** |   **7.48 KB** |
| **BpeOnOnePathologicalToken** | **1024**   |  **32.17 μs** |   **2.344 μs** | **0.128 μs** | **0.8545** |      **-** |  **14.53 KB** |
| **BpeOnOnePathologicalToken** | **2048**   |  **67.51 μs** |   **4.119 μs** | **0.226 μs** | **1.7090** |      **-** |  **28.58 KB** |
| **BpeOnOnePathologicalToken** | **4096**   | **239.88 μs** | **136.774 μs** | **7.497 μs** | **3.4180** | **0.2441** |  **56.63 KB** |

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
| EncodeUnseenProse | 18.26 ms | 32.10 ms | 1.760 ms |    7.5 MB |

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
| **DpGroup**    | **cjk**      |  **14.998 μs** | **1.0858 μs** | **0.0595 μs** |         **-** |
| MyersGroup | cjk      | 129.926 μs | 0.7764 μs | 0.0426 μs |         - |
| **DpGroup**    | **latin**    |   **8.053 μs** | **0.2210 μs** | **0.0121 μs** |         **-** |
| MyersGroup | latin    |  87.684 μs | 2.9196 μs | 0.1600 μs |         - |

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

| Method                                    | Mean      | Error    | StdDev   | Ratio | RatioSD |
|------------------------------------------ |----------:|---------:|---------:|------:|--------:|
| TruncatedSvd_Rank20                       |  22.51 ms | 1.351 ms | 0.074 ms |  1.00 |    0.00 |
| Nmf_Rank20                                | 160.65 ms | 8.955 ms | 0.491 ms |  7.14 |    0.03 |
| MlNet_ProjectToPrincipalComponents_Rank20 |  19.07 ms | 1.593 ms | 0.087 ms |  0.85 |    0.00 |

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
| Ratio          |    84.33 ns |     4.048 ns |  0.222 ns |  1.00 |    0.00 |      - |         - |          NA |
| PartialRatio   |   593.58 ns |     5.794 ns |  0.318 ns |  7.04 |    0.02 |      - |         - |          NA |
| TokenSortRatio |   773.02 ns |    35.798 ns |  1.962 ns |  9.17 |    0.03 | 0.0782 |    1312 B |          NA |
| TokenSetRatio  |   931.38 ns |   669.747 ns | 36.711 ns | 11.04 |    0.38 | 0.0858 |    1448 B |          NA |
| WRatio         | 1,851.70 ns | 1,629.303 ns | 89.308 ns | 21.96 |    0.92 | 0.1640 |    2760 B |          NA |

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
| **Lodestar**   | **Ratio**         |    **86.02 ns** |  **22.373 ns** |  **1.226 ns** |  **1.00** |    **0.02** |      **-** |         **-** |          **NA** |
| FuzzySharp | Ratio         |   178.24 ns |  44.910 ns |  2.462 ns |  2.07 |    0.04 | 0.0048 |      80 B |          NA |
|            |               |             |            |           |       |         |        |           |             |
| **Lodestar**   | **PartialRatio**  |   **593.77 ns** |   **9.274 ns** |  **0.508 ns** |  **1.00** |    **0.00** |      **-** |         **-** |          **NA** |
| FuzzySharp | PartialRatio  | 8,171.16 ns | 450.251 ns | 24.680 ns | 13.76 |    0.04 |      - |     160 B |          NA |
|            |               |             |            |           |       |         |        |           |             |
| **Lodestar**   | **TokenSetRatio** |   **872.23 ns** | **134.078 ns** |  **7.349 ns** |  **1.00** |    **0.01** | **0.0858** |    **1448 B** |        **1.00** |
| FuzzySharp | TokenSetRatio | 1,575.19 ns | 124.825 ns |  6.842 ns |  1.81 |    0.01 | 0.1144 |    1944 B |        1.34 |
|            |               |             |            |           |       |         |        |           |             |
| **Lodestar**   | **WRatio**        | **1,865.89 ns** | **934.760 ns** | **51.237 ns** |  **1.00** |    **0.03** | **0.1640** |    **2760 B** |        **1.00** |
| FuzzySharp | WRatio        | 3,848.80 ns | 209.201 ns | 11.467 ns |  2.06 |    0.05 | 0.1831 |    3096 B |        1.12 |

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

| Method                     | Length | Mean        | Error        | StdDev    | Ratio | RatioSD | Allocated | Alloc Ratio |
|--------------------------- |------- |------------:|-------------:|----------:|------:|--------:|----------:|------------:|
| **Distance_Utf16**             | **8**      |    **22.88 ns** |     **0.433 ns** |  **0.024 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Distance_CodePoint         | 8      |    27.15 ns |     0.604 ns |  0.033 ns |  1.19 |    0.00 |         - |          NA |
| NormalizedSimilarity_Utf16 | 8      |    24.21 ns |     0.293 ns |  0.016 ns |  1.06 |    0.00 |         - |          NA |
| SubsequenceLength_Utf16    | 8      |    24.17 ns |     0.074 ns |  0.004 ns |  1.06 |    0.00 |         - |          NA |
|                            |        |             |              |           |       |         |           |             |
| **Distance_Utf16**             | **12**     |    **25.05 ns** |     **0.469 ns** |  **0.026 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Distance_CodePoint         | 12     |    34.12 ns |     0.951 ns |  0.052 ns |  1.36 |    0.00 |         - |          NA |
| NormalizedSimilarity_Utf16 | 12     |    27.28 ns |     0.549 ns |  0.030 ns |  1.09 |    0.00 |         - |          NA |
| SubsequenceLength_Utf16    | 12     |    23.86 ns |     0.170 ns |  0.009 ns |  0.95 |    0.00 |         - |          NA |
|                            |        |             |              |           |       |         |           |             |
| **Distance_Utf16**             | **16**     |    **27.31 ns** |     **0.153 ns** |  **0.008 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Distance_CodePoint         | 16     |    31.17 ns |     4.009 ns |  0.220 ns |  1.14 |    0.01 |         - |          NA |
| NormalizedSimilarity_Utf16 | 16     |    27.59 ns |     0.260 ns |  0.014 ns |  1.01 |    0.00 |         - |          NA |
| SubsequenceLength_Utf16    | 16     |    27.12 ns |     0.331 ns |  0.018 ns |  0.99 |    0.00 |         - |          NA |
|                            |        |             |              |           |       |         |           |             |
| **Distance_Utf16**             | **20**     |    **29.89 ns** |     **0.490 ns** |  **0.027 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Distance_CodePoint         | 20     |    34.24 ns |    10.445 ns |  0.573 ns |  1.15 |    0.02 |         - |          NA |
| NormalizedSimilarity_Utf16 | 20     |    30.44 ns |     2.243 ns |  0.123 ns |  1.02 |    0.00 |         - |          NA |
| SubsequenceLength_Utf16    | 20     |    27.01 ns |     2.007 ns |  0.110 ns |  0.90 |    0.00 |         - |          NA |
|                            |        |             |              |           |       |         |           |             |
| **Distance_Utf16**             | **24**     |    **48.22 ns** |     **1.365 ns** |  **0.075 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Distance_CodePoint         | 24     |    51.41 ns |     0.582 ns |  0.032 ns |  1.07 |    0.00 |         - |          NA |
| NormalizedSimilarity_Utf16 | 24     |    47.33 ns |     0.931 ns |  0.051 ns |  0.98 |    0.00 |         - |          NA |
| SubsequenceLength_Utf16    | 24     |    44.21 ns |     1.206 ns |  0.066 ns |  0.92 |    0.00 |         - |          NA |
|                            |        |             |              |           |       |         |           |             |
| **Distance_Utf16**             | **32**     |    **53.80 ns** |     **0.626 ns** |  **0.034 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Distance_CodePoint         | 32     |    57.79 ns |     1.249 ns |  0.068 ns |  1.07 |    0.00 |         - |          NA |
| NormalizedSimilarity_Utf16 | 32     |    57.78 ns |     9.884 ns |  0.542 ns |  1.07 |    0.01 |         - |          NA |
| SubsequenceLength_Utf16    | 32     |    50.83 ns |     5.046 ns |  0.277 ns |  0.94 |    0.00 |         - |          NA |
|                            |        |             |              |           |       |         |           |             |
| **Distance_Utf16**             | **128**    |   **313.57 ns** |     **3.764 ns** |  **0.206 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Distance_CodePoint         | 128    |   326.83 ns |    25.573 ns |  1.402 ns |  1.04 |    0.00 |         - |          NA |
| NormalizedSimilarity_Utf16 | 128    |   341.39 ns |     9.122 ns |  0.500 ns |  1.09 |    0.00 |         - |          NA |
| SubsequenceLength_Utf16    | 128    |   311.96 ns |     3.497 ns |  0.192 ns |  0.99 |    0.00 |         - |          NA |
|                            |        |             |              |           |       |         |           |             |
| **Distance_Utf16**             | **512**    | **3,912.18 ns** |    **28.943 ns** |  **1.586 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Distance_CodePoint         | 512    | 4,197.18 ns | 1,034.981 ns | 56.731 ns |  1.07 |    0.01 |         - |          NA |
| NormalizedSimilarity_Utf16 | 512    | 3,925.01 ns |    16.830 ns |  0.922 ns |  1.00 |    0.00 |         - |          NA |
| SubsequenceLength_Utf16    | 512    | 3,908.36 ns |    21.077 ns |  1.155 ns |  1.00 |    0.00 |         - |          NA |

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
| **Distance_CodePoint** | **20**     |    **327.3 ns** |     **0.93 ns** |   **0.05 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Distance_Utf16     | 20     |    157.0 ns |     5.25 ns |   0.29 ns |  0.48 |    0.00 |         - |          NA |
|                    |        |             |             |           |       |         |           |             |
| **Distance_CodePoint** | **128**    |  **1,909.8 ns** |    **67.04 ns** |   **3.67 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Distance_Utf16     | 128    |  4,048.5 ns |    34.25 ns |   1.88 ns |  2.12 |    0.00 |         - |          NA |
|                    |        |             |             |           |       |         |           |             |
| **Distance_CodePoint** | **512**    | **11,561.6 ns** | **2,631.85 ns** | **144.26 ns** |  **1.00** |    **0.02** |         **-** |          **NA** |
| Distance_Utf16     | 512    | 29,930.0 ns | 1,573.74 ns |  86.26 ns |  2.59 |    0.03 |         - |          NA |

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
| **Lodestar_Fit**     | **10000x16x16** |   **5,243.0 μs** |    **311.05 μs** |    **17.05 μs** |  **1.00** |    **0.00** | **7.8125** |      **-** | **162.63 KB** |        **1.00** |
| NumFlat_Fit      | 10000x16x16 |  29,239.6 μs |  7,520.16 μs |   412.21 μs |  5.58 |    0.07 |      - |      - |  10.33 KB |        0.06 |
| MetaNumerics_Fit | 10000x16x16 |  72,459.4 μs | 45,849.85 μs | 2,513.19 μs | 13.82 |    0.42 |      - |      - |  41.89 KB |        0.26 |
|                  |             |              |              |             |       |         |        |        |           |             |
| **Lodestar_Fit**     | **10000x2x8**   |     **567.1 μs** |    **176.52 μs** |     **9.68 μs** |  **1.00** |    **0.02** | **8.7891** | **0.9766** | **156.73 KB** |        **1.00** |
| NumFlat_Fit      | 10000x2x8   |   4,219.4 μs |     57.18 μs |     3.13 μs |  7.44 |    0.11 |      - |      - |      3 KB |        0.02 |
| MetaNumerics_Fit | 10000x2x8   |   2,265.6 μs |    317.68 μs |    17.41 μs |  4.00 |    0.06 |      - |      - |  39.57 KB |        0.25 |
|                  |             |              |              |             |       |         |        |        |           |             |
| **Lodestar_Fit**     | **50000x8x32**  |  **26,833.5 μs** |  **1,542.23 μs** |    **84.53 μs** |  **1.00** |    **0.00** |      **-** |      **-** | **787.79 KB** |        **1.00** |
| NumFlat_Fit      | 50000x8x32  | 352,169.5 μs | 94,369.47 μs | 5,172.71 μs | 13.12 |    0.17 |      - |      - |  16.01 KB |        0.02 |
| MetaNumerics_Fit | 50000x8x32  | 549,285.4 μs | 90,669.80 μs | 4,969.92 μs | 20.47 |    0.17 |      - |      - | 199.91 KB |        0.25 |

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
| **Lodestar_Lloyd** | **10000x16x16** |   **8.647 ms** |   **0.8269 ms** | **0.0453 ms** |  **1.00** |    **0.01** |   **88.7 KB** |        **1.00** |
| NumFlat_Lloyd  | 10000x16x16 |  13.014 ms |   0.2569 ms | 0.0141 ms |  1.51 |    0.01 |  13.58 KB |        0.15 |
|                |             |            |             |           |       |         |           |             |
| **Lodestar_Lloyd** | **10000x2x8**   |  **25.510 ms** |   **1.7827 ms** | **0.0977 ms** |  **1.00** |    **0.00** |  **98.92 KB** |        **1.00** |
| NumFlat_Lloyd  | 10000x2x8   |  97.111 ms |  11.3195 ms | 0.6205 ms |  3.81 |    0.02 |  96.44 KB |        0.97 |
|                |             |            |             |           |       |         |           |             |
| **Lodestar_Lloyd** | **50000x8x32**  |  **81.409 ms** | **132.4689 ms** | **7.2611 ms** |  **1.01** |    **0.11** | **410.27 KB** |        **1.00** |
| NumFlat_Lloyd  | 50000x8x32  | 173.972 ms |  60.1430 ms | 3.2966 ms |  2.15 |    0.16 |  36.47 KB |        0.09 |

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
| **Dp**         | **8**    |   **100.77 ns** |     **0.867 ns** |   **0.048 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Kernel     | 8    |    47.95 ns |    10.875 ns |   0.596 ns |  0.48 |    0.01 |         - |          NA |
| Dp_Cjk     | 8    |   101.58 ns |     2.136 ns |   0.117 ns |  1.01 |    0.00 |         - |          NA |
| Kernel_Cjk | 8    |    83.07 ns |     0.247 ns |   0.014 ns |  0.82 |    0.00 |         - |          NA |
|            |      |             |              |            |       |         |           |             |
| **Dp**         | **12**   |   **172.71 ns** |    **30.473 ns** |   **1.670 ns** |  **1.00** |    **0.01** |         **-** |          **NA** |
| Kernel     | 12   |    53.62 ns |     0.328 ns |   0.018 ns |  0.31 |    0.00 |         - |          NA |
| Dp_Cjk     | 12   |   171.54 ns |     0.682 ns |   0.037 ns |  0.99 |    0.01 |         - |          NA |
| Kernel_Cjk | 12   |    94.61 ns |     1.179 ns |   0.065 ns |  0.55 |    0.00 |         - |          NA |
|            |      |             |              |            |       |         |           |             |
| **Dp**         | **14**   |   **234.13 ns** |   **158.412 ns** |   **8.683 ns** |  **1.00** |    **0.05** |         **-** |          **NA** |
| Kernel     | 14   |    57.14 ns |     0.592 ns |   0.032 ns |  0.24 |    0.01 |         - |          NA |
| Dp_Cjk     | 14   |   237.53 ns |   355.350 ns |  19.478 ns |  1.02 |    0.08 |         - |          NA |
| Kernel_Cjk | 14   |    96.61 ns |     1.608 ns |   0.088 ns |  0.41 |    0.01 |         - |          NA |
|            |      |             |              |            |       |         |           |             |
| **Dp**         | **16**   |   **269.80 ns** |    **30.598 ns** |   **1.677 ns** |  **1.00** |    **0.01** |         **-** |          **NA** |
| Kernel     | 16   |    60.14 ns |     0.863 ns |   0.047 ns |  0.22 |    0.00 |         - |          NA |
| Dp_Cjk     | 16   |   267.06 ns |     1.155 ns |   0.063 ns |  0.99 |    0.01 |         - |          NA |
| Kernel_Cjk | 16   |   101.38 ns |     1.402 ns |   0.077 ns |  0.38 |    0.00 |         - |          NA |
|            |      |             |              |            |       |         |           |             |
| **Dp**         | **18**   |   **533.03 ns** |    **74.658 ns** |   **4.092 ns** |  **1.00** |    **0.01** |         **-** |          **NA** |
| Kernel     | 18   |    66.76 ns |     2.705 ns |   0.148 ns |  0.13 |    0.00 |         - |          NA |
| Dp_Cjk     | 18   |   497.41 ns |   400.651 ns |  21.961 ns |  0.93 |    0.04 |         - |          NA |
| Kernel_Cjk | 18   |   105.52 ns |     6.018 ns |   0.330 ns |  0.20 |    0.00 |         - |          NA |
|            |      |             |              |            |       |         |           |             |
| **Dp**         | **20**   |   **622.16 ns** |    **78.277 ns** |   **4.291 ns** |  **1.00** |    **0.01** |         **-** |          **NA** |
| Kernel     | 20   |    68.03 ns |     1.558 ns |   0.085 ns |  0.11 |    0.00 |         - |          NA |
| Dp_Cjk     | 20   |   620.35 ns |    15.000 ns |   0.822 ns |  1.00 |    0.01 |         - |          NA |
| Kernel_Cjk | 20   |   108.95 ns |     0.389 ns |   0.021 ns |  0.18 |    0.00 |         - |          NA |
|            |      |             |              |            |       |         |           |             |
| **Dp**         | **24**   |   **766.87 ns** |     **0.574 ns** |   **0.031 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Kernel     | 24   |    75.12 ns |     2.626 ns |   0.144 ns |  0.10 |    0.00 |         - |          NA |
| Dp_Cjk     | 24   |   774.01 ns |    20.002 ns |   1.096 ns |  1.01 |    0.00 |         - |          NA |
| Kernel_Cjk | 24   |   118.92 ns |     2.287 ns |   0.125 ns |  0.16 |    0.00 |         - |          NA |
|            |      |             |              |            |       |         |           |             |
| **Dp**         | **32**   | **1,243.99 ns** |   **241.075 ns** |  **13.214 ns** |  **1.00** |    **0.01** |         **-** |          **NA** |
| Kernel     | 32   |    90.46 ns |     0.939 ns |   0.051 ns |  0.07 |    0.00 |         - |          NA |
| Dp_Cjk     | 32   | 1,222.09 ns |    25.046 ns |   1.373 ns |  0.98 |    0.01 |         - |          NA |
| Kernel_Cjk | 32   |   139.85 ns |     6.142 ns |   0.337 ns |  0.11 |    0.00 |         - |          NA |
|            |      |             |              |            |       |         |           |             |
| **Dp**         | **48**   | **2,604.03 ns** |     **8.333 ns** |   **0.457 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Kernel     | 48   |   113.41 ns |     2.112 ns |   0.116 ns |  0.04 |    0.00 |         - |          NA |
| Dp_Cjk     | 48   | 2,481.24 ns | 2,077.858 ns | 113.894 ns |  0.95 |    0.04 |         - |          NA |
| Kernel_Cjk | 48   |   202.01 ns |     3.625 ns |   0.199 ns |  0.08 |    0.00 |         - |          NA |
|            |      |             |              |            |       |         |           |             |
| **Dp**         | **64**   | **4,263.19 ns** |   **512.963 ns** |  **28.117 ns** |  **1.00** |    **0.01** |         **-** |          **NA** |
| Kernel     | 64   |   133.43 ns |     0.328 ns |   0.018 ns |  0.03 |    0.00 |         - |          NA |
| Dp_Cjk     | 64   | 4,055.84 ns | 1,147.446 ns |  62.895 ns |  0.95 |    0.01 |         - |          NA |
| Kernel_Cjk | 64   |   241.26 ns |     1.814 ns |   0.099 ns |  0.06 |    0.00 |         - |          NA |
|            |      |             |              |            |       |         |           |             |
| **Dp**         | **96**   | **8,838.77 ns** | **6,583.277 ns** | **360.852 ns** |  **1.00** |    **0.05** |         **-** |          **NA** |
| Kernel     | 96   |   280.32 ns |    26.842 ns |   1.471 ns |  0.03 |    0.00 |         - |          NA |
| Dp_Cjk     | 96   | 8,387.57 ns | 1,791.515 ns |  98.199 ns |  0.95 |    0.03 |         - |          NA |
| Kernel_Cjk | 96   |   745.61 ns |    14.386 ns |   0.789 ns |  0.08 |    0.00 |         - |          NA |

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

| Method                     | Length | Mean         | Error      | StdDev   | Ratio | Allocated | Alloc Ratio |
|--------------------------- |------- |-------------:|-----------:|---------:|------:|----------:|------------:|
| **Distance_Utf16**             | **8**      |     **21.70 ns** |   **0.689 ns** | **0.038 ns** |  **1.00** |         **-** |          **NA** |
| Distance_Utf16_Cjk         | 8      |     21.67 ns |   0.857 ns | 0.047 ns |  1.00 |         - |          NA |
| Distance_CodePoint         | 8      |    100.39 ns |   0.888 ns | 0.049 ns |  4.63 |         - |          NA |
| NormalizedSimilarity_Utf16 | 8      |     21.85 ns |   0.174 ns | 0.010 ns |  1.01 |         - |          NA |
|                            |        |              |            |          |       |           |             |
| **Distance_Utf16**             | **64**     |    **242.62 ns** |   **9.459 ns** | **0.519 ns** |  **1.00** |         **-** |          **NA** |
| Distance_Utf16_Cjk         | 64     |    313.30 ns |   3.249 ns | 0.178 ns |  1.29 |         - |          NA |
| Distance_CodePoint         | 64     |    546.50 ns |   3.426 ns | 0.188 ns |  2.25 |         - |          NA |
| NormalizedSimilarity_Utf16 | 64     |    244.13 ns |   8.733 ns | 0.479 ns |  1.01 |         - |          NA |
|                            |        |              |            |          |       |           |             |
| **Distance_Utf16**             | **128**    |    **776.74 ns** |  **12.286 ns** | **0.673 ns** |  **1.00** |         **-** |          **NA** |
| Distance_Utf16_Cjk         | 128    |  1,552.76 ns |  75.982 ns | 4.165 ns |  2.00 |         - |          NA |
| Distance_CodePoint         | 128    |  1,293.21 ns |   6.997 ns | 0.384 ns |  1.66 |         - |          NA |
| NormalizedSimilarity_Utf16 | 128    |    774.71 ns |   4.271 ns | 0.234 ns |  1.00 |         - |          NA |
|                            |        |              |            |          |       |           |             |
| **Distance_Utf16**             | **512**    |  **9,676.18 ns** |  **72.184 ns** | **3.957 ns** |  **1.00** |         **-** |          **NA** |
| Distance_Utf16_Cjk         | 512    | 14,188.74 ns | 171.314 ns | 9.390 ns |  1.47 |         - |          NA |
| Distance_CodePoint         | 512    | 11,483.65 ns | 164.111 ns | 8.995 ns |  1.19 |         - |          NA |
| NormalizedSimilarity_Utf16 | 512    |  9,773.31 ns |  93.941 ns | 5.149 ns |  1.01 |         - |          NA |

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

| Method             | Length | Distinct | Mean         | Error        | StdDev      | Ratio | RatioSD | Allocated | Alloc Ratio |
|------------------- |------- |--------- |-------------:|-------------:|------------:|------:|--------:|----------:|------------:|
| **Distance_CodePoint** | **16**     | **32**       |     **272.4 ns** |     **16.79 ns** |     **0.92 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Distance_Utf16     | 16     | 32       |     197.8 ns |      1.33 ns |     0.07 ns |  0.73 |    0.00 |         - |          NA |
|                    |        |          |              |              |             |       |         |           |             |
| **Distance_CodePoint** | **16**     | **512**      |     **272.5 ns** |      **6.38 ns** |     **0.35 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Distance_Utf16     | 16     | 512      |     198.2 ns |     10.67 ns |     0.58 ns |  0.73 |    0.00 |         - |          NA |
|                    |        |          |              |              |             |       |         |           |             |
| **Distance_CodePoint** | **24**     | **32**       |     **353.9 ns** |     **21.27 ns** |     **1.17 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Distance_Utf16     | 24     | 32       |     271.2 ns |      2.28 ns |     0.13 ns |  0.77 |    0.00 |         - |          NA |
|                    |        |          |              |              |             |       |         |           |             |
| **Distance_CodePoint** | **24**     | **512**      |     **347.2 ns** |     **69.21 ns** |     **3.79 ns** |  **1.00** |    **0.01** |         **-** |          **NA** |
| Distance_Utf16     | 24     | 512      |     269.8 ns |      6.35 ns |     0.35 ns |  0.78 |    0.01 |         - |          NA |
|                    |        |          |              |              |             |       |         |           |             |
| **Distance_CodePoint** | **32**     | **32**       |     **508.7 ns** |     **36.86 ns** |     **2.02 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Distance_Utf16     | 32     | 32       |     344.0 ns |      6.06 ns |     0.33 ns |  0.68 |    0.00 |         - |          NA |
|                    |        |          |              |              |             |       |         |           |             |
| **Distance_CodePoint** | **32**     | **512**      |     **417.8 ns** |     **76.38 ns** |     **4.19 ns** |  **1.00** |    **0.01** |         **-** |          **NA** |
| Distance_Utf16     | 32     | 512      |     348.0 ns |      0.85 ns |     0.05 ns |  0.83 |    0.01 |         - |          NA |
|                    |        |          |              |              |             |       |         |           |             |
| **Distance_CodePoint** | **40**     | **32**       |     **488.7 ns** |      **7.66 ns** |     **0.42 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Distance_Utf16     | 40     | 32       |   1,064.9 ns |      0.81 ns |     0.04 ns |  2.18 |    0.00 |         - |          NA |
|                    |        |          |              |              |             |       |         |           |             |
| **Distance_CodePoint** | **40**     | **512**      |     **490.4 ns** |     **47.05 ns** |     **2.58 ns** |  **1.00** |    **0.01** |         **-** |          **NA** |
| Distance_Utf16     | 40     | 512      |   1,016.4 ns |     11.91 ns |     0.65 ns |  2.07 |    0.01 |         - |          NA |
|                    |        |          |              |              |             |       |         |           |             |
| **Distance_CodePoint** | **128**    | **32**       |   **1,580.7 ns** |    **254.80 ns** |    **13.97 ns** |  **1.00** |    **0.01** |         **-** |          **NA** |
| Distance_Utf16     | 128    | 32       |   4,477.8 ns |    336.56 ns |    18.45 ns |  2.83 |    0.02 |         - |          NA |
|                    |        |          |              |              |             |       |         |           |             |
| **Distance_CodePoint** | **128**    | **512**      |   **1,546.8 ns** |      **3.80 ns** |     **0.21 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Distance_Utf16     | 128    | 512      |   4,440.3 ns |    619.98 ns |    33.98 ns |  2.87 |    0.02 |         - |          NA |
|                    |        |          |              |              |             |       |         |           |             |
| **Distance_CodePoint** | **512**    | **32**       |  **12,851.2 ns** |  **3,336.27 ns** |   **182.87 ns** |  **1.00** |    **0.02** |         **-** |          **NA** |
| Distance_Utf16     | 512    | 32       |  51,195.5 ns | 11,135.13 ns |   610.35 ns |  3.98 |    0.06 |         - |          NA |
|                    |        |          |              |              |             |       |         |           |             |
| **Distance_CodePoint** | **512**    | **512**      | **345,245.5 ns** | **73,938.16 ns** | **4,052.80 ns** |  **1.00** |    **0.01** |         **-** |          **NA** |
| Distance_Utf16     | 512    | 512      |  51,700.0 ns |  2,583.93 ns |   141.63 ns |  0.15 |    0.00 |         - |          NA |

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
| **Lodestar**             | **8**      |      **21.69 ns** |       **0.652 ns** |     **0.036 ns** |  **1.00** |    **0.00** |      **-** |         **-** |          **NA** |
| Fastenshtein         | 8      |      61.36 ns |       8.467 ns |     0.464 ns |  2.83 |    0.02 | 0.0033 |      56 B |          NA |
| Quickenshtein        | 8      |      65.06 ns |      16.663 ns |     0.913 ns |  3.00 |    0.04 |      - |         - |          NA |
| F23_StringSimilarity | 8      |     143.06 ns |      42.121 ns |     2.309 ns |  6.60 |    0.09 | 0.0076 |     128 B |          NA |
|                      |        |               |                |              |       |         |        |           |             |
| **Lodestar**             | **64**     |     **244.31 ns** |       **8.728 ns** |     **0.478 ns** |  **1.00** |    **0.00** |      **-** |         **-** |          **NA** |
| Fastenshtein         | 64     |   3,719.04 ns |     195.759 ns |    10.730 ns | 15.22 |    0.05 | 0.0153 |     280 B |          NA |
| Quickenshtein        | 64     |     996.14 ns |      82.723 ns |     4.534 ns |  4.08 |    0.02 |      - |         - |          NA |
| F23_StringSimilarity | 64     |   7,547.22 ns |     492.281 ns |    26.984 ns | 30.89 |    0.11 | 0.0305 |     576 B |          NA |
|                      |        |               |                |              |       |         |        |           |             |
| **Lodestar**             | **512**    |   **9,635.16 ns** |      **81.257 ns** |     **4.454 ns** |  **1.00** |    **0.00** |      **-** |         **-** |          **NA** |
| Fastenshtein         | 512    | 300,252.68 ns | 147,171.341 ns | 8,066.958 ns | 31.16 |    0.73 |      - |    2072 B |          NA |
| Quickenshtein        | 512    |  27,889.49 ns |     989.931 ns |    54.261 ns |  2.89 |    0.01 |      - |         - |          NA |
| F23_StringSimilarity | 512    | 582,011.21 ns | 174,708.470 ns | 9,576.361 ns | 60.40 |    0.86 |      - |    4161 B |          NA |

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

| Method         | Samples | Classes | Mean           | Error         | StdDev       | Gen0   | Allocated |
|--------------- |-------- |-------- |---------------:|--------------:|-------------:|-------:|----------:|
| **Matrix**         | **1000**    | **2**       |     **5,627.6 ns** |     **166.02 ns** |      **9.10 ns** | **0.0153** |     **312 B** |
| MatrixWeighted | 1000    | 2       |     5,563.5 ns |     171.48 ns |      9.40 ns | 0.0153 |     312 B |
| AccuracyScore  | 1000    | 2       |       807.4 ns |       8.27 ns |      0.45 ns |      - |         - |
| F1Macro        | 1000    | 2       |     5,474.5 ns |     203.98 ns |     11.18 ns | 0.0229 |     472 B |
| Report         | 1000    | 2       |     7,877.0 ns |     141.01 ns |      7.73 ns | 0.3815 |    6520 B |
| **Matrix**         | **1000**    | **10**      |     **5,684.7 ns** |     **360.42 ns** |     **19.76 ns** | **0.0687** |    **1248 B** |
| MatrixWeighted | 1000    | 10      |     5,615.2 ns |     167.33 ns |      9.17 ns | 0.0687 |    1248 B |
| AccuracyScore  | 1000    | 10      |       799.7 ns |       2.59 ns |      0.14 ns |      - |         - |
| F1Macro        | 1000    | 10      |     6,057.1 ns |     356.67 ns |     19.55 ns | 0.0992 |    1664 B |
| Report         | 1000    | 10      |    11,423.9 ns |   1,292.00 ns |     70.82 ns | 0.9155 |   15496 B |
| **Matrix**         | **100000**  | **2**       |   **649,616.4 ns** |  **30,499.88 ns** |  **1,671.80 ns** |      **-** |     **313 B** |
| MatrixWeighted | 100000  | 2       |   650,849.0 ns |  56,796.05 ns |  3,113.18 ns |      - |     313 B |
| AccuracyScore  | 100000  | 2       |   143,921.6 ns |   6,688.04 ns |    366.59 ns |      - |         - |
| F1Macro        | 100000  | 2       |   659,132.0 ns |   7,879.75 ns |    431.92 ns |      - |     473 B |
| Report         | 100000  | 2       |   688,197.3 ns | 138,297.42 ns |  7,580.55 ns |      - |    6545 B |
| **Matrix**         | **100000**  | **10**      |   **749,480.8 ns** |   **2,946.73 ns** |    **161.52 ns** |      **-** |    **1249 B** |
| MatrixWeighted | 100000  | 10      |   731,678.3 ns | 256,898.55 ns | 14,081.48 ns |      - |    1249 B |
| AccuracyScore  | 100000  | 10      |   158,516.2 ns |   4,548.13 ns |    249.30 ns |      - |         - |
| F1Macro        | 100000  | 10      |   759,339.8 ns |  48,060.52 ns |  2,634.36 ns |      - |    1665 B |
| Report         | 100000  | 10      |   780,736.9 ns |  43,499.28 ns |  2,384.34 ns |      - |   15841 B |
| **Matrix**         | **1000000** | **2**       | **6,618,573.6 ns** | **676,814.26 ns** | **37,098.47 ns** |      **-** |     **318 B** |
| MatrixWeighted | 1000000 | 2       | 6,760,469.1 ns | 955,311.08 ns | 52,363.82 ns |      - |     318 B |
| AccuracyScore  | 1000000 | 2       | 1,557,084.3 ns |  15,212.74 ns |    833.86 ns |      - |         - |
| F1Macro        | 1000000 | 2       | 7,041,701.5 ns | 358,442.93 ns | 19,647.47 ns |      - |     478 B |
| Report         | 1000000 | 2       | 6,868,977.1 ns | 104,898.80 ns |  5,749.86 ns |      - |    6566 B |
| **Matrix**         | **1000000** | **10**      | **7,939,097.5 ns** | **212,522.79 ns** | **11,649.09 ns** |      **-** |    **1260 B** |
| MatrixWeighted | 1000000 | 10      | 7,729,726.4 ns | 451,720.80 ns | 24,760.34 ns |      - |    1260 B |
| AccuracyScore  | 1000000 | 10      | 2,417,944.8 ns |  64,404.76 ns |  3,530.24 ns |      - |         - |
| F1Macro        | 1000000 | 10      | 8,141,069.8 ns | 534,646.60 ns | 29,305.78 ns |      - |    1676 B |
| Report         | 1000000 | 10      | 7,924,872.9 ns | 571,141.17 ns | 31,306.17 ns |      - |   15892 B |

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

| Method   | Samples | Request       | Mean          | Error        | StdDev       | Ratio  | RatioSD | Gen0     | Gen1     | Gen2     | Allocated  | Alloc Ratio |
|--------- |-------- |-------------- |--------------:|-------------:|-------------:|-------:|--------:|---------:|---------:|---------:|-----------:|------------:|
| **Lodestar** | **100000**  | **Bundle**        |   **5,972.80 μs** |  **1,748.99 μs** |    **95.868 μs** |   **1.00** |    **0.02** |        **-** |        **-** |        **-** |     **1000 B** |        **1.00** |
| MlNet    | 100000  | Bundle        |  30,065.41 μs |  2,005.60 μs |   109.934 μs |   5.03 |    0.07 | 593.7500 | 593.7500 | 593.7500 |  5089537 B |    5,089.54 |
|          |         |               |               |              |              |        |         |          |          |          |            |             |
| **Lodestar** | **100000**  | **AccuracyAlone** |      **90.35 μs** |     **13.25 μs** |     **0.726 μs** |   **1.00** |    **0.01** |        **-** |        **-** |        **-** |          **-** |          **NA** |
| MlNet    | 100000  | AccuracyAlone |  30,452.65 μs |    417.16 μs |    22.866 μs | 337.08 |    2.35 | 593.7500 | 593.7500 | 593.7500 |  5090005 B |          NA |
|          |         |               |               |              |              |        |         |          |          |          |            |             |
| **Lodestar** | **1000000** | **Bundle**        | **107,118.95 μs** | **60,872.50 μs** | **3,336.627 μs** |   **1.00** |    **0.04** |        **-** |        **-** |        **-** |          **-** |          **NA** |
| MlNet    | 1000000 | Bundle        | 217,453.39 μs |  5,372.74 μs |   294.498 μs |   2.03 |    0.06 |        - |        - |        - | 23229116 B |          NA |
|          |         |               |               |              |              |        |         |          |          |          |            |             |
| **Lodestar** | **1000000** | **AccuracyAlone** |   **2,270.35 μs** |     **79.14 μs** |     **4.338 μs** |   **1.00** |    **0.00** |        **-** |        **-** |        **-** |          **-** |          **NA** |
| MlNet    | 1000000 | AccuracyAlone | 200,376.22 μs |  9,796.13 μs |   536.959 μs |  88.26 |    0.25 |        - |        - |        - | 23228972 B |          NA |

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

| Method     | Band | Mean        | Error        | StdDev    | Ratio | RatioSD | Allocated | Alloc Ratio |
|----------- |----- |------------:|-------------:|----------:|------:|--------:|----------:|------------:|
| **Dp**         | **4**    |    **63.66 ns** |     **4.862 ns** |  **0.266 ns** |  **1.00** |    **0.01** |         **-** |          **NA** |
| Kernel     | 4    |    62.30 ns |     1.923 ns |  0.105 ns |  0.98 |    0.00 |         - |          NA |
| Dp_Cjk     | 4    |    64.99 ns |     1.626 ns |  0.089 ns |  1.02 |    0.00 |         - |          NA |
| Kernel_Cjk | 4    |    62.47 ns |     0.622 ns |  0.034 ns |  0.98 |    0.00 |         - |          NA |
|            |      |             |              |           |       |         |           |             |
| **Dp**         | **6**    |    **92.00 ns** |    **16.116 ns** |  **0.883 ns** |  **1.00** |    **0.01** |         **-** |          **NA** |
| Kernel     | 6    |    67.40 ns |     1.107 ns |  0.061 ns |  0.73 |    0.01 |         - |          NA |
| Dp_Cjk     | 6    |    91.25 ns |     3.903 ns |  0.214 ns |  0.99 |    0.01 |         - |          NA |
| Kernel_Cjk | 6    |   119.53 ns |     5.933 ns |  0.325 ns |  1.30 |    0.01 |         - |          NA |
|            |      |             |              |           |       |         |           |             |
| **Dp**         | **8**    |   **121.99 ns** |     **1.934 ns** |  **0.106 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Kernel     | 8    |    77.96 ns |     6.137 ns |  0.336 ns |  0.64 |    0.00 |         - |          NA |
| Dp_Cjk     | 8    |   121.97 ns |     8.460 ns |  0.464 ns |  1.00 |    0.00 |         - |          NA |
| Kernel_Cjk | 8    |   150.82 ns |    12.014 ns |  0.659 ns |  1.24 |    0.00 |         - |          NA |
|            |      |             |              |           |       |         |           |             |
| **Dp**         | **10**   |   **157.45 ns** |     **6.065 ns** |  **0.332 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Kernel     | 10   |    85.95 ns |     1.095 ns |  0.060 ns |  0.55 |    0.00 |         - |          NA |
| Dp_Cjk     | 10   |   157.17 ns |     4.119 ns |  0.226 ns |  1.00 |    0.00 |         - |          NA |
| Kernel_Cjk | 10   |   130.86 ns |     0.536 ns |  0.029 ns |  0.83 |    0.00 |         - |          NA |
|            |      |             |              |           |       |         |           |             |
| **Dp**         | **12**   |   **209.26 ns** |    **44.930 ns** |  **2.463 ns** |  **1.00** |    **0.01** |         **-** |          **NA** |
| Kernel     | 12   |    91.69 ns |     8.796 ns |  0.482 ns |  0.44 |    0.00 |         - |          NA |
| Dp_Cjk     | 12   |   209.36 ns |    13.184 ns |  0.723 ns |  1.00 |    0.01 |         - |          NA |
| Kernel_Cjk | 12   |   140.88 ns |     0.532 ns |  0.029 ns |  0.67 |    0.01 |         - |          NA |
|            |      |             |              |           |       |         |           |             |
| **Dp**         | **16**   |   **331.90 ns** |    **96.706 ns** |  **5.301 ns** |  **1.00** |    **0.02** |         **-** |          **NA** |
| Kernel     | 16   |   107.78 ns |     0.568 ns |  0.031 ns |  0.32 |    0.00 |         - |          NA |
| Dp_Cjk     | 16   |   330.48 ns |    10.996 ns |  0.603 ns |  1.00 |    0.01 |         - |          NA |
| Kernel_Cjk | 16   |   155.51 ns |     1.579 ns |  0.087 ns |  0.47 |    0.01 |         - |          NA |
|            |      |             |              |           |       |         |           |             |
| **Dp**         | **24**   |   **671.81 ns** |    **48.755 ns** |  **2.672 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Kernel     | 24   |   138.80 ns |     3.655 ns |  0.200 ns |  0.21 |    0.00 |         - |          NA |
| Dp_Cjk     | 24   |   669.64 ns |     4.874 ns |  0.267 ns |  1.00 |    0.00 |         - |          NA |
| Kernel_Cjk | 24   |   191.01 ns |     7.130 ns |  0.391 ns |  0.28 |    0.00 |         - |          NA |
|            |      |             |              |           |       |         |           |             |
| **Dp**         | **32**   | **1,163.78 ns** |   **335.540 ns** | **18.392 ns** |  **1.00** |    **0.02** |         **-** |          **NA** |
| Kernel     | 32   |   171.72 ns |    28.443 ns |  1.559 ns |  0.15 |    0.00 |         - |          NA |
| Dp_Cjk     | 32   | 1,149.65 ns |    26.038 ns |  1.427 ns |  0.99 |    0.01 |         - |          NA |
| Kernel_Cjk | 32   |   227.83 ns |     2.163 ns |  0.119 ns |  0.20 |    0.00 |         - |          NA |
|            |      |             |              |           |       |         |           |             |
| **Dp**         | **48**   | **2,517.16 ns** |    **39.580 ns** |  **2.170 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Kernel     | 48   |   235.69 ns |    27.656 ns |  1.516 ns |  0.09 |    0.00 |         - |          NA |
| Dp_Cjk     | 48   | 2,597.49 ns |   781.134 ns | 42.817 ns |  1.03 |    0.01 |         - |          NA |
| Kernel_Cjk | 48   |   347.74 ns | 1,433.752 ns | 78.589 ns |  0.14 |    0.03 |         - |          NA |
|            |      |             |              |           |       |         |           |             |
| **Dp**         | **64**   | **4,397.27 ns** |   **209.259 ns** | **11.470 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Kernel     | 64   |   303.12 ns |   131.066 ns |  7.184 ns |  0.07 |    0.00 |         - |          NA |
| Dp_Cjk     | 64   | 4,393.60 ns |   212.855 ns | 11.667 ns |  1.00 |    0.00 |         - |          NA |
| Kernel_Cjk | 64   |   378.12 ns |     7.710 ns |  0.423 ns |  0.09 |    0.00 |         - |          NA |
|            |      |             |              |           |       |         |           |             |
| **Dp**         | **96**   | **9,999.27 ns** |   **677.389 ns** | **37.130 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Kernel     | 96   |   627.28 ns |     2.462 ns |  0.135 ns |  0.06 |    0.00 |         - |          NA |
| Dp_Cjk     | 96   | 9,727.33 ns |    72.055 ns |  3.950 ns |  0.97 |    0.00 |         - |          NA |
| Kernel_Cjk | 96   | 1,216.48 ns |     5.475 ns |  0.300 ns |  0.12 |    0.00 |         - |          NA |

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

| Method      | NeedleLength | Mean         | Error      | StdDev    | Allocated |
|------------ |------------- |-------------:|-----------:|----------:|----------:|
| **Embedded**    | **65**           |     **7.665 μs** |  **1.0463 μs** | **0.0573 μs** |         **-** |
| EqualLength | 65           |     2.260 μs |  0.0265 μs | 0.0015 μs |         - |
| **Embedded**    | **128**          |    **28.387 μs** |  **5.9546 μs** | **0.3264 μs** |         **-** |
| EqualLength | 128          |     4.293 μs |  0.0658 μs | 0.0036 μs |         - |
| **Embedded**    | **512**          | **2,299.017 μs** | **64.6171 μs** | **3.5419 μs** |         **-** |
| EqualLength | 512          |    36.883 μs |  1.3128 μs | 0.0720 μs |         - |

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

| Method                     | Shape   | Mean         | Error      | StdDev    | Ratio | Gen0     | Gen1     | Gen2     | Allocated | Alloc Ratio |
|--------------------------- |-------- |-------------:|-----------:|----------:|------:|---------:|---------:|---------:|----------:|------------:|
| **Lodestar_ExplainedVariance** | **100x200** | **10,808.95 μs** | **386.921 μs** | **21.208 μs** |  **1.00** |  **46.8750** |  **46.8750** |  **46.8750** | **318.27 KB** |        **1.00** |
| NumFlat_Pca                | 100x200 | 12,664.54 μs | 233.515 μs | 12.800 μs |  1.17 | 187.5000 | 187.5000 | 187.5000 | 628.54 KB |        1.97 |
|                            |         |              |            |           |       |          |          |          |           |             |
| **Lodestar_ExplainedVariance** | **2000x10** |    **113.45 μs** |   **3.171 μs** |  **0.174 μs** |  **1.00** |   **0.1221** |        **-** |        **-** |   **2.38 KB** |        **1.00** |
| NumFlat_Pca                | 2000x10 |    155.54 μs |   7.916 μs |  0.434 μs |  1.37 |        - |        - |        - |   1.94 KB |        0.82 |
|                            |         |              |            |           |       |          |          |          |           |             |
| **Lodestar_ExplainedVariance** | **2000x50** |  **2,724.73 μs** | **167.306 μs** |  **9.171 μs** |  **1.00** |        **-** |        **-** |        **-** |  **42.07 KB** |        **1.00** |
| NumFlat_Pca                | 2000x50 |  2,202.26 μs | 141.764 μs |  7.771 μs |  0.81 |        - |        - |        - |  40.07 KB |        0.95 |
|                            |         |              |            |           |       |          |          |          |           |             |
| **Lodestar_ExplainedVariance** | **200x10**  |     **20.42 μs** |   **0.833 μs** |  **0.046 μs** |  **1.00** |   **0.1221** |        **-** |        **-** |   **2.38 KB** |        **1.00** |
| NumFlat_Pca                | 200x10  |     21.26 μs |   1.403 μs |  0.077 μs |  1.04 |   0.0916 |        - |        - |   1.94 KB |        0.82 |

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

| Method   | Samples | Mean        | Error      | StdDev    | Gen0     | Gen1     | Gen2     | Allocated |
|--------- |-------- |------------:|-----------:|----------:|---------:|---------:|---------:|----------:|
| **Mse**      | **100000**  |    **37.38 μs** |  **11.398 μs** |  **0.625 μs** |        **-** |        **-** |        **-** |         **-** |
| Mae      | 100000  |    36.42 μs |   1.537 μs |  0.084 μs |        - |        - |        - |         - |
| R2Score  | 100000  |    95.18 μs |   1.977 μs |  0.108 μs |        - |        - |        - |      64 B |
| MedianAe | 100000  |   399.72 μs |  24.178 μs |  1.325 μs | 199.7070 | 199.7070 | 199.7070 |  800186 B |
| **Mse**      | **1000000** |   **369.61 μs** |   **4.666 μs** |  **0.256 μs** |        **-** |        **-** |        **-** |         **-** |
| Mae      | 1000000 |   363.90 μs |   2.052 μs |  0.112 μs |        - |        - |        - |         - |
| R2Score  | 1000000 |   949.30 μs |  10.616 μs |  0.582 μs |        - |        - |        - |      65 B |
| MedianAe | 1000000 | 4,615.31 μs | 255.952 μs | 14.030 μs | 320.3125 | 320.3125 | 320.3125 | 8000269 B |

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

| Method       | Model         | Mean      | Error      | StdDev    | Ratio | RatioSD | Gen0      | Allocated | Alloc Ratio |
|------------- |-------------- |----------:|-----------:|----------:|------:|--------:|----------:|----------:|------------:|
| **Lodestar**     | **WordPiece**     |  **28.46 ms** |   **2.990 ms** |  **0.164 ms** |  **1.00** |    **0.01** |  **531.2500** |   **8.71 MB** |        **1.00** |
| MlTokenizers | WordPiece     |  42.77 ms |  10.882 ms |  0.596 ms |  1.50 |    0.02 |  166.6667 |   3.55 MB |        0.41 |
|              |               |           |            |           |       |         |           |           |             |
| **Lodestar**     | **SentencePiece** |  **38.88 ms** |   **4.693 ms** |  **0.257 ms** |  **1.00** |    **0.01** |  **285.7143** |   **5.44 MB** |        **1.00** |
| MlTokenizers | SentencePiece |  45.52 ms |   6.179 ms |  0.339 ms |  1.17 |    0.01 |  166.6667 |   3.09 MB |        0.57 |
|              |               |           |            |           |       |         |           |           |             |
| **Lodestar**     | **ByteLevelBpe**  |  **70.66 ms** |  **20.627 ms** |  **1.131 ms** |  **1.00** |    **0.02** | **1750.0000** |  **28.47 MB** |        **1.00** |
| MlTokenizers | ByteLevelBpe  | 226.77 ms | 394.342 ms | 21.615 ms |  3.21 |    0.27 | 3500.0000 |  59.08 MB |        2.08 |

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

| Method   | Documents | Mean       | Error      | StdDev     | Ratio | RatioSD | Gen0       | Gen1       | Gen2       | Allocated | Alloc Ratio |
|--------- |---------- |-----------:|-----------:|-----------:|------:|--------:|-----------:|-----------:|-----------:|----------:|------------:|
| **Lodestar** | **200**       |   **6.625 ms** |   **3.629 ms** |  **0.1989 ms** |  **1.00** |    **0.04** |   **296.8750** |   **218.7500** |   **140.6250** |   **5.13 MB** |        **1.00** |
| MlNet    | 200       |  37.779 ms |  33.588 ms |  1.8411 ms |  5.71 |    0.28 |  5833.3333 |  5833.3333 |  5833.3333 |  28.34 MB |        5.53 |
|          |           |            |            |            |       |         |            |            |            |           |             |
| **Lodestar** | **1000**      |  **26.152 ms** |  **10.447 ms** |  **0.5726 ms** |  **1.00** |    **0.03** |  **2687.5000** |  **2531.2500** |  **1500.0000** |  **24.92 MB** |        **1.00** |
| MlNet    | 1000      | 346.891 ms | 210.368 ms | 11.5310 ms | 13.27 |    0.46 | 77000.0000 | 77000.0000 | 77000.0000 |  324.7 MB |       13.03 |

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
| glm_negative_binomial_n1000 | 0.564 | 2.261 | 4.01x | 0.564 | 2.261 | 4.01x |
| glm_gamma_n1000 | 0.517 | 2.979 | 5.76x | 0.517 | 2.979 | 5.76x |
| glm_poisson_exposure_n1000 | 0.399 | 2.655 | 6.65x | 0.399 | 2.655 | 6.65x |
| mnlogit_n1000 | 0.737 | 10.985 | 14.91x | 0.736 | 10.984 | 14.92x |
| glm_negative_binomial_n10000 | 5.498 | 8.151 | 1.48x | 5.725 | 8.151 | 1.42x |
| glm_gamma_n10000 | 4.691 | 9.616 | 2.05x | 4.984 | 9.615 | 1.93x |
| glm_poisson_exposure_n10000 | 4.339 | 9.420 | 2.17x | 4.532 | 9.419 | 2.08x |
| mnlogit_n10000 | 8.031 | 56.484 | 7.03x | 8.037 | 56.484 | 7.03x |
| glm_negative_binomial_n100000 | 57.301 | 92.778 | 1.62x | 58.874 | 370.352 | 6.29x |
| glm_gamma_n100000 | 47.619 | 92.276 | 1.94x | 49.078 | 367.941 | 7.50x |
| glm_poisson_exposure_n100000 | 57.514 | 85.203 | 1.48x | 59.729 | 339.985 | 5.69x |
| mnlogit_n100000 | 76.368 | 529.788 | 6.94x | 76.669 | 1117.283 | 14.57x |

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
| latin | 8 | 88.1 | 18.2 | 4.85x C# faster |
| latin | 32 | 124.8 | 53.4 | 2.34x C# faster |
| latin | 128 | 371.5 | 315.8 | 1.18x C# faster |
| latin | 512 | 3764.1 | 4274.4 | 1.14x Py faster |
| cjk | 8 | 98.2 | 18.2 | 5.39x C# faster |
| cjk | 32 | 181.0 | 112.9 | 1.60x C# faster |
| cjk | 128 | 1575.9 | 1195.8 | 1.32x C# faster |
| cjk | 512 | 12992.2 | 7450.0 | 1.74x C# faster |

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
| latin | 8 | 103.9 | 14.0 | 7.42x C# faster |
| latin | 32 | 194.4 | 100.3 | 1.94x C# faster |
| latin | 128 | 1414.4 | 744.8 | 1.90x C# faster |
| latin | 512 | 12084.1 | 10377.4 | 1.16x C# faster |
| cjk | 8 | 106.5 | 14.0 | 7.59x C# faster |
| cjk | 32 | 225.3 | 155.3 | 1.45x C# faster |
| cjk | 128 | 2349.5 | 1692.9 | 1.39x C# faster |
| cjk | 512 | 20338.5 | 15057.0 | 1.35x C# faster |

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
| confusion_matrix_n1000_k2 | 0.007 | 0.594 | 86.51x | 0.007 | 0.594 | 86.51x |
| accuracy_n1000_k2 | 0.001 | 0.310 | 380.32x | 0.001 | 0.310 | 380.25x |
| precision_recall_f1_macro_n1000_k2 | 0.006 | 1.071 | 187.81x | 0.006 | 1.071 | 187.82x |
| classification_report_n1000_k2 | 0.008 | 4.089 | 531.87x | 0.008 | 4.088 | 531.78x |
| roc_auc_binary_n1000_k2 | 0.013 | 1.188 | 93.00x | 0.013 | 1.188 | 93.00x |
| balanced_accuracy_n1000_k2 | 0.006 | 0.635 | 113.03x | 0.006 | 0.635 | 112.96x |
| matthews_n1000_k2 | 0.006 | 1.194 | 212.77x | 0.006 | 1.194 | 212.79x |
| cohen_kappa_n1000_k2 | 0.006 | 0.672 | 119.53x | 0.006 | 0.672 | 119.51x |
| mse_n1000_k2 | 0.000 | 0.164 | 404.65x | 0.000 | 0.164 | 404.67x |
| mae_n1000_k2 | 0.000 | 0.165 | 415.31x | 0.000 | 0.165 | 415.32x |
| median_ae_n1000_k2 | 0.004 | 0.177 | 45.82x | 0.004 | 0.177 | 45.82x |
| r2_n1000_k2 | 0.001 | 0.208 | 201.41x | 0.001 | 0.208 | 201.41x |
| confusion_matrix_n1000_k10 | 0.007 | 0.594 | 83.62x | 0.007 | 0.594 | 83.62x |
| accuracy_n1000_k10 | 0.001 | 0.310 | 376.52x | 0.001 | 0.310 | 376.49x |
| precision_recall_f1_macro_n1000_k10 | 0.006 | 1.103 | 177.18x | 0.006 | 1.103 | 177.18x |
| classification_report_n1000_k10 | 0.011 | 4.295 | 374.31x | 0.011 | 4.294 | 374.29x |
| roc_auc_ovr_macro_n1000_k10 | 0.416 | 6.256 | 15.02x | 0.416 | 6.256 | 15.02x |
| balanced_accuracy_n1000_k10 | 0.006 | 0.636 | 102.24x | 0.006 | 0.636 | 102.23x |
| matthews_n1000_k10 | 0.006 | 1.228 | 198.36x | 0.006 | 1.228 | 198.38x |
| cohen_kappa_n1000_k10 | 0.007 | 0.678 | 103.95x | 0.007 | 0.678 | 103.96x |
| mse_n1000_k10 | 0.000 | 0.164 | 402.65x | 0.000 | 0.164 | 402.66x |
| mae_n1000_k10 | 0.000 | 0.161 | 406.94x | 0.000 | 0.161 | 406.91x |
| median_ae_n1000_k10 | 0.004 | 0.176 | 44.63x | 0.004 | 0.176 | 44.63x |
| r2_n1000_k10 | 0.001 | 0.204 | 197.15x | 0.001 | 0.204 | 197.13x |
| confusion_matrix_n100000_k2 | 0.786 | 8.528 | 10.85x | 0.786 | 8.527 | 10.85x |
| accuracy_n100000_k2 | 0.082 | 2.934 | 35.73x | 0.082 | 2.934 | 35.73x |
| precision_recall_f1_macro_n100000_k2 | 0.656 | 9.719 | 14.81x | 0.656 | 9.718 | 14.81x |
| classification_report_n100000_k2 | 0.685 | 20.760 | 30.30x | 0.684 | 20.757 | 30.33x |
| roc_auc_binary_n100000_k2 | 2.335 | 22.043 | 9.44x | 2.334 | 22.042 | 9.44x |
| balanced_accuracy_n100000_k2 | 0.676 | 8.567 | 12.68x | 0.676 | 8.567 | 12.68x |
| matthews_n100000_k2 | 0.682 | 17.121 | 25.11x | 0.682 | 17.120 | 25.11x |
| cohen_kappa_n100000_k2 | 0.678 | 8.582 | 12.66x | 0.678 | 8.582 | 12.66x |
| mse_n100000_k2 | 0.037 | 0.283 | 7.67x | 0.037 | 0.283 | 7.67x |
| mae_n100000_k2 | 0.036 | 0.282 | 7.78x | 0.036 | 0.282 | 7.78x |
| median_ae_n100000_k2 | 0.458 | 1.466 | 3.20x | 0.472 | 1.466 | 3.10x |
| r2_n100000_k2 | 0.095 | 0.447 | 4.70x | 0.095 | 0.447 | 4.70x |
| confusion_matrix_n100000_k10 | 0.814 | 8.506 | 10.45x | 0.814 | 8.506 | 10.45x |
| accuracy_n100000_k10 | 0.082 | 2.945 | 35.78x | 0.082 | 2.944 | 35.77x |
| precision_recall_f1_macro_n100000_k10 | 0.742 | 10.331 | 13.92x | 0.742 | 10.329 | 13.92x |
| classification_report_n100000_k10 | 0.820 | 23.141 | 28.23x | 0.820 | 23.137 | 28.23x |
| roc_auc_ovr_macro_n100000_k10 | 24.857 | 184.680 | 7.43x | 24.863 | 184.653 | 7.43x |
| balanced_accuracy_n100000_k10 | 0.787 | 8.776 | 11.15x | 0.787 | 8.775 | 11.15x |
| matthews_n100000_k10 | 0.806 | 18.218 | 22.60x | 0.806 | 18.215 | 22.60x |
| cohen_kappa_n100000_k10 | 0.887 | 8.673 | 9.78x | 0.887 | 8.673 | 9.78x |
| mse_n100000_k10 | 0.037 | 0.285 | 7.67x | 0.037 | 0.285 | 7.67x |
| mae_n100000_k10 | 0.036 | 0.282 | 7.78x | 0.036 | 0.282 | 7.78x |
| median_ae_n100000_k10 | 0.492 | 1.463 | 2.97x | 0.533 | 1.462 | 2.74x |
| r2_n100000_k10 | 0.095 | 0.449 | 4.72x | 0.095 | 0.449 | 4.72x |
| confusion_matrix_n1000000_k2 | 7.005 | 80.529 | 11.50x | 7.004 | 80.490 | 11.49x |
| accuracy_n1000000_k2 | 1.783 | 26.897 | 15.09x | 1.783 | 26.890 | 15.08x |
| precision_recall_f1_macro_n1000000_k2 | 6.750 | 88.240 | 13.07x | 6.750 | 88.228 | 13.07x |
| classification_report_n1000000_k2 | 6.988 | 172.270 | 24.65x | 6.987 | 172.260 | 24.65x |
| roc_auc_binary_n1000000_k2 | 39.841 | 247.218 | 6.21x | 39.835 | 247.184 | 6.21x |
| balanced_accuracy_n1000000_k2 | 6.985 | 80.715 | 11.56x | 6.985 | 80.709 | 11.56x |
| matthews_n1000000_k2 | 6.967 | 162.730 | 23.36x | 6.967 | 162.720 | 23.36x |
| cohen_kappa_n1000000_k2 | 7.026 | 80.766 | 11.50x | 7.025 | 80.765 | 11.50x |
| mse_n1000000_k2 | 0.369 | 1.699 | 4.61x | 0.369 | 1.699 | 4.61x |
| mae_n1000000_k2 | 0.363 | 1.578 | 4.34x | 0.363 | 1.578 | 4.34x |
| median_ae_n1000000_k2 | 4.307 | 12.548 | 2.91x | 4.384 | 12.548 | 2.86x |
| r2_n1000000_k2 | 0.950 | 3.390 | 3.57x | 0.950 | 3.389 | 3.57x |
| confusion_matrix_n1000000_k10 | 8.307 | 80.541 | 9.70x | 8.306 | 80.531 | 9.70x |
| accuracy_n1000000_k10 | 2.594 | 26.902 | 10.37x | 2.593 | 26.900 | 10.37x |
| precision_recall_f1_macro_n1000000_k10 | 7.704 | 93.644 | 12.15x | 7.704 | 93.626 | 12.15x |
| classification_report_n1000000_k10 | 8.340 | 194.284 | 23.29x | 8.340 | 194.254 | 23.29x |
| balanced_accuracy_n1000000_k10 | 8.335 | 80.828 | 9.70x | 8.333 | 80.819 | 9.70x |
| matthews_n1000000_k10 | 8.264 | 168.329 | 20.37x | 8.263 | 168.325 | 20.37x |
| cohen_kappa_n1000000_k10 | 8.289 | 81.547 | 9.84x | 8.289 | 81.538 | 9.84x |
| mse_n1000000_k10 | 0.366 | 1.687 | 4.61x | 0.366 | 1.687 | 4.61x |
| mae_n1000000_k10 | 0.361 | 1.788 | 4.96x | 0.361 | 1.788 | 4.96x |
| median_ae_n1000000_k10 | 4.475 | 12.521 | 2.80x | 4.611 | 12.520 | 2.72x |
| r2_n1000000_k10 | 0.955 | 3.211 | 3.36x | 0.955 | 3.210 | 3.36x |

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
| ols_summary_n1000 | 0.038 | 1.945 | 51.03x | 0.038 | 1.945 | 51.03x |
| ols_hac_n1000 | 0.136 | 2.358 | 17.28x | 0.136 | 2.358 | 17.28x |
| ols_cluster_n1000 | 0.051 | 2.398 | 47.23x | 0.051 | 2.398 | 47.23x |
| ols_summary_n10000 | 0.361 | 8.729 | 24.16x | 0.361 | 8.729 | 24.16x |
| ols_hac_n10000 | 1.396 | 9.876 | 7.07x | 1.402 | 9.876 | 7.05x |
| ols_cluster_n10000 | 0.491 | 10.265 | 20.92x | 0.493 | 10.264 | 20.80x |
| ols_summary_n100000 | 3.607 | 85.134 | 23.61x | 3.623 | 340.058 | 93.87x |
| ols_hac_n100000 | 13.946 | 96.241 | 6.90x | 14.181 | 384.351 | 27.10x |
| ols_cluster_n100000 | 5.518 | 97.993 | 17.76x | 5.694 | 391.199 | 68.70x |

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
| vocab_txt | 3.938 | 7.819 | 1.99x | 4.219 | 7.819 | 1.85x | 228,891 | 228,891 |
| tokenizer_json_wordpiece | 9.594 | 13.744 | 1.43x | 9.812 | 13.742 | 1.40x | 706,526 | 706,526 |
| tokenizer_json_unigram | 9.392 | 38.422 | 4.09x | 9.657 | 38.420 | 3.98x | 1,990,038 | 1,990,038 |
| spiece_model | 3.912 | 24.102 | 6.16x | 4.110 | 24.098 | 5.86x | 533,084 | 533,084 |
| tfidf_save | 1.246 | 1.960 | 1.57x | 1.269 | 1.960 | 1.54x | 581,787 | 591,922 |
| tfidf_load | 3.917 | 3.311 | 0.85x | 4.076 | 3.311 | 0.81x | 581,787 | 591,922 |
| embedding_index_save | 3.280 | 1.282 | 0.39x | 3.460 | 1.282 | 0.37x | 20,589,007 | 15,360,128 |
| embedding_index_save_file | 79.988 | 77.180 | 0.96x | 8.858 | 4.058 | 0.46x | 20,589,007 | 15,360,128 |
| embedding_index_load | 3.807 | 1.382 | 0.36x | 4.109 | 1.381 | 0.34x | 20,589,007 | 15,360,128 |
| embedding_index_load_file | 4.434 | 0.979 | 0.22x | 4.747 | 0.978 | 0.21x | 20,589,007 | 15,360,128 |
| embedding_index_load_memory | 2.877 | 1.356 | 0.47x | 3.146 | 1.355 | 0.43x | 20,589,007 | 15,360,128 |
| embedding_index_ingest_npy | 1.206 | 1.422 | 1.18x | 1.487 | 1.422 | 0.96x | 15,360,128 | 15,360,128 |
| embedding_index_view_floor | 0.000 | 0.000 | 71.83x | 0.000 | 0.000 | 71.83x | 20,589,007 | 15,360,128 |
| embedding_index_save_gzip | 351.433 | 496.563 | 1.41x | 353.322 | 496.489 | 1.41x | 15,250,490 | 14,022,374 |
| embedding_index_load_gzip | 58.165 | 56.612 | 0.97x | 58.323 | 56.604 | 0.97x | 15,250,490 | 14,022,374 |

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
| kfold_n10000 | 0.067 | 0.084 | 1.26x | 0.067 | 0.084 | 1.26x |
| stratified_n10000 | 0.183 | 0.655 | 3.58x | 0.183 | 0.655 | 3.58x |
| traintest_n10000 | 0.004 | 0.136 | 35.23x | 0.004 | 0.136 | 35.23x |
| kfold_n100000 | 0.932 | 2.349 | 2.52x | 1.047 | 2.348 | 2.24x |
| stratified_n100000 | 2.122 | 6.976 | 3.29x | 2.244 | 6.975 | 3.11x |
| traintest_n100000 | 0.162 | 0.295 | 1.82x | 0.163 | 0.295 | 1.81x |
| kfold_n1000000 | 8.100 | 15.699 | 1.94x | 8.651 | 15.699 | 1.81x |
| stratified_n1000000 | 21.082 | 57.999 | 2.75x | 21.497 | 57.991 | 2.70x |
| traintest_n1000000 | 0.537 | 1.749 | 3.26x | 0.625 | 1.749 | 2.80x |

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
| welch_t_n1000 | 0.003 | 0.492 | 141.18x | 0.003 | 0.492 | 141.13x |
| mann_whitney_n1000 | 0.025 | 0.437 | 17.23x | 0.025 | 0.437 | 17.23x |
| chi_square_n1000 | 0.000 | 0.198 | 1353.60x | 0.000 | 0.198 | 1353.49x |
| welch_t_n10000 | 0.033 | 0.519 | 15.79x | 0.033 | 0.519 | 15.79x |
| mann_whitney_n10000 | 0.386 | 2.281 | 5.91x | 0.386 | 2.281 | 5.91x |
| chi_square_n10000 | 0.001 | 0.200 | 194.36x | 0.001 | 0.200 | 194.37x |
| welch_t_n100000 | 0.328 | 0.853 | 2.60x | 0.328 | 0.853 | 2.60x |
| mann_whitney_n100000 | 4.775 | 24.039 | 5.03x | 4.773 | 24.037 | 5.04x |
| chi_square_n100000 | 0.011 | 0.214 | 18.90x | 0.011 | 0.214 | 18.89x |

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
| var_n1000 | 0.055 | 1.965 | 35.71x | 0.055 | 1.964 | 35.71x |
| var_n10000 | 0.603 | 13.851 | 22.96x | 0.606 | 13.851 | 22.85x |
| var_n100000 | 6.103 | 120.582 | 19.76x | 6.411 | 120.571 | 18.81x |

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

**New tonight: 2.** Each of these had not moved on its previous reading.

| class | parameters | method | kind | tonight | against | change | threshold |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: |
| `MyersGateBenchmarks` | Band=96 | `Kernel` | drift | 0.06 | 0.1 | -30% | 20% |
| `LevenshteinIncumbentBenchmarks` | Length=64 | `Fastenshtein` | drift | 15.22 | 22.45 | -24% | 20% |

**Still away from their median: 22.** These moved on an earlier run, and their median has not caught up yet.

| class | parameters | method | kind | tonight | against | change | threshold |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: |
| `FuzzIncumbentBenchmarks` | Operation=PartialRatio | `FuzzySharp` | drift | 13.76 | 0.85 | +1519% | 20% |
| `TokenizerIncumbentBenchmarks` | Model=SentencePiece | `MlTokenizers` | step | 1.17 | 0.16 | +631% | 30% |
| `MetricsIncumbentBenchmarks` | Samples=100000, Request=AccuracyAlone | `MlNet` | step | 337.08 | 133.83 | +152% | 41% |
| `IndelBenchmarks` | Length=512 | `Distance_CodePoint` | step | 1.07 | 44.42 | -98% | 60% |
| `IndelBenchmarks` | Length=128 | `Distance_CodePoint` | step | 1.04 | 22.68 | -95% | 37% |
| `FuzzBenchmarks` | — | `PartialRatio` | step | 7.04 | 115.27 | -94% | 82% |
| `IndelBenchmarks` | Length=32 | `Distance_CodePoint` | step | 1.07 | 15.24 | -93% | 44% |
| `IndelBenchmarks` | Length=24 | `Distance_CodePoint` | step | 1.07 | 12.86 | -92% | 66% |
| `IndelBenchmarks` | Length=16 | `Distance_CodePoint` | step | 1.14 | 5.3 | -78% | 48% |
| `IndelBenchmarks` | Length=20 | `Distance_CodePoint` | step | 1.15 | 4.98 | -77% | 30% |
| `IndelBenchmarks` | Length=8 | `Distance_CodePoint` | step | 1.19 | 4.82 | -75% | 34% |
| `TokenizerIncumbentBenchmarks` | Model=WordPiece | `MlTokenizers` | step | 1.5 | 0.87 | +72% | 30% |
| `IndelBenchmarks` | Length=12 | `Distance_CodePoint` | step | 1.36 | 4.86 | -72% | 43% |
| `BpeBenchmarks` | — | `Bpe` | step | 2.69 | 1.74 | +55% | 30% |
| `LcsGateBenchmarks` | Band=96 | `Kernel` | drift | 0.03 | 0.06 | -50% | 20% |
| `LevenshteinCodePointBenchmarks` | Length=128, Distinct=512 | `Distance_Utf16` | step | 2.87 | 2.11 | +36% | 30% |
| `LevenshteinCodePointBenchmarks` | Length=128, Distinct=32 | `Distance_Utf16` | drift | 2.83 | 2.14 | +32% | 20% |
| `LcsGateBenchmarks` | Band=18 | `Kernel_Cjk` | drift | 0.2 | 0.28 | -32% | 20% |
| `LcsGateBenchmarks` | Band=18 | `Kernel` | drift | 0.13 | 0.17 | -29% | 20% |
| `MyersGateBenchmarks` | Band=64 | `Kernel_Cjk` | drift | 0.09 | 0.07 | +29% | 20% |
| `LcsGateBenchmarks` | Band=48 | `Kernel` | drift | 0.04 | 0.04 | +25% | 20% |
| `MetricsIncumbentBenchmarks` | Samples=100000, Request=Bundle | `MlNet` | drift | 5.03 | 4.17 | +21% | 20% |
