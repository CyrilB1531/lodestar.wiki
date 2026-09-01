# Latest known benchmark result, per method

> **Generated. Do not edit.** Produced by `.github/workflows/bench-nightly.yml` from the
> wiki's own history, alongside [nightly_run](nightly_run).

**Not a comparison across methods.** Each section below is the last night that method was
actually re-run -- whichever night touched the source near it, not necessarily last night,
and not the same night as its neighbours here. Every run measures on a GitHub hosted
runner whose hardware differs night to night, so a number here says "this is the last
known reading", never "faster than the section above it".

## Per method

### Lodestar.Text.Benchmarks.BatchEmbeddingBenchmarks-report-github

_As of 2026-09-01, measured at commit `7f4b67f36418eeb64123c90433169a72a849b6b6`._

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.4 LTS (Noble Numbat)
AMD EPYC 9V74, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.400
  [Host]   : .NET 10.0.11 (10.0.1126.37416), X64 RyuJIT AVX2
  ShortRun : .NET 10.0.11 (10.0.1126.37416), X64 RyuJIT AVX2

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method             | CorpusSize | Mean         | Error       | StdDev    | Ratio | Gen0    | Gen1    | Allocated  | Alloc Ratio |
|------------------- |----------- |-------------:|------------:|----------:|------:|--------:|--------:|-----------:|------------:|
| **UnitLoop**           | **1**          |     **5.829 μs** |   **0.2600 μs** | **0.0143 μs** |  **1.00** |  **0.1526** |       **-** |     **2.6 KB** |        **1.00** |
| EmbedBatch         | 1          |     5.718 μs |   0.3978 μs | 0.0218 μs |  0.98 |  0.1831 |       - |       3 KB |        1.15 |
| EmbedBatchBucketed | 1          |     5.870 μs |   0.8635 μs | 0.0473 μs |  1.01 |  0.1831 |       - |       3 KB |        1.15 |
|                    |            |              |             |           |       |         |         |            |             |
| **UnitLoop**           | **8**          |    **90.596 μs** |   **7.6996 μs** | **0.4220 μs** |  **1.00** |  **5.7373** |  **0.1221** |   **94.76 KB** |        **1.00** |
| EmbedBatch         | 8          |    53.240 μs |   2.9766 μs | 0.1632 μs |  0.59 |  5.3711 |  0.2441 |   87.78 KB |        0.93 |
| EmbedBatchBucketed | 8          |    54.613 μs |  10.6398 μs | 0.5832 μs |  0.60 |  5.3711 |  0.2441 |   87.78 KB |        0.93 |
|                    |            |              |             |           |       |         |         |            |             |
| **UnitLoop**           | **32**         |   **328.698 μs** |  **47.8390 μs** | **2.6222 μs** |  **1.00** | **20.0195** |  **0.4883** |  **334.02 KB** |        **1.00** |
| EmbedBatch         | 32         |   185.998 μs |  16.1373 μs | 0.8845 μs |  0.57 | 18.5547 |  1.2207 |  306.63 KB |        0.92 |
| EmbedBatchBucketed | 32         |   179.602 μs |  11.1465 μs | 0.6110 μs |  0.55 | 17.8223 |  1.2207 |  293.12 KB |        0.88 |
|                    |            |              |             |           |       |         |         |            |             |
| **UnitLoop**           | **128**        | **1,306.544 μs** |  **56.7638 μs** | **3.1114 μs** |  **1.00** | **80.0781** |  **3.9063** | **1336.03 KB** |        **1.00** |
| EmbedBatch         | 128        |   766.910 μs |  69.6920 μs | 3.8201 μs |  0.59 | 74.2188 | 10.7422 | 1225.67 KB |        0.92 |
| EmbedBatchBucketed | 128        |   705.237 μs | 131.7995 μs | 7.2244 μs |  0.54 | 70.3125 |  9.7656 | 1158.15 KB |        0.87 |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.BlockedTableBenchmarks-report-github

_As of 2026-09-01, measured at commit `7f4b67f36418eeb64123c90433169a72a849b6b6`._

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.4 LTS (Noble Numbat)
AMD EPYC 9V74, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.400
  [Host]   : .NET 10.0.11 (10.0.1126.37416), X64 RyuJIT AVX2
  ShortRun : .NET 10.0.11 (10.0.1126.37416), X64 RyuJIT AVX2

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method | length | Mean          | Error        | StdDev     | Allocated |
|------- |------- |--------------:|-------------:|-----------:|----------:|
| **Latin**  | **1000**   |      **55.74 μs** |     **0.736 μs** |   **0.040 μs** |         **-** |
| Cjk    | 1000   |      63.70 μs |     2.637 μs |   0.145 μs |         - |
| **Latin**  | **10000**  |   **5,546.85 μs** |   **150.776 μs** |   **8.265 μs** |         **-** |
| Cjk    | 10000  |   7,007.71 μs |    41.502 μs |   2.275 μs |         - |
| **Latin**  | **65536**  | **228,124.56 μs** | **1,929.222 μs** | **105.747 μs** |         **-** |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.BlockedTableBenchmarks-report-github (run 2)

_As of 2026-08-27, measured at commit `2483f1a00691271083f00baf3835de96bf0a4076`._

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.4 LTS (Noble Numbat)
AMD EPYC 9V74, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.400
  [Host]   : .NET 10.0.11 (10.0.1126.37416), X64 RyuJIT AVX2
  ShortRun : .NET 10.0.11 (10.0.1126.37416), X64 RyuJIT AVX2

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method | length | Mean          | Error        | StdDev     | Allocated |
|------- |------- |--------------:|-------------:|-----------:|----------:|
| **Latin**  | **1000**   |      **51.93 μs** |     **0.631 μs** |   **0.035 μs** |         **-** |
| Cjk    | 1000   |      56.06 μs |     2.402 μs |   0.132 μs |         - |
| **Latin**  | **10000**  |   **5,514.80 μs** | **1,122.506 μs** |  **61.528 μs** |         **-** |
| Cjk    | 10000  |   6,234.71 μs |   289.373 μs |  15.862 μs |         - |
| **Latin**  | **65536**  | **202,152.38 μs** | **5,826.234 μs** | **319.356 μs** |         **-** |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.BpeBenchmarks-report-github

_As of 2026-09-01, measured at commit `7f4b67f36418eeb64123c90433169a72a849b6b6`._

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.4 LTS (Noble Numbat)
AMD EPYC 9V74, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.400
  [Host]   : .NET 10.0.11 (10.0.1126.37416), X64 RyuJIT AVX2
  ShortRun : .NET 10.0.11 (10.0.1126.37416), X64 RyuJIT AVX2

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method  | Mean     | Error    | StdDev  | Ratio | Gen0      | Allocated | Alloc Ratio |
|-------- |---------:|---------:|--------:|------:|----------:|----------:|------------:|
| Unigram | 339.7 ms |  8.81 ms | 0.48 ms |  1.00 | 1000.0000 |  30.32 MB |        1.00 |
| Bpe     | 561.7 ms | 24.59 ms | 1.35 ms |  1.65 | 7000.0000 | 112.18 MB |        3.70 |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.BpeScalingBenchmarks-report-github

_As of 2026-09-01, measured at commit `7f4b67f36418eeb64123c90433169a72a849b6b6`._

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.4 LTS (Noble Numbat)
AMD EPYC 9V74, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.400
  [Host]   : .NET 10.0.11 (10.0.1126.37416), X64 RyuJIT AVX2
  ShortRun : .NET 10.0.11 (10.0.1126.37416), X64 RyuJIT AVX2

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method                    | Length | Mean       | Error    | StdDev  | Gen0   | Allocated |
|-------------------------- |------- |-----------:|---------:|--------:|-------:|----------:|
| **BpeOnOnePathologicalToken** | **512**    |   **104.2 μs** |  **8.02 μs** | **0.44 μs** | **1.2207** |  **20.38 KB** |
| **BpeOnOnePathologicalToken** | **1024**   |   **212.4 μs** |  **4.83 μs** | **0.26 μs** | **2.4414** |  **39.93 KB** |
| **BpeOnOnePathologicalToken** | **2048**   |   **498.9 μs** | **52.38 μs** | **2.87 μs** | **3.9063** |  **78.98 KB** |
| **BpeOnOnePathologicalToken** | **4096**   | **1,029.4 μs** | **52.99 μs** | **2.90 μs** | **7.8125** | **157.03 KB** |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.BucketRouteDiagnostics-report-github

_As of 2026-09-01, measured at commit `7f4b67f36418eeb64123c90433169a72a849b6b6`._

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.4 LTS (Noble Numbat)
AMD EPYC 9V74, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.400
  [Host]   : .NET 10.0.11 (10.0.1126.37416), X64 RyuJIT AVX2
  ShortRun : .NET 10.0.11 (10.0.1126.37416), X64 RyuJIT AVX2

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method     | Alphabet | Mean      | Error    | StdDev   | Allocated |
|----------- |--------- |----------:|---------:|---------:|----------:|
| **DpGroup**    | **cjk**      |  **19.13 μs** | **0.947 μs** | **0.052 μs** |         **-** |
| MyersGroup | cjk      | 170.45 μs | 6.730 μs | 0.369 μs |         - |
| **DpGroup**    | **latin**    |  **10.48 μs** | **0.193 μs** | **0.011 μs** |         **-** |
| MyersGroup | latin    | 111.93 μs | 0.661 μs | 0.036 μs |         - |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.FuzzBenchmarks-report-github

_As of 2026-09-01, measured at commit `7f4b67f36418eeb64123c90433169a72a849b6b6`._

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.4 LTS (Noble Numbat)
AMD EPYC 9V74, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.400
  [Host]   : .NET 10.0.11 (10.0.1126.37416), X64 RyuJIT AVX2
  ShortRun : .NET 10.0.11 (10.0.1126.37416), X64 RyuJIT AVX2

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method         | Mean        | Error     | StdDev   | Ratio  | RatioSD | Gen0   | Allocated | Alloc Ratio |
|--------------- |------------:|----------:|---------:|-------:|--------:|-------:|----------:|------------:|
| Ratio          |    116.0 ns |  11.55 ns |  0.63 ns |   1.00 |    0.01 |      - |         - |          NA |
| PartialRatio   | 11,942.0 ns | 305.76 ns | 16.76 ns | 102.97 |    0.50 |      - |         - |          NA |
| TokenSortRatio |  1,015.1 ns | 270.90 ns | 14.85 ns |   8.75 |    0.12 | 0.0782 |    1312 B |          NA |
| TokenSetRatio  |  1,134.9 ns |  88.04 ns |  4.83 ns |   9.79 |    0.06 | 0.0858 |    1448 B |          NA |
| WRatio         |  2,317.6 ns | 835.37 ns | 45.79 ns |  19.98 |    0.35 | 0.1640 |    2760 B |          NA |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.FuzzIncumbentBenchmarks-report-github

_As of 2026-09-01, measured at commit `7f4b67f36418eeb64123c90433169a72a849b6b6`._

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.4 LTS (Noble Numbat)
AMD EPYC 9V74, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.400
  [Host]   : .NET 10.0.11 (10.0.1126.37416), X64 RyuJIT AVX2
  ShortRun : .NET 10.0.11 (10.0.1126.37416), X64 RyuJIT AVX2

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method     | Operation     | Mean        | Error     | StdDev   | Ratio | Gen0   | Allocated | Alloc Ratio |
|----------- |-------------- |------------:|----------:|---------:|------:|-------:|----------:|------------:|
| **Lodestar**   | **Ratio**         |    **108.6 ns** |   **5.96 ns** |  **0.33 ns** |  **1.00** |      **-** |         **-** |          **NA** |
| FuzzySharp | Ratio         |    227.6 ns |   6.28 ns |  0.34 ns |  2.10 | 0.0048 |      80 B |          NA |
|            |               |             |           |          |       |        |           |             |
| **Lodestar**   | **PartialRatio**  | **12,006.2 ns** |  **86.11 ns** |  **4.72 ns** |  **1.00** |      **-** |         **-** |          **NA** |
| FuzzySharp | PartialRatio  | 10,158.6 ns | 587.77 ns | 32.22 ns |  0.85 |      - |     160 B |          NA |
|            |               |             |           |          |       |        |           |             |
| **Lodestar**   | **TokenSetRatio** |  **1,150.3 ns** | **125.46 ns** |  **6.88 ns** |  **1.00** | **0.0858** |    **1448 B** |        **1.00** |
| FuzzySharp | TokenSetRatio |  2,176.4 ns | 131.31 ns |  7.20 ns |  1.89 | 0.1144 |    1944 B |        1.34 |
|            |               |             |           |          |       |        |           |             |
| **Lodestar**   | **WRatio**        |  **2,236.4 ns** |  **18.72 ns** |  **1.03 ns** |  **1.00** | **0.1640** |    **2760 B** |        **1.00** |
| FuzzySharp | WRatio        |  4,905.2 ns |  61.42 ns |  3.37 ns |  2.19 | 0.1831 |    3096 B |        1.12 |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.IndelBenchmarks-report-github

_As of 2026-09-01, measured at commit `7f4b67f36418eeb64123c90433169a72a849b6b6`._

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.4 LTS (Noble Numbat)
AMD EPYC 9V74, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.400
  [Host]   : .NET 10.0.11 (10.0.1126.37416), X64 RyuJIT AVX2
  ShortRun : .NET 10.0.11 (10.0.1126.37416), X64 RyuJIT AVX2

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method                     | Length | Mean          | Error         | StdDev       | Ratio | RatioSD | Allocated | Alloc Ratio |
|--------------------------- |------- |--------------:|--------------:|-------------:|------:|--------:|----------:|------------:|
| **Distance_Utf16**             | **8**      |      **29.58 ns** |      **2.219 ns** |     **0.122 ns** |  **1.00** |    **0.01** |         **-** |          **NA** |
| Distance_CodePoint         | 8      |     132.23 ns |      9.092 ns |     0.498 ns |  4.47 |    0.02 |         - |          NA |
| NormalizedSimilarity_Utf16 | 8      |      29.62 ns |      0.734 ns |     0.040 ns |  1.00 |    0.00 |         - |          NA |
| SubsequenceLength_Utf16    | 8      |      28.84 ns |      0.209 ns |     0.011 ns |  0.97 |    0.00 |         - |          NA |
|                            |        |               |               |              |       |         |           |             |
| **Distance_Utf16**             | **12**     |      **32.50 ns** |      **0.551 ns** |     **0.030 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Distance_CodePoint         | 12     |     141.57 ns |     22.688 ns |     1.244 ns |  4.36 |    0.03 |         - |          NA |
| NormalizedSimilarity_Utf16 | 12     |      32.96 ns |      0.501 ns |     0.027 ns |  1.01 |    0.00 |         - |          NA |
| SubsequenceLength_Utf16    | 12     |      31.96 ns |      1.037 ns |     0.057 ns |  0.98 |    0.00 |         - |          NA |
|                            |        |               |               |              |       |         |           |             |
| **Distance_Utf16**             | **16**     |      **33.85 ns** |      **2.609 ns** |     **0.143 ns** |  **1.00** |    **0.01** |         **-** |          **NA** |
| Distance_CodePoint         | 16     |     146.72 ns |      8.304 ns |     0.455 ns |  4.33 |    0.02 |         - |          NA |
| NormalizedSimilarity_Utf16 | 16     |      36.54 ns |      0.865 ns |     0.047 ns |  1.08 |    0.00 |         - |          NA |
| SubsequenceLength_Utf16    | 16     |      33.92 ns |      0.706 ns |     0.039 ns |  1.00 |    0.00 |         - |          NA |
|                            |        |               |               |              |       |         |           |             |
| **Distance_Utf16**             | **20**     |      **39.23 ns** |      **3.330 ns** |     **0.183 ns** |  **1.00** |    **0.01** |         **-** |          **NA** |
| Distance_CodePoint         | 20     |     192.81 ns |      6.049 ns |     0.332 ns |  4.92 |    0.02 |         - |          NA |
| NormalizedSimilarity_Utf16 | 20     |      40.97 ns |      0.933 ns |     0.051 ns |  1.04 |    0.00 |         - |          NA |
| SubsequenceLength_Utf16    | 20     |      39.89 ns |      0.806 ns |     0.044 ns |  1.02 |    0.00 |         - |          NA |
|                            |        |               |               |              |       |         |           |             |
| **Distance_Utf16**             | **24**     |      **56.87 ns** |      **0.501 ns** |     **0.027 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Distance_CodePoint         | 24     |     849.14 ns |    208.532 ns |    11.430 ns | 14.93 |    0.17 |         - |          NA |
| NormalizedSimilarity_Utf16 | 24     |      61.26 ns |      5.441 ns |     0.298 ns |  1.08 |    0.00 |         - |          NA |
| SubsequenceLength_Utf16    | 24     |      60.92 ns |      1.632 ns |     0.089 ns |  1.07 |    0.00 |         - |          NA |
|                            |        |               |               |              |       |         |           |             |
| **Distance_Utf16**             | **32**     |      **69.15 ns** |      **3.166 ns** |     **0.174 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Distance_CodePoint         | 32     |   1,041.04 ns |    245.280 ns |    13.445 ns | 15.05 |    0.17 |         - |          NA |
| NormalizedSimilarity_Utf16 | 32     |      73.01 ns |      0.589 ns |     0.032 ns |  1.06 |    0.00 |         - |          NA |
| SubsequenceLength_Utf16    | 32     |      68.85 ns |      6.384 ns |     0.350 ns |  1.00 |    0.00 |         - |          NA |
|                            |        |               |               |              |       |         |           |             |
| **Distance_Utf16**             | **128**    |     **875.14 ns** |     **18.185 ns** |     **0.997 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Distance_CodePoint         | 128    |  18,193.96 ns |  6,582.291 ns |   360.798 ns | 20.79 |    0.36 |         - |          NA |
| NormalizedSimilarity_Utf16 | 128    |     910.83 ns |     15.011 ns |     0.823 ns |  1.04 |    0.00 |         - |          NA |
| SubsequenceLength_Utf16    | 128    |     879.29 ns |    333.090 ns |    18.258 ns |  1.00 |    0.02 |         - |          NA |
|                            |        |               |               |              |       |         |           |             |
| **Distance_Utf16**             | **512**    |   **8,070.72 ns** |    **685.300 ns** |    **37.564 ns** |  **1.00** |    **0.01** |         **-** |          **NA** |
| Distance_CodePoint         | 512    | 334,999.50 ns | 81,694.266 ns | 4,477.938 ns | 41.51 |    0.51 |         - |          NA |
| NormalizedSimilarity_Utf16 | 512    |   8,038.87 ns |     58.268 ns |     3.194 ns |  1.00 |    0.00 |         - |          NA |
| SubsequenceLength_Utf16    | 512    |   8,113.51 ns |     95.464 ns |     5.233 ns |  1.01 |    0.00 |         - |          NA |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.LcsGateBenchmarks-report-github

_As of 2026-09-01, measured at commit `7f4b67f36418eeb64123c90433169a72a849b6b6`._

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.4 LTS (Noble Numbat)
AMD EPYC 9V74, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.400
  [Host]   : .NET 10.0.11 (10.0.1126.37416), X64 RyuJIT AVX2
  ShortRun : .NET 10.0.11 (10.0.1126.37416), X64 RyuJIT AVX2

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method     | Band | Mean         | Error        | StdDev     | Ratio | RatioSD | Allocated | Alloc Ratio |
|----------- |----- |-------------:|-------------:|-----------:|------:|--------:|----------:|------------:|
| **Dp**         | **8**    |    **130.52 ns** |    **14.131 ns** |   **0.775 ns** |  **1.00** |    **0.01** |         **-** |          **NA** |
| Kernel     | 8    |     59.56 ns |     1.304 ns |   0.071 ns |  0.46 |    0.00 |         - |          NA |
| Dp_Cjk     | 8    |    130.20 ns |     6.171 ns |   0.338 ns |  1.00 |    0.01 |         - |          NA |
| Kernel_Cjk | 8    |    106.59 ns |     0.594 ns |   0.033 ns |  0.82 |    0.00 |         - |          NA |
|            |      |              |              |            |       |         |           |             |
| **Dp**         | **12**   |    **220.55 ns** |     **8.307 ns** |   **0.455 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Kernel     | 12   |     68.55 ns |     1.410 ns |   0.077 ns |  0.31 |    0.00 |         - |          NA |
| Dp_Cjk     | 12   |    220.74 ns |     6.341 ns |   0.348 ns |  1.00 |    0.00 |         - |          NA |
| Kernel_Cjk | 12   |    118.74 ns |     2.370 ns |   0.130 ns |  0.54 |    0.00 |         - |          NA |
|            |      |              |              |            |       |         |           |             |
| **Dp**         | **14**   |    **296.14 ns** |   **358.890 ns** |  **19.672 ns** |  **1.00** |    **0.08** |         **-** |          **NA** |
| Kernel     | 14   |     73.81 ns |    15.033 ns |   0.824 ns |  0.25 |    0.01 |         - |          NA |
| Dp_Cjk     | 14   |    287.56 ns |   365.657 ns |  20.043 ns |  0.97 |    0.08 |         - |          NA |
| Kernel_Cjk | 14   |    124.30 ns |     4.094 ns |   0.224 ns |  0.42 |    0.02 |         - |          NA |
|            |      |              |              |            |       |         |           |             |
| **Dp**         | **16**   |    **381.18 ns** |   **334.450 ns** |  **18.332 ns** |  **1.00** |    **0.06** |         **-** |          **NA** |
| Kernel     | 16   |     77.62 ns |     0.841 ns |   0.046 ns |  0.20 |    0.01 |         - |          NA |
| Dp_Cjk     | 16   |    380.77 ns |   450.592 ns |  24.698 ns |  1.00 |    0.07 |         - |          NA |
| Kernel_Cjk | 16   |    131.56 ns |    18.698 ns |   1.025 ns |  0.35 |    0.01 |         - |          NA |
|            |      |              |              |            |       |         |           |             |
| **Dp**         | **18**   |    **719.56 ns** |   **656.993 ns** |  **36.012 ns** |  **1.00** |    **0.06** |         **-** |          **NA** |
| Kernel     | 18   |     84.55 ns |     6.099 ns |   0.334 ns |  0.12 |    0.00 |         - |          NA |
| Dp_Cjk     | 18   |    732.65 ns |   288.466 ns |  15.812 ns |  1.02 |    0.05 |         - |          NA |
| Kernel_Cjk | 18   |    135.27 ns |     6.621 ns |   0.363 ns |  0.19 |    0.01 |         - |          NA |
|            |      |              |              |            |       |         |           |             |
| **Dp**         | **20**   |    **823.18 ns** |    **17.369 ns** |   **0.952 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Kernel     | 20   |     87.44 ns |     2.549 ns |   0.140 ns |  0.11 |    0.00 |         - |          NA |
| Dp_Cjk     | 20   |    824.75 ns |   152.156 ns |   8.340 ns |  1.00 |    0.01 |         - |          NA |
| Kernel_Cjk | 20   |    141.56 ns |     1.981 ns |   0.109 ns |  0.17 |    0.00 |         - |          NA |
|            |      |              |              |            |       |         |           |             |
| **Dp**         | **24**   |    **993.06 ns** |    **34.864 ns** |   **1.911 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Kernel     | 24   |     97.49 ns |    17.914 ns |   0.982 ns |  0.10 |    0.00 |         - |          NA |
| Dp_Cjk     | 24   |    995.64 ns |    44.463 ns |   2.437 ns |  1.00 |    0.00 |         - |          NA |
| Kernel_Cjk | 24   |    153.55 ns |     0.325 ns |   0.018 ns |  0.15 |    0.00 |         - |          NA |
|            |      |              |              |            |       |         |           |             |
| **Dp**         | **32**   |  **1,601.78 ns** |   **426.655 ns** |  **23.386 ns** |  **1.00** |    **0.02** |         **-** |          **NA** |
| Kernel     | 32   |    117.36 ns |     1.166 ns |   0.064 ns |  0.07 |    0.00 |         - |          NA |
| Dp_Cjk     | 32   |  1,622.55 ns |   586.351 ns |  32.140 ns |  1.01 |    0.02 |         - |          NA |
| Kernel_Cjk | 32   |    179.38 ns |     6.368 ns |   0.349 ns |  0.11 |    0.00 |         - |          NA |
|            |      |              |              |            |       |         |           |             |
| **Dp**         | **48**   |  **3,162.52 ns** | **1,692.730 ns** |  **92.784 ns** |  **1.00** |    **0.04** |         **-** |          **NA** |
| Kernel     | 48   |    149.33 ns |    15.847 ns |   0.869 ns |  0.05 |    0.00 |         - |          NA |
| Dp_Cjk     | 48   |  3,317.02 ns |   118.398 ns |   6.490 ns |  1.05 |    0.03 |         - |          NA |
| Kernel_Cjk | 48   |    259.81 ns |     4.907 ns |   0.269 ns |  0.08 |    0.00 |         - |          NA |
|            |      |              |              |            |       |         |           |             |
| **Dp**         | **64**   |  **5,467.15 ns** | **1,122.941 ns** |  **61.552 ns** |  **1.00** |    **0.01** |         **-** |          **NA** |
| Kernel     | 64   |    172.81 ns |     1.531 ns |   0.084 ns |  0.03 |    0.00 |         - |          NA |
| Dp_Cjk     | 64   |  5,403.39 ns | 2,196.306 ns | 120.387 ns |  0.99 |    0.02 |         - |          NA |
| Kernel_Cjk | 64   |    309.68 ns |     3.428 ns |   0.188 ns |  0.06 |    0.00 |         - |          NA |
|            |      |              |              |            |       |         |           |             |
| **Dp**         | **96**   | **11,175.13 ns** | **7,380.415 ns** | **404.545 ns** |  **1.00** |    **0.04** |         **-** |          **NA** |
| Kernel     | 96   |    739.37 ns |    16.591 ns |   0.909 ns |  0.07 |    0.00 |         - |          NA |
| Dp_Cjk     | 96   | 11,092.34 ns | 7,055.831 ns | 386.754 ns |  0.99 |    0.04 |         - |          NA |
| Kernel_Cjk | 96   |  1,071.27 ns |     3.877 ns |   0.213 ns |  0.10 |    0.00 |         - |          NA |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.LevenshteinBenchmarks-report-github

_As of 2026-09-01, measured at commit `7f4b67f36418eeb64123c90433169a72a849b6b6`._

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.4 LTS (Noble Numbat)
AMD EPYC 9V74, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.400
  [Host]   : .NET 10.0.11 (10.0.1126.37416), X64 RyuJIT AVX2
  ShortRun : .NET 10.0.11 (10.0.1126.37416), X64 RyuJIT AVX2

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method                     | Length | Mean         | Error        | StdDev     | Ratio | RatioSD | Allocated | Alloc Ratio |
|--------------------------- |------- |-------------:|-------------:|-----------:|------:|--------:|----------:|------------:|
| **Distance_Utf16**             | **8**      |     **28.57 ns** |     **0.834 ns** |   **0.046 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Distance_CodePoint         | 8      |    144.45 ns |     1.700 ns |   0.093 ns |  5.06 |    0.01 |         - |          NA |
| NormalizedSimilarity_Utf16 | 8      |     28.15 ns |     0.249 ns |   0.014 ns |  0.99 |    0.00 |         - |          NA |
|                            |        |              |              |            |       |         |           |             |
| **Distance_Utf16**             | **64**     |    **312.99 ns** |     **5.144 ns** |   **0.282 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Distance_CodePoint         | 64     |    730.85 ns |   119.072 ns |   6.527 ns |  2.34 |    0.02 |         - |          NA |
| NormalizedSimilarity_Utf16 | 64     |    312.31 ns |     9.852 ns |   0.540 ns |  1.00 |    0.00 |         - |          NA |
|                            |        |              |              |            |       |         |           |             |
| **Distance_Utf16**             | **512**    | **16,244.55 ns** | **4,905.642 ns** | **268.895 ns** |  **1.00** |    **0.02** |         **-** |          **NA** |
| Distance_CodePoint         | 512    | 18,082.61 ns |   312.915 ns |  17.152 ns |  1.11 |    0.02 |         - |          NA |
| NormalizedSimilarity_Utf16 | 512    | 15,512.05 ns |   168.352 ns |   9.228 ns |  0.96 |    0.01 |         - |          NA |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.LevenshteinCodePointBenchmarks-report-github

_As of 2026-09-01, measured at commit `7f4b67f36418eeb64123c90433169a72a849b6b6`._

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.4 LTS (Noble Numbat)
AMD EPYC 9V74, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.400
  [Host]   : .NET 10.0.11 (10.0.1126.37416), X64 RyuJIT AVX2
  ShortRun : .NET 10.0.11 (10.0.1126.37416), X64 RyuJIT AVX2

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method             | Length | Distinct | Mean         | Error        | StdDev      | Ratio | RatioSD | Allocated | Alloc Ratio |
|------------------- |------- |--------- |-------------:|-------------:|------------:|------:|--------:|----------:|------------:|
| **Distance_CodePoint** | **16**     | **32**       |     **355.8 ns** |     **25.92 ns** |     **1.42 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Distance_Utf16     | 16     | 32       |     267.9 ns |     80.18 ns |     4.39 ns |  0.75 |    0.01 |         - |          NA |
|                    |        |          |              |              |             |       |         |           |             |
| **Distance_CodePoint** | **16**     | **512**      |     **354.2 ns** |     **35.53 ns** |     **1.95 ns** |  **1.00** |    **0.01** |         **-** |          **NA** |
| Distance_Utf16     | 16     | 512      |     257.6 ns |     10.00 ns |     0.55 ns |  0.73 |    0.00 |         - |          NA |
|                    |        |          |              |              |             |       |         |           |             |
| **Distance_CodePoint** | **24**     | **32**       |     **455.5 ns** |    **126.57 ns** |     **6.94 ns** |  **1.00** |    **0.02** |         **-** |          **NA** |
| Distance_Utf16     | 24     | 32       |     349.6 ns |      4.69 ns |     0.26 ns |  0.77 |    0.01 |         - |          NA |
|                    |        |          |              |              |             |       |         |           |             |
| **Distance_CodePoint** | **24**     | **512**      |     **445.7 ns** |     **33.99 ns** |     **1.86 ns** |  **1.00** |    **0.01** |         **-** |          **NA** |
| Distance_Utf16     | 24     | 512      |     356.7 ns |      1.22 ns |     0.07 ns |  0.80 |    0.00 |         - |          NA |
|                    |        |          |              |              |             |       |         |           |             |
| **Distance_CodePoint** | **32**     | **32**       |     **534.5 ns** |      **8.65 ns** |     **0.47 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Distance_Utf16     | 32     | 32       |     445.0 ns |      3.79 ns |     0.21 ns |  0.83 |    0.00 |         - |          NA |
|                    |        |          |              |              |             |       |         |           |             |
| **Distance_CodePoint** | **32**     | **512**      |     **545.3 ns** |    **149.71 ns** |     **8.21 ns** |  **1.00** |    **0.02** |         **-** |          **NA** |
| Distance_Utf16     | 32     | 512      |     446.9 ns |      1.02 ns |     0.06 ns |  0.82 |    0.01 |         - |          NA |
|                    |        |          |              |              |             |       |         |           |             |
| **Distance_CodePoint** | **40**     | **32**       |     **629.0 ns** |     **98.15 ns** |     **5.38 ns** |  **1.00** |    **0.01** |         **-** |          **NA** |
| Distance_Utf16     | 40     | 32       |   1,306.6 ns |     10.07 ns |     0.55 ns |  2.08 |    0.02 |         - |          NA |
|                    |        |          |              |              |             |       |         |           |             |
| **Distance_CodePoint** | **40**     | **512**      |     **634.4 ns** |     **82.63 ns** |     **4.53 ns** |  **1.00** |    **0.01** |         **-** |          **NA** |
| Distance_Utf16     | 40     | 512      |   1,308.2 ns |     35.69 ns |     1.96 ns |  2.06 |    0.01 |         - |          NA |
|                    |        |          |              |              |             |       |         |           |             |
| **Distance_CodePoint** | **128**    | **32**       |   **2,570.4 ns** |  **1,035.56 ns** |    **56.76 ns** |  **1.00** |    **0.03** |         **-** |          **NA** |
| Distance_Utf16     | 128    | 32       |   5,830.1 ns |  1,729.68 ns |    94.81 ns |  2.27 |    0.05 |         - |          NA |
|                    |        |          |              |              |             |       |         |           |             |
| **Distance_CodePoint** | **128**    | **512**      |   **2,614.5 ns** |     **88.63 ns** |     **4.86 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Distance_Utf16     | 128    | 512      |   5,750.0 ns |     57.06 ns |     3.13 ns |  2.20 |    0.00 |         - |          NA |
|                    |        |          |              |              |             |       |         |           |             |
| **Distance_CodePoint** | **512**    | **32**       |  **20,027.4 ns** |     **76.47 ns** |     **4.19 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Distance_Utf16     | 512    | 32       |  65,499.6 ns |    893.09 ns |    48.95 ns |  3.27 |    0.00 |         - |          NA |
|                    |        |          |              |              |             |       |         |           |             |
| **Distance_CodePoint** | **512**    | **512**      | **432,420.7 ns** | **22,889.57 ns** | **1,254.65 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Distance_Utf16     | 512    | 512      |  66,459.1 ns |    763.13 ns |    41.83 ns |  0.15 |    0.00 |         - |          NA |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.LevenshteinIncumbentBenchmarks-report-github

_As of 2026-09-01, measured at commit `7f4b67f36418eeb64123c90433169a72a849b6b6`._

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.4 LTS (Noble Numbat)
AMD EPYC 9V74, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.400
  [Host]   : .NET 10.0.11 (10.0.1126.37416), X64 RyuJIT AVX2
  ShortRun : .NET 10.0.11 (10.0.1126.37416), X64 RyuJIT AVX2

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method               | Length | Mean          | Error          | StdDev       | Ratio | RatioSD | Gen0   | Allocated | Alloc Ratio |
|--------------------- |------- |--------------:|---------------:|-------------:|------:|--------:|-------:|----------:|------------:|
| **Lodestar**             | **8**      |      **27.02 ns** |       **0.505 ns** |     **0.028 ns** |  **1.00** |    **0.00** |      **-** |         **-** |          **NA** |
| Fastenshtein         | 8      |      81.50 ns |       6.599 ns |     0.362 ns |  3.02 |    0.01 | 0.0033 |      56 B |          NA |
| Quickenshtein        | 8      |      82.26 ns |       2.498 ns |     0.137 ns |  3.04 |    0.01 |      - |         - |          NA |
| F23_StringSimilarity | 8      |     169.06 ns |      14.041 ns |     0.770 ns |  6.26 |    0.03 | 0.0076 |     128 B |          NA |
|                      |        |               |                |              |       |         |        |           |             |
| **Lodestar**             | **64**     |     **312.18 ns** |       **3.376 ns** |     **0.185 ns** |  **1.00** |    **0.00** |      **-** |         **-** |          **NA** |
| Fastenshtein         | 64     |   5,452.33 ns |   3,977.575 ns |   218.024 ns | 17.47 |    0.60 | 0.0153 |     280 B |          NA |
| Quickenshtein        | 64     |   1,357.82 ns |     250.144 ns |    13.711 ns |  4.35 |    0.04 |      - |         - |          NA |
| F23_StringSimilarity | 64     |   9,206.19 ns |     917.660 ns |    50.300 ns | 29.49 |    0.14 | 0.0305 |     576 B |          NA |
|                      |        |               |                |              |       |         |        |           |             |
| **Lodestar**             | **512**    |  **15,850.32 ns** |      **60.795 ns** |     **3.332 ns** |  **1.00** |    **0.00** |      **-** |         **-** |          **NA** |
| Fastenshtein         | 512    | 417,496.75 ns |  92,031.288 ns | 5,044.545 ns | 26.34 |    0.28 |      - |    2072 B |          NA |
| Quickenshtein        | 512    |  35,209.35 ns |     528.804 ns |    28.986 ns |  2.22 |    0.00 |      - |         - |          NA |
| F23_StringSimilarity | 512    | 809,061.01 ns | 102,190.623 ns | 5,601.413 ns | 51.04 |    0.31 |      - |    4161 B |          NA |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.MetricsBenchmarks-report-github

_As of 2026-09-01, measured at commit `7f4b67f36418eeb64123c90433169a72a849b6b6`._

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.4 LTS (Noble Numbat)
AMD EPYC 9V74, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.400
  [Host]   : .NET 10.0.11 (10.0.1126.37416), X64 RyuJIT AVX2
  ShortRun : .NET 10.0.11 (10.0.1126.37416), X64 RyuJIT AVX2

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method         | Samples | Classes | Mean          | Error         | StdDev     | Gen0   | Allocated |
|--------------- |-------- |-------- |--------------:|--------------:|-----------:|-------:|----------:|
| **Matrix**         | **1000**    | **2**       |      **6.934 μs** |     **0.9532 μs** |  **0.0523 μs** | **0.0153** |     **312 B** |
| MatrixWeighted | 1000    | 2       |      7.333 μs |     0.2592 μs |  0.0142 μs | 0.0153 |     312 B |
| AccuracyScore  | 1000    | 2       |      1.030 μs |     0.0048 μs |  0.0003 μs |      - |         - |
| F1Macro        | 1000    | 2       |      7.127 μs |     0.2262 μs |  0.0124 μs | 0.0229 |     472 B |
| Report         | 1000    | 2       |      9.968 μs |     0.5120 μs |  0.0281 μs | 0.3815 |    6520 B |
| **Matrix**         | **1000**    | **10**      |      **7.251 μs** |     **0.1725 μs** |  **0.0095 μs** | **0.0687** |    **1248 B** |
| MatrixWeighted | 1000    | 10      |      7.286 μs |     1.0339 μs |  0.0567 μs | 0.0687 |    1248 B |
| AccuracyScore  | 1000    | 10      |      1.032 μs |     0.0462 μs |  0.0025 μs |      - |         - |
| F1Macro        | 1000    | 10      |      7.575 μs |     1.0632 μs |  0.0583 μs | 0.0992 |    1664 B |
| Report         | 1000    | 10      |     14.614 μs |     1.2226 μs |  0.0670 μs | 0.9155 |   15496 B |
| **Matrix**         | **100000**  | **2**       |    **817.542 μs** |     **6.9478 μs** |  **0.3808 μs** |      **-** |     **313 B** |
| MatrixWeighted | 100000  | 2       |    817.089 μs |    62.6125 μs |  3.4320 μs |      - |     313 B |
| AccuracyScore  | 100000  | 2       |    134.945 μs |    20.4468 μs |  1.1208 μs |      - |         - |
| F1Macro        | 100000  | 2       |    833.041 μs |    34.5186 μs |  1.8921 μs |      - |     473 B |
| Report         | 100000  | 2       |    841.672 μs |    81.8955 μs |  4.4890 μs |      - |    6545 B |
| **Matrix**         | **100000**  | **10**      |    **960.804 μs** |    **51.5732 μs** |  **2.8269 μs** |      **-** |    **1249 B** |
| MatrixWeighted | 100000  | 10      |    959.059 μs |    69.3945 μs |  3.8037 μs |      - |    1249 B |
| AccuracyScore  | 100000  | 10      |    239.801 μs |   146.1591 μs |  8.0115 μs |      - |         - |
| F1Macro        | 100000  | 10      |    950.043 μs |    49.6945 μs |  2.7239 μs |      - |    1665 B |
| Report         | 100000  | 10      |    984.242 μs |   186.9856 μs | 10.2493 μs |      - |   15841 B |
| **Matrix**         | **1000000** | **2**       |  **9,126.802 μs** |   **567.6778 μs** | **31.1163 μs** |      **-** |     **324 B** |
| MatrixWeighted | 1000000 | 2       |  8,416.170 μs |   417.0033 μs | 22.8574 μs |      - |     324 B |
| AccuracyScore  | 1000000 | 2       |  1,930.484 μs |     4.7760 μs |  0.2618 μs |      - |         - |
| F1Macro        | 1000000 | 2       |  8,549.807 μs |   636.4791 μs | 34.8876 μs |      - |     484 B |
| Report         | 1000000 | 2       |  8,870.297 μs |   721.8026 μs | 39.5644 μs |      - |    6572 B |
| **Matrix**         | **1000000** | **10**      | **10,086.172 μs** | **1,610.3035 μs** | **88.2662 μs** |      **-** |    **1260 B** |
| MatrixWeighted | 1000000 | 10      | 10,063.756 μs |   972.3017 μs | 53.2951 μs |      - |    1260 B |
| AccuracyScore  | 1000000 | 10      |  3,090.009 μs |   170.9190 μs |  9.3686 μs |      - |         - |
| F1Macro        | 1000000 | 10      | 10,449.608 μs |   549.2538 μs | 30.1065 μs |      - |    1676 B |
| Report         | 1000000 | 10      | 10,768.501 μs | 1,628.0931 μs | 89.2413 μs |      - |   15892 B |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.MetricsIncumbentBenchmarks-report-github

_As of 2026-09-01, measured at commit `7f4b67f36418eeb64123c90433169a72a849b6b6`._

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.4 LTS (Noble Numbat)
AMD EPYC 9V74, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.400
  [Host]   : .NET 10.0.11 (10.0.1126.37416), X64 RyuJIT AVX2
  ShortRun : .NET 10.0.11 (10.0.1126.37416), X64 RyuJIT AVX2

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method   | Samples | Request       | Mean         | Error        | StdDev      | Ratio  | RatioSD | Gen0     | Gen1     | Gen2     | Allocated  | Alloc Ratio |
|--------- |-------- |-------------- |-------------:|-------------:|------------:|-------:|--------:|---------:|---------:|---------:|-----------:|------------:|
| **Lodestar** | **100000**  | **Bundle**        |   **7,330.4 μs** |  **1,142.37 μs** |    **62.62 μs** |   **1.00** |    **0.01** |        **-** |        **-** |        **-** |     **1000 B** |        **1.00** |
| MlNet    | 100000  | Bundle        |  38,299.9 μs |  3,072.85 μs |   168.43 μs |   5.23 |    0.04 | 642.8571 | 642.8571 | 642.8571 |  5090114 B |    5,090.11 |
|          |         |               |              |              |             |        |         |          |          |          |            |             |
| **Lodestar** | **100000**  | **AccuracyAlone** |     **123.0 μs** |     **29.61 μs** |     **1.62 μs** |   **1.00** |    **0.02** |        **-** |        **-** |        **-** |          **-** |          **NA** |
| MlNet    | 100000  | AccuracyAlone |  38,545.1 μs |  1,091.71 μs |    59.84 μs | 313.32 |    3.63 | 642.8571 | 642.8571 | 642.8571 |  5090419 B |          NA |
|          |         |               |              |              |             |        |         |          |          |          |            |             |
| **Lodestar** | **1000000** | **Bundle**        | **101,865.7 μs** | **20,620.92 μs** | **1,130.30 μs** |   **1.00** |    **0.01** |        **-** |        **-** |        **-** |          **-** |          **NA** |
| MlNet    | 1000000 | Bundle        | 249,570.8 μs |  3,101.28 μs |   169.99 μs |   2.45 |    0.02 |        - |        - |        - | 23231816 B |          NA |
|          |         |               |              |              |             |        |         |          |          |          |            |             |
| **Lodestar** | **1000000** | **AccuracyAlone** |   **2,925.9 μs** |    **134.25 μs** |     **7.36 μs** |   **1.00** |    **0.00** |        **-** |        **-** |        **-** |          **-** |          **NA** |
| MlNet    | 1000000 | AccuracyAlone | 249,466.3 μs | 11,141.14 μs |   610.68 μs |  85.26 |    0.26 |        - |        - |        - | 23232104 B |          NA |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.MyersGateBenchmarks-report-github

_As of 2026-09-01, measured at commit `7f4b67f36418eeb64123c90433169a72a849b6b6`._

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.4 LTS (Noble Numbat)
AMD EPYC 9V74, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.400
  [Host]   : .NET 10.0.11 (10.0.1126.37416), X64 RyuJIT AVX2
  ShortRun : .NET 10.0.11 (10.0.1126.37416), X64 RyuJIT AVX2

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method     | Band | Mean         | Error        | StdDev     | Ratio | RatioSD | Allocated | Alloc Ratio |
|----------- |----- |-------------:|-------------:|-----------:|------:|--------:|----------:|------------:|
| **Dp**         | **4**    |     **81.99 ns** |     **2.140 ns** |   **0.117 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Kernel     | 4    |     80.06 ns |     1.875 ns |   0.103 ns |  0.98 |    0.00 |         - |          NA |
| Dp_Cjk     | 4    |     82.73 ns |     5.740 ns |   0.315 ns |  1.01 |    0.00 |         - |          NA |
| Kernel_Cjk | 4    |     81.57 ns |     3.584 ns |   0.196 ns |  0.99 |    0.00 |         - |          NA |
|            |      |              |              |            |       |         |           |             |
| **Dp**         | **6**    |    **120.99 ns** |     **1.610 ns** |   **0.088 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Kernel     | 6    |     86.59 ns |     0.894 ns |   0.049 ns |  0.72 |    0.00 |         - |          NA |
| Dp_Cjk     | 6    |    120.96 ns |     2.656 ns |   0.146 ns |  1.00 |    0.00 |         - |          NA |
| Kernel_Cjk | 6    |    145.77 ns |     9.627 ns |   0.528 ns |  1.20 |    0.00 |         - |          NA |
|            |      |              |              |            |       |         |           |             |
| **Dp**         | **8**    |    **155.43 ns** |    **22.282 ns** |   **1.221 ns** |  **1.00** |    **0.01** |         **-** |          **NA** |
| Kernel     | 8    |     99.76 ns |     5.743 ns |   0.315 ns |  0.64 |    0.00 |         - |          NA |
| Dp_Cjk     | 8    |    157.93 ns |    20.265 ns |   1.111 ns |  1.02 |    0.01 |         - |          NA |
| Kernel_Cjk | 8    |    199.15 ns |     3.297 ns |   0.181 ns |  1.28 |    0.01 |         - |          NA |
|            |      |              |              |            |       |         |           |             |
| **Dp**         | **10**   |    **208.20 ns** |    **19.586 ns** |   **1.074 ns** |  **1.00** |    **0.01** |         **-** |          **NA** |
| Kernel     | 10   |    108.87 ns |     1.642 ns |   0.090 ns |  0.52 |    0.00 |         - |          NA |
| Dp_Cjk     | 10   |    207.81 ns |    19.398 ns |   1.063 ns |  1.00 |    0.01 |         - |          NA |
| Kernel_Cjk | 10   |    188.10 ns |    11.570 ns |   0.634 ns |  0.90 |    0.00 |         - |          NA |
|            |      |              |              |            |       |         |           |             |
| **Dp**         | **12**   |    **268.60 ns** |     **4.165 ns** |   **0.228 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Kernel     | 12   |    118.87 ns |     8.596 ns |   0.471 ns |  0.44 |    0.00 |         - |          NA |
| Dp_Cjk     | 12   |    270.48 ns |    35.830 ns |   1.964 ns |  1.01 |    0.01 |         - |          NA |
| Kernel_Cjk | 12   |    179.04 ns |     3.465 ns |   0.190 ns |  0.67 |    0.00 |         - |          NA |
|            |      |              |              |            |       |         |           |             |
| **Dp**         | **16**   |    **431.59 ns** |    **15.104 ns** |   **0.828 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Kernel     | 16   |    140.69 ns |     0.812 ns |   0.045 ns |  0.33 |    0.00 |         - |          NA |
| Dp_Cjk     | 16   |    429.08 ns |    14.073 ns |   0.771 ns |  0.99 |    0.00 |         - |          NA |
| Kernel_Cjk | 16   |    200.66 ns |     1.305 ns |   0.072 ns |  0.46 |    0.00 |         - |          NA |
|            |      |              |              |            |       |         |           |             |
| **Dp**         | **24**   |    **863.19 ns** |     **5.382 ns** |   **0.295 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Kernel     | 24   |    180.07 ns |    11.670 ns |   0.640 ns |  0.21 |    0.00 |         - |          NA |
| Dp_Cjk     | 24   |    862.52 ns |    14.168 ns |   0.777 ns |  1.00 |    0.00 |         - |          NA |
| Kernel_Cjk | 24   |    245.01 ns |     2.891 ns |   0.158 ns |  0.28 |    0.00 |         - |          NA |
|            |      |              |              |            |       |         |           |             |
| **Dp**         | **32**   |  **1,497.55 ns** |   **264.318 ns** |  **14.488 ns** |  **1.00** |    **0.01** |         **-** |          **NA** |
| Kernel     | 32   |    220.81 ns |     6.089 ns |   0.334 ns |  0.15 |    0.00 |         - |          NA |
| Dp_Cjk     | 32   |  1,486.80 ns |     4.472 ns |   0.245 ns |  0.99 |    0.01 |         - |          NA |
| Kernel_Cjk | 32   |    294.94 ns |     0.020 ns |   0.001 ns |  0.20 |    0.00 |         - |          NA |
|            |      |              |              |            |       |         |           |             |
| **Dp**         | **48**   |  **3,251.91 ns** |   **101.676 ns** |   **5.573 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Kernel     | 48   |    300.57 ns |     3.453 ns |   0.189 ns |  0.09 |    0.00 |         - |          NA |
| Dp_Cjk     | 48   |  3,366.07 ns | 3,312.442 ns | 181.566 ns |  1.04 |    0.05 |         - |          NA |
| Kernel_Cjk | 48   |    391.56 ns |     9.590 ns |   0.526 ns |  0.12 |    0.00 |         - |          NA |
|            |      |              |              |            |       |         |           |             |
| **Dp**         | **64**   |  **5,655.06 ns** |    **30.630 ns** |   **1.679 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Kernel     | 64   |    383.21 ns |     9.587 ns |   0.525 ns |  0.07 |    0.00 |         - |          NA |
| Dp_Cjk     | 64   |  5,641.41 ns |   128.044 ns |   7.019 ns |  1.00 |    0.00 |         - |          NA |
| Kernel_Cjk | 64   |    490.12 ns |     2.321 ns |   0.127 ns |  0.09 |    0.00 |         - |          NA |
|            |      |              |              |            |       |         |           |             |
| **Dp**         | **96**   | **12,573.71 ns** |   **492.252 ns** |  **26.982 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Kernel     | 96   |  1,287.22 ns |    12.634 ns |   0.693 ns |  0.10 |    0.00 |         - |          NA |
| Dp_Cjk     | 96   | 12,911.03 ns |   604.571 ns |  33.139 ns |  1.03 |    0.00 |         - |          NA |
| Kernel_Cjk | 96   |  1,602.81 ns |   190.261 ns |  10.429 ns |  0.13 |    0.00 |         - |          NA |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.PersistenceBenchmarks-report-github

_As of 2026-09-01, measured at commit `7f4b67f36418eeb64123c90433169a72a849b6b6`._

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.4 LTS (Noble Numbat)
AMD EPYC 9V74, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.400
  [Host]   : .NET 10.0.11 (10.0.1126.37416), X64 RyuJIT AVX2
  ShortRun : .NET 10.0.11 (10.0.1126.37416), X64 RyuJIT AVX2

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method                 | Mean      | Error     | StdDev    | Gen0     | Gen1     | Gen2     | Allocated |
|----------------------- |----------:|----------:|----------:|---------:|---------:|---------:|----------:|
| VocabTxt               |  4.453 ms | 2.3189 ms | 0.1271 ms | 117.1875 | 109.3750 |  39.0625 |   3.62 MB |
| TokenizerJsonWordPiece | 11.227 ms | 2.7440 ms | 0.1504 ms | 187.5000 | 171.8750 |  46.8750 |   5.72 MB |
| TokenizerJsonUnigram   | 11.121 ms | 0.7341 ms | 0.0402 ms |  93.7500 |  78.1250 |  31.2500 |   4.64 MB |
| SpieceModel            |  3.932 ms | 1.1386 ms | 0.0624 ms | 109.3750 | 101.5625 |  31.2500 |   3.36 MB |
| TfidfSave              |  1.961 ms | 0.3635 ms | 0.0199 ms |  33.2031 |  27.3438 |  27.3438 |   2.09 MB |
| TfidfLoad              |  4.573 ms | 1.4481 ms | 0.0794 ms |  85.9375 |  78.1250 |  23.4375 |   2.86 MB |
| EmbeddingIndexSave     |  3.820 ms | 0.3272 ms | 0.0179 ms | 273.4375 | 273.4375 | 273.4375 |  19.87 MB |
| EmbeddingIndexLoad     |  5.014 ms | 0.5185 ms | 0.0284 ms | 203.1250 | 171.8750 | 140.6250 |  15.72 MB |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.StopWordBenchmarks-report-github

_As of 2026-09-01, measured at commit `7f4b67f36418eeb64123c90433169a72a849b6b6`._

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.4 LTS (Noble Numbat)
AMD EPYC 9V74, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.400
  [Host]   : .NET 10.0.11 (10.0.1126.37416), X64 RyuJIT AVX2
  ShortRun : .NET 10.0.11 (10.0.1126.37416), X64 RyuJIT AVX2

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method               | Documents | Mean      | Error     | StdDev    | Ratio | RatioSD | Gen0      | Gen1      | Gen2     | Allocated | Alloc Ratio |
|--------------------- |---------- |----------:|----------:|----------:|------:|--------:|----------:|----------:|---------:|----------:|------------:|
| **Count**                | **200**       |  **7.620 ms** | **0.9341 ms** | **0.0512 ms** |  **1.00** |    **0.01** |  **500.0000** |  **234.3750** |  **62.5000** |   **7.92 MB** |        **1.00** |
| CountWithStopWords   | 200       |  6.337 ms | 0.4264 ms | 0.0234 ms |  0.83 |    0.01 |  390.6250 |  187.5000 |        - |   6.34 MB |        0.80 |
| Hashing              | 200       |  7.563 ms | 1.5987 ms | 0.0876 ms |  0.99 |    0.01 |  500.0000 |  156.2500 |  62.5000 |   8.08 MB |        1.02 |
| HashingWithStopWords | 200       |  6.591 ms | 2.6924 ms | 0.1476 ms |  0.87 |    0.02 |  406.2500 |  156.2500 |        - |   6.52 MB |        0.82 |
|                      |           |           |           |           |       |         |           |           |          |           |             |
| **Count**                | **1000**      | **31.212 ms** | **0.3021 ms** | **0.0166 ms** |  **1.00** |    **0.00** | **2718.7500** | **1031.2500** | **531.2500** |  **38.64 MB** |        **1.00** |
| CountWithStopWords   | 1000      | 23.632 ms | 2.8476 ms | 0.1561 ms |  0.76 |    0.00 | 1968.7500 |  781.2500 | 250.0000 |  30.99 MB |        0.80 |
| Hashing              | 1000      | 29.411 ms | 1.8551 ms | 0.1017 ms |  0.94 |    0.00 | 2562.5000 |  750.0000 | 593.7500 |  39.55 MB |        1.02 |
| HashingWithStopWords | 1000      | 24.854 ms | 0.9739 ms | 0.0534 ms |  0.80 |    0.00 | 2031.2500 |  625.0000 | 250.0000 |  31.83 MB |        0.82 |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.TokenizerIncumbentBenchmarks-report-github

_As of 2026-09-01, measured at commit `7f4b67f36418eeb64123c90433169a72a849b6b6`._

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.4 LTS (Noble Numbat)
AMD EPYC 9V74, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.400
  [Host]   : .NET 10.0.11 (10.0.1126.37416), X64 RyuJIT AVX2
  ShortRun : .NET 10.0.11 (10.0.1126.37416), X64 RyuJIT AVX2

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method       | Model         | Mean      | Error     | StdDev   | Ratio | Gen0      | Gen1     | Allocated | Alloc Ratio |
|------------- |-------------- |----------:|----------:|---------:|------:|----------:|---------:|----------:|------------:|
| **Lodestar**     | **WordPiece**     |  **64.69 ms** | **13.010 ms** | **0.713 ms** |  **1.00** | **4250.0000** | **125.0000** |  **68.25 MB** |        **1.00** |
| MlTokenizers | WordPiece     |  53.43 ms |  1.985 ms | 0.109 ms |  0.83 |  200.0000 |        - |   3.55 MB |        0.05 |
|              |               |           |           |          |       |           |          |           |             |
| **Lodestar**     | **SentencePiece** | **353.36 ms** |  **9.531 ms** | **0.522 ms** |  **1.00** | **1000.0000** |        **-** |  **30.33 MB** |        **1.00** |
| MlTokenizers | SentencePiece |  52.97 ms |  1.642 ms | 0.090 ms |  0.15 |  100.0000 |        - |   3.09 MB |        0.10 |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.VectorMathBenchmarks-report-github

_As of 2026-09-01, measured at commit `7f4b67f36418eeb64123c90433169a72a849b6b6`._

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.4 LTS (Noble Numbat)
AMD EPYC 9V74, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.400
  [Host]   : .NET 10.0.11 (10.0.1126.37416), X64 RyuJIT AVX2
  ShortRun : .NET 10.0.11 (10.0.1126.37416), X64 RyuJIT AVX2

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method | Dim  | Mean      | Error    | StdDev   | Ratio | Allocated | Alloc Ratio |
|------- |----- |----------:|---------:|---------:|------:|----------:|------------:|
| **Dot**    | **384**  |  **51.04 ns** | **0.438 ns** | **0.024 ns** |  **1.00** |         **-** |          **NA** |
| L2Norm | 384  |  48.63 ns | 0.722 ns | 0.040 ns |  0.95 |         - |          NA |
|        |      |           |          |          |       |           |             |
| **Dot**    | **768**  |  **98.48 ns** | **2.829 ns** | **0.155 ns** |  **1.00** |         **-** |          **NA** |
| L2Norm | 768  |  90.70 ns | 0.731 ns | 0.040 ns |  0.92 |         - |          NA |
|        |      |           |          |          |       |           |             |
| **Dot**    | **1024** | **132.61 ns** | **1.438 ns** | **0.079 ns** |  **1.00** |         **-** |          **NA** |
| L2Norm | 1024 | 125.19 ns | 2.325 ns | 0.127 ns |  0.94 |         - |          NA |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.VectorizerBenchmarks-report-github

_As of 2026-09-01, measured at commit `7f4b67f36418eeb64123c90433169a72a849b6b6`._

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.4 LTS (Noble Numbat)
AMD EPYC 9V74, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.400
  [Host]   : .NET 10.0.11 (10.0.1126.37416), X64 RyuJIT AVX2
  ShortRun : .NET 10.0.11 (10.0.1126.37416), X64 RyuJIT AVX2

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method       | Documents | Mean      | Error     | StdDev    | Ratio | RatioSD | Gen0     | Gen1     | Gen2     | Allocated | Alloc Ratio |
|------------- |---------- |----------:|----------:|----------:|------:|--------:|---------:|---------:|---------:|----------:|------------:|
| **Count**        | **200**       |  **2.978 ms** | **1.6083 ms** | **0.0882 ms** |  **1.00** |    **0.04** |  **93.7500** |  **39.0625** |        **-** |    **1.6 MB** |        **1.00** |
| Tfidf        | 200       |  3.208 ms | 6.3684 ms | 0.3491 ms |  1.08 |    0.11 | 101.5625 |  39.0625 |        - |   1.63 MB |        1.02 |
| CountBigrams | 200       |  3.892 ms | 0.2672 ms | 0.0146 ms |  1.31 |    0.03 | 171.8750 | 109.3750 |        - |   2.78 MB |        1.74 |
| Hashing      | 200       |  3.058 ms | 1.7888 ms | 0.0980 ms |  1.03 |    0.04 |  93.7500 |  23.4375 |        - |    1.6 MB |        1.00 |
|              |           |           |           |           |       |         |          |          |          |           |             |
| **Count**        | **1000**      |  **7.268 ms** | **1.0973 ms** | **0.0601 ms** |  **1.00** |    **0.01** | **484.3750** | **343.7500** |  **62.5000** |   **7.83 MB** |        **1.00** |
| Tfidf        | 1000      |  7.396 ms | 1.1866 ms | 0.0650 ms |  1.02 |    0.01 | 484.3750 | 312.5000 |  93.7500 |   7.97 MB |        1.02 |
| CountBigrams | 1000      | 11.817 ms | 1.8015 ms | 0.0987 ms |  1.63 |    0.02 | 906.2500 | 375.0000 | 265.6250 |  13.42 MB |        1.71 |
| Hashing      | 1000      |  7.213 ms | 0.9683 ms | 0.0531 ms |  0.99 |    0.01 | 492.1875 | 156.2500 |  70.3125 |   7.85 MB |        1.00 |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.VectorizerIncumbentBenchmarks-report-github

_As of 2026-09-01, measured at commit `7f4b67f36418eeb64123c90433169a72a849b6b6`._

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.4 LTS (Noble Numbat)
AMD EPYC 9V74, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.400
  [Host]   : .NET 10.0.11 (10.0.1126.37416), X64 RyuJIT AVX2
  ShortRun : .NET 10.0.11 (10.0.1126.37416), X64 RyuJIT AVX2

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method   | Documents | Mean       | Error     | StdDev    | Ratio | RatioSD | Gen0       | Gen1       | Gen2       | Allocated | Alloc Ratio |
|--------- |---------- |-----------:|----------:|----------:|------:|--------:|-----------:|-----------:|-----------:|----------:|------------:|
| **Lodestar** | **200**       |   **7.492 ms** |  **1.103 ms** | **0.0604 ms** |  **1.00** |    **0.01** |   **296.8750** |   **218.7500** |   **140.6250** |   **5.13 MB** |        **1.00** |
| MlNet    | 200       |  51.628 ms | 39.518 ms | 2.1661 ms |  6.89 |    0.25 |  7500.0000 |  7500.0000 |  7500.0000 |  28.27 MB |        5.52 |
|          |           |            |           |           |       |         |            |            |            |           |             |
| **Lodestar** | **1000**      |  **31.002 ms** |  **1.705 ms** | **0.0934 ms** |  **1.00** |    **0.00** |  **2687.5000** |  **2468.7500** |  **1500.0000** |  **24.92 MB** |        **1.00** |
| MlNet    | 1000      | 451.994 ms | 48.661 ms | 2.6673 ms | 14.58 |    0.08 | 79000.0000 | 79000.0000 | 79000.0000 | 324.26 MB |       13.01 |

<!-- markdownlint-enable MD060 -->

### compare-indel

_As of 2026-09-01, measured at commit `7f4b67f36418eeb64123c90433169a72a849b6b6`._

```text
Python: rapidfuzz 3.14.5 (py 3.12.14)
C#:     Lodestar.Text on .NET 10.0.11 (mode Utf16Unit)
```

<!-- markdownlint-disable MD060 -->

| alphabet | length | Python ns/pair | C# ns/pair | speedup (py/C#) |
|---|---:|---:|---:|:---|
| latin | 8 | 109.0 | 24.1 | 4.52x C# faster |
| latin | 32 | 158.8 | 68.0 | 2.33x C# faster |
| latin | 128 | 479.8 | 857.4 | 1.79x Py faster |
| latin | 512 | 4846.1 | 8431.2 | 1.74x Py faster |
| cjk | 8 | 126.9 | 24.0 | 5.28x C# faster |
| cjk | 32 | 233.4 | 144.4 | 1.62x C# faster |
| cjk | 128 | 2046.7 | 1722.3 | 1.19x C# faster |
| cjk | 512 | 16666.6 | 12096.9 | 1.38x C# faster |

Note: Indel is len(a)+len(b)-2*LCS on both sides, so this compares the subsequence kernels. Lodestar's is Hyyro's bit-parallel LLCS above a pattern of 8 and a rolling-row dynamic program below it (#273).

<!-- markdownlint-enable MD060 -->

### compare-levenshtein

_As of 2026-09-01, measured at commit `7f4b67f36418eeb64123c90433169a72a849b6b6`._

```text
Python: rapidfuzz 3.14.5 (py 3.12.14)
C#:     Lodestar.Text on .NET 10.0.11 (mode Utf16Unit)
```

<!-- markdownlint-disable MD060 -->

| alphabet | length | Python ns/pair | C# ns/pair | speedup (py/C#) |
|---|---:|---:|---:|:---|
| latin | 8 | 142.5 | 18.3 | 7.78x C# faster |
| latin | 32 | 257.5 | 126.2 | 2.04x C# faster |
| latin | 128 | 1844.7 | 1598.7 | 1.15x C# faster |
| latin | 512 | 15706.8 | 16898.2 | 1.08x Py faster |
| cjk | 8 | 144.4 | 18.2 | 7.96x C# faster |
| cjk | 32 | 295.4 | 189.4 | 1.56x C# faster |
| cjk | 128 | 3024.7 | 2771.7 | 1.09x C# faster |
| cjk | 512 | 26213.9 | 20512.1 | 1.28x C# faster |

Note: Python times the realistic per-call loop; rapidfuzz's C core uses the bit-parallel Myers algorithm, so it scales better on long strings.

<!-- markdownlint-enable MD060 -->

### compare-metrics

_As of 2026-09-01, measured at commit `7f4b67f36418eeb64123c90433169a72a849b6b6`._

```text
Python: {'scikit-learn': '1.9.0', 'numpy': '2.5.1'} (py 3.12.14)
C#:     Lodestar on .NET 10.0.11
```

<!-- markdownlint-disable MD060 -->

| operation | C# ms | Py ms | wall | C# cpu | Py cpu | cpu |
|:---|---:|---:|---:|---:|---:|---:|
| confusion_matrix_n1000_k2 | 0.009 | 0.778 | 87.44x | 0.009 | 0.778 | 87.44x |
| accuracy_n1000_k2 | 0.001 | 0.405 | 385.86x | 0.001 | 0.405 | 385.87x |
| precision_recall_f1_macro_n1000_k2 | 0.007 | 1.413 | 192.89x | 0.007 | 1.413 | 192.89x |
| classification_report_n1000_k2 | 0.010 | 5.339 | 531.60x | 0.010 | 5.338 | 531.57x |
| roc_auc_binary_n1000_k2 | 0.016 | 1.560 | 96.54x | 0.016 | 1.559 | 96.53x |
| balanced_accuracy_n1000_k2 | 0.007 | 0.836 | 116.63x | 0.007 | 0.836 | 116.64x |
| matthews_n1000_k2 | 0.007 | 1.569 | 219.01x | 0.007 | 1.569 | 219.02x |
| cohen_kappa_n1000_k2 | 0.007 | 0.880 | 122.60x | 0.007 | 0.880 | 122.59x |
| mse_n1000_k2 | 0.003 | 0.220 | 80.83x | 0.003 | 0.220 | 80.83x |
| mae_n1000_k2 | 0.003 | 0.220 | 80.77x | 0.003 | 0.220 | 80.77x |
| median_ae_n1000_k2 | 0.006 | 0.235 | 38.08x | 0.006 | 0.235 | 38.08x |
| r2_n1000_k2 | 0.003 | 0.279 | 102.28x | 0.003 | 0.279 | 102.29x |
| confusion_matrix_n1000_k10 | 0.009 | 0.779 | 84.72x | 0.009 | 0.779 | 84.72x |
| accuracy_n1000_k10 | 0.001 | 0.412 | 393.45x | 0.001 | 0.412 | 393.46x |
| precision_recall_f1_macro_n1000_k10 | 0.008 | 1.454 | 182.43x | 0.008 | 1.454 | 182.43x |
| classification_report_n1000_k10 | 0.015 | 5.633 | 382.15x | 0.015 | 5.632 | 382.13x |
| roc_auc_ovr_macro_n1000_k10 | 0.503 | 8.224 | 16.34x | 0.503 | 8.223 | 16.34x |
| balanced_accuracy_n1000_k10 | 0.008 | 0.844 | 106.01x | 0.008 | 0.844 | 106.02x |
| matthews_n1000_k10 | 0.008 | 1.620 | 204.30x | 0.008 | 1.620 | 204.32x |
| cohen_kappa_n1000_k10 | 0.008 | 0.890 | 106.70x | 0.008 | 0.890 | 106.69x |
| mse_n1000_k10 | 0.003 | 0.218 | 80.09x | 0.003 | 0.218 | 80.09x |
| mae_n1000_k10 | 0.003 | 0.216 | 79.38x | 0.003 | 0.216 | 79.39x |
| median_ae_n1000_k10 | 0.006 | 0.234 | 38.20x | 0.006 | 0.234 | 38.20x |
| r2_n1000_k10 | 0.003 | 0.271 | 99.32x | 0.003 | 0.271 | 99.32x |
| confusion_matrix_n100000_k2 | 1.007 | 10.981 | 10.90x | 1.007 | 10.980 | 10.90x |
| accuracy_n100000_k2 | 0.106 | 3.791 | 35.84x | 0.106 | 3.790 | 35.83x |
| precision_recall_f1_macro_n100000_k2 | 0.854 | 12.560 | 14.70x | 0.854 | 12.559 | 14.70x |
| classification_report_n100000_k2 | 0.821 | 26.864 | 32.73x | 0.821 | 26.861 | 32.73x |
| roc_auc_binary_n100000_k2 | 2.940 | 28.419 | 9.67x | 2.940 | 28.416 | 9.67x |
| balanced_accuracy_n100000_k2 | 0.799 | 11.027 | 13.80x | 0.799 | 11.026 | 13.80x |
| matthews_n100000_k2 | 0.814 | 22.100 | 27.15x | 0.814 | 22.099 | 27.15x |
| cohen_kappa_n100000_k2 | 0.799 | 11.061 | 13.84x | 0.799 | 11.061 | 13.84x |
| mse_n100000_k2 | 0.268 | 0.377 | 1.40x | 0.268 | 0.377 | 1.40x |
| mae_n100000_k2 | 0.269 | 0.376 | 1.40x | 0.269 | 0.376 | 1.40x |
| median_ae_n100000_k2 | 0.678 | 1.889 | 2.79x | 0.694 | 1.889 | 2.72x |
| r2_n100000_k2 | 0.260 | 0.595 | 2.29x | 0.260 | 0.595 | 2.29x |
| confusion_matrix_n100000_k10 | 0.958 | 10.939 | 11.41x | 0.958 | 10.935 | 11.41x |
| accuracy_n100000_k10 | 0.106 | 3.791 | 35.82x | 0.106 | 3.790 | 35.82x |
| precision_recall_f1_macro_n100000_k10 | 0.991 | 13.295 | 13.41x | 0.991 | 13.293 | 13.41x |
| classification_report_n100000_k10 | 1.010 | 29.766 | 29.48x | 1.010 | 29.759 | 29.47x |
| roc_auc_ovr_macro_n100000_k10 | 31.382 | 233.517 | 7.44x | 31.376 | 233.480 | 7.44x |
| balanced_accuracy_n100000_k10 | 1.000 | 11.029 | 11.03x | 1.000 | 11.028 | 11.03x |
| matthews_n100000_k10 | 0.989 | 22.894 | 23.15x | 0.989 | 22.893 | 23.15x |
| cohen_kappa_n100000_k10 | 0.997 | 11.087 | 11.12x | 0.996 | 11.086 | 11.13x |
| mse_n100000_k10 | 0.268 | 0.371 | 1.39x | 0.268 | 0.371 | 1.39x |
| mae_n100000_k10 | 0.268 | 0.370 | 1.38x | 0.268 | 0.370 | 1.38x |
| median_ae_n100000_k10 | 0.675 | 1.884 | 2.79x | 0.714 | 1.884 | 2.64x |
| r2_n100000_k10 | 0.260 | 0.582 | 2.24x | 0.260 | 0.582 | 2.24x |
| confusion_matrix_n1000000_k2 | 8.608 | 102.916 | 11.96x | 8.608 | 102.889 | 11.95x |
| accuracy_n1000000_k2 | 2.138 | 34.526 | 16.15x | 2.138 | 34.521 | 16.15x |
| precision_recall_f1_macro_n1000000_k2 | 8.765 | 112.992 | 12.89x | 8.764 | 112.979 | 12.89x |
| classification_report_n1000000_k2 | 8.754 | 220.240 | 25.16x | 8.753 | 220.220 | 25.16x |
| roc_auc_binary_n1000000_k2 | 45.127 | 313.262 | 6.94x | 45.122 | 313.252 | 6.94x |
| balanced_accuracy_n1000000_k2 | 8.756 | 103.524 | 11.82x | 8.755 | 103.496 | 11.82x |
| matthews_n1000000_k2 | 8.762 | 208.744 | 23.82x | 8.762 | 208.720 | 23.82x |
| cohen_kappa_n1000000_k2 | 8.600 | 103.617 | 12.05x | 8.600 | 103.606 | 12.05x |
| mse_n1000000_k2 | 2.674 | 1.913 | 0.72x | 2.674 | 1.912 | 0.72x |
| mae_n1000000_k2 | 2.686 | 1.902 | 0.71x | 2.686 | 1.902 | 0.71x |
| median_ae_n1000000_k2 | 6.254 | 15.518 | 2.48x | 6.296 | 15.516 | 2.46x |
| r2_n1000000_k2 | 2.606 | 3.479 | 1.33x | 2.606 | 3.479 | 1.33x |
| confusion_matrix_n1000000_k10 | 10.029 | 102.518 | 10.22x | 10.028 | 102.511 | 10.22x |
| accuracy_n1000000_k10 | 3.147 | 34.311 | 10.90x | 3.146 | 34.299 | 10.90x |
| precision_recall_f1_macro_n1000000_k10 | 10.307 | 119.433 | 11.59x | 10.305 | 119.424 | 11.59x |
| classification_report_n1000000_k10 | 10.351 | 246.734 | 23.84x | 10.351 | 246.707 | 23.83x |
| balanced_accuracy_n1000000_k10 | 10.358 | 102.833 | 9.93x | 10.357 | 102.824 | 9.93x |
| matthews_n1000000_k10 | 10.274 | 215.155 | 20.94x | 10.274 | 215.144 | 20.94x |
| cohen_kappa_n1000000_k10 | 10.005 | 102.896 | 10.28x | 10.005 | 102.891 | 10.28x |
| mse_n1000000_k10 | 2.664 | 1.975 | 0.74x | 2.664 | 1.974 | 0.74x |
| mae_n1000000_k10 | 2.662 | 1.960 | 0.74x | 2.662 | 1.960 | 0.74x |
| median_ae_n1000000_k10 | 6.535 | 15.667 | 2.40x | 6.661 | 15.666 | 2.35x |
| r2_n1000000_k10 | 2.779 | 3.796 | 1.37x | 2.779 | 3.795 | 1.37x |

ratio > 1 means Lodestar is faster. cpu is the merge gate for this branch
(docs/guides/performance.md): every operation, every size, must be >= 1x.

BELOW GATE on processor time:
  mse_n1000000_k2                  0.72x
  mae_n1000000_k2                  0.71x
  mse_n1000000_k10                 0.74x
  mae_n1000000_k10                 0.74x

<!-- markdownlint-enable MD060 -->

### compare-persistence

_As of 2026-09-01, measured at commit `7f4b67f36418eeb64123c90433169a72a849b6b6`._

```text
Python: {'tokenizers': '0.23.1', 'sentencepiece': '0.2.2', 'scikit-learn': '1.9.0', 'numpy': '2.5.1'} (py 3.12.14)
C#:     Lodestar on .NET 10.0.11
```

<!-- markdownlint-disable MD060 -->

| operation | C# ms | Py ms | wall | C# cpu | Py cpu | cpu | C# bytes | Py bytes |
|:---|---:|---:|---:|---:|---:|---:|---:|---:|
| vocab_txt | 4.736 | 9.996 | 2.11x | 5.072 | 9.995 | 1.97x | 228,891 | 228,891 |
| tokenizer_json_wordpiece | 12.861 | 17.012 | 1.32x | 13.291 | 17.012 | 1.28x | 706,526 | 706,526 |
| tokenizer_json_unigram | 11.942 | 40.010 | 3.35x | 12.289 | 40.009 | 3.26x | 1,990,038 | 1,990,038 |
| spiece_model | 4.979 | 30.391 | 6.10x | 5.194 | 30.389 | 5.85x | 533,084 | 533,084 |
| tfidf_save | 1.627 | 2.417 | 1.49x | 1.661 | 2.417 | 1.46x | 581,787 | 591,922 |
| tfidf_load | 4.975 | 4.229 | 0.85x | 5.178 | 4.229 | 0.82x | 581,787 | 591,922 |
| embedding_index_save | 3.910 | 1.339 | 0.34x | 4.118 | 1.339 | 0.33x | 20,589,007 | 15,360,128 |
| embedding_index_save_file | 49.192 | 37.199 | 0.76x | 10.449 | 4.485 | 0.43x | 20,589,007 | 15,360,128 |
| embedding_index_load | 4.774 | 1.550 | 0.32x | 5.282 | 1.549 | 0.29x | 20,589,007 | 15,360,128 |
| embedding_index_load_file | 6.833 | 0.970 | 0.14x | 7.213 | 0.970 | 0.13x | 20,589,007 | 15,360,128 |
| embedding_index_load_memory | 3.533 | 1.584 | 0.45x | 3.793 | 1.584 | 0.42x | 20,589,007 | 15,360,128 |
| embedding_index_ingest_npy | 1.268 | 1.565 | 1.23x | 1.557 | 1.565 | 1.00x | 15,360,128 | 15,360,128 |
| embedding_index_view_floor | 0.000 | 0.001 | 75.39x | 0.000 | 0.001 | 75.39x | 20,589,007 | 15,360,128 |
| embedding_index_save_gzip | 453.205 | 638.902 | 1.41x | 453.269 | 638.856 | 1.41x | 15,250,490 | 14,022,374 |
| embedding_index_load_gzip | 82.676 | 72.810 | 0.88x | 84.456 | 72.804 | 0.86x | 15,250,490 | 14,022,374 |

ratio > 1 means Lodestar is faster. cpu is the honest one: elapsed time
hides work .NET does on background GC threads; CPython is single-threaded.
bytes is what the row wrote or read; a results file from before #378
carries none, and the two columns then disappear rather than read zero.

<!-- markdownlint-enable MD060 -->
