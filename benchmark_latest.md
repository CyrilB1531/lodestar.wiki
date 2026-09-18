# Latest known benchmark result, per method

> **Generated. Do not edit.** Produced by `.github/workflows/bench-nightly.yml` from the
> wiki's own history, alongside [nightly_run](nightly_run).

**Not a comparison across methods.** Each section below is the last night that method was
actually re-run -- whichever night touched the source near it, not necessarily last night,
and not the same night as its neighbours here. Every run measures on a GitHub hosted
runner whose hardware differs night to night, so a number here says "this is the last
known reading", never "faster than the section above it".

## Per method

### Lodestar.Stats.Benchmarks.DistributionTailBenchmarks-report-github

_As of 2026-09-18, measured at commit `a891e078a2dc2531149eba169d905639dfedd3af`._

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

| Method                     | Mean      | Error      | StdDev    | Ratio | RatioSD | Allocated | Alloc Ratio |
|--------------------------- |----------:|-----------:|----------:|------:|--------:|----------:|------------:|
| ChiSquaredSfOneDf          | 23.589 ns |  0.1918 ns | 0.0105 ns |  1.00 |    0.00 |         - |          NA |
| ChiSquaredSfFourDf         |  9.427 ns |  0.0644 ns | 0.0035 ns |  0.40 |    0.00 |         - |          NA |
| ChiSquaredSfThreeDfFarTail | 28.050 ns |  1.0756 ns | 0.0590 ns |  1.19 |    0.00 |         - |          NA |
| ChiSquaredSfHundredDf      | 59.668 ns |  0.6424 ns | 0.0352 ns |  2.53 |    0.00 |         - |          NA |
| ChiSquaredSfFractionalDf   | 94.525 ns | 14.7553 ns | 0.8088 ns |  4.01 |    0.03 |         - |          NA |
| NormalQuantile             | 90.758 ns |  0.1317 ns | 0.0072 ns |  3.85 |    0.00 |         - |          NA |

<!-- markdownlint-enable MD060 -->

### Lodestar.Stats.Benchmarks.GlsBenchmarks-report-github

_As of 2026-09-18, measured at commit `a891e078a2dc2531149eba169d905639dfedd3af`._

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

| Method       | SampleSize | Mean          | Error         | StdDev       | Ratio | RatioSD | Gen0     | Gen1     | Gen2     | Allocated  | Alloc Ratio |
|------------- |----------- |--------------:|--------------:|-------------:|------:|--------:|---------:|---------:|---------:|-----------:|------------:|
| **Lodestar_Gls** | **50**         |      **23.43 μs** |      **1.018 μs** |     **0.056 μs** |  **1.00** |    **0.00** |   **1.6479** |   **0.0916** |        **-** |   **27.04 KB** |        **1.00** |
| MathNet_Gls  | 50         |      46.77 μs |     10.242 μs |     0.561 μs |  2.00 |    0.02 |   2.0142 |   0.1221 |        - |   33.28 KB |        1.23 |
|              |            |               |               |              |       |         |          |          |          |            |             |
| **Lodestar_Gls** | **200**        |     **490.46 μs** |     **73.623 μs** |     **4.036 μs** |  **1.00** |    **0.01** |  **99.6094** |  **99.6094** |  **99.6094** |  **336.51 KB** |        **1.00** |
| MathNet_Gls  | 200        |   1,430.01 μs |    191.813 μs |    10.514 μs |  2.92 |    0.03 |  99.6094 |  99.6094 |  99.6094 |  370.28 KB |        1.10 |
|              |            |               |               |              |       |         |          |          |          |            |             |
| **Lodestar_Gls** | **500**        |   **4,662.04 μs** |    **478.215 μs** |    **26.213 μs** |  **1.00** |    **0.01** | **320.3125** | **320.3125** | **320.3125** | **2010.15 KB** |        **1.00** |
| MathNet_Gls  | 500        |  17,614.83 μs |  3,003.655 μs |   164.640 μs |  3.78 |    0.04 | 281.2500 | 281.2500 | 281.2500 | 2229.28 KB |        1.11 |
|              |            |               |               |              |       |         |          |          |          |            |             |
| **Lodestar_Gls** | **1000**       |  **39,279.21 μs** |  **3,035.624 μs** |   **166.393 μs** |  **1.00** |    **0.01** | **153.8462** | **153.8462** | **153.8462** | **7924.13 KB** |        **1.00** |
| MathNet_Gls  | 1000       | 118,592.97 μs | 75,289.780 μs | 4,126.887 μs |  3.02 |    0.09 |        - |        - |        - | 8856.15 KB |        1.12 |

<!-- markdownlint-enable MD060 -->

### Lodestar.Stats.Benchmarks.KsAutoBenchmarks-report-github

_As of 2026-09-18, measured at commit `a891e078a2dc2531149eba169d905639dfedd3af`._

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

| Method            | SampleSize | Mean        | Error     | StdDev   | Ratio | Gen0   | Allocated | Alloc Ratio |
|------------------ |----------- |------------:|----------:|---------:|------:|-------:|----------:|------------:|
| **Before_Asymptotic** | **1000**       |    **25.03 μs** |  **1.159 μs** | **0.064 μs** |  **1.00** | **0.9460** |  **15.73 KB** |        **1.00** |
| After_Auto        | 1000       |    28.35 μs |  5.377 μs | 0.295 μs |  1.13 | 0.9460 |  15.67 KB |        1.00 |
|                   |            |             |           |          |       |        |           |             |
| **Before_Asymptotic** | **10000**      | **1,682.55 μs** | **62.668 μs** | **3.435 μs** |  **1.00** | **7.8125** |  **156.3 KB** |        **1.00** |
| After_Auto        | 10000      | 1,273.83 μs | 41.181 μs | 2.257 μs |  0.76 | 7.8125 |  156.3 KB |        1.00 |

<!-- markdownlint-enable MD060 -->

### Lodestar.Stats.Benchmarks.MetaNumericsStatsBenchmarks-report-github

_As of 2026-09-18, measured at commit `a891e078a2dc2531149eba169d905639dfedd3af`._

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

| Method                         | SampleSize | Mean            | Error          | StdDev        | Ratio  | RatioSD | Gen0   | Allocated | Alloc Ratio |
|------------------------------- |----------- |----------------:|---------------:|--------------:|-------:|--------:|-------:|----------:|------------:|
| **Lodestar_StudentT**              | **100**        |       **664.98 ns** |     **112.501 ns** |      **6.167 ns** |   **1.00** |    **0.01** |      **-** |         **-** |          **NA** |
| MetaNumerics_StudentT          | 100        |     1,924.28 ns |     180.462 ns |      9.892 ns |   2.89 |    0.03 | 0.0038 |     104 B |          NA |
| Lodestar_MannWhitney           | 100        |     2,013.16 ns |     521.479 ns |     28.584 ns |   3.03 |    0.04 |      - |         - |          NA |
| MetaNumerics_MannWhitney       | 100        |     3,008.45 ns |     172.558 ns |      9.458 ns |   4.52 |    0.04 | 0.0687 |    1176 B |          NA |
| Lodestar_KruskalWallis         | 100        |     5,565.45 ns |   2,200.825 ns |    120.635 ns |   8.37 |    0.17 |      - |      32 B |          NA |
| MetaNumerics_KruskalWallis     | 100        |     7,312.55 ns |     521.022 ns |     28.559 ns |  11.00 |    0.10 | 0.1068 |    1896 B |          NA |
| Lodestar_KolmogorovSmirnov     | 100        |     2,035.43 ns |   1,077.108 ns |     59.040 ns |   3.06 |    0.08 | 0.0954 |    1648 B |          NA |
| MetaNumerics_KolmogorovSmirnov | 100        |     3,075.45 ns |     714.947 ns |     39.189 ns |   4.63 |    0.06 | 0.0687 |    1168 B |          NA |
| Lodestar_OneWayAnova           | 100        |       793.93 ns |      58.173 ns |      3.189 ns |   1.19 |    0.01 | 0.0019 |      32 B |          NA |
| MetaNumerics_OneWayAnova       | 100        |     2,735.63 ns |      97.763 ns |      5.359 ns |   4.11 |    0.03 | 0.0420 |     744 B |          NA |
| Lodestar_Wilcoxon              | 100        |       820.85 ns |       1.743 ns |      0.096 ns |   1.23 |    0.01 | 0.0486 |     824 B |          NA |
| MetaNumerics_Wilcoxon          | 100        |       811.39 ns |      18.960 ns |      1.039 ns |   1.22 |    0.01 | 0.0582 |     976 B |          NA |
| Lodestar_FisherExact           | 100        |       341.12 ns |      14.264 ns |      0.782 ns |   0.51 |    0.00 |      - |         - |          NA |
| MetaNumerics_FisherExact       | 100        |     1,189.01 ns |     104.577 ns |      5.732 ns |   1.79 |    0.02 | 0.0553 |     944 B |          NA |
| Lodestar_ChiSquare             | 100        |        87.43 ns |       5.989 ns |      0.328 ns |   0.13 |    0.00 | 0.0100 |     168 B |          NA |
| MetaNumerics_ChiSquare         | 100        |       539.07 ns |      61.067 ns |      3.347 ns |   0.81 |    0.01 | 0.0572 |     968 B |          NA |
|                                |            |                 |                |               |        |         |        |           |             |
| **Lodestar_StudentT**              | **10000**      |    **32,865.50 ns** |     **112.851 ns** |      **6.186 ns** |  **1.000** |    **0.00** |      **-** |         **-** |          **NA** |
| MetaNumerics_StudentT          | 10000      |   158,360.84 ns |   2,665.406 ns |    146.100 ns |  4.818 |    0.00 |      - |     104 B |          NA |
| Lodestar_MannWhitney           | 10000      |   344,376.72 ns |  47,148.514 ns |  2,584.369 ns | 10.478 |    0.07 |      - |         - |          NA |
| MetaNumerics_MannWhitney       | 10000      | 1,849,465.63 ns | 232,095.204 ns | 12,721.921 ns | 56.274 |    0.34 | 3.9063 |   80379 B |          NA |
| Lodestar_KruskalWallis         | 10000      |   918,470.71 ns |  26,619.805 ns |  1,459.121 ns | 27.946 |    0.04 |      - |      33 B |          NA |
| MetaNumerics_KruskalWallis     | 10000      | 3,159,162.89 ns | 106,453.684 ns |  5,835.086 ns | 96.124 |    0.15 | 3.9063 |  120702 B |          NA |
| Lodestar_KolmogorovSmirnov     | 10000      | 1,287,152.76 ns |  82,128.019 ns |  4,501.714 ns | 39.164 |    0.12 | 7.8125 |  160051 B |          NA |
| MetaNumerics_KolmogorovSmirnov | 10000      | 1,893,530.97 ns | 133,192.908 ns |  7,300.753 ns | 57.615 |    0.19 | 3.9063 |   80371 B |          NA |
| Lodestar_OneWayAnova           | 10000      |    74,143.61 ns |  11,343.829 ns |    621.794 ns |  2.256 |    0.02 |      - |      32 B |          NA |
| MetaNumerics_OneWayAnova       | 10000      |   238,077.11 ns |   6,929.102 ns |    379.807 ns |  7.244 |    0.01 |      - |     744 B |          NA |
| Lodestar_Wilcoxon              | 10000      |   140,394.85 ns |   6,527.072 ns |    357.771 ns |  4.272 |    0.01 | 4.6387 |   80056 B |          NA |
| MetaNumerics_Wilcoxon          | 10000      |   159,834.55 ns |  11,049.649 ns |    605.669 ns |  4.863 |    0.02 | 4.6387 |   80176 B |          NA |
| Lodestar_FisherExact           | 10000      |       338.18 ns |       3.750 ns |      0.206 ns |  0.010 |    0.00 |      - |         - |          NA |
| MetaNumerics_FisherExact       | 10000      |     1,185.53 ns |      11.663 ns |      0.639 ns |  0.036 |    0.00 | 0.0553 |     944 B |          NA |
| Lodestar_ChiSquare             | 10000      |        87.29 ns |       6.680 ns |      0.366 ns |  0.003 |    0.00 | 0.0100 |     168 B |          NA |
| MetaNumerics_ChiSquare         | 10000      |       534.63 ns |      22.862 ns |      1.253 ns |  0.016 |    0.00 | 0.0572 |     968 B |          NA |

<!-- markdownlint-enable MD060 -->

### Lodestar.Stats.Benchmarks.OlsBenchmarks-report-github

_As of 2026-09-18, measured at commit `a891e078a2dc2531149eba169d905639dfedd3af`._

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

| Method       | SampleSize | Mean         | Error      | StdDev     | Ratio | RatioSD | Gen0     | Gen1     | Gen2     | Allocated  | Alloc Ratio |
|------------- |----------- |-------------:|-----------:|-----------:|------:|--------:|---------:|---------:|---------:|-----------:|------------:|
| **Lodestar_Ols** | **100**        |     **5.515 μs** |   **1.494 μs** |  **0.0819 μs** |  **1.00** |    **0.02** |   **0.1526** |        **-** |        **-** |    **2.59 KB** |        **1.00** |
| Accord_Ols   | 100        |   192.608 μs |   9.094 μs |  0.4985 μs | 34.93 |    0.45 |   2.4414 |        - |        - |      43 KB |       16.63 |
| MathNet_Ols  | 100        |    24.341 μs |   2.625 μs |  0.1439 μs |  4.41 |    0.06 |   2.1667 |   0.0610 |        - |   35.61 KB |       13.77 |
|              |            |              |            |            |       |         |          |          |          |            |             |
| **Lodestar_Ols** | **10000**      |   **358.656 μs** |   **8.164 μs** |  **0.4475 μs** |  **1.00** |    **0.00** |   **4.3945** |   **0.9766** |        **-** |   **79.93 KB** |        **1.00** |
| Accord_Ols   | 10000      | 3,597.377 μs | 184.665 μs | 10.1221 μs | 10.03 |    0.03 | 214.8438 | 195.3125 |        - | 3523.47 KB |       44.08 |
| MathNet_Ols  | 10000      | 1,380.547 μs | 205.277 μs | 11.2519 μs |  3.85 |    0.03 | 443.3594 | 443.3594 | 443.3594 |  1766.1 KB |       22.10 |

<!-- markdownlint-enable MD060 -->

### Lodestar.Stats.Benchmarks.QuantileBenchmarks-report-github

_As of 2026-09-18, measured at commit `a891e078a2dc2531149eba169d905639dfedd3af`._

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

| Method                       | Mean      | Error     | StdDev   | Ratio | Allocated | Alloc Ratio |
|----------------------------- |----------:|----------:|---------:|------:|----------:|------------:|
| NormalQuantile               |  69.60 ns |  0.270 ns | 0.015 ns |  1.00 |         - |          NA |
| NormalQuantileFarTail        |  69.89 ns |  4.062 ns | 0.223 ns |  1.00 |         - |          NA |
| StudentQuantile              | 525.21 ns |  4.081 ns | 0.224 ns |  7.55 |         - |          NA |
| StudentQuantileCauchyFarTail | 162.78 ns | 10.839 ns | 0.594 ns |  2.34 |         - |          NA |

<!-- markdownlint-enable MD060 -->

### Lodestar.Stats.Benchmarks.RankTestBenchmarks-report-github

_As of 2026-09-18, measured at commit `a891e078a2dc2531149eba169d905639dfedd3af`._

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

| Method                    | SampleSize | Ties  | Mean        | Error       | StdDev   | Gen0     | Gen1     | Gen2     | Allocated  |
|-------------------------- |----------- |------ |------------:|------------:|---------:|---------:|---------:|---------:|-----------:|
| **KruskalWallisTest**         | **10000**      | **False** |    **943.6 μs** |   **159.70 μs** |  **8.75 μs** |        **-** |        **-** |        **-** |       **81 B** |
| WilcoxonPaired            | 10000      | False |    196.7 μs |    88.98 μs |  4.88 μs |   4.6387 |        - |        - |    80056 B |
| KruskalWallisManyGroups   | 10000      | False |    628.0 μs |   159.24 μs |  8.73 μs |  16.6016 |        - |        - |   279681 B |
| WilcoxonPooledDifferences | 10000      | False |    728.7 μs |   169.03 μs |  9.27 μs |        - |        - |        - |          - |
| MannWhitneyTest           | 10000      | False |    358.4 μs |    99.83 μs |  5.47 μs |        - |        - |        - |          - |
| **KruskalWallisTest**         | **10000**      | **True**  |    **430.9 μs** |    **11.27 μs** |  **0.62 μs** |        **-** |        **-** |        **-** |       **81 B** |
| WilcoxonPaired            | 10000      | True  |    163.1 μs |     7.61 μs |  0.42 μs |   4.6387 |        - |        - |    80056 B |
| KruskalWallisManyGroups   | 10000      | True  |    142.9 μs |    31.29 μs |  1.72 μs |  16.6016 |        - |        - |   279680 B |
| WilcoxonPooledDifferences | 10000      | True  |    491.4 μs |   194.78 μs | 10.68 μs |        - |        - |        - |          - |
| MannWhitneyTest           | 10000      | True  |    277.9 μs |     6.49 μs |  0.36 μs |        - |        - |        - |          - |
| **KruskalWallisTest**         | **100000**     | **False** |  **9,546.0 μs** |   **346.68 μs** | **19.00 μs** |        **-** |        **-** |        **-** |          **-** |
| WilcoxonPaired            | 100000     | False |  2,774.1 μs |   297.14 μs | 16.29 μs | 113.2813 | 113.2813 | 113.2813 |   800172 B |
| KruskalWallisManyGroups   | 100000     | False |  8,562.8 μs |   113.83 μs |  6.24 μs | 343.7500 | 343.7500 | 343.7500 |  2800358 B |
| WilcoxonPooledDifferences | 100000     | False | 30,169.7 μs | 1,775.99 μs | 97.35 μs | 968.7500 | 968.7500 | 968.7500 | 13200772 B |
| MannWhitneyTest           | 100000     | False |  4,090.6 μs |   246.92 μs | 13.53 μs |        - |        - |        - |          - |
| **KruskalWallisTest**         | **100000**     | **True**  |  **4,247.2 μs** |   **423.63 μs** | **23.22 μs** |        **-** |        **-** |        **-** |       **88 B** |
| WilcoxonPaired            | 100000     | True  |  2,081.1 μs |   102.23 μs |  5.60 μs | 113.2813 | 113.2813 | 113.2813 |   800172 B |
| KruskalWallisManyGroups   | 100000     | True  |  5,020.7 μs |   126.29 μs |  6.92 μs | 367.1875 | 367.1875 | 367.1875 |  2800370 B |
| WilcoxonPooledDifferences | 100000     | True  | 18,566.9 μs |   486.20 μs | 26.65 μs | 968.7500 | 968.7500 | 968.7500 | 13076300 B |
| MannWhitneyTest           | 100000     | True  |  2,761.1 μs |    62.91 μs |  3.45 μs |        - |        - |        - |          - |

<!-- markdownlint-enable MD060 -->

### Lodestar.Stats.Benchmarks.RobustCovarianceBenchmarks-report-github

_As of 2026-09-18, measured at commit `a891e078a2dc2531149eba169d905639dfedd3af`._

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

| Method | SampleSize | Covariance | Mean       | Error       | StdDev    | Gen0     | Gen1     | Gen2     | Allocated |
|------- |----------- |----------- |-----------:|------------:|----------:|---------:|---------:|---------:|----------:|
| **Fit**    | **100**        | **Nonrobust**  |   **5.512 μs** |   **0.1857 μs** | **0.0102 μs** |   **0.1526** |        **-** |        **-** |   **2.54 KB** |
| **Fit**    | **100**        | **Hc0**        |   **7.932 μs** |   **2.4633 μs** | **0.1350 μs** |   **0.5188** |        **-** |        **-** |   **8.53 KB** |
| **Fit**    | **100**        | **Hc1**        |   **7.906 μs** |   **0.8708 μs** | **0.0477 μs** |   **0.5188** |        **-** |        **-** |   **8.53 KB** |
| **Fit**    | **100**        | **Hc2**        |   **9.143 μs** |   **0.6870 μs** | **0.0377 μs** |   **0.5646** |        **-** |        **-** |    **9.4 KB** |
| **Fit**    | **100**        | **Hc3**        |   **9.384 μs** |   **5.8605 μs** | **0.3212 μs** |   **0.5646** |        **-** |        **-** |    **9.4 KB** |
| **Fit**    | **10000**      | **Nonrobust**  | **365.581 μs** | **131.9300 μs** | **7.2315 μs** |   **4.3945** |   **0.9766** |        **-** |  **79.88 KB** |
| **Fit**    | **10000**      | **Hc0**        | **757.395 μs** |  **83.8257 μs** | **4.5948 μs** | **124.0234** | **124.0234** | **124.0234** | **472.68 KB** |
| **Fit**    | **10000**      | **Hc1**        | **749.200 μs** |  **15.1043 μs** | **0.8279 μs** | **124.0234** | **124.0234** | **124.0234** | **472.68 KB** |
| **Fit**    | **10000**      | **Hc2**        | **868.884 μs** | **145.9053 μs** | **7.9976 μs** | **124.0234** | **124.0234** | **124.0234** | **550.89 KB** |
| **Fit**    | **10000**      | **Hc3**        | **877.018 μs** | **140.1184 μs** | **7.6804 μs** | **124.0234** | **124.0234** | **124.0234** | **550.89 KB** |

<!-- markdownlint-enable MD060 -->

### Lodestar.Stats.Benchmarks.SerialCorrelationBenchmarks-report-github

_As of 2026-09-18, measured at commit `a891e078a2dc2531149eba169d905639dfedd3af`._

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

| Method                         | SampleSize | Mean       | Error     | StdDev    | Ratio | RatioSD | Gen0   | Allocated | Alloc Ratio |
|------------------------------- |----------- |-----------:|----------:|----------:|------:|--------:|-------:|----------:|------------:|
| **LodestarAutocorrelation**        | **200**        |   **3.883 μs** | **1.4986 μs** | **0.0821 μs** |  **1.00** |    **0.03** | **0.1564** |    **2624 B** |        **1.00** |
| CortexAutocorrelation          | 200        |  10.085 μs | 0.4133 μs | 0.0227 μs |  2.60 |    0.05 |      - |     192 B |        0.07 |
| LodestarPartialAutocorrelation | 200        |   4.369 μs | 0.1123 μs | 0.0062 μs |  1.13 |    0.02 | 0.1678 |    2816 B |        1.07 |
| CortexPartialAutocorrelation   | 200        |  10.600 μs | 0.5309 μs | 0.0291 μs |  2.73 |    0.05 | 0.0458 |     768 B |        0.29 |
| LodestarLjungBox               | 200        |   4.165 μs | 0.4197 μs | 0.0230 μs |  1.07 |    0.02 | 0.1373 |    2344 B |        0.89 |
| CortexLjungBox                 | 200        |  10.186 μs | 0.4627 μs | 0.0254 μs |  2.62 |    0.05 |      - |     224 B |        0.09 |
|                                |            |            |           |           |       |         |        |           |             |
| **LodestarAutocorrelation**        | **2000**       |  **42.512 μs** | **0.8142 μs** | **0.0446 μs** |  **1.00** |    **0.00** | **0.9766** |   **17024 B** |        **1.00** |
| CortexAutocorrelation          | 2000       | 105.937 μs | 2.1619 μs | 0.1185 μs |  2.49 |    0.00 |      - |     192 B |        0.01 |
| LodestarPartialAutocorrelation | 2000       |  43.176 μs | 1.2682 μs | 0.0695 μs |  1.02 |    0.00 | 0.9766 |   17216 B |        1.01 |
| CortexPartialAutocorrelation   | 2000       | 106.889 μs | 8.5026 μs | 0.4661 μs |  2.51 |    0.01 |      - |     768 B |        0.05 |
| LodestarLjungBox               | 2000       |  43.022 μs | 1.7491 μs | 0.0959 μs |  1.01 |    0.00 | 0.9766 |   16744 B |        0.98 |
| CortexLjungBox                 | 2000       | 106.084 μs | 2.9819 μs | 0.1634 μs |  2.50 |    0.00 |      - |     224 B |        0.01 |

<!-- markdownlint-enable MD060 -->

### Lodestar.Stats.Benchmarks.StationarityBenchmarks-report-github

_As of 2026-09-18, measured at commit `a891e078a2dc2531149eba169d905639dfedd3af`._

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

| Method                        | SampleSize | Mean       | Error       | StdDev    | Ratio | RatioSD | Gen0     | Gen1     | Gen2     | Allocated | Alloc Ratio |
|------------------------------ |----------- |-----------:|------------:|----------:|------:|--------:|---------:|---------:|---------:|----------:|------------:|
| **LodestarAugmentedDickeyFuller** | **200**        |   **4.453 μs** |   **1.2362 μs** | **0.0678 μs** |  **1.00** |    **0.02** |   **1.2741** |   **0.0305** |        **-** |  **20.82 KB** |        **1.00** |
| LodestarAdfAutolag            | 200        |  20.378 μs |  11.0377 μs | 0.6050 μs |  4.58 |    0.13 |   3.5706 |        - |        - |  58.88 KB |        2.83 |
| CortexAugmentedDickeyFuller   | 200        |  22.156 μs |   1.9361 μs | 0.1061 μs |  4.98 |    0.07 |   0.9766 |   0.0305 |        - |  16.18 KB |        0.78 |
| LodestarKpss                  | 200        |   3.098 μs |   0.1035 μs | 0.0057 μs |  0.70 |    0.01 |   0.1030 |        - |        - |   1.69 KB |        0.08 |
| CortexKpss                    | 200        |   3.269 μs |   0.9850 μs | 0.0540 μs |  0.73 |    0.01 |   0.2098 |        - |        - |   3.43 KB |        0.16 |
| LodestarDecompose             | 200        |   1.162 μs |   0.3661 μs | 0.0201 μs |  0.26 |    0.01 |   0.3967 |   0.0038 |        - |    6.5 KB |        0.31 |
| CortexDecompose               | 200        |   2.075 μs |   0.1199 μs | 0.0066 μs |  0.47 |    0.01 |   0.4997 |   0.0076 |        - |   8.16 KB |        0.39 |
|                               |            |            |             |           |       |         |          |          |          |           |             |
| **LodestarAugmentedDickeyFuller** | **2000**       |  **77.182 μs** |   **8.7094 μs** | **0.4774 μs** |  **1.00** |    **0.01** |  **30.2734** |  **30.2734** |  **30.2734** | **203.65 KB** |        **1.00** |
| LodestarAdfAutolag            | 2000       | 759.813 μs | 170.8887 μs | 9.3670 μs |  9.84 |    0.12 | 249.0234 | 249.0234 | 249.0234 | 957.73 KB |        4.70 |
| CortexAugmentedDickeyFuller   | 2000       | 255.561 μs |  14.2193 μs | 0.7794 μs |  3.31 |    0.02 |  30.2734 |  30.2734 |  30.2734 | 142.76 KB |        0.70 |
| LodestarKpss                  | 2000       |  82.913 μs |   2.4593 μs | 0.1348 μs |  1.07 |    0.01 |   0.8545 |        - |        - |  15.75 KB |        0.08 |
| CortexKpss                    | 2000       |  85.810 μs |  36.3098 μs | 1.9903 μs |  1.11 |    0.02 |   1.8311 |        - |        - |  31.55 KB |        0.15 |
| LodestarDecompose             | 2000       |  11.581 μs |   5.3684 μs | 0.2943 μs |  0.15 |    0.00 |   3.8300 |   0.4120 |        - |  62.75 KB |        0.31 |
| CortexDecompose               | 2000       |  21.992 μs |   1.5438 μs | 0.0846 μs |  0.28 |    0.00 |   4.7913 |   0.4578 |        - |  78.48 KB |        0.39 |

<!-- markdownlint-enable MD060 -->

### Lodestar.Stats.Benchmarks.StatsBenchmarks-report-github

_As of 2026-09-18, measured at commit `a891e078a2dc2531149eba169d905639dfedd3af`._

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

| Method              | SampleSize | Mean             | Error          | StdDev        | Ratio   | RatioSD | Gen0     | Gen1     | Gen2     | Allocated | Alloc Ratio |
|-------------------- |----------- |-----------------:|---------------:|--------------:|--------:|--------:|---------:|---------:|---------:|----------:|------------:|
| **LodestarWelchT**      | **100**        |        **787.67 ns** |      **35.839 ns** |      **1.964 ns** |    **1.00** |    **0.00** |        **-** |        **-** |        **-** |         **-** |          **NA** |
| AccordWelchT        | 100        |     26,421.61 ns |   2,432.048 ns |    133.309 ns |   33.54 |    0.16 |        - |        - |        - |     392 B |          NA |
| LodestarMannWhitney | 100        |      1,941.38 ns |      18.592 ns |      1.019 ns |    2.46 |    0.01 |        - |        - |        - |         - |          NA |
| AccordMannWhitney   | 100        |     17,656.22 ns |   2,213.896 ns |    121.351 ns |   22.42 |    0.14 |   1.3733 |   0.0305 |        - |   23336 B |          NA |
| LodestarChiSquare   | 100        |         87.59 ns |       4.135 ns |      0.227 ns |    0.11 |    0.00 |   0.0100 |        - |        - |     168 B |          NA |
| AccordChiSquare     | 100        |        171.17 ns |      19.757 ns |      1.083 ns |    0.22 |    0.00 |   0.0100 |        - |        - |     168 B |          NA |
|                     |            |                  |                |               |         |         |          |          |          |           |             |
| **LodestarWelchT**      | **10000**      |     **32,873.32 ns** |     **218.395 ns** |     **11.971 ns** |   **1.000** |    **0.00** |        **-** |        **-** |        **-** |         **-** |          **NA** |
| AccordWelchT        | 10000      |    107,002.66 ns |   6,385.115 ns |    349.990 ns |   3.255 |    0.01 |        - |        - |        - |     392 B |          NA |
| LodestarMannWhitney | 10000      |    344,529.81 ns |   4,667.075 ns |    255.818 ns |  10.481 |    0.01 |        - |        - |        - |         - |          NA |
| AccordMannWhitney   | 10000      | 10,907,961.39 ns | 987,028.520 ns | 54,102.364 ns | 331.818 |    1.43 | 234.3750 | 234.3750 | 234.3750 | 2241217 B |          NA |
| LodestarChiSquare   | 10000      |         90.92 ns |       6.232 ns |      0.342 ns |   0.003 |    0.00 |   0.0100 |        - |        - |     168 B |          NA |
| AccordChiSquare     | 10000      |        172.25 ns |      67.285 ns |      3.688 ns |   0.005 |    0.00 |   0.0100 |        - |        - |     168 B |          NA |

<!-- markdownlint-enable MD060 -->

### Lodestar.Stats.Benchmarks.WeightedLeastSquaresBenchmarks-report-github

_As of 2026-09-18, measured at commit `a891e078a2dc2531149eba169d905639dfedd3af`._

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

| Method       | SampleSize | Mean          | Error        | StdDev      | Ratio | RatioSD | Gen0     | Gen1     | Gen2     | Allocated   | Alloc Ratio |
|------------- |----------- |--------------:|-------------:|------------:|------:|--------:|---------:|---------:|---------:|------------:|------------:|
| **Lodestar_Wls** | **200**        |      **9.533 μs** |     **4.498 μs** |   **0.2465 μs** |  **1.00** |    **0.03** |   **0.1984** |        **-** |        **-** |     **3.37 KB** |        **1.00** |
| MathNet_Wls  | 200        |     15.120 μs |     1.796 μs |   0.0984 μs |  1.59 |    0.04 |   3.7079 |   0.1984 |        - |    58.21 KB |       17.29 |
|              |            |               |              |             |       |         |          |          |          |             |             |
| **Lodestar_Wls** | **2000**       |     **77.318 μs** |    **15.522 μs** |   **0.8508 μs** |  **1.00** |    **0.01** |   **0.9766** |        **-** |        **-** |    **17.43 KB** |        **1.00** |
| MathNet_Wls  | 2000       |     89.966 μs |    24.123 μs |   1.3222 μs |  1.16 |    0.02 |  33.0811 |  13.9160 |        - |   508.36 KB |       29.17 |
|              |            |               |              |             |       |         |          |          |          |             |             |
| **Lodestar_Wls** | **20000**      |    **747.819 μs** |    **82.817 μs** |   **4.5395 μs** |  **1.00** |    **0.01** |  **46.8750** |  **46.8750** |  **46.8750** |   **158.44 KB** |        **1.00** |
| MathNet_Wls  | 20000      |  1,183.552 μs |   966.972 μs |  53.0030 μs |  1.58 |    0.06 | 994.1406 | 992.1875 | 992.1875 |  5029.69 KB |       31.74 |
|              |            |               |              |             |       |         |          |          |          |             |             |
| **Lodestar_Wls** | **200000**     |  **7,604.937 μs** |   **210.303 μs** |  **11.5274 μs** |  **1.00** |    **0.00** |  **93.7500** |  **93.7500** |  **93.7500** |  **1564.65 KB** |        **1.00** |
| MathNet_Wls  | 200000     | 12,915.615 μs | 6,167.047 μs | 338.0367 μs |  1.70 |    0.04 | 859.3750 | 859.3750 | 859.3750 | 50023.37 KB |       31.97 |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.AddedTokenScanBenchmarks-report-github

_As of 2026-09-18, measured at commit `a891e078a2dc2531149eba169d905639dfedd3af`._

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

| Method                  | Mean     | Error     | StdDev   | Gen0      | Allocated |
|------------------------ |---------:|----------:|---------:|----------:|----------:|
| ChatTemplate            | 86.59 ms | 55.728 ms | 3.055 ms | 2000.0000 |   33.3 MB |
| ProseWithoutAddedTokens | 71.57 ms |  4.595 ms | 0.252 ms | 1750.0000 |  28.47 MB |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.AgglomerativeIncumbentBenchmarks-report-github

_As of 2026-09-18, measured at commit `a891e078a2dc2531149eba169d905639dfedd3af`._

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

| Method                 | Rows | Method   | Mean           | Error         | StdDev       | Ratio  | RatioSD | Gen0       | Gen1       | Gen2      | Allocated    | Alloc Ratio |
|----------------------- |----- |--------- |---------------:|--------------:|-------------:|-------:|--------:|-----------:|-----------:|----------:|-------------:|------------:|
| **Lodestar_Fit**           | **500**  | **average**  |     **1,468.8 μs** |      **29.00 μs** |      **1.59 μs** |   **1.00** |    **0.00** |   **248.0469** |   **248.0469** |  **248.0469** |   **1022.55 KB** |        **1.00** |
| Aglomera_GetClustering | 500  | average  |    71,023.8 μs |   1,605.89 μs |     88.02 μs |  48.36 |    0.07 |  3875.0000 |  1625.0000 | 1000.0000 |  59880.71 KB |       58.56 |
|                        |      |          |                |               |              |        |         |            |            |           |              |             |
| **Lodestar_Fit**           | **500**  | **complete** |     **1,376.1 μs** |      **60.24 μs** |      **3.30 μs** |   **1.00** |    **0.00** |   **248.0469** |   **248.0469** |  **248.0469** |    **1022.4 KB** |        **1.00** |
| Aglomera_GetClustering | 500  | complete |    83,491.3 μs |  22,988.37 μs |  1,260.07 μs |  60.67 |    0.80 |  5000.0000 |  1857.1429 |  857.1429 |  83111.72 KB |       81.29 |
|                        |      |          |                |               |              |        |         |            |            |           |              |             |
| **Lodestar_Fit**           | **500**  | **single**   |       **552.2 μs** |      **31.61 μs** |      **1.73 μs** |   **1.00** |    **0.00** |     **0.9766** |          **-** |         **-** |     **30.34 KB** |        **1.00** |
| Aglomera_GetClustering | 500  | single   |   114,615.9 μs |  33,536.74 μs |  1,838.26 μs | 207.57 |    2.94 |  4800.0000 |  1800.0000 |  800.0000 |  81289.96 KB |    2,678.88 |
|                        |      |          |                |               |              |        |         |            |            |           |              |             |
| **Lodestar_Fit**           | **500**  | **ward**     |     **1,714.2 μs** |     **360.66 μs** |     **19.77 μs** |   **1.00** |    **0.01** |   **248.0469** |   **248.0469** |  **248.0469** |    **1022.4 KB** |        **1.00** |
| Aglomera_GetClustering | 500  | ward     |    57,833.7 μs |  35,130.77 μs |  1,925.64 μs |  33.74 |    1.03 |  3875.0000 |  1750.0000 |  875.0000 |  64191.22 KB |       62.78 |
|                        |      |          |                |               |              |        |         |            |            |           |              |             |
| **Lodestar_Fit**           | **1500** | **average**  |    **11,299.8 μs** |   **1,323.12 μs** |     **72.52 μs** |   **1.00** |    **0.01** |   **500.0000** |   **500.0000** |  **500.0000** |   **8925.15 KB** |        **1.00** |
| Aglomera_GetClustering | 1500 | average  | 1,300,337.5 μs | 224,295.05 μs | 12,294.37 μs | 115.08 |    1.14 | 35000.0000 | 10000.0000 | 4000.0000 | 537151.56 KB |       60.18 |
|                        |      |          |                |               |              |        |         |            |            |           |              |             |
| **Lodestar_Fit**           | **1500** | **complete** |    **10,021.7 μs** |   **2,757.53 μs** |    **151.15 μs** |   **1.00** |    **0.02** |   **500.0000** |   **500.0000** |  **500.0000** |      **8925 KB** |        **1.00** |
| Aglomera_GetClustering | 1500 | complete | 1,537,768.5 μs |  71,461.00 μs |  3,917.02 μs | 153.47 |    2.02 | 48000.0000 | 12000.0000 | 4000.0000 | 747351.77 KB |       83.74 |
|                        |      |          |                |               |              |        |         |            |            |           |              |             |
| **Lodestar_Fit**           | **1500** | **single**   |     **4,692.1 μs** |      **29.28 μs** |      **1.60 μs** |   **1.00** |    **0.00** |          **-** |          **-** |         **-** |     **89.92 KB** |        **1.00** |
| Aglomera_GetClustering | 1500 | single   | 2,529,909.8 μs | 101,765.13 μs |  5,578.09 μs | 539.18 |    1.04 | 47000.0000 | 12000.0000 | 4000.0000 | 732674.19 KB |    8,147.90 |
|                        |      |          |                |               |              |        |         |            |            |           |              |             |
| **Lodestar_Fit**           | **1500** | **ward**     |    **12,860.3 μs** |     **202.28 μs** |     **11.09 μs** |   **1.00** |    **0.00** |   **500.0000** |   **500.0000** |  **500.0000** |      **8925 KB** |        **1.00** |
| Aglomera_GetClustering | 1500 | ward     | 1,321,127.9 μs | 103,896.11 μs |  5,694.90 μs | 102.73 |    0.39 | 38000.0000 | 11000.0000 | 4000.0000 | 573621.47 KB |       64.27 |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.BatchEmbeddingBenchmarks-report-github

_As of 2026-09-18, measured at commit `a891e078a2dc2531149eba169d905639dfedd3af`._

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
| **UnitLoop**           | **1**          |   **4.367 μs** |  **0.2728 μs** | **0.0150 μs** |  **1.00** |  **0.1297** |      **-** |   **2.23 KB** |        **1.00** |
| EmbedBatch         | 1          |   4.545 μs |  0.1831 μs | 0.0100 μs |  1.04 |  0.1602 |      - |   2.63 KB |        1.18 |
| EmbedBatchBucketed | 1          |   4.480 μs |  0.2111 μs | 0.0116 μs |  1.03 |  0.1602 |      - |   2.63 KB |        1.18 |
|                    |            |            |            |           |       |         |        |           |             |
| **UnitLoop**           | **8**          |  **44.096 μs** |  **6.2618 μs** | **0.3432 μs** |  **1.00** |  **1.7700** |      **-** |  **29.16 KB** |        **1.00** |
| EmbedBatch         | 8          |  18.219 μs |  0.3624 μs | 0.0199 μs |  0.41 |  1.3428 | 0.0305 |  22.19 KB |        0.76 |
| EmbedBatchBucketed | 8          |  18.138 μs |  0.3692 μs | 0.0202 μs |  0.41 |  1.3428 | 0.0305 |  22.19 KB |        0.76 |
|                    |            |            |            |           |       |         |        |           |             |
| **UnitLoop**           | **32**         | **174.537 μs** |  **6.5604 μs** | **0.3596 μs** |  **1.00** |  **6.5918** |      **-** | **109.74 KB** |        **1.00** |
| EmbedBatch         | 32         |  68.281 μs |  1.1551 μs | 0.0633 μs |  0.39 |  5.0049 | 0.1221 |  82.35 KB |        0.75 |
| EmbedBatchBucketed | 32         |  60.561 μs |  4.4919 μs | 0.2462 μs |  0.35 |  4.2114 | 0.1221 |  68.84 KB |        0.63 |
|                    |            |            |            |           |       |         |        |           |             |
| **UnitLoop**           | **128**        | **696.439 μs** | **23.5672 μs** | **1.2918 μs** |  **1.00** | **26.3672** |      **-** |  **438.9 KB** |        **1.00** |
| EmbedBatch         | 128        | 271.664 μs | 35.8274 μs | 1.9638 μs |  0.39 | 20.0195 | 2.4414 | 328.54 KB |        0.75 |
| EmbedBatchBucketed | 128        | 227.128 μs |  2.7811 μs | 0.1524 μs |  0.33 | 15.8691 | 1.9531 | 261.02 KB |        0.59 |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.BkTreeBenchmarks-report-github

_As of 2026-09-18, measured at commit `a891e078a2dc2531149eba169d905639dfedd3af`._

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

| Method             | Radius | Shape     | Mean      | Error     | StdDev   | Ratio | RatioSD | Allocated  | Alloc Ratio |
|------------------- |------- |---------- |----------:|----------:|---------:|------:|--------:|-----------:|------------:|
| **LengthFilteredScan** | **1**      | **clustered** | **113.34 ms** | **14.523 ms** | **0.796 ms** |  **1.00** |    **0.01** |   **27.17 KB** |        **1.00** |
| TreeWithinDistance | 1      | clustered |  57.17 ms |  1.090 ms | 0.060 ms |  0.50 |    0.00 |  103.66 KB |        3.82 |
|                    |        |           |           |           |          |       |         |            |             |
| **LengthFilteredScan** | **1**      | **uniform**   | **122.33 ms** |  **4.897 ms** | **0.268 ms** |  **1.00** |    **0.00** |   **23.72 KB** |        **1.00** |
| TreeWithinDistance | 1      | uniform   |  53.64 ms |  3.000 ms | 0.164 ms |  0.44 |    0.00 |  116.28 KB |        4.90 |
|                    |        |           |           |           |          |       |         |            |             |
| **LengthFilteredScan** | **2**      | **clustered** | **171.48 ms** |  **2.171 ms** | **0.119 ms** |  **1.00** |    **0.00** |  **103.44 KB** |        **1.00** |
| TreeWithinDistance | 2      | clustered | 220.84 ms | 62.619 ms | 3.432 ms |  1.29 |    0.02 |     259 KB |        2.50 |
|                    |        |           |           |           |          |       |         |            |             |
| **LengthFilteredScan** | **2**      | **uniform**   | **175.41 ms** |  **1.822 ms** | **0.100 ms** |  **1.00** |    **0.00** |   **54.65 KB** |        **1.00** |
| TreeWithinDistance | 2      | uniform   | 186.25 ms | 33.786 ms | 1.852 ms |  1.06 |    0.01 |  192.47 KB |        3.52 |
|                    |        |           |           |           |          |       |         |            |             |
| **LengthFilteredScan** | **3**      | **clustered** | **214.65 ms** |  **1.422 ms** | **0.078 ms** |  **1.00** |    **0.00** |  **949.52 KB** |        **1.00** |
| TreeWithinDistance | 3      | clustered | 299.99 ms | 30.052 ms | 1.647 ms |  1.40 |    0.01 | 1365.78 KB |        1.44 |
|                    |        |           |           |           |          |       |         |            |             |
| **LengthFilteredScan** | **3**      | **uniform**   | **220.09 ms** |  **4.723 ms** | **0.259 ms** |  **1.00** |    **0.00** |  **741.28 KB** |        **1.00** |
| TreeWithinDistance | 3      | uniform   | 273.18 ms |  7.927 ms | 0.435 ms |  1.24 |    0.00 | 1152.95 KB |        1.56 |
|                    |        |           |           |           |          |       |         |            |             |
| **LengthFilteredScan** | **4**      | **clustered** | **249.96 ms** |  **9.241 ms** | **0.507 ms** |  **1.00** |    **0.00** | **5113.56 KB** |        **1.00** |
| TreeWithinDistance | 4      | clustered | 348.25 ms |  8.633 ms | 0.473 ms |  1.39 |    0.00 |  7216.2 KB |        1.41 |
|                    |        |           |           |           |          |       |         |            |             |
| **LengthFilteredScan** | **4**      | **uniform**   | **255.57 ms** | **12.696 ms** | **0.696 ms** |  **1.00** |    **0.00** | **5514.13 KB** |        **1.00** |
| TreeWithinDistance | 4      | uniform   | 341.39 ms | 10.706 ms | 0.587 ms |  1.34 |    0.00 | 7964.22 KB |        1.44 |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.BlockedTableBenchmarks-report-github

_As of 2026-09-18, measured at commit `a891e078a2dc2531149eba169d905639dfedd3af`._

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
| **Latin**  | **1000**   |      **38.41 μs** |      **1.310 μs** |   **0.072 μs** |         **-** |
| Cjk    | 1000   |      52.69 μs |      0.991 μs |   0.054 μs |         - |
| **Latin**  | **10000**  |   **3,548.04 μs** |    **221.782 μs** |  **12.157 μs** |         **-** |
| Cjk    | 10000  |   5,514.51 μs |    413.732 μs |  22.678 μs |         - |
| **Latin**  | **65536**  | **161,125.20 μs** | **16,642.556 μs** | **912.235 μs** |         **-** |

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

### Lodestar.Text.Benchmarks.Bm25Benchmarks-report-github

_As of 2026-09-18, measured at commit `a891e078a2dc2531149eba169d905639dfedd3af`._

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

| Method                 | Documents | Mean           | Error          | StdDev        | Ratio    | RatioSD | Gen0      | Gen1      | Gen2     | Allocated  | Alloc Ratio |
|----------------------- |---------- |---------------:|---------------:|--------------:|---------:|--------:|----------:|----------:|---------:|-----------:|------------:|
| **LodestarQuery**          | **1000**      |       **1.649 μs** |      **0.3817 μs** |     **0.0209 μs** |     **1.00** |    **0.02** |    **0.0248** |         **-** |        **-** |      **424 B** |        **1.00** |
| LodestarQueryMultiTerm | 1000      |       2.094 μs |      1.5234 μs |     0.0835 μs |     1.27 |    0.05 |    0.0229 |         - |        - |      424 B |        1.00 |
| LuceneQuery            | 1000      |       2.609 μs |      0.5069 μs |     0.0278 μs |     1.58 |    0.02 |    0.3128 |         - |        - |     5264 B |       12.42 |
| LodestarFromText       | 1000      |   6,272.416 μs |    885.4049 μs |    48.5320 μs | 3,804.55 |   48.74 |  968.7500 |  890.6250 | 875.0000 |  4837921 B |   11,410.19 |
| LuceneFromText         | 1000      |   5,761.598 μs |    456.9927 μs |    25.0493 μs | 3,494.71 |   40.36 |   85.9375 |   78.1250 |   7.8125 |  1374836 B |    3,242.54 |
|                        |           |                |                |               |          |         |           |           |          |            |             |
| **LodestarQuery**          | **20000**     |      **21.932 μs** |      **0.7377 μs** |     **0.0404 μs** |     **1.00** |    **0.00** |         **-** |         **-** |        **-** |      **424 B** |        **1.00** |
| LodestarQueryMultiTerm | 20000     |      29.421 μs |      3.8516 μs |     0.2111 μs |     1.34 |    0.01 |         - |         - |        - |      424 B |        1.00 |
| LuceneQuery            | 20000     |      14.343 μs |      0.4576 μs |     0.0251 μs |     0.65 |    0.00 |    0.5035 |         - |        - |     8648 B |       20.40 |
| LodestarFromText       | 20000     |  91,079.900 μs | 11,709.2663 μs |   641.8244 μs | 4,152.91 |   26.20 | 2166.6667 | 1166.6667 | 833.3333 | 83750335 B |  197,524.38 |
| LuceneFromText         | 20000     | 115,541.581 μs | 52,966.7617 μs | 2,903.2870 μs | 5,268.28 |  114.95 | 1000.0000 |         - |        - | 22420504 B |   52,878.55 |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.BpeBenchmarks-report-github

_As of 2026-09-18, measured at commit `a891e078a2dc2531149eba169d905639dfedd3af`._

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
| Unigram | 24.96 ms | 0.448 ms | 0.025 ms |  1.00 |  312.5000 |   5.43 MB |        1.00 |
| Bpe     | 66.20 ms | 1.952 ms | 0.107 ms |  2.65 | 1750.0000 |  28.47 MB |        5.24 |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.BpeScalingBenchmarks-report-github

_As of 2026-09-18, measured at commit `a891e078a2dc2531149eba169d905639dfedd3af`._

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

| Method                    | Length | Mean      | Error      | StdDev    | Gen0   | Gen1   | Allocated |
|-------------------------- |------- |----------:|-----------:|----------:|-------:|-------:|----------:|
| **BpeOnOnePathologicalToken** | **512**    |  **14.62 μs** |   **0.327 μs** |  **0.018 μs** | **0.4578** |      **-** |   **7.48 KB** |
| **BpeOnOnePathologicalToken** | **1024**   |  **29.79 μs** |   **2.209 μs** |  **0.121 μs** | **0.8545** |      **-** |  **14.53 KB** |
| **BpeOnOnePathologicalToken** | **2048**   |  **67.45 μs** |   **2.507 μs** |  **0.137 μs** | **1.7090** |      **-** |  **28.58 KB** |
| **BpeOnOnePathologicalToken** | **4096**   | **220.78 μs** | **230.646 μs** | **12.642 μs** | **3.4180** | **0.2441** |  **56.63 KB** |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.BpeWordCacheBenchmarks-report-github

_As of 2026-09-18, measured at commit `a891e078a2dc2531149eba169d905639dfedd3af`._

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
| EncodeUnseenProse | 15.65 ms | 25.92 ms | 1.421 ms |    7.5 MB |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.BucketRouteDiagnostics-report-github

_As of 2026-09-18, measured at commit `a891e078a2dc2531149eba169d905639dfedd3af`._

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

| Method     | Alphabet | Mean       | Error      | StdDev    | Allocated |
|----------- |--------- |-----------:|-----------:|----------:|----------:|
| **DpGroup**    | **cjk**      |  **15.180 μs** |  **0.9458 μs** | **0.0518 μs** |         **-** |
| MyersGroup | cjk      | 130.899 μs | 12.5337 μs | 0.6870 μs |         - |
| **DpGroup**    | **latin**    |   **8.169 μs** |  **2.2323 μs** | **0.1224 μs** |         **-** |
| MyersGroup | latin    |  87.623 μs |  4.2765 μs | 0.2344 μs |         - |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.ClassificationReportBenchmarks-report-github

_As of 2026-09-18, measured at commit `a891e078a2dc2531149eba169d905639dfedd3af`._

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

| Method | Classes | Mean         | Error        | StdDev    | Gen0   | Gen1   | Allocated |
|------- |-------- |-------------:|-------------:|----------:|-------:|-------:|----------:|
| **Report** | **10**      |     **313.8 ns** |     **83.71 ns** |   **4.59 ns** | **0.0939** |      **-** |   **1.54 KB** |
| **Report** | **1000**    | **452,915.3 ns** | **15,725.68 ns** | **861.98 ns** | **6.8359** | **1.4648** | **117.55 KB** |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.ClassifierCurveBenchmarks-report-github

_As of 2026-09-18, measured at commit `a891e078a2dc2531149eba169d905639dfedd3af`._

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

| Method          | Samples | Mean     | Error   | StdDev  | Gen0     | Gen1     | Gen2     | Allocated |
|---------------- |-------- |---------:|--------:|--------:|---------:|---------:|---------:|----------:|
| Roc             | 1000000 | 118.7 ms | 7.29 ms | 0.40 ms | 600.0000 | 600.0000 | 600.0000 |  53.79 MB |
| PrecisionRecall | 1000000 | 108.3 ms | 9.83 ms | 0.54 ms | 800.0000 | 800.0000 | 800.0000 |  68.66 MB |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.ClusteringAgreementBenchmarks-report-github

_As of 2026-09-18, measured at commit `a891e078a2dc2531149eba169d905639dfedd3af`._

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

| Method                         | Samples | Clusters | Mean       | Error      | StdDev    | Gen0     | Gen1     | Gen2     | Allocated  |
|------------------------------- |-------- |--------- |-----------:|-----------:|----------:|---------:|---------:|---------:|-----------:|
| **AdjustedRandScore**              | **100000**  | **10**       |   **1.868 ms** |  **0.2428 ms** | **0.0133 ms** |        **-** |        **-** |        **-** |   **12.06 KB** |
| MutualInformationScore         | 100000  | 10       |   1.858 ms |  0.0489 ms | 0.0027 ms |        - |        - |        - |   12.06 KB |
| AdjustedMutualInformationScore | 100000  | 10       |  17.520 ms |  0.3878 ms | 0.0213 ms | 218.7500 | 218.7500 | 218.7500 | 1031.09 KB |
| **AdjustedRandScore**              | **100000**  | **100**      |   **2.512 ms** |  **0.7572 ms** | **0.0415 ms** | **210.9375** | **199.2188** | **199.2188** |  **937.61 KB** |
| MutualInformationScore         | 100000  | 100      |   2.621 ms |  0.1443 ms | 0.0079 ms | 210.9375 | 199.2188 | 199.2188 |  937.61 KB |
| AdjustedMutualInformationScore | 100000  | 100      | 151.155 ms | 71.8751 ms | 3.9397 ms | 250.0000 | 250.0000 | 250.0000 | 1744.81 KB |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.DamerauLevenshteinBenchmarks-report-github

_As of 2026-09-18, measured at commit `a891e078a2dc2531149eba169d905639dfedd3af`._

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

| Method   | Length | Mean        | Error       | StdDev    | Gen0   | Allocated |
|--------- |------- |------------:|------------:|----------:|-------:|----------:|
| **Distance** | **12**     |    **783.4 ns** |    **41.80 ns** |   **2.29 ns** | **0.0496** |     **840 B** |
| **Distance** | **120**    | **49,313.0 ns** | **4,810.50 ns** | **263.68 ns** | **0.1221** |    **2128 B** |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.DbscanDimensionBenchmarks-report-github

_As of 2026-09-18, measured at commit `a891e078a2dc2531149eba169d905639dfedd3af`._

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

| Method       | Shape     | Mean       | Error     | StdDev  | Ratio | RatioSD | Gen0       | Gen1      | Gen2      | Allocated | Alloc Ratio |
|------------- |---------- |-----------:|----------:|--------:|------:|--------:|-----------:|----------:|----------:|----------:|------------:|
| **Lodestar_Fit** | **10000x8x8** |   **326.2 ms** |  **36.45 ms** | **2.00 ms** |  **1.00** |    **0.01** |  **1500.0000** | **1500.0000** | **1500.0000** |  **28.69 MB** |        **1.00** |
| NumFlat_Fit  | 10000x8x8 | 2,071.9 ms | 108.23 ms | 5.93 ms |  6.35 |    0.04 | 14000.0000 | 8000.0000 | 7000.0000 | 156.31 MB |        5.45 |
|              |           |            |           |         |       |         |            |           |           |           |             |
| **Lodestar_Fit** | **5000x16x8** |   **112.7 ms** |  **12.15 ms** | **0.67 ms** |  **1.00** |    **0.01** |  **1400.0000** | **1400.0000** | **1400.0000** |  **13.29 MB** |        **1.00** |
| NumFlat_Fit  | 5000x16x8 |   695.6 ms |  36.17 ms | 1.98 ms |  6.17 |    0.03 |  5000.0000 | 3000.0000 | 3000.0000 |  59.78 MB |        4.50 |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.DbscanIncumbentBenchmarks-report-github

_As of 2026-09-18, measured at commit `a891e078a2dc2531149eba169d905639dfedd3af`._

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

| Method                   | Shape      | Mean        | Error      | StdDev    | Ratio | RatioSD | Gen0       | Gen1       | Gen2       | Allocated | Alloc Ratio |
|------------------------- |----------- |------------:|-----------:|----------:|------:|--------:|-----------:|-----------:|-----------:|----------:|------------:|
| **Lodestar_Fit**             | **20000x2x10** |   **853.46 ms** |   **4.586 ms** |  **0.251 ms** |  **1.00** |    **0.00** |  **2000.0000** |  **2000.0000** |  **2000.0000** | **112.13 MB** |        **1.00** |
| NumFlat_Fit              | 20000x2x10 | 5,597.62 ms |  98.858 ms |  5.419 ms |  6.56 |    0.01 | 38000.0000 | 12000.0000 | 11000.0000 | 531.86 MB |        4.74 |
| Dbscan_CalculateClusters | 20000x2x10 | 3,134.81 ms | 649.858 ms | 35.621 ms |  3.67 |    0.04 | 22000.0000 | 12000.0000 | 10000.0000 | 372.12 MB |        3.32 |
|                          |            |             |            |           |       |         |            |            |            |           |             |
| **Lodestar_Fit**             | **5000x2x5**   |    **46.00 ms** |   **1.791 ms** |  **0.098 ms** |  **1.00** |    **0.00** |  **1250.0000** |  **1250.0000** |  **1250.0000** |  **14.02 MB** |        **1.00** |
| NumFlat_Fit              | 5000x2x5   |   414.41 ms |  49.671 ms |  2.723 ms |  9.01 |    0.05 |  4000.0000 |  3000.0000 |  2000.0000 |  66.59 MB |        4.75 |
| Dbscan_CalculateClusters | 5000x2x5   |   210.60 ms |   7.461 ms |  0.409 ms |  4.58 |    0.01 |  3666.6667 |  3666.6667 |  3666.6667 |   40.4 MB |        2.88 |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.DecompositionBenchmarks-report-github

_As of 2026-09-18, measured at commit `a891e078a2dc2531149eba169d905639dfedd3af`._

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

| Method                                    | Mean     | Error    | StdDev   | Ratio | RatioSD |
|------------------------------------------ |---------:|---------:|---------:|------:|--------:|
| TruncatedSvd_Rank20                       | 15.73 ms | 3.572 ms | 0.196 ms |  1.00 |    0.02 |
| Nmf_Rank20                                | 90.70 ms | 7.851 ms | 0.430 ms |  5.77 |    0.07 |
| MlNet_ProjectToPrincipalComponents_Rank20 | 18.97 ms | 2.739 ms | 0.150 ms |  1.21 |    0.02 |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.DecompositionWidthBenchmarks-report-github

_As of 2026-09-18, measured at commit `a891e078a2dc2531149eba169d905639dfedd3af`._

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

| Method                     | Columns | Mean         | Error        | StdDev      | Gen0      | Gen1      | Gen2      | Allocated    |
|--------------------------- |-------- |-------------:|-------------:|------------:|----------:|----------:|----------:|-------------:|
| **TruncatedSvd_Rank20**        | **500**     |  **30,109.6 μs** |  **1,182.62 μs** |    **64.82 μs** | **3031.2500** | **3000.0000** | **3000.0000** |  **12151.25 KB** |
| TruncatedSvd_Transform     | 500     |     447.9 μs |     25.64 μs |     1.41 μs |   95.2148 |   90.8203 |   90.8203 |    390.73 KB |
| Nmf_Frobenius_Rank20       | 500     | 157,476.5 μs | 20,113.98 μs | 1,102.52 μs | 4500.0000 | 4500.0000 | 4500.0000 |  18143.21 KB |
| Nmf_KullbackLeibler_Rank20 | 500     | 208,424.9 μs | 14,082.63 μs |   771.92 μs | 4333.3333 | 4333.3333 | 4333.3333 |  18595.88 KB |
| **TruncatedSvd_Rank20**        | **20000**   | **171,009.5 μs** | **14,539.53 μs** |   **796.96 μs** | **2666.6667** | **2666.6667** | **2666.6667** | **105766.49 KB** |
| TruncatedSvd_Transform     | 20000   |   1,218.5 μs |    632.57 μs |    34.67 μs |  496.0938 |  496.0938 |  496.0938 |   3437.86 KB |
| Nmf_Frobenius_Rank20       | 20000   | 649,573.7 μs | 49,053.69 μs | 2,688.80 μs | 5000.0000 | 5000.0000 | 5000.0000 | 156850.65 KB |
| Nmf_KullbackLeibler_Rank20 | 20000   | 525,461.9 μs | 21,490.43 μs | 1,177.96 μs | 5000.0000 | 5000.0000 | 5000.0000 | 157305.66 KB |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.DoubleMetaphoneBenchmarks-report-github

_As of 2026-09-17, measured at commit `a5f400484df38ca0ec04247446d4e85df7013528`._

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

| Method | Mean     | Error    | StdDev  | Gen0    | Allocated |
|------- |---------:|---------:|--------:|--------:|----------:|
| Encode | 194.4 μs | 21.30 μs | 1.17 μs | 29.7852 |  488.6 KB |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.EmbeddingSearchBenchmarks-report-github

_As of 2026-09-18, measured at commit `a891e078a2dc2531149eba169d905639dfedd3af`._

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

| Method      | Count  | Mean       | Error     | StdDev   | Allocated |
|------------ |------- |-----------:|----------:|---------:|----------:|
| **SearchTop10** | **10000**  |   **433.4 μs** |  **38.65 μs** |  **2.12 μs** |   **1.63 KB** |
| **SearchTop10** | **100000** | **5,205.4 μs** | **677.88 μs** | **37.16 μs** |   **1.63 KB** |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.EmbeddingSearchHelpersBenchmarks-report-github

_As of 2026-09-18, measured at commit `a891e078a2dc2531149eba169d905639dfedd3af`._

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

| Method              | Rows   | Mean        | Error       | StdDev    | Gen0     | Gen1     | Gen2     | Allocated    |
|-------------------- |------- |------------:|------------:|----------:|---------:|---------:|---------:|-------------:|
| **FromBlockNormalized** | **1000**   |    **588.5 μs** |   **114.29 μs** |   **6.26 μs** | **249.0234** | **249.0234** | **249.0234** |   **1500.18 KB** |
| MmrSelect100        | 1000   |  5,630.0 μs |   168.87 μs |   9.26 μs |        - |        - |        - |     21.02 KB |
| **FromBlockNormalized** | **100000** | **52,784.7 μs** | **3,543.53 μs** | **194.23 μs** | **300.0000** | **300.0000** | **300.0000** | **150000.29 KB** |
| MmrSelect100        | 100000 |  5,606.7 μs |    36.67 μs |   2.01 μs |        - |        - |        - |     21.02 KB |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.EncoderIncumbentBenchmarks-report-github

_As of 2026-09-18, measured at commit `a891e078a2dc2531149eba169d905639dfedd3af`._

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.5 LTS (Noble Numbat)
AMD EPYC 9V74, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.401
  [Host]     : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX-512F+CD+BW+DQ+VL+VBMI
  Job-CUVXAR : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX-512F+CD+BW+DQ+VL+VBMI
  ShortRun   : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX-512F+CD+BW+DQ+VL+VBMI

LaunchCount=1
```

<!-- markdownlint-disable MD060 -->

| Method                          | Job        | InvocationCount | IterationCount | RunStrategy | UnrollFactor | WarmupCount | RowCount | Mean         | Error        | StdDev       | Ratio | RatioSD | Gen0     | Gen1     | Gen2     | Allocated  | Alloc Ratio |
|-------------------------------- |----------- |---------------- |--------------- |------------ |------------- |------------ |--------- |-------------:|-------------:|-------------:|------:|--------:|---------:|---------:|---------:|-----------:|------------:|
| **Lodestar_OneHot**                 | **Job-CUVXAR** | **1**               | **20**             | **Throughput**  | **1**            | **5**           | **1000**     |    **168.56 μs** |    **18.773 μs** |    **20.866 μs** |  **1.01** |    **0.17** |        **-** |        **-** |        **-** |   **165.8 KB** |        **1.00** |
| Lodestar_Ordinal                | Job-CUVXAR | 1               | 20             | Throughput  | 1            | 5           | 1000     |    163.41 μs |    16.271 μs |    18.085 μs |  0.98 |    0.15 |        - |        - |        - |   17.53 KB |        0.11 |
| Lodestar_Impute                 | Job-CUVXAR | 1               | 20             | Throughput  | 1            | 5           | 1000     |    118.12 μs |     8.978 μs |     9.979 μs |  0.71 |    0.10 |        - |        - |        - |   93.25 KB |        0.56 |
| MlNet_OneHotEncoding_Fit        | Job-CUVXAR | 1               | 20             | Throughput  | 1            | 5           | 1000     |    276.94 μs |    13.651 μs |    15.174 μs |  1.66 |    0.20 |        - |        - |        - |   34.19 KB |        0.21 |
| MlNet_OneHotEncoding_Read       | Job-CUVXAR | 1               | 20             | Throughput  | 1            | 5           | 1000     |  1,163.02 μs |    26.649 μs |    29.621 μs |  6.99 |    0.78 |        - |        - |        - |  339.88 KB |        2.05 |
| MlNet_ReplaceMissingValues_Read | Job-CUVXAR | 1               | 20             | Throughput  | 1            | 5           | 1000     |    896.04 μs |    37.642 μs |    40.277 μs |  5.39 |    0.63 |        - |        - |        - |  312.61 KB |        1.89 |
|                                 |            |                 |                |             |              |             |          |              |              |              |       |         |          |          |          |            |             |
| Lodestar_OneHot                 | ShortRun   | Default         | 3              | Default     | 16           | 3           | 1000     |    120.89 μs |     8.301 μs |     0.455 μs |  1.00 |    0.00 |  49.9268 |  49.9268 |  49.9268 |  165.37 KB |        1.00 |
| Lodestar_Ordinal                | ShortRun   | Default         | 3              | Default     | 16           | 3           | 1000     |     52.06 μs |    17.949 μs |     0.984 μs |  0.43 |    0.01 |   0.9766 |        - |        - |   16.81 KB |        0.10 |
| Lodestar_Impute                 | ShortRun   | Default         | 3              | Default     | 16           | 3           | 1000     |     19.09 μs |     4.806 μs |     0.263 μs |  0.16 |    0.00 |   5.6458 |   0.1526 |        - |   92.53 KB |        0.56 |
| MlNet_OneHotEncoding_Fit        | ShortRun   | Default         | 3              | Default     | 16           | 3           | 1000     |    717.45 μs | 1,857.705 μs |   101.827 μs |  5.93 |    0.73 |  59.5703 |   7.8125 |        - |  986.36 KB |        5.96 |
| MlNet_OneHotEncoding_Read       | ShortRun   | Default         | 3              | Default     | 16           | 3           | 1000     |    821.44 μs |   131.937 μs |     7.232 μs |  6.79 |    0.06 |  48.8281 |   7.8125 |        - |  793.02 KB |        4.80 |
| MlNet_ReplaceMissingValues_Read | ShortRun   | Default         | 3              | Default     | 16           | 3           | 1000     |    217.85 μs |   231.801 μs |    12.706 μs |  1.80 |    0.09 |  18.5547 |  18.0664 |        - |  292.02 KB |        1.77 |
|                                 |            |                 |                |             |              |             |          |              |              |              |       |         |          |          |          |            |             |
| **Lodestar_OneHot**                 | **Job-CUVXAR** | **1**               | **20**             | **Throughput**  | **1**            | **5**           | **20000**    |  **3,280.86 μs** |   **165.749 μs** |   **170.212 μs** |  **1.00** |    **0.07** |        **-** |        **-** |        **-** | **3283.27 KB** |        **1.00** |
| Lodestar_Ordinal                | Job-CUVXAR | 1               | 20             | Throughput  | 1            | 5           | 20000    |  2,962.82 μs |    26.078 μs |    30.031 μs |  0.91 |    0.05 |        - |        - |        - |  314.41 KB |        0.10 |
| Lodestar_Impute                 | Job-CUVXAR | 1               | 20             | Throughput  | 1            | 5           | 20000    |  1,131.88 μs |    14.778 μs |    15.812 μs |  0.35 |    0.02 |        - |        - |        - | 1844.05 KB |        0.56 |
| MlNet_OneHotEncoding_Fit        | Job-CUVXAR | 1               | 20             | Throughput  | 1            | 5           | 20000    |  2,800.34 μs |    46.401 μs |    51.575 μs |  0.86 |    0.05 |        - |        - |        - |   34.19 KB |        0.01 |
| MlNet_OneHotEncoding_Read       | Job-CUVXAR | 1               | 20             | Throughput  | 1            | 5           | 20000    | 11,669.71 μs |   872.081 μs |   856.500 μs |  3.57 |    0.32 |        - |        - |        - |  448.03 KB |        0.14 |
| MlNet_ReplaceMissingValues_Read | Job-CUVXAR | 1               | 20             | Throughput  | 1            | 5           | 20000    |  9,248.38 μs | 1,509.437 μs | 1,677.736 μs |  2.83 |    0.52 |        - |        - |        - |  442.03 KB |        0.13 |
|                                 |            |                 |                |             |              |             |          |              |              |              |       |         |          |          |          |            |             |
| Lodestar_OneHot                 | ShortRun   | Default         | 3              | Default     | 16           | 3           | 20000    |  2,697.23 μs |   478.399 μs |    26.223 μs |  1.00 |    0.01 | 992.1875 | 992.1875 | 992.1875 | 3290.94 KB |        1.00 |
| Lodestar_Ordinal                | ShortRun   | Default         | 3              | Default     | 16           | 3           | 20000    |  2,440.55 μs |   231.906 μs |    12.712 μs |  0.90 |    0.01 |  89.8438 |  89.8438 |  89.8438 |  314.36 KB |        0.10 |
| Lodestar_Impute                 | ShortRun   | Default         | 3              | Default     | 16           | 3           | 20000    |    584.64 μs |   327.438 μs |    17.948 μs |  0.22 |    0.01 | 321.2891 | 321.2891 | 321.2891 | 1845.96 KB |        0.56 |
| MlNet_OneHotEncoding_Fit        | ShortRun   | Default         | 3              | Default     | 16           | 3           | 20000    |  1,210.80 μs | 1,815.683 μs |    99.524 μs |  0.45 |    0.03 |  29.2969 |   5.8594 |        - |  510.02 KB |        0.15 |
| MlNet_OneHotEncoding_Read       | ShortRun   | Default         | 3              | Default     | 16           | 3           | 20000    |  3,305.34 μs | 1,706.109 μs |    93.518 μs |  1.23 |    0.03 |  39.0625 |   7.8125 |        - |  682.89 KB |        0.21 |
| MlNet_ReplaceMissingValues_Read | ShortRun   | Default         | 3              | Default     | 16           | 3           | 20000    |  2,013.55 μs |   364.846 μs |    19.998 μs |  0.75 |    0.01 |  27.3438 |  11.7188 |        - |  448.67 KB |        0.14 |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.FilteredVectorSearchBenchmarks-report-github

_As of 2026-09-18, measured at commit `a891e078a2dc2531149eba169d905639dfedd3af`._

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

| Method        | Records | Mean        | Error     | StdDev   | Allocated |
|-------------- |-------- |------------:|----------:|---------:|----------:|
| **FilteredTop10** | **10000**   |    **430.9 μs** | **408.10 μs** | **22.37 μs** |    **7.2 KB** |
| Unfiltered    | 10000   |    440.3 μs |  62.56 μs |  3.43 μs |    2.8 KB |
| **FilteredTop10** | **100000**  | **10,649.1 μs** | **634.28 μs** | **34.77 μs** |   **7.21 KB** |
| Unfiltered    | 100000  |  5,498.9 μs | 439.04 μs | 24.07 μs |    2.8 KB |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.FuzzBenchmarks-report-github

_As of 2026-09-18, measured at commit `a891e078a2dc2531149eba169d905639dfedd3af`._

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

| Method         | Mean      | Error      | StdDev   | Ratio | RatioSD | Gen0   | Allocated | Alloc Ratio |
|--------------- |----------:|-----------:|---------:|------:|--------:|-------:|----------:|------------:|
| Ratio          |  83.11 ns |   1.947 ns | 0.107 ns |  1.00 |    0.00 |      - |         - |          NA |
| PartialRatio   | 592.19 ns |   4.131 ns | 0.226 ns |  7.13 |    0.01 |      - |         - |          NA |
| TokenSortRatio | 670.98 ns | 180.865 ns | 9.914 ns |  8.07 |    0.10 | 0.0668 |    1120 B |          NA |
| TokenSetRatio  | 740.12 ns |  95.150 ns | 5.215 ns |  8.91 |    0.06 | 0.0534 |     896 B |          NA |
| WRatio         | 898.64 ns |  74.316 ns | 4.074 ns | 10.81 |    0.04 | 0.0668 |    1120 B |          NA |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.FuzzIncumbentBenchmarks-report-github

_As of 2026-09-18, measured at commit `a891e078a2dc2531149eba169d905639dfedd3af`._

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
| **Lodestar**   | **Ratio**         |    **86.24 ns** |   **4.805 ns** |  **0.263 ns** |  **1.00** |    **0.00** |      **-** |         **-** |          **NA** |
| FuzzySharp | Ratio         |   232.34 ns |   4.148 ns |  0.227 ns |  2.69 |    0.01 | 0.0048 |      80 B |          NA |
|            |               |             |            |           |       |         |        |           |             |
| **Lodestar**   | **PartialRatio**  |   **591.52 ns** |   **0.570 ns** |  **0.031 ns** |  **1.00** |    **0.00** |      **-** |         **-** |          **NA** |
| FuzzySharp | PartialRatio  | 7,836.87 ns | 774.010 ns | 42.426 ns | 13.25 |    0.06 |      - |     160 B |          NA |
|            |               |             |            |           |       |         |        |           |             |
| **Lodestar**   | **TokenSetRatio** |   **717.76 ns** | **227.522 ns** | **12.471 ns** |  **1.00** |    **0.02** | **0.0534** |     **896 B** |        **1.00** |
| FuzzySharp | TokenSetRatio | 1,577.81 ns | 187.264 ns | 10.265 ns |  2.20 |    0.04 | 0.1144 |    1944 B |        2.17 |
|            |               |             |            |           |       |         |        |           |             |
| **Lodestar**   | **WRatio**        |   **900.02 ns** |  **37.805 ns** |  **2.072 ns** |  **1.00** |    **0.00** | **0.0668** |    **1120 B** |        **1.00** |
| FuzzySharp | WRatio        | 3,774.22 ns | 436.502 ns | 23.926 ns |  4.19 |    0.02 | 0.1831 |    3096 B |        2.76 |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.HouseholderQrBenchmarks-report-github

_As of 2026-09-18, measured at commit `a891e078a2dc2531149eba169d905639dfedd3af`._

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

| Method      | Rows  | Mean      | Error     | StdDev    | Gen0     | Gen1     | Gen2     | Allocated |
|------------ |------ |----------:|----------:|----------:|---------:|---------:|---------:|----------:|
| **Householder** | **2000**  |  **1.186 ms** | **0.0732 ms** | **0.0040 ms** | **277.3438** | **267.5781** | **250.0000** |   **1.38 MB** |
| **Householder** | **20000** | **13.477 ms** | **4.1830 ms** | **0.2293 ms** | **984.3750** | **984.3750** | **984.3750** |  **13.74 MB** |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.IndelBenchmarks-report-github

_As of 2026-09-18, measured at commit `a891e078a2dc2531149eba169d905639dfedd3af`._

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

| Method                     | Length | Mean        | Error        | StdDev     | Ratio | RatioSD | Allocated | Alloc Ratio |
|--------------------------- |------- |------------:|-------------:|-----------:|------:|--------:|----------:|------------:|
| **Distance_Utf16**             | **8**      |    **26.47 ns** |     **5.033 ns** |   **0.276 ns** |  **1.00** |    **0.01** |         **-** |          **NA** |
| Distance_CodePoint         | 8      |    27.96 ns |     6.175 ns |   0.338 ns |  1.06 |    0.01 |         - |          NA |
| NormalizedSimilarity_Utf16 | 8      |    22.92 ns |     0.486 ns |   0.027 ns |  0.87 |    0.01 |         - |          NA |
| SubsequenceLength_Utf16    | 8      |    23.02 ns |     0.518 ns |   0.028 ns |  0.87 |    0.01 |         - |          NA |
|                            |        |             |              |            |       |         |           |             |
| **Distance_Utf16**             | **12**     |    **25.01 ns** |     **1.094 ns** |   **0.060 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Distance_CodePoint         | 12     |    28.20 ns |     0.346 ns |   0.019 ns |  1.13 |    0.00 |         - |          NA |
| NormalizedSimilarity_Utf16 | 12     |    27.00 ns |     0.411 ns |   0.023 ns |  1.08 |    0.00 |         - |          NA |
| SubsequenceLength_Utf16    | 12     |    22.80 ns |     0.616 ns |   0.034 ns |  0.91 |    0.00 |         - |          NA |
|                            |        |             |              |            |       |         |           |             |
| **Distance_Utf16**             | **16**     |    **27.85 ns** |     **1.302 ns** |   **0.071 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Distance_CodePoint         | 16     |    31.28 ns |     1.520 ns |   0.083 ns |  1.12 |    0.00 |         - |          NA |
| NormalizedSimilarity_Utf16 | 16     |    28.63 ns |     4.237 ns |   0.232 ns |  1.03 |    0.01 |         - |          NA |
| SubsequenceLength_Utf16    | 16     |    25.82 ns |     0.250 ns |   0.014 ns |  0.93 |    0.00 |         - |          NA |
|                            |        |             |              |            |       |         |           |             |
| **Distance_Utf16**             | **20**     |    **31.17 ns** |     **1.157 ns** |   **0.063 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Distance_CodePoint         | 20     |    33.81 ns |     0.452 ns |   0.025 ns |  1.08 |    0.00 |         - |          NA |
| NormalizedSimilarity_Utf16 | 20     |    30.32 ns |     3.272 ns |   0.179 ns |  0.97 |    0.01 |         - |          NA |
| SubsequenceLength_Utf16    | 20     |    27.12 ns |     1.461 ns |   0.080 ns |  0.87 |    0.00 |         - |          NA |
|                            |        |             |              |            |       |         |           |             |
| **Distance_Utf16**             | **24**     |    **47.57 ns** |     **1.452 ns** |   **0.080 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Distance_CodePoint         | 24     |    51.00 ns |     2.417 ns |   0.133 ns |  1.07 |    0.00 |         - |          NA |
| NormalizedSimilarity_Utf16 | 24     |    48.76 ns |    11.637 ns |   0.638 ns |  1.02 |    0.01 |         - |          NA |
| SubsequenceLength_Utf16    | 24     |    47.16 ns |     1.882 ns |   0.103 ns |  0.99 |    0.00 |         - |          NA |
|                            |        |             |              |            |       |         |           |             |
| **Distance_Utf16**             | **32**     |    **53.72 ns** |     **2.118 ns** |   **0.116 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Distance_CodePoint         | 32     |    57.52 ns |     1.867 ns |   0.102 ns |  1.07 |    0.00 |         - |          NA |
| NormalizedSimilarity_Utf16 | 32     |    57.23 ns |     0.834 ns |   0.046 ns |  1.07 |    0.00 |         - |          NA |
| SubsequenceLength_Utf16    | 32     |    51.09 ns |     6.958 ns |   0.381 ns |  0.95 |    0.01 |         - |          NA |
|                            |        |             |              |            |       |         |           |             |
| **Distance_Utf16**             | **128**    |   **591.97 ns** | **2,718.458 ns** | **149.008 ns** |  **1.05** |    **0.36** |         **-** |          **NA** |
| Distance_CodePoint         | 128    |   327.64 ns |    21.418 ns |   1.174 ns |  0.58 |    0.15 |         - |          NA |
| NormalizedSimilarity_Utf16 | 128    |   314.37 ns |    22.988 ns |   1.260 ns |  0.56 |    0.14 |         - |          NA |
| SubsequenceLength_Utf16    | 128    |   311.51 ns |     2.792 ns |   0.153 ns |  0.55 |    0.14 |         - |          NA |
|                            |        |             |              |            |       |         |           |             |
| **Distance_Utf16**             | **512**    | **3,914.55 ns** |   **212.698 ns** |  **11.659 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Distance_CodePoint         | 512    | 4,111.97 ns |    49.435 ns |   2.710 ns |  1.05 |    0.00 |         - |          NA |
| NormalizedSimilarity_Utf16 | 512    | 3,863.33 ns |    57.097 ns |   3.130 ns |  0.99 |    0.00 |         - |          NA |
| SubsequenceLength_Utf16    | 512    | 3,872.70 ns |   284.685 ns |  15.605 ns |  0.99 |    0.00 |         - |          NA |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.IndelCodePointBenchmarks-report-github

_As of 2026-09-18, measured at commit `a891e078a2dc2531149eba169d905639dfedd3af`._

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
| **Distance_CodePoint** | **20**     |    **331.0 ns** |    **96.85 ns** |   **5.31 ns** |  **1.00** |    **0.02** |         **-** |          **NA** |
| Distance_Utf16     | 20     |    157.9 ns |    23.71 ns |   1.30 ns |  0.48 |    0.01 |         - |          NA |
|                    |        |             |             |           |       |         |           |             |
| **Distance_CodePoint** | **128**    |  **1,956.3 ns** |    **89.84 ns** |   **4.92 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Distance_Utf16     | 128    |  3,987.7 ns |   399.32 ns |  21.89 ns |  2.04 |    0.01 |         - |          NA |
|                    |        |             |             |           |       |         |           |             |
| **Distance_CodePoint** | **512**    | **11,222.1 ns** | **2,614.48 ns** | **143.31 ns** |  **1.00** |    **0.02** |         **-** |          **NA** |
| Distance_Utf16     | 512    | 29,388.5 ns |   386.31 ns |  21.18 ns |  2.62 |    0.03 |         - |          NA |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.KMeansFitIncumbentBenchmarks-report-github

_As of 2026-09-18, measured at commit `a891e078a2dc2531149eba169d905639dfedd3af`._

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
| **Lodestar_Fit**     | **10000x16x16** |   **4,570.4 μs** |    **302.67 μs** |    **16.59 μs** |  **1.00** |    **0.00** | **7.8125** |      **-** | **162.63 KB** |        **1.00** |
| NumFlat_Fit      | 10000x16x16 |  28,614.0 μs |  2,279.88 μs |   124.97 μs |  6.26 |    0.03 |      - |      - |  10.33 KB |        0.06 |
| MetaNumerics_Fit | 10000x16x16 |  73,121.8 μs | 32,717.45 μs | 1,793.35 μs | 16.00 |    0.34 |      - |      - |  41.89 KB |        0.26 |
|                  |             |              |              |             |       |         |        |        |           |             |
| **Lodestar_Fit**     | **10000x2x8**   |     **587.0 μs** |     **70.20 μs** |     **3.85 μs** |  **1.00** |    **0.01** | **8.7891** | **0.9766** | **156.73 KB** |        **1.00** |
| NumFlat_Fit      | 10000x2x8   |   4,247.5 μs |     99.34 μs |     5.44 μs |  7.24 |    0.04 |      - |      - |      3 KB |        0.02 |
| MetaNumerics_Fit | 10000x2x8   |   2,259.2 μs |     76.60 μs |     4.20 μs |  3.85 |    0.02 |      - |      - |  39.57 KB |        0.25 |
|                  |             |              |              |             |       |         |        |        |           |             |
| **Lodestar_Fit**     | **50000x8x32**  |  **22,588.0 μs** |    **303.98 μs** |    **16.66 μs** |  **1.00** |    **0.00** |      **-** |      **-** | **787.79 KB** |        **1.00** |
| NumFlat_Fit      | 50000x8x32  | 349,362.7 μs | 13,590.23 μs |   744.93 μs | 15.47 |    0.03 |      - |      - |  16.29 KB |        0.02 |
| MetaNumerics_Fit | 50000x8x32  | 550,766.7 μs | 81,892.83 μs | 4,488.82 μs | 24.38 |    0.17 |      - |      - | 199.91 KB |        0.25 |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.KMeansLloydIncumbentBenchmarks-report-github

_As of 2026-09-18, measured at commit `a891e078a2dc2531149eba169d905639dfedd3af`._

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

| Method         | Shape       | Mean       | Error      | StdDev    | Ratio | RatioSD | Allocated | Alloc Ratio |
|--------------- |------------ |-----------:|-----------:|----------:|------:|--------:|----------:|------------:|
| **Lodestar_Lloyd** | **10000x16x16** |   **6.001 ms** |  **0.9441 ms** | **0.0518 ms** |  **1.00** |    **0.01** |   **88.7 KB** |        **1.00** |
| NumFlat_Lloyd  | 10000x16x16 |  12.959 ms |  1.8624 ms | 0.1021 ms |  2.16 |    0.02 |  13.58 KB |        0.15 |
|                |             |            |            |           |       |         |           |             |
| **Lodestar_Lloyd** | **10000x2x8**   |  **21.811 ms** |  **3.2140 ms** | **0.1762 ms** |  **1.00** |    **0.01** |  **98.92 KB** |        **1.00** |
| NumFlat_Lloyd  | 10000x2x8   |  97.657 ms | 10.5242 ms | 0.5769 ms |  4.48 |    0.04 |  96.44 KB |        0.97 |
|                |             |            |            |           |       |         |           |             |
| **Lodestar_Lloyd** | **50000x8x32**  |  **59.691 ms** | **23.3436 ms** | **1.2795 ms** |  **1.00** |    **0.03** | **410.24 KB** |        **1.00** |
| NumFlat_Lloyd  | 50000x8x32  | 171.913 ms |  5.4462 ms | 0.2985 ms |  2.88 |    0.05 |  36.47 KB |        0.09 |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.LcsGateBenchmarks-report-github

_As of 2026-09-18, measured at commit `a891e078a2dc2531149eba169d905639dfedd3af`._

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
| **Dp**         | **8**    |   **101.10 ns** |     **4.589 ns** |   **0.252 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Kernel     | 8    |    48.03 ns |     5.381 ns |   0.295 ns |  0.48 |    0.00 |         - |          NA |
| Dp_Cjk     | 8    |   101.74 ns |    21.968 ns |   1.204 ns |  1.01 |    0.01 |         - |          NA |
| Kernel_Cjk | 8    |    82.80 ns |     2.000 ns |   0.110 ns |  0.82 |    0.00 |         - |          NA |
|            |      |             |              |            |       |         |           |             |
| **Dp**         | **12**   |   **171.44 ns** |     **6.978 ns** |   **0.382 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Kernel     | 12   |    53.61 ns |     1.250 ns |   0.069 ns |  0.31 |    0.00 |         - |          NA |
| Dp_Cjk     | 12   |   172.06 ns |    10.517 ns |   0.576 ns |  1.00 |    0.00 |         - |          NA |
| Kernel_Cjk | 12   |    92.18 ns |     3.785 ns |   0.207 ns |  0.54 |    0.00 |         - |          NA |
|            |      |             |              |            |       |         |           |             |
| **Dp**         | **14**   |   **234.38 ns** |   **272.600 ns** |  **14.942 ns** |  **1.00** |    **0.08** |         **-** |          **NA** |
| Kernel     | 14   |    56.84 ns |     0.502 ns |   0.028 ns |  0.24 |    0.01 |         - |          NA |
| Dp_Cjk     | 14   |   215.59 ns |    52.861 ns |   2.898 ns |  0.92 |    0.05 |         - |          NA |
| Kernel_Cjk | 14   |    96.22 ns |     0.836 ns |   0.046 ns |  0.41 |    0.02 |         - |          NA |
|            |      |             |              |            |       |         |           |             |
| **Dp**         | **16**   |   **267.11 ns** |     **1.624 ns** |   **0.089 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Kernel     | 16   |    60.40 ns |     2.813 ns |   0.154 ns |  0.23 |    0.00 |         - |          NA |
| Dp_Cjk     | 16   |   268.24 ns |    15.675 ns |   0.859 ns |  1.00 |    0.00 |         - |          NA |
| Kernel_Cjk | 16   |   101.51 ns |    29.857 ns |   1.637 ns |  0.38 |    0.01 |         - |          NA |
|            |      |             |              |            |       |         |           |             |
| **Dp**         | **18**   |   **512.01 ns** |   **326.776 ns** |  **17.912 ns** |  **1.00** |    **0.04** |         **-** |          **NA** |
| Kernel     | 18   |    65.76 ns |     2.807 ns |   0.154 ns |  0.13 |    0.00 |         - |          NA |
| Dp_Cjk     | 18   |   504.28 ns |   489.212 ns |  26.815 ns |  0.99 |    0.05 |         - |          NA |
| Kernel_Cjk | 18   |   104.33 ns |     0.402 ns |   0.022 ns |  0.20 |    0.01 |         - |          NA |
|            |      |             |              |            |       |         |           |             |
| **Dp**         | **20**   |   **622.50 ns** |    **14.088 ns** |   **0.772 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Kernel     | 20   |    68.07 ns |     1.419 ns |   0.078 ns |  0.11 |    0.00 |         - |          NA |
| Dp_Cjk     | 20   |   628.43 ns |     4.257 ns |   0.233 ns |  1.01 |    0.00 |         - |          NA |
| Kernel_Cjk | 20   |   109.54 ns |     4.982 ns |   0.273 ns |  0.18 |    0.00 |         - |          NA |
|            |      |             |              |            |       |         |           |             |
| **Dp**         | **24**   |   **769.48 ns** |    **17.388 ns** |   **0.953 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Kernel     | 24   |    75.30 ns |     0.936 ns |   0.051 ns |  0.10 |    0.00 |         - |          NA |
| Dp_Cjk     | 24   |   770.32 ns |    60.606 ns |   3.322 ns |  1.00 |    0.00 |         - |          NA |
| Kernel_Cjk | 24   |   123.80 ns |     3.284 ns |   0.180 ns |  0.16 |    0.00 |         - |          NA |
|            |      |             |              |            |       |         |           |             |
| **Dp**         | **32**   | **1,292.61 ns** |   **427.628 ns** |  **23.440 ns** |  **1.00** |    **0.02** |         **-** |          **NA** |
| Kernel     | 32   |    90.82 ns |     2.702 ns |   0.148 ns |  0.07 |    0.00 |         - |          NA |
| Dp_Cjk     | 32   | 1,283.35 ns |   128.264 ns |   7.031 ns |  0.99 |    0.02 |         - |          NA |
| Kernel_Cjk | 32   |   139.98 ns |     1.402 ns |   0.077 ns |  0.11 |    0.00 |         - |          NA |
|            |      |             |              |            |       |         |           |             |
| **Dp**         | **48**   | **2,473.90 ns** | **1,684.420 ns** |  **92.329 ns** |  **1.00** |    **0.05** |         **-** |          **NA** |
| Kernel     | 48   |   114.69 ns |     4.539 ns |   0.249 ns |  0.05 |    0.00 |         - |          NA |
| Dp_Cjk     | 48   | 2,547.68 ns | 1,127.998 ns |  61.829 ns |  1.03 |    0.04 |         - |          NA |
| Kernel_Cjk | 48   |   201.60 ns |    12.027 ns |   0.659 ns |  0.08 |    0.00 |         - |          NA |
|            |      |             |              |            |       |         |           |             |
| **Dp**         | **64**   | **3,987.11 ns** |   **666.333 ns** |  **36.524 ns** |  **1.00** |    **0.01** |         **-** |          **NA** |
| Kernel     | 64   |   134.58 ns |     4.965 ns |   0.272 ns |  0.03 |    0.00 |         - |          NA |
| Dp_Cjk     | 64   | 4,179.08 ns | 3,689.310 ns | 202.224 ns |  1.05 |    0.04 |         - |          NA |
| Kernel_Cjk | 64   |   240.96 ns |     2.530 ns |   0.139 ns |  0.06 |    0.00 |         - |          NA |
|            |      |             |              |            |       |         |           |             |
| **Dp**         | **96**   | **8,781.43 ns** | **3,898.368 ns** | **213.683 ns** |  **1.00** |    **0.03** |         **-** |          **NA** |
| Kernel     | 96   |   280.43 ns |    18.712 ns |   1.026 ns |  0.03 |    0.00 |         - |          NA |
| Dp_Cjk     | 96   | 8,621.57 ns | 4,741.951 ns | 259.922 ns |  0.98 |    0.03 |         - |          NA |
| Kernel_Cjk | 96   |   748.12 ns |     3.678 ns |   0.202 ns |  0.09 |    0.00 |         - |          NA |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.LevenshteinBenchmarks-report-github

_As of 2026-09-18, measured at commit `a891e078a2dc2531149eba169d905639dfedd3af`._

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

| Method                     | Length | Mean         | Error      | StdDev    | Ratio | RatioSD | Allocated | Alloc Ratio |
|--------------------------- |------- |-------------:|-----------:|----------:|------:|--------:|----------:|------------:|
| **Distance_Utf16**             | **8**      |     **21.71 ns** |   **0.409 ns** |  **0.022 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Distance_Utf16_Cjk         | 8      |     21.97 ns |   0.380 ns |  0.021 ns |  1.01 |    0.00 |         - |          NA |
| Distance_CodePoint         | 8      |     97.99 ns |  24.656 ns |  1.351 ns |  4.51 |    0.05 |         - |          NA |
| NormalizedSimilarity_Utf16 | 8      |     22.77 ns |   0.821 ns |  0.045 ns |  1.05 |    0.00 |         - |          NA |
|                            |        |              |            |           |       |         |           |             |
| **Distance_Utf16**             | **64**     |    **242.67 ns** |   **6.817 ns** |  **0.374 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Distance_Utf16_Cjk         | 64     |    311.01 ns |   2.339 ns |  0.128 ns |  1.28 |    0.00 |         - |          NA |
| Distance_CodePoint         | 64     |    552.97 ns |  57.432 ns |  3.148 ns |  2.28 |    0.01 |         - |          NA |
| NormalizedSimilarity_Utf16 | 64     |    245.39 ns |   4.851 ns |  0.266 ns |  1.01 |    0.00 |         - |          NA |
|                            |        |              |            |           |       |         |           |             |
| **Distance_Utf16**             | **128**    |    **775.49 ns** |  **37.424 ns** |  **2.051 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Distance_Utf16_Cjk         | 128    |  1,513.96 ns |  18.390 ns |  1.008 ns |  1.95 |    0.00 |         - |          NA |
| Distance_CodePoint         | 128    |  1,313.94 ns |  53.141 ns |  2.913 ns |  1.69 |    0.01 |         - |          NA |
| NormalizedSimilarity_Utf16 | 128    |    776.48 ns |  30.659 ns |  1.681 ns |  1.00 |    0.00 |         - |          NA |
|                            |        |              |            |           |       |         |           |             |
| **Distance_Utf16**             | **512**    |  **9,658.85 ns** |  **25.334 ns** |  **1.389 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Distance_Utf16_Cjk         | 512    | 14,143.32 ns | 202.785 ns | 11.115 ns |  1.46 |    0.00 |         - |          NA |
| Distance_CodePoint         | 512    | 11,429.69 ns |  61.676 ns |  3.381 ns |  1.18 |    0.00 |         - |          NA |
| NormalizedSimilarity_Utf16 | 512    |  9,690.78 ns |  44.856 ns |  2.459 ns |  1.00 |    0.00 |         - |          NA |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.LevenshteinCodePointBenchmarks-report-github

_As of 2026-09-18, measured at commit `a891e078a2dc2531149eba169d905639dfedd3af`._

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
| **Distance_CodePoint** | **16**     | **32**       |     **275.7 ns** |     **48.97 ns** |     **2.68 ns** |  **1.00** |    **0.01** |         **-** |          **NA** |
| Distance_Utf16     | 16     | 32       |     203.5 ns |      3.39 ns |     0.19 ns |  0.74 |    0.01 |         - |          NA |
|                    |        |          |              |              |             |       |         |           |             |
| **Distance_CodePoint** | **16**     | **512**      |     **271.4 ns** |      **7.75 ns** |     **0.42 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Distance_Utf16     | 16     | 512      |     198.3 ns |      1.91 ns |     0.10 ns |  0.73 |    0.00 |         - |          NA |
|                    |        |          |              |              |             |       |         |           |             |
| **Distance_CodePoint** | **24**     | **32**       |     **364.6 ns** |     **11.16 ns** |     **0.61 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Distance_Utf16     | 24     | 32       |     270.4 ns |      0.83 ns |     0.05 ns |  0.74 |    0.00 |         - |          NA |
|                    |        |          |              |              |             |       |         |           |             |
| **Distance_CodePoint** | **24**     | **512**      |     **342.4 ns** |      **2.80 ns** |     **0.15 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Distance_Utf16     | 24     | 512      |     268.8 ns |      1.93 ns |     0.11 ns |  0.79 |    0.00 |         - |          NA |
|                    |        |          |              |              |             |       |         |           |             |
| **Distance_CodePoint** | **32**     | **32**       |     **418.9 ns** |    **105.53 ns** |     **5.78 ns** |  **1.00** |    **0.02** |         **-** |          **NA** |
| Distance_Utf16     | 32     | 32       |     348.4 ns |    123.01 ns |     6.74 ns |  0.83 |    0.02 |         - |          NA |
|                    |        |          |              |              |             |       |         |           |             |
| **Distance_CodePoint** | **32**     | **512**      |     **414.4 ns** |     **11.03 ns** |     **0.60 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Distance_Utf16     | 32     | 512      |     347.1 ns |      8.80 ns |     0.48 ns |  0.84 |    0.00 |         - |          NA |
|                    |        |          |              |              |             |       |         |           |             |
| **Distance_CodePoint** | **40**     | **32**       |     **483.7 ns** |     **11.21 ns** |     **0.61 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Distance_Utf16     | 40     | 32       |   1,012.2 ns |      7.04 ns |     0.39 ns |  2.09 |    0.00 |         - |          NA |
|                    |        |          |              |              |             |       |         |           |             |
| **Distance_CodePoint** | **40**     | **512**      |     **491.2 ns** |     **40.50 ns** |     **2.22 ns** |  **1.00** |    **0.01** |         **-** |          **NA** |
| Distance_Utf16     | 40     | 512      |   1,015.3 ns |     18.12 ns |     0.99 ns |  2.07 |    0.01 |         - |          NA |
|                    |        |          |              |              |             |       |         |           |             |
| **Distance_CodePoint** | **128**    | **32**       |   **1,568.4 ns** |     **20.73 ns** |     **1.14 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Distance_Utf16     | 128    | 32       |   4,469.6 ns |    626.75 ns |    34.35 ns |  2.85 |    0.02 |         - |          NA |
|                    |        |          |              |              |             |       |         |           |             |
| **Distance_CodePoint** | **128**    | **512**      |   **1,578.7 ns** |    **394.62 ns** |    **21.63 ns** |  **1.00** |    **0.02** |         **-** |          **NA** |
| Distance_Utf16     | 128    | 512      |   4,429.0 ns |    187.45 ns |    10.27 ns |  2.81 |    0.03 |         - |          NA |
|                    |        |          |              |              |             |       |         |           |             |
| **Distance_CodePoint** | **512**    | **32**       |  **12,792.1 ns** |    **529.02 ns** |    **29.00 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Distance_Utf16     | 512    | 32       |  54,353.4 ns |  2,739.45 ns |   150.16 ns |  4.25 |    0.01 |         - |          NA |
|                    |        |          |              |              |             |       |         |           |             |
| **Distance_CodePoint** | **512**    | **512**      | **343,548.8 ns** | **65,193.54 ns** | **3,573.48 ns** |  **1.00** |    **0.01** |         **-** |          **NA** |
| Distance_Utf16     | 512    | 512      |  55,390.1 ns |  2,327.97 ns |   127.60 ns |  0.16 |    0.00 |         - |          NA |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.LevenshteinIncumbentBenchmarks-report-github

_As of 2026-09-18, measured at commit `a891e078a2dc2531149eba169d905639dfedd3af`._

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
| **Lodestar**             | **8**      |      **22.06 ns** |       **0.892 ns** |     **0.049 ns** |  **1.00** |    **0.00** |      **-** |         **-** |          **NA** |
| Fastenshtein         | 8      |      67.07 ns |       5.825 ns |     0.319 ns |  3.04 |    0.01 | 0.0033 |      56 B |          NA |
| Quickenshtein        | 8      |      65.16 ns |       3.278 ns |     0.180 ns |  2.95 |    0.01 |      - |         - |          NA |
| F23_StringSimilarity | 8      |     135.73 ns |      22.365 ns |     1.226 ns |  6.15 |    0.05 | 0.0076 |     128 B |          NA |
|                      |        |               |                |              |       |         |        |           |             |
| **Lodestar**             | **64**     |     **242.74 ns** |       **5.685 ns** |     **0.312 ns** |  **1.00** |    **0.00** |      **-** |         **-** |          **NA** |
| Fastenshtein         | 64     |   3,736.11 ns |     667.138 ns |    36.568 ns | 15.39 |    0.13 | 0.0153 |     280 B |          NA |
| Quickenshtein        | 64     |     991.00 ns |      31.303 ns |     1.716 ns |  4.08 |    0.01 |      - |         - |          NA |
| F23_StringSimilarity | 64     |   7,090.90 ns |     310.392 ns |    17.014 ns | 29.21 |    0.07 | 0.0305 |     576 B |          NA |
|                      |        |               |                |              |       |         |        |           |             |
| **Lodestar**             | **512**    |   **9,672.08 ns** |      **55.574 ns** |     **3.046 ns** |  **1.00** |    **0.00** |      **-** |         **-** |          **NA** |
| Fastenshtein         | 512    | 376,690.43 ns | 142,514.879 ns | 7,811.721 ns | 38.95 |    0.70 |      - |    2072 B |          NA |
| Quickenshtein        | 512    |  27,849.30 ns |     115.549 ns |     6.334 ns |  2.88 |    0.00 |      - |         - |          NA |
| F23_StringSimilarity | 512    | 613,935.12 ns | 157,999.747 ns | 8,660.499 ns | 63.47 |    0.78 |      - |    4161 B |          NA |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.MetaNumericsPcaBenchmarks-report-github

_As of 2026-09-17, measured at commit `a5f400484df38ca0ec04247446d4e85df7013528`._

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

| Method                          | Shape   | Mean          | Error         | StdDev       | Ratio  | RatioSD | Gen0     | Gen1     | Gen2     | Allocated   | Alloc Ratio |
|-------------------------------- |-------- |--------------:|--------------:|-------------:|-------:|--------:|---------:|---------:|---------:|------------:|------------:|
| **Lodestar_ExplainedVarianceRatio** | **2000x10** |     **112.60 μs** |      **7.226 μs** |     **0.396 μs** |   **1.00** |    **0.00** |   **0.1221** |        **-** |        **-** |     **2.38 KB** |        **1.00** |
| MetaNumerics_VarianceFraction   | 2000x10 |  74,332.58 μs | 25,571.647 μs | 1,401.668 μs | 660.17 |   10.97 | 857.1429 | 857.1429 | 857.1429 | 31413.73 KB |   13,226.83 |
|                                 |         |               |               |              |        |         |          |          |          |             |             |
| **Lodestar_ExplainedVarianceRatio** | **2000x50** |   **2,459.89 μs** |     **86.566 μs** |     **4.745 μs** |   **1.00** |    **0.00** |        **-** |        **-** |        **-** |    **42.07 KB** |        **1.00** |
| MetaNumerics_VarianceFraction   | 2000x50 | 349,621.84 μs | 63,079.703 μs | 3,457.611 μs | 142.13 |    1.24 |        - |        - |        - | 32054.48 KB |      762.01 |
|                                 |         |               |               |              |        |         |          |          |          |             |             |
| **Lodestar_ExplainedVarianceRatio** | **200x10**  |      **18.76 μs** |      **0.127 μs** |     **0.007 μs** |   **1.00** |    **0.00** |   **0.1221** |        **-** |        **-** |     **2.38 KB** |        **1.00** |
| MetaNumerics_VarianceFraction   | 200x10  |     721.65 μs |    234.164 μs |    12.835 μs |  38.48 |    0.59 |  99.6094 |  99.6094 |  99.6094 |   329.71 KB |      138.82 |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.MetricsBenchmarks-report-github

_As of 2026-09-18, measured at commit `a891e078a2dc2531149eba169d905639dfedd3af`._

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

| Method         | Samples | Classes | Mean            | Error           | StdDev        | Gen0   | Allocated |
|--------------- |-------- |-------- |----------------:|----------------:|--------------:|-------:|----------:|
| **Matrix**         | **1000**    | **2**       |     **3,425.41 ns** |       **651.76 ns** |     **35.725 ns** | **0.0191** |     **376 B** |
| MatrixWeighted | 1000    | 2       |     5,772.52 ns |       193.29 ns |     10.595 ns | 0.0153 |     376 B |
| AccuracyScore  | 1000    | 2       |        90.98 ns |        29.14 ns |      1.597 ns |      - |         - |
| F1Macro        | 1000    | 2       |     3,427.94 ns |       194.92 ns |     10.684 ns | 0.0305 |     536 B |
| Report         | 1000    | 2       |     5,395.29 ns |       110.66 ns |      6.066 ns | 0.3128 |    5344 B |
| **Matrix**         | **1000**    | **10**      |     **3,183.83 ns** |       **192.72 ns** |     **10.563 ns** | **0.0763** |    **1312 B** |
| MatrixWeighted | 1000    | 10      |     5,712.07 ns |     2,159.87 ns |    118.390 ns | 0.0763 |    1312 B |
| AccuracyScore  | 1000    | 10      |        90.01 ns |        18.91 ns |      1.037 ns |      - |         - |
| F1Macro        | 1000    | 10      |     3,437.58 ns |        80.57 ns |      4.416 ns | 0.1030 |    1728 B |
| Report         | 1000    | 10      |     8,430.31 ns |     2,618.85 ns |    143.548 ns | 0.7324 |   12336 B |
| **Matrix**         | **100000**  | **2**       |   **313,985.49 ns** |     **3,773.35 ns** |    **206.830 ns** |      **-** |     **376 B** |
| MatrixWeighted | 100000  | 2       |   685,416.43 ns |   161,223.49 ns |  8,837.204 ns |      - |     377 B |
| AccuracyScore  | 100000  | 2       |     9,431.60 ns |     2,991.77 ns |    163.989 ns |      - |         - |
| F1Macro        | 100000  | 2       |   316,634.01 ns |    76,237.27 ns |  4,178.822 ns |      - |     536 B |
| Report         | 100000  | 2       |   349,595.64 ns |    14,543.04 ns |    797.153 ns |      - |    5368 B |
| **Matrix**         | **100000**  | **10**      |   **292,248.95 ns** |    **21,540.07 ns** |  **1,180.684 ns** |      **-** |    **1312 B** |
| MatrixWeighted | 100000  | 10      |   744,442.60 ns |   171,837.23 ns |  9,418.979 ns |      - |    1313 B |
| AccuracyScore  | 100000  | 10      |     9,444.79 ns |     1,829.47 ns |    100.279 ns |      - |         - |
| F1Macro        | 100000  | 10      |   311,962.43 ns |    84,352.65 ns |  4,623.653 ns |      - |    1728 B |
| Report         | 100000  | 10      |   298,073.22 ns |    30,162.92 ns |  1,653.332 ns | 0.4883 |   12680 B |
| **Matrix**         | **1000000** | **2**       | **3,274,074.52 ns** |    **17,456.63 ns** |    **956.857 ns** |      **-** |     **379 B** |
| MatrixWeighted | 1000000 | 2       | 6,603,467.90 ns | 1,533,927.75 ns | 84,079.756 ns |      - |     382 B |
| AccuracyScore  | 1000000 | 2       |    95,244.78 ns |     1,768.92 ns |     96.960 ns |      - |         - |
| F1Macro        | 1000000 | 2       | 3,141,133.88 ns |    21,178.90 ns |  1,160.887 ns |      - |     539 B |
| Report         | 1000000 | 2       | 3,322,516.34 ns |   101,429.50 ns |  5,559.693 ns |      - |    5387 B |
| **Matrix**         | **1000000** | **10**      | **2,904,834.88 ns** |    **71,417.00 ns** |  **3,914.607 ns** |      **-** |    **1315 B** |
| MatrixWeighted | 1000000 | 10      | 8,010,249.66 ns |   288,923.95 ns | 15,836.897 ns |      - |    1324 B |
| AccuracyScore  | 1000000 | 10      |    95,013.88 ns |     2,700.62 ns |    148.030 ns |      - |         - |
| F1Macro        | 1000000 | 10      | 2,968,446.10 ns |   399,691.90 ns | 21,908.462 ns |      - |    1731 B |
| Report         | 1000000 | 10      | 2,916,268.56 ns |   153,960.86 ns |  8,439.114 ns |      - |   12723 B |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.MetricsIncumbentBenchmarks-report-github

_As of 2026-09-18, measured at commit `a891e078a2dc2531149eba169d905639dfedd3af`._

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

| Method   | Samples | Request       | Mean           | Error          | StdDev        | Ratio    | RatioSD | Gen0     | Gen1     | Gen2     | Allocated  | Alloc Ratio |
|--------- |-------- |-------------- |---------------:|---------------:|--------------:|---------:|--------:|---------:|---------:|---------:|-----------:|------------:|
| **Lodestar** | **100000**  | **Bundle**        |   **5,344.820 μs** |    **144.7779 μs** |     **7.9358 μs** |     **1.00** |    **0.00** |        **-** |        **-** |        **-** |     **1064 B** |        **1.00** |
| MlNet    | 100000  | Bundle        |  31,297.588 μs |  2,538.2426 μs |   139.1296 μs |     5.86 |    0.02 | 593.7500 | 593.7500 | 593.7500 |  5090172 B |    4,784.00 |
|          |         |               |                |                |               |          |         |          |          |          |            |             |
| **Lodestar** | **100000**  | **AccuracyAlone** |       **9.462 μs** |      **2.0946 μs** |     **0.1148 μs** |     **1.00** |    **0.01** |        **-** |        **-** |        **-** |          **-** |          **NA** |
| MlNet    | 100000  | AccuracyAlone |  30,376.972 μs |  3,623.3027 μs |   198.6054 μs | 3,210.61 |   38.44 | 593.7500 | 593.7500 | 593.7500 |  5090172 B |          NA |
|          |         |               |                |                |               |          |         |          |          |          |            |             |
| **Lodestar** | **1000000** | **Bundle**        |  **91,815.677 μs** | **62,528.6181 μs** | **3,427.4046 μs** |     **1.00** |    **0.05** |        **-** |        **-** |        **-** |          **-** |          **NA** |
| MlNet    | 1000000 | Bundle        | 196,893.734 μs |  1,600.6788 μs |    87.7386 μs |     2.15 |    0.07 |        - |        - |        - | 23228104 B |          NA |
|          |         |               |                |                |               |          |         |          |          |          |            |             |
| **Lodestar** | **1000000** | **AccuracyAlone** |      **94.926 μs** |      **0.6867 μs** |     **0.0376 μs** |     **1.00** |    **0.00** |        **-** |        **-** |        **-** |          **-** |          **NA** |
| MlNet    | 1000000 | AccuracyAlone | 201,663.929 μs | 48,437.7647 μs | 2,655.0373 μs | 2,124.43 |   24.23 |        - |        - |        - | 23228008 B |          NA |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.MultiClassRocAucBenchmarks-report-github

_As of 2026-09-18, measured at commit `a891e078a2dc2531149eba169d905639dfedd3af`._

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

| Method    | Samples | Mean        | Error      | StdDev    | Allocated |
|---------- |-------- |------------:|-----------:|----------:|----------:|
| **OneVsRest** | **100000**  |    **25.97 ms** |   **2.067 ms** |  **0.113 ms** |     **473 B** |
| OneVsOne  | 100000  |    67.44 ms |  47.924 ms |  2.627 ms |  801828 B |
| **OneVsRest** | **1000000** |   **476.22 ms** | **142.401 ms** |  **7.805 ms** |         **-** |
| OneVsOne  | 1000000 | 1,039.27 ms | 510.578 ms | 27.987 ms | 8003648 B |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.MultilabelConfusionMatrixBenchmarks-report-github

_As of 2026-09-18, measured at commit `a891e078a2dc2531149eba169d905639dfedd3af`._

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

| Method           | Rows   | Mean      | Error      | StdDev    | Gen0      | Gen1      | Gen2     | Allocated   |
|----------------- |------- |----------:|-----------:|----------:|----------:|----------:|---------:|------------:|
| PerLabel         | 100000 |  6.158 ms |  2.0967 ms | 0.1149 ms |         - |         - |        - |     6.28 KB |
| PerLabelWeighted | 100000 |  9.777 ms |  1.2499 ms | 0.0685 ms |         - |         - |        - |     6.29 KB |
| PerSample        | 100000 | 52.462 ms | 20.7426 ms | 1.1370 ms | 2600.0000 | 2500.0000 | 800.0000 | 31250.64 KB |
| PerClass         | 100000 |  3.926 ms |  0.0629 ms | 0.0034 ms |         - |         - |        - |     6.43 KB |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.MyersGateBenchmarks-report-github

_As of 2026-09-18, measured at commit `a891e078a2dc2531149eba169d905639dfedd3af`._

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

| Method     | Band | Mean         | Error        | StdDev    | Ratio | RatioSD | Allocated | Alloc Ratio |
|----------- |----- |-------------:|-------------:|----------:|------:|--------:|----------:|------------:|
| **Dp**         | **4**    |     **63.39 ns** |     **0.376 ns** |  **0.021 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Kernel     | 4    |     63.26 ns |     3.011 ns |  0.165 ns |  1.00 |    0.00 |         - |          NA |
| Dp_Cjk     | 4    |     64.75 ns |     1.773 ns |  0.097 ns |  1.02 |    0.00 |         - |          NA |
| Kernel_Cjk | 4    |     63.81 ns |    16.988 ns |  0.931 ns |  1.01 |    0.01 |         - |          NA |
|            |      |              |              |           |       |         |           |             |
| **Dp**         | **6**    |     **94.44 ns** |    **16.030 ns** |  **0.879 ns** |  **1.00** |    **0.01** |         **-** |          **NA** |
| Kernel     | 6    |     67.31 ns |     1.105 ns |  0.061 ns |  0.71 |    0.01 |         - |          NA |
| Dp_Cjk     | 6    |     91.09 ns |     1.056 ns |  0.058 ns |  0.96 |    0.01 |         - |          NA |
| Kernel_Cjk | 6    |    121.04 ns |    13.451 ns |  0.737 ns |  1.28 |    0.01 |         - |          NA |
|            |      |              |              |           |       |         |           |             |
| **Dp**         | **8**    |    **121.39 ns** |     **3.068 ns** |  **0.168 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Kernel     | 8    |     77.87 ns |     0.185 ns |  0.010 ns |  0.64 |    0.00 |         - |          NA |
| Dp_Cjk     | 8    |    122.36 ns |     4.709 ns |  0.258 ns |  1.01 |    0.00 |         - |          NA |
| Kernel_Cjk | 8    |    150.16 ns |    25.207 ns |  1.382 ns |  1.24 |    0.01 |         - |          NA |
|            |      |              |              |           |       |         |           |             |
| **Dp**         | **10**   |    **160.06 ns** |    **11.767 ns** |  **0.645 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Kernel     | 10   |     85.20 ns |     0.591 ns |  0.032 ns |  0.53 |    0.00 |         - |          NA |
| Dp_Cjk     | 10   |    162.92 ns |     6.343 ns |  0.348 ns |  1.02 |    0.00 |         - |          NA |
| Kernel_Cjk | 10   |    129.79 ns |     3.280 ns |  0.180 ns |  0.81 |    0.00 |         - |          NA |
|            |      |              |              |           |       |         |           |             |
| **Dp**         | **12**   |    **209.33 ns** |    **10.922 ns** |  **0.599 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Kernel     | 12   |     93.81 ns |     3.230 ns |  0.177 ns |  0.45 |    0.00 |         - |          NA |
| Dp_Cjk     | 12   |    207.67 ns |     3.195 ns |  0.175 ns |  0.99 |    0.00 |         - |          NA |
| Kernel_Cjk | 12   |    140.35 ns |     5.837 ns |  0.320 ns |  0.67 |    0.00 |         - |          NA |
|            |      |              |              |           |       |         |           |             |
| **Dp**         | **16**   |    **333.68 ns** |    **61.973 ns** |  **3.397 ns** |  **1.00** |    **0.01** |         **-** |          **NA** |
| Kernel     | 16   |    107.49 ns |     3.210 ns |  0.176 ns |  0.32 |    0.00 |         - |          NA |
| Dp_Cjk     | 16   |    328.72 ns |    18.021 ns |  0.988 ns |  0.99 |    0.01 |         - |          NA |
| Kernel_Cjk | 16   |    154.94 ns |    13.611 ns |  0.746 ns |  0.46 |    0.00 |         - |          NA |
|            |      |              |              |           |       |         |           |             |
| **Dp**         | **24**   |    **671.04 ns** |    **53.640 ns** |  **2.940 ns** |  **1.00** |    **0.01** |         **-** |          **NA** |
| Kernel     | 24   |    204.23 ns |    22.454 ns |  1.231 ns |  0.30 |    0.00 |         - |          NA |
| Dp_Cjk     | 24   |    672.70 ns |    25.244 ns |  1.384 ns |  1.00 |    0.00 |         - |          NA |
| Kernel_Cjk | 24   |    190.83 ns |     1.333 ns |  0.073 ns |  0.28 |    0.00 |         - |          NA |
|            |      |              |              |           |       |         |           |             |
| **Dp**         | **32**   |  **1,160.09 ns** |   **333.230 ns** | **18.265 ns** |  **1.00** |    **0.02** |         **-** |          **NA** |
| Kernel     | 32   |    170.50 ns |     1.806 ns |  0.099 ns |  0.15 |    0.00 |         - |          NA |
| Dp_Cjk     | 32   |  1,153.91 ns |     8.963 ns |  0.491 ns |  0.99 |    0.01 |         - |          NA |
| Kernel_Cjk | 32   |    228.43 ns |    31.759 ns |  1.741 ns |  0.20 |    0.00 |         - |          NA |
|            |      |              |              |           |       |         |           |             |
| **Dp**         | **48**   |  **2,538.31 ns** |   **750.931 ns** | **41.161 ns** |  **1.00** |    **0.02** |         **-** |          **NA** |
| Kernel     | 48   |    233.70 ns |     5.812 ns |  0.319 ns |  0.09 |    0.00 |         - |          NA |
| Dp_Cjk     | 48   |  2,511.50 ns |   114.311 ns |  6.266 ns |  0.99 |    0.01 |         - |          NA |
| Kernel_Cjk | 48   |    302.57 ns |     2.884 ns |  0.158 ns |  0.12 |    0.00 |         - |          NA |
|            |      |              |              |           |       |         |           |             |
| **Dp**         | **64**   |  **4,411.89 ns** |   **111.847 ns** |  **6.131 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Kernel     | 64   |    296.84 ns |    25.193 ns |  1.381 ns |  0.07 |    0.00 |         - |          NA |
| Dp_Cjk     | 64   |  4,385.78 ns |    35.613 ns |  1.952 ns |  0.99 |    0.00 |         - |          NA |
| Kernel_Cjk | 64   |    378.12 ns |     5.961 ns |  0.327 ns |  0.09 |    0.00 |         - |          NA |
|            |      |              |              |           |       |         |           |             |
| **Dp**         | **96**   | **10,053.35 ns** |   **253.467 ns** | **13.893 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Kernel     | 96   |    632.62 ns |    32.805 ns |  1.798 ns |  0.06 |    0.00 |         - |          NA |
| Dp_Cjk     | 96   |  9,872.61 ns | 1,070.361 ns | 58.670 ns |  0.98 |    0.01 |         - |          NA |
| Kernel_Cjk | 96   |  1,288.58 ns |    12.216 ns |  0.670 ns |  0.13 |    0.00 |         - |          NA |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.OsaBenchmarks-report-github

_As of 2026-09-18, measured at commit `a891e078a2dc2531149eba169d905639dfedd3af`._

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

| Method             | Length | Mean         | Error        | StdDev     | Ratio | RatioSD | Allocated | Alloc Ratio |
|------------------- |------- |-------------:|-------------:|-----------:|------:|--------:|----------:|------------:|
| **Distance_Utf16**     | **8**      |     **34.42 ns** |     **0.212 ns** |   **0.012 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Distance_CodePoint | 8      |    101.40 ns |     0.501 ns |   0.027 ns |  2.95 |    0.00 |         - |          NA |
|                    |        |              |              |            |       |         |           |             |
| **Distance_Utf16**     | **32**     |    **121.89 ns** |     **0.677 ns** |   **0.037 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Distance_CodePoint | 32     |  1,108.42 ns |    20.364 ns |   1.116 ns |  9.09 |    0.01 |         - |          NA |
|                    |        |              |              |            |       |         |           |             |
| **Distance_Utf16**     | **64**     |    **268.79 ns** |     **9.051 ns** |   **0.496 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Distance_CodePoint | 64     |  5,704.75 ns |   535.903 ns |  29.375 ns | 21.22 |    0.10 |         - |          NA |
|                    |        |              |              |            |       |         |           |             |
| **Distance_Utf16**     | **128**    | **31,267.98 ns** | **1,145.235 ns** |  **62.774 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Distance_CodePoint | 128    | 28,943.20 ns | 8,018.122 ns | 439.500 ns |  0.93 |    0.01 |         - |          NA |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.PartialFitBenchmarks-report-github

_As of 2026-09-18, measured at commit `a891e078a2dc2531149eba169d905639dfedd3af`._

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

| Method                | RowCount | BatchCount | Mean        | Error      | StdDev   | Ratio | Gen0   | Allocated | Alloc Ratio |
|---------------------- |--------- |----------- |------------:|-----------:|---------:|------:|-------:|----------:|------------:|
| **WholeFit**              | **10000**    | **10**         |   **352.17 μs** |  **20.859 μs** | **1.143 μs** |  **1.00** |      **-** |     **576 B** |        **1.00** |
| BatchedFit            | 10000    | 10         |   293.57 μs |  78.319 μs | 4.293 μs |  0.83 |      - |    3680 B |        6.39 |
| SparseFit             | 10000    | 10         |    20.91 μs |   1.969 μs | 0.108 μs |  0.06 | 0.0305 |     576 B |        1.00 |
| DenseFitOfTheSameData | 10000    | 10         |   236.13 μs |   4.382 μs | 0.240 μs |  0.67 |      - |     368 B |        0.64 |
|                       |          |            |             |            |          |       |        |           |             |
| **WholeFit**              | **10000**    | **100**        |   **351.09 μs** |  **22.672 μs** | **1.243 μs** |  **1.00** |      **-** |     **576 B** |        **1.00** |
| BatchedFit            | 10000    | 100        |   470.65 μs |  11.586 μs | 0.635 μs |  1.34 | 1.9531 |   36800 B |       63.89 |
| SparseFit             | 10000    | 100        |    20.86 μs |   1.882 μs | 0.103 μs |  0.06 | 0.0305 |     576 B |        1.00 |
| DenseFitOfTheSameData | 10000    | 100        |   235.93 μs |   4.286 μs | 0.235 μs |  0.67 |      - |     368 B |        0.64 |
|                       |          |            |             |            |          |       |        |           |             |
| **WholeFit**              | **100000**   | **10**         | **3,508.55 μs** |  **53.165 μs** | **2.914 μs** |  **1.00** |      **-** |     **579 B** |        **1.00** |
| BatchedFit            | 100000   | 10         | 2,978.80 μs |  97.214 μs | 5.329 μs |  0.85 |      - |    3683 B |        6.36 |
| SparseFit             | 100000   | 10         |   202.01 μs |  10.840 μs | 0.594 μs |  0.06 |      - |     576 B |        0.99 |
| DenseFitOfTheSameData | 100000   | 10         | 2,362.76 μs |  23.208 μs | 1.272 μs |  0.67 |      - |     371 B |        0.64 |
|                       |          |            |             |            |          |       |        |           |             |
| **WholeFit**              | **100000**   | **100**        | **3,498.90 μs** | **171.311 μs** | **9.390 μs** |  **1.00** |      **-** |     **579 B** |        **1.00** |
| BatchedFit            | 100000   | 100        | 3,795.75 μs | 108.505 μs | 5.948 μs |  1.08 |      - |   36803 B |       63.56 |
| SparseFit             | 100000   | 100        |   202.94 μs |   2.988 μs | 0.164 μs |  0.06 |      - |     576 B |        0.99 |
| DenseFitOfTheSameData | 100000   | 100        | 2,362.24 μs |  11.423 μs | 0.626 μs |  0.68 |      - |     371 B |        0.64 |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.PartialRatioLongNeedleBenchmarks-report-github

_As of 2026-09-18, measured at commit `a891e078a2dc2531149eba169d905639dfedd3af`._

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

| Method      | NeedleLength | Mean         | Error       | StdDev    | Allocated |
|------------ |------------- |-------------:|------------:|----------:|----------:|
| **Embedded**    | **65**           |     **7.622 μs** |   **0.4762 μs** | **0.0261 μs** |         **-** |
| EqualLength | 65           |     2.283 μs |   0.1494 μs | 0.0082 μs |         - |
| **Embedded**    | **128**          |    **28.043 μs** |   **0.2217 μs** | **0.0122 μs** |         **-** |
| EqualLength | 128          |     4.245 μs |   0.0444 μs | 0.0024 μs |         - |
| **Embedded**    | **512**          | **2,301.817 μs** | **137.8336 μs** | **7.5551 μs** |         **-** |
| EqualLength | 512          |    37.224 μs |   0.9052 μs | 0.0496 μs |         - |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.PartitionValidityBenchmarks-report-github

_As of 2026-09-18, measured at commit `a891e078a2dc2531149eba169d905639dfedd3af`._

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

| Method                | Samples | Mean      | Error     | StdDev    | Gen0     | Gen1     | Gen2     | Allocated |
|---------------------- |-------- |----------:|----------:|----------:|---------:|---------:|---------:|----------:|
| DaviesBouldinScore    | 1000000 |  8.232 ms | 0.7368 ms | 0.0404 ms | 140.6250 | 140.6250 | 140.6250 |   3.82 MB |
| CalinskiHarabaszScore | 1000000 | 13.271 ms | 0.6939 ms | 0.0380 ms | 140.6250 | 140.6250 | 140.6250 |   3.82 MB |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.PersistenceBenchmarks-report-github

_As of 2026-09-18, measured at commit `a891e078a2dc2531149eba169d905639dfedd3af`._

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

| Method                 | Mean       | Error       | StdDev     | Gen0     | Gen1     | Gen2     | Allocated   |
|----------------------- |-----------:|------------:|-----------:|---------:|---------:|---------:|------------:|
| VocabTxt               |   3.319 ms |   1.2362 ms |  0.0678 ms | 117.1875 | 113.2813 |  35.1563 |  3711.61 KB |
| TokenizerJsonWordPiece |   8.819 ms |   4.5086 ms |  0.2471 ms | 187.5000 | 171.8750 |  46.8750 |  5852.29 KB |
| TokenizerJsonUnigram   |   8.720 ms |   0.8551 ms |  0.0469 ms |  78.1250 |  62.5000 |  15.6250 |   4748.8 KB |
| SpieceModel            |   3.191 ms |   1.3631 ms |  0.0747 ms | 117.1875 | 113.2813 |  35.1563 |  3440.08 KB |
| TfidfSave              |   1.326 ms |   0.3464 ms |  0.0190 ms |  21.4844 |  15.6250 |  15.6250 |  2137.06 KB |
| TfidfLoad              |   3.530 ms |   0.3426 ms |  0.0188 ms |  85.9375 |  78.1250 |  23.4375 |  2930.51 KB |
| EmbeddingIndexSave     |   3.188 ms |   0.4274 ms |  0.0234 ms | 199.2188 | 195.3125 | 195.3125 | 20349.83 KB |
| EmbeddingIndexLoad     |   3.798 ms |   1.8668 ms |  0.1023 ms | 195.3125 | 156.2500 | 128.9063 | 16094.97 KB |
| EmbeddingIndexSaveFile | 121.273 ms | 468.1440 ms | 25.6606 ms |        - |        - |        - |   323.73 KB |
| EmbeddingIndexLoadGzip |  58.003 ms |   3.8382 ms |  0.2104 ms |        - |        - |        - | 16095.18 KB |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.PrecompiledNormalizerBenchmarks-report-github

_As of 2026-09-18, measured at commit `a891e078a2dc2531149eba169d905639dfedd3af`._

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

| Method             | Mean     | Error    | StdDev   | Gen0     | Allocated |
|------------------- |---------:|---------:|---------:|---------:|----------:|
| NormalizeDocuments | 11.45 ms | 0.350 ms | 0.019 ms | 171.8750 |   2.75 MB |
| EncodeDocuments    | 49.87 ms | 6.539 ms | 0.358 ms | 454.5455 |   8.19 MB |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.PrincipalComponentVarianceBenchmarks-report-github

_As of 2026-09-18, measured at commit `a891e078a2dc2531149eba169d905639dfedd3af`._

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

| Method                     | Shape   | Mean         | Error      | StdDev    | Ratio | RatioSD | Gen0     | Gen1     | Gen2     | Allocated | Alloc Ratio |
|--------------------------- |-------- |-------------:|-----------:|----------:|------:|--------:|---------:|---------:|---------:|----------:|------------:|
| **Lodestar_ExplainedVariance** | **100x200** |  **7,642.42 μs** | **290.281 μs** | **15.911 μs** |  **1.00** |    **0.00** |  **46.8750** |  **46.8750** |  **46.8750** | **318.28 KB** |        **1.00** |
| NumFlat_Pca                | 100x200 | 12,665.15 μs | 119.500 μs |  6.550 μs |  1.66 |    0.00 | 187.5000 | 187.5000 | 187.5000 | 628.54 KB |        1.97 |
|                            |         |              |            |           |       |         |          |          |          |           |             |
| **Lodestar_ExplainedVariance** | **2000x10** |    **113.99 μs** |   **6.497 μs** |  **0.356 μs** |  **1.00** |    **0.00** |   **0.1221** |        **-** |        **-** |   **2.38 KB** |        **1.00** |
| NumFlat_Pca                | 2000x10 |    151.78 μs |  14.784 μs |  0.810 μs |  1.33 |    0.01 |        - |        - |        - |   1.94 KB |        0.82 |
|                            |         |              |            |           |       |         |          |          |          |           |             |
| **Lodestar_ExplainedVariance** | **2000x50** |  **2,482.33 μs** | **115.125 μs** |  **6.310 μs** |  **1.00** |    **0.00** |        **-** |        **-** |        **-** |  **42.07 KB** |        **1.00** |
| NumFlat_Pca                | 2000x50 |  2,200.68 μs |  64.983 μs |  3.562 μs |  0.89 |    0.00 |        - |        - |        - |  40.07 KB |        0.95 |
|                            |         |              |            |           |       |         |          |          |          |           |             |
| **Lodestar_ExplainedVariance** | **200x10**  |     **19.04 μs** |   **5.131 μs** |  **0.281 μs** |  **1.00** |    **0.02** |   **0.1221** |        **-** |        **-** |   **2.38 KB** |        **1.00** |
| NumFlat_Pca                | 200x10  |     21.19 μs |   0.746 μs |  0.041 μs |  1.11 |    0.01 |   0.0916 |        - |        - |   1.94 KB |        0.82 |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.ProcessExtractBenchmarks-report-github

_As of 2026-09-18, measured at commit `a891e078a2dc2531149eba169d905639dfedd3af`._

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

| Method     | Limit | Mean     | Error     | StdDev    | Ratio | Allocated | Alloc Ratio |
|----------- |------ |---------:|----------:|----------:|------:|----------:|------------:|
| **Extract**    | **1**     | **5.554 ms** | **0.0394 ms** | **0.0022 ms** |  **1.00** |     **118 B** |        **1.00** |
| ExtractOne | 1     | 5.602 ms | 0.0545 ms | 0.0030 ms |  1.01 |         - |        0.00 |
|            |       |          |           |           |       |           |             |
| **Extract**    | **5**     | **5.580 ms** | **1.1926 ms** | **0.0654 ms** |  **1.00** |     **212 B** |        **1.00** |
| ExtractOne | 5     | 5.605 ms | 0.0296 ms | 0.0016 ms |  1.00 |         - |        0.00 |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.QgramBenchmarks-report-github

_As of 2026-09-18, measured at commit `a891e078a2dc2531149eba169d905639dfedd3af`._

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

| Method            | Q | Mean     | Error     | StdDev    | Gen0   | Allocated |
|------------------ |-- |---------:|----------:|----------:|-------:|----------:|
| **JaccardSimilarity** | **1** | **3.905 μs** | **0.3644 μs** | **0.0200 μs** | **0.0076** |     **192 B** |
| **JaccardSimilarity** | **3** | **4.783 μs** | **0.3388 μs** | **0.0186 μs** | **0.0076** |     **192 B** |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.RankingMetricsBenchmarks-report-github

_As of 2026-09-18, measured at commit `a891e078a2dc2531149eba169d905639dfedd3af`._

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

| Method                            | Rows   | Mean      | Error     | StdDev    | Gen0    | Gen1    | Gen2    | Allocated |
|---------------------------------- |------- |----------:|----------:|----------:|--------:|--------:|--------:|----------:|
| NdcgTieAveraged                   | 100000 | 31.576 ms | 2.2916 ms | 0.1256 ms |       - |       - |       - |  800342 B |
| NdcgIgnoringTies                  | 100000 | 29.901 ms | 3.7302 ms | 0.2045 ms |       - |       - |       - |  800319 B |
| DcgTieAveraged                    | 100000 | 18.356 ms | 0.3346 ms | 0.0183 ms |       - |       - |       - |  800215 B |
| ReciprocalRankScore               | 100000 | 15.587 ms | 1.0228 ms | 0.0561 ms |       - |       - |       - |     180 B |
| CoverageErrorScore                | 100000 |  5.115 ms | 0.2242 ms | 0.0123 ms | 15.6250 | 15.6250 | 15.6250 |  800271 B |
| LabelRankingAveragePrecisionScore | 100000 | 45.946 ms | 0.5858 ms | 0.0321 ms |       - |       - |       - |         - |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.RatcliffObershelpBenchmarks-report-github

_As of 2026-09-18, measured at commit `a891e078a2dc2531149eba169d905639dfedd3af`._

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

| Method                   | Length | Mean         | Error       | StdDev    | Ratio | RatioSD | Allocated | Alloc Ratio |
|------------------------- |------- |-------------:|------------:|----------:|------:|--------:|----------:|------------:|
| **Similarity_Containment**   | **64**     |     **321.8 ns** |     **5.30 ns** |   **0.29 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Similarity_NearDuplicate | 64     |   4,191.2 ns |   382.79 ns |  20.98 ns | 13.03 |    0.06 |         - |          NA |
|                          |        |              |             |           |       |         |           |             |
| **Similarity_Containment**   | **512**    |  **15,856.7 ns** |    **52.63 ns** |   **2.88 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Similarity_NearDuplicate | 512    | 453,392.9 ns | 5,778.17 ns | 316.72 ns | 28.59 |    0.02 |         - |          NA |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.RegressionMetricsBenchmarks-report-github

_As of 2026-09-18, measured at commit `a891e078a2dc2531149eba169d905639dfedd3af`._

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
| **Mse**      | **100000**  |    **37.13 μs** |   **0.539 μs** |  **0.030 μs** |        **-** |        **-** |        **-** |         **-** |
| Mae      | 100000  |    36.50 μs |   2.164 μs |  0.119 μs |        - |        - |        - |         - |
| R2Score  | 100000  |    95.34 μs |   3.002 μs |  0.165 μs |        - |        - |        - |      64 B |
| MedianAe | 100000  |   404.13 μs | 158.998 μs |  8.715 μs | 199.7070 | 199.7070 | 199.7070 |  800186 B |
| **Mse**      | **1000000** |   **369.35 μs** |   **3.872 μs** |  **0.212 μs** |        **-** |        **-** |        **-** |         **-** |
| Mae      | 1000000 |   364.57 μs |   9.979 μs |  0.547 μs |        - |        - |        - |         - |
| R2Score  | 1000000 |   951.79 μs |  33.806 μs |  1.853 μs |        - |        - |        - |      65 B |
| MedianAe | 1000000 | 4,578.50 μs | 451.445 μs | 24.745 μs | 320.3125 | 320.3125 | 320.3125 | 8000269 B |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.RobustScalerSparseBenchmarks-report-github

_As of 2026-09-18, measured at commit `a891e078a2dc2531149eba169d905639dfedd3af`._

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

| Method | Shape        | Mean     | Error    | StdDev   | Gen0    | Gen1    | Gen2    | Allocated |
|------- |------------- |---------:|---------:|---------:|--------:|--------:|--------:|----------:|
| **Fit**    | **2000x2000x20** | **20.34 ms** | **6.130 ms** | **0.336 ms** | **93.7500** | **93.7500** | **93.7500** | **359.63 KB** |
| **Fit**    | **500x20000x5**  | **34.53 ms** | **1.948 ms** | **0.107 ms** |       **-** |       **-** |       **-** | **336.16 KB** |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.ScalerIncumbentBenchmarks-report-github

_As of 2026-09-18, measured at commit `a891e078a2dc2531149eba169d905639dfedd3af`._

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.5 LTS (Noble Numbat)
AMD EPYC 9V74, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.401
  [Host]     : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX-512F+CD+BW+DQ+VL+VBMI
  Job-XXABJY : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX-512F+CD+BW+DQ+VL+VBMI
  ShortRun   : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX-512F+CD+BW+DQ+VL+VBMI

LaunchCount=1
```

<!-- markdownlint-disable MD060 -->

| Method                            | Job        | InvocationCount | IterationCount | RunStrategy | UnrollFactor | WarmupCount | RowCount | Mean         | Error        | StdDev       | Median       | Ratio | RatioSD | Gen0     | Gen1     | Gen2     | Allocated  | Alloc Ratio |
|---------------------------------- |----------- |---------------- |--------------- |------------ |------------- |------------ |--------- |-------------:|-------------:|-------------:|-------------:|------:|--------:|---------:|---------:|---------:|-----------:|------------:|
| **Lodestar_MinMax**                   | **Job-XXABJY** | **1**               | **20**             | **Throughput**  | **1**            | **5**           | **1000**     |     **90.66 μs** |     **8.221 μs** |     **8.796 μs** |     **88.84 μs** |  **1.01** |    **0.13** |        **-** |        **-** |        **-** |   **79.59 KB** |        **1.00** |
| Lodestar_MaxAbs                   | Job-XXABJY | 1               | 20             | Throughput  | 1            | 5           | 1000     |    101.62 μs |    29.789 μs |    34.305 μs |     80.72 μs |  1.13 |    0.39 |        - |        - |        - |   79.14 KB |        0.99 |
| Lodestar_Robust                   | Job-XXABJY | 1               | 20             | Throughput  | 1            | 5           | 1000     |  1,600.77 μs |    19.993 μs |    23.023 μs |  1,602.53 μs | 17.81 |    1.62 |        - |        - |        - |  157.51 KB |        1.98 |
| Lodestar_Standard                 | Job-XXABJY | 1               | 20             | Throughput  | 1            | 5           | 1000     |     93.63 μs |     7.704 μs |     7.912 μs |     96.14 μs |  1.04 |    0.13 |        - |        - |        - |   79.66 KB |        1.00 |
| MlNet_NormalizeMinMax_Fit         | Job-XXABJY | 1               | 20             | Throughput  | 1            | 5           | 1000     |    319.10 μs |    16.793 μs |    19.338 μs |    318.44 μs |  3.55 |    0.38 |        - |        - |        - |     9.3 KB |        0.12 |
| MlNet_NormalizeMinMax_Read        | Job-XXABJY | 1               | 20             | Throughput  | 1            | 5           | 1000     |  1,599.07 μs |    59.201 μs |    60.795 μs |  1,600.51 μs | 17.79 |    1.73 |        - |        - |        - |  324.07 KB |        4.07 |
| MlNet_NormalizeRobustScaling_Read | Job-XXABJY | 1               | 20             | Throughput  | 1            | 5           | 1000     |  4,305.55 μs |    75.192 μs |    77.217 μs |  4,294.18 μs | 47.89 |    4.40 |        - |        - |        - |  432.68 KB |        5.44 |
|                                   |            |                 |                |             |              |             |          |              |              |              |              |       |         |          |          |          |            |             |
| Lodestar_MinMax                   | ShortRun   | Default         | 3              | Default     | 16           | 3           | 1000     |     32.57 μs |     3.964 μs |     0.217 μs |     32.52 μs |  1.00 |    0.01 |   4.7607 |        - |        - |   78.87 KB |        1.00 |
| Lodestar_MaxAbs                   | ShortRun   | Default         | 3              | Default     | 16           | 3           | 1000     |     33.61 μs |     1.869 μs |     0.102 μs |     33.56 μs |  1.03 |    0.01 |   4.7607 |        - |        - |    78.4 KB |        0.99 |
| Lodestar_Robust                   | ShortRun   | Default         | 3              | Default     | 16           | 3           | 1000     |    303.35 μs |   165.880 μs |     9.092 μs |    303.20 μs |  9.31 |    0.25 |   9.2773 |        - |        - |  156.79 KB |        1.99 |
| Lodestar_Standard                 | ShortRun   | Default         | 3              | Default     | 16           | 3           | 1000     |     39.52 μs |     2.315 μs |     0.127 μs |     39.57 μs |  1.21 |    0.01 |   4.7607 |        - |        - |   78.45 KB |        0.99 |
| MlNet_NormalizeMinMax_Fit         | ShortRun   | Default         | 3              | Default     | 16           | 3           | 1000     |  1,174.85 μs | 3,349.653 μs |   183.606 μs |  1,179.70 μs | 36.07 |    4.89 |  83.4961 |   7.3242 |        - |  1366.2 KB |       17.32 |
| MlNet_NormalizeMinMax_Read        | ShortRun   | Default         | 3              | Default     | 16           | 3           | 1000     |    873.77 μs | 1,150.880 μs |    63.084 μs |    867.29 μs | 26.83 |    1.68 |  39.0625 |   1.9531 |        - |  639.09 KB |        8.10 |
| MlNet_NormalizeRobustScaling_Read | ShortRun   | Default         | 3              | Default     | 16           | 3           | 1000     |  1,322.84 μs |   165.955 μs |     9.097 μs |  1,322.91 μs | 40.62 |    0.34 |  46.8750 |   1.9531 |        - |  777.16 KB |        9.85 |
|                                   |            |                 |                |             |              |             |          |              |              |              |              |       |         |          |          |          |            |             |
| **Lodestar_MinMax**                   | **Job-XXABJY** | **1**               | **20**             | **Throughput**  | **1**            | **5**           | **20000**    |  **1,136.59 μs** |     **9.557 μs** |    **10.226 μs** |  **1,137.30 μs** |  **1.00** |    **0.01** |        **-** |        **-** |        **-** | **1563.96 KB** |       **1.000** |
| Lodestar_MaxAbs                   | Job-XXABJY | 1               | 20             | Throughput  | 1            | 5           | 20000    |  1,105.73 μs |    39.481 μs |    45.467 μs |  1,089.43 μs |  0.97 |    0.04 |        - |        - |        - | 1563.52 KB |       1.000 |
| Lodestar_Robust                   | Job-XXABJY | 1               | 20             | Throughput  | 1            | 5           | 20000    | 13,728.03 μs |    41.130 μs |    44.008 μs | 13,734.71 μs | 12.08 |    0.11 |        - |        - |        - | 3126.26 KB |       1.999 |
| Lodestar_Standard                 | Job-XXABJY | 1               | 20             | Throughput  | 1            | 5           | 20000    |  1,318.76 μs |    41.324 μs |    47.589 μs |  1,308.60 μs |  1.16 |    0.04 |        - |        - |        - | 1564.03 KB |       1.000 |
| MlNet_NormalizeMinMax_Fit         | Job-XXABJY | 1               | 20             | Throughput  | 1            | 5           | 20000    |  4,838.90 μs |    36.384 μs |    38.931 μs |  4,840.75 μs |  4.26 |    0.05 |        - |        - |        - |     9.3 KB |       0.006 |
| MlNet_NormalizeMinMax_Read        | Job-XXABJY | 1               | 20             | Throughput  | 1            | 5           | 20000    | 15,960.84 μs | 5,484.968 μs | 6,316.497 μs | 18,524.97 μs | 14.04 |    5.43 |        - |        - |        - |  507.77 KB |       0.325 |
| MlNet_NormalizeRobustScaling_Read | Job-XXABJY | 1               | 20             | Throughput  | 1            | 5           | 20000    | 16,773.49 μs |    95.343 μs |   109.798 μs | 16,770.33 μs | 14.76 |    0.16 |        - |        - |        - | 4180.48 KB |       2.673 |
|                                   |            |                 |                |             |              |             |          |              |              |              |              |       |         |          |          |          |            |             |
| Lodestar_MinMax                   | ShortRun   | Default         | 3              | Default     | 16           | 3           | 20000    |  1,300.48 μs | 2,283.203 μs |   125.150 μs |  1,353.15 μs |  1.01 |    0.12 | 332.0313 | 332.0313 | 332.0313 | 1564.31 KB |        1.00 |
| Lodestar_MaxAbs                   | ShortRun   | Default         | 3              | Default     | 16           | 3           | 20000    |  1,068.66 μs | 2,760.309 μs |   151.302 μs |  1,125.51 μs |  0.83 |    0.13 | 332.0313 | 332.0313 | 332.0313 | 1562.99 KB |        1.00 |
| Lodestar_Robust                   | ShortRun   | Default         | 3              | Default     | 16           | 3           | 20000    | 12,932.05 μs |   469.203 μs |    25.719 μs | 12,922.72 μs | 10.01 |    0.88 | 890.6250 | 890.6250 | 890.6250 | 3126.11 KB |        2.00 |
| Lodestar_Standard                 | ShortRun   | Default         | 3              | Default     | 16           | 3           | 20000    |  1,160.53 μs |   782.956 μs |    42.916 μs |  1,163.32 μs |  0.90 |    0.08 | 332.0313 | 332.0313 | 332.0313 | 1563.04 KB |        1.00 |
| MlNet_NormalizeMinMax_Fit         | ShortRun   | Default         | 3              | Default     | 16           | 3           | 20000    |  1,272.68 μs | 1,772.557 μs |    97.160 μs |  1,270.95 μs |  0.99 |    0.11 |  41.0156 |   6.8359 |        - |  686.19 KB |        0.44 |
| MlNet_NormalizeMinMax_Read        | ShortRun   | Default         | 3              | Default     | 16           | 3           | 20000    |  3,513.93 μs |   743.801 μs |    40.770 μs |  3,504.00 μs |  2.72 |    0.24 |  39.0625 |        - |        - |  667.71 KB |        0.43 |
| MlNet_NormalizeRobustScaling_Read | ShortRun   | Default         | 3              | Default     | 16           | 3           | 20000    | 17,037.89 μs | 2,034.274 μs |   111.505 μs | 17,033.43 μs | 13.19 |    1.16 | 250.0000 | 125.0000 |        - | 4198.56 KB |        2.68 |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.SentencePieceBpeLineageBenchmarks-report-github

_As of 2026-09-18, measured at commit `a891e078a2dc2531149eba169d905639dfedd3af`._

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

| Method          | Model   | Mean     | Error     | StdDev  | Gen0      | Allocated |
|---------------- |-------- |---------:|----------:|--------:|----------:|----------:|
| **EncodeDocuments** | **Llama2**  | **125.3 ms** |  **23.35 ms** | **1.28 ms** | **2200.0000** |  **37.05 MB** |
| **EncodeDocuments** | **Mistral** | **119.0 ms** | **123.25 ms** | **6.76 ms** | **2200.0000** |  **37.03 MB** |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.SilhouetteBenchmarks-report-github

_As of 2026-09-18, measured at commit `a891e078a2dc2531149eba169d905639dfedd3af`._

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

| Method    | Samples | Mean      | Error     | StdDev   | Gen0    | Gen1    | Gen2    | Allocated |
|---------- |-------- |----------:|----------:|---------:|--------:|--------:|--------:|----------:|
| **PerSample** | **2000**    |  **20.07 ms** |  **1.847 ms** | **0.101 ms** | **31.2500** | **31.2500** | **31.2500** | **148.75 KB** |
| **PerSample** | **5000**    | **135.23 ms** | **12.064 ms** | **0.661 ms** |       **-** |       **-** |       **-** | **371.54 KB** |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.SimilaritySketchBenchmarks-report-github

_As of 2026-09-18, measured at commit `a891e078a2dc2531149eba169d905639dfedd3af`._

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

| Method               | Documents | Permutations | Mean       | Error       | StdDev    | Ratio | Gen0      | Gen1      | Gen2     | Allocated    | Alloc Ratio |
|--------------------- |---------- |------------- |-----------:|------------:|----------:|------:|----------:|----------:|---------:|-------------:|------------:|
| **ExactPairwise**        | **500**       | **64**           |  **43.357 ms** |   **0.9943 ms** | **0.0545 ms** |  **1.00** |  **416.6667** |         **-** |        **-** |    **8152.4 KB** |        **1.00** |
| SketchThenVerify     | 500       | 64           |   9.864 ms |   5.0704 ms | 0.2779 ms |  0.23 |  171.8750 |  156.2500 |  78.1250 |   2492.48 KB |        0.31 |
| SignaturesOnly       | 500       | 64           |   7.926 ms |   0.6025 ms | 0.0330 ms |  0.18 |   15.6250 |         - |        - |    304.74 KB |        0.04 |
| AffineSignaturesOnly | 500       | 64           |   5.314 ms |   0.3472 ms | 0.0190 ms |  0.12 |   15.6250 |         - |        - |    305.28 KB |        0.04 |
| FingerprintsOnly     | 500       | 64           |   9.442 ms |   3.1494 ms | 0.1726 ms |  0.22 |   15.6250 |         - |        - |     429.7 KB |        0.05 |
|                      |           |              |            |             |           |       |           |           |          |              |             |
| **ExactPairwise**        | **500**       | **128**          |  **43.941 ms** |   **0.7087 ms** | **0.0388 ms** |  **1.00** |  **416.6667** |         **-** |        **-** |    **8152.4 KB** |        **1.00** |
| SketchThenVerify     | 500       | 128          |  11.391 ms |   0.6122 ms | 0.0336 ms |  0.26 |  312.5000 |  312.5000 | 218.7500 |   4538.23 KB |        0.56 |
| SignaturesOnly       | 500       | 128          |   8.159 ms |   0.7363 ms | 0.0404 ms |  0.19 |   15.6250 |         - |        - |    429.74 KB |        0.05 |
| AffineSignaturesOnly | 500       | 128          |   5.697 ms |   0.2860 ms | 0.0157 ms |  0.13 |   23.4375 |         - |        - |    430.78 KB |        0.05 |
| FingerprintsOnly     | 500       | 128          |   8.316 ms |   3.4236 ms | 0.1877 ms |  0.19 |   15.6250 |         - |        - |     429.7 KB |        0.05 |
|                      |           |              |            |             |           |       |           |           |          |              |             |
| **ExactPairwise**        | **2000**      | **64**           | **765.943 ms** | **105.4385 ms** | **5.7794 ms** |  **1.00** | **7000.0000** |         **-** |        **-** | **126360.09 KB** |       **1.000** |
| SketchThenVerify     | 2000      | 64           |  37.194 ms |   4.2677 ms | 0.2339 ms |  0.05 |  928.5714 |  928.5714 | 500.0000 |  10165.66 KB |       0.080 |
| SignaturesOnly       | 2000      | 64           |  27.157 ms |   4.1758 ms | 0.2289 ms |  0.04 |   62.5000 |         - |        - |   1218.81 KB |       0.010 |
| AffineSignaturesOnly | 2000      | 64           |  20.989 ms |   0.6802 ms | 0.0373 ms |  0.03 |   62.5000 |         - |        - |   1219.36 KB |       0.010 |
| FingerprintsOnly     | 2000      | 64           |  33.278 ms |  12.7685 ms | 0.6999 ms |  0.04 |   66.6667 |         - |        - |    1718.8 KB |       0.014 |
|                      |           |              |            |             |           |       |           |           |          |              |             |
| **ExactPairwise**        | **2000**      | **128**          | **761.298 ms** |  **11.6432 ms** | **0.6382 ms** |  **1.00** | **7000.0000** |         **-** |        **-** | **126360.09 KB** |        **1.00** |
| SketchThenVerify     | 2000      | 128          |  51.470 ms |  10.1024 ms | 0.5537 ms |  0.07 | 1600.0000 | 1600.0000 | 800.0000 |  18495.59 KB |        0.15 |
| SignaturesOnly       | 2000      | 128          |  37.271 ms |   0.4235 ms | 0.0232 ms |  0.05 |   71.4286 |         - |        - |   1718.84 KB |        0.01 |
| AffineSignaturesOnly | 2000      | 128          |  21.781 ms |   1.4407 ms | 0.0790 ms |  0.03 |   93.7500 |         - |        - |   1719.86 KB |        0.01 |
| FingerprintsOnly     | 2000      | 128          |  37.315 ms |   3.1606 ms | 0.1732 ms |  0.05 |   71.4286 |         - |        - |    1718.8 KB |        0.01 |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.SplitterIncumbentBenchmarks-report-github

_As of 2026-09-18, measured at commit `a891e078a2dc2531149eba169d905639dfedd3af`._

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

| Method                          | SampleCount | Mean          | Error        | StdDev      | Ratio | RatioSD | Gen0     | Gen1     | Gen2     | Allocated  | Alloc Ratio |
|-------------------------------- |------------ |--------------:|-------------:|------------:|------:|--------:|---------:|---------:|---------:|-----------:|------------:|
| **Lodestar_KFold**                  | **10000**       |     **70.666 μs** |    **10.757 μs** |   **0.5896 μs** |  **1.00** |    **0.01** |  **16.6016** |   **6.5918** |        **-** |  **273.94 KB** |        **1.00** |
| Lodestar_StratifiedKFold        | 10000       |    169.591 μs |    23.268 μs |   1.2754 μs |  2.40 |    0.02 |  19.0430 |   4.6387 |        - |  313.53 KB |        1.14 |
| Lodestar_TrainTest              | 10000       |      3.882 μs |     3.135 μs |   0.1719 μs |  0.05 |    0.00 |   2.3880 |   0.2594 |        - |   39.14 KB |        0.14 |
| MlNet_CrossValidationSplit      | 10000       |    202.682 μs |    41.347 μs |   2.2663 μs |  2.87 |    0.03 |   2.4414 |   0.9766 |        - |   40.55 KB |        0.15 |
| MlNet_CrossValidationSplit_Read | 10000       |  4,223.629 μs |   292.266 μs |  16.0201 μs | 59.77 |    0.47 |   7.8125 |        - |        - |  149.06 KB |        0.54 |
| MlNet_TrainTestSplit            | 10000       |     38.016 μs |    13.876 μs |   0.7606 μs |  0.54 |    0.01 |   0.7324 |   0.3052 |        - |   12.55 KB |        0.05 |
| MlNet_TrainTestSplit_Read       | 10000       |    824.551 μs |   359.292 μs |  19.6940 μs | 11.67 |    0.26 |   1.9531 |        - |        - |   34.26 KB |        0.13 |
|                                 |             |               |              |             |       |         |          |          |          |            |             |
| **Lodestar_KFold**                  | **100000**      |    **869.128 μs** |   **183.051 μs** |  **10.0336 μs** |  **1.00** |    **0.01** | **420.8984** | **406.2500** | **396.4844** | **2738.09 KB** |       **1.000** |
| Lodestar_StratifiedKFold        | 100000      |  1,985.105 μs |   185.785 μs |  10.1835 μs |  2.28 |    0.02 | 589.8438 | 576.1719 | 566.4063 | 3130.64 KB |       1.143 |
| Lodestar_TrainTest              | 100000      |     66.617 μs |    64.451 μs |   3.5328 μs |  0.08 |    0.00 |  50.9033 |  50.9033 |  50.9033 |  391.12 KB |       0.143 |
| MlNet_CrossValidationSplit      | 100000      |    201.923 μs |     9.830 μs |   0.5388 μs |  0.23 |    0.00 |   2.4414 |   0.7324 |        - |   40.55 KB |       0.015 |
| MlNet_CrossValidationSplit_Read | 100000      | 34,584.716 μs | 8,325.512 μs | 456.3494 μs | 39.80 |    0.60 |        - |        - |        - |  148.74 KB |       0.054 |
| MlNet_TrainTestSplit            | 100000      |     38.166 μs |     3.861 μs |   0.2116 μs |  0.04 |    0.00 |   0.7324 |   0.2441 |        - |   12.55 KB |       0.005 |
| MlNet_TrainTestSplit_Read       | 100000      |  5,972.243 μs |   587.134 μs |  32.1828 μs |  6.87 |    0.08 |        - |        - |        - |   34.17 KB |       0.012 |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.StopWordBenchmarks-report-github

_As of 2026-09-18, measured at commit `a891e078a2dc2531149eba169d905639dfedd3af`._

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

| Method               | Documents | Mean      | Error     | StdDev    | Ratio | Gen0     | Gen1     | Gen2     | Allocated  | Alloc Ratio |
|--------------------- |---------- |----------:|----------:|----------:|------:|---------:|---------:|---------:|-----------:|------------:|
| **Count**                | **200**       |  **3.913 ms** | **0.5547 ms** | **0.0304 ms** |  **1.00** | **109.3750** | **109.3750** | **109.3750** | **1366.79 KB** |        **1.00** |
| CountWithStopWords   | 200       |  3.428 ms | 0.2353 ms | 0.0129 ms |  0.88 |  42.9688 |  19.5313 |        - |  725.83 KB |        0.53 |
| Hashing              | 200       |  4.009 ms | 0.2457 ms | 0.0135 ms |  1.02 |  70.3125 |  70.3125 |  70.3125 | 1051.16 KB |        0.77 |
| HashingWithStopWords | 200       |  3.617 ms | 0.9309 ms | 0.0510 ms |  0.92 |  35.1563 |  19.5313 |        - |   591.9 KB |        0.43 |
|                      |           |           |           |           |       |          |          |          |            |             |
| **Count**                | **1000**      | **12.982 ms** | **1.5274 ms** | **0.0837 ms** |  **1.00** | **828.1250** | **828.1250** | **828.1250** | **5881.04 KB** |        **1.00** |
| CountWithStopWords   | 1000      | 10.879 ms | 1.7264 ms | 0.0946 ms |  0.84 | 375.0000 | 375.0000 | 375.0000 | 3155.02 KB |        0.54 |
| Hashing              | 1000      | 12.960 ms | 0.2192 ms | 0.0120 ms |  1.00 | 640.6250 | 546.8750 | 546.8750 | 4793.48 KB |        0.82 |
| HashingWithStopWords | 1000      | 11.983 ms | 1.0083 ms | 0.0553 ms |  0.92 | 265.6250 | 265.6250 | 265.6250 | 2633.77 KB |        0.45 |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.TextRankBenchmarks-report-github

_As of 2026-09-18, measured at commit `a891e078a2dc2531149eba169d905639dfedd3af`._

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

| Method  | Words | Mean      | Error     | StdDev   | Gen0      | Gen1      | Gen2     | Allocated |
|-------- |------ |----------:|----------:|---------:|----------:|----------:|---------:|----------:|
| **Extract** | **2000**  |  **12.39 ms** |  **1.021 ms** | **0.056 ms** |  **187.5000** |  **125.0000** |        **-** |   **3.13 MB** |
| **Extract** | **8000**  | **235.56 ms** | **75.019 ms** | **4.112 ms** | **2000.0000** | **1500.0000** | **500.0000** |  **35.34 MB** |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.TokenizerIncumbentBenchmarks-report-github

_As of 2026-09-18, measured at commit `a891e078a2dc2531149eba169d905639dfedd3af`._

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
| **Lodestar**     | **WordPiece**     |  **17.56 ms** |   **2.025 ms** |  **0.111 ms** |  **1.00** |    **0.01** |  **531.2500** |   **8.71 MB** |        **1.00** |
| MlTokenizers | WordPiece     |  42.59 ms |  20.898 ms |  1.145 ms |  2.43 |    0.06 |  166.6667 |   3.55 MB |        0.41 |
|              |               |           |            |           |       |         |           |           |             |
| **Lodestar**     | **SentencePiece** |  **36.70 ms** |   **3.709 ms** |  **0.203 ms** |  **1.00** |    **0.01** |  **285.7143** |   **5.44 MB** |        **1.00** |
| MlTokenizers | SentencePiece |  44.90 ms |   2.006 ms |  0.110 ms |  1.22 |    0.01 |  166.6667 |   3.09 MB |        0.57 |
|              |               |           |            |           |       |         |           |           |             |
| **Lodestar**     | **ByteLevelBpe**  |  **72.33 ms** |  **16.140 ms** |  **0.885 ms** |  **1.00** |    **0.02** | **1750.0000** |  **28.47 MB** |        **1.00** |
| MlTokenizers | ByteLevelBpe  | 288.99 ms | 711.150 ms | 38.981 ms |  4.00 |    0.47 | 3500.0000 |  59.08 MB |        2.08 |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.TopKAccuracyBenchmarks-report-github

_As of 2026-09-18, measured at commit `a891e078a2dc2531149eba169d905639dfedd3af`._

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

| Method | Classes | Mean     | Error     | StdDev   | Allocated |
|------- |-------- |---------:|----------:|---------:|----------:|
| **TopTwo** | **10**      | **10.62 ms** |  **0.137 ms** | **0.007 ms** |         **-** |
| **TopTwo** | **100**     | **79.19 ms** | **37.938 ms** | **2.080 ms** |         **-** |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.VectorMathBenchmarks-report-github

_As of 2026-09-18, measured at commit `a891e078a2dc2531149eba169d905639dfedd3af`._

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

| Method | Dim  | Mean      | Error    | StdDev   | Ratio | Allocated | Alloc Ratio |
|------- |----- |----------:|---------:|---------:|------:|----------:|------------:|
| **Dot**    | **384**  |  **39.26 ns** | **0.675 ns** | **0.037 ns** |  **1.00** |         **-** |          **NA** |
| L2Norm | 384  |  37.67 ns | 0.658 ns | 0.036 ns |  0.96 |         - |          NA |
|        |      |           |          |          |       |           |             |
| **Dot**    | **768**  |  **77.28 ns** | **9.612 ns** | **0.527 ns** |  **1.00** |         **-** |          **NA** |
| L2Norm | 768  |  70.37 ns | 0.880 ns | 0.048 ns |  0.91 |         - |          NA |
|        |      |           |          |          |       |           |             |
| **Dot**    | **1024** | **102.68 ns** | **0.690 ns** | **0.038 ns** |  **1.00** |         **-** |          **NA** |
| L2Norm | 1024 |  97.01 ns | 0.626 ns | 0.034 ns |  0.94 |         - |          NA |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.VectorizerBenchmarks-report-github

_As of 2026-09-18, measured at commit `a891e078a2dc2531149eba169d905639dfedd3af`._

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

| Method                | Documents | Mean      | Error     | StdDev    | Ratio | RatioSD | Gen0      | Gen1      | Gen2      | Allocated   | Alloc Ratio |
|---------------------- |---------- |----------:|----------:|----------:|------:|--------:|----------:|----------:|----------:|------------:|------------:|
| **Count**                 | **200**       |  **1.879 ms** | **0.2614 ms** | **0.0143 ms** |  **1.00** |    **0.01** |   **15.6250** |   **11.7188** |         **-** |      **303 KB** |        **1.00** |
| Tfidf                 | 200       |  1.938 ms | 0.5089 ms | 0.0279 ms |  1.03 |    0.01 |   19.5313 |   15.6250 |         - |   332.14 KB |        1.10 |
| CountBigrams          | 200       |  2.238 ms | 0.1254 ms | 0.0069 ms |  1.19 |    0.01 |   35.1563 |   23.4375 |         - |   590.34 KB |        1.95 |
| CountCharWordBoundary | 200       |  1.789 ms | 0.1358 ms | 0.0074 ms |  0.95 |    0.01 |  375.0000 |  375.0000 |  375.0000 |  1685.77 KB |        5.56 |
| Hashing               | 200       |  1.887 ms | 0.1315 ms | 0.0072 ms |  1.00 |    0.01 |   11.7188 |    7.8125 |         - |   233.65 KB |        0.77 |
|                       |           |           |           |           |       |         |           |           |           |             |             |
| **Count**                 | **1000**      |  **3.590 ms** | **1.0333 ms** | **0.0566 ms** |  **1.00** |    **0.02** |  **109.3750** |  **109.3750** |  **109.3750** |  **1280.03 KB** |        **1.00** |
| Tfidf                 | 1000      |  3.738 ms | 0.6557 ms | 0.0359 ms |  1.04 |    0.02 |  140.6250 |  140.6250 |  140.6250 |  1424.43 KB |        1.11 |
| CountBigrams          | 1000      |  5.173 ms | 0.0884 ms | 0.0048 ms |  1.44 |    0.02 |  398.4375 |  398.4375 |  398.4375 |  2291.91 KB |        1.79 |
| CountCharWordBoundary | 1000      | 10.891 ms | 2.8019 ms | 0.1536 ms |  3.03 |    0.06 | 1046.8750 | 1015.6250 | 1015.6250 | 12022.21 KB |        9.39 |
| Hashing               | 1000      |  3.581 ms | 0.7609 ms | 0.0417 ms |  1.00 |    0.02 |   70.3125 |   70.3125 |   70.3125 |  1015.48 KB |        0.79 |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.VectorizerIncumbentBenchmarks-report-github

_As of 2026-09-18, measured at commit `a891e078a2dc2531149eba169d905639dfedd3af`._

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
| **Lodestar** | **200**       |   **4.277 ms** |   **1.455 ms** |  **0.0797 ms** |  **1.00** |    **0.02** |   **140.6250** |   **140.6250** |   **140.6250** |   **2.01 MB** |        **1.00** |
| MlNet    | 200       |  46.224 ms |  80.042 ms |  4.3874 ms | 10.81 |    0.91 |  7400.0000 |  7400.0000 |  7400.0000 |  28.27 MB |       14.10 |
|          |           |            |            |            |       |         |            |            |            |           |             |
| **Lodestar** | **1000**      |  **15.516 ms** |   **2.942 ms** |  **0.1612 ms** |  **1.00** |    **0.01** |  **1500.0000** |  **1500.0000** |  **1500.0000** |   **9.17 MB** |        **1.00** |
| MlNet    | 1000      | 337.228 ms | 207.978 ms | 11.4000 ms | 21.74 |    0.67 | 79000.0000 | 79000.0000 | 79000.0000 | 324.39 MB |       35.36 |

<!-- markdownlint-enable MD060 -->

### compare-glm

_As of 2026-09-18, measured at commit `a891e078a2dc2531149eba169d905639dfedd3af`._

```text
Python: {'scipy': '1.18.1', 'statsmodels': '0.15.0', 'numpy': '2.5.3'} (py 3.12.14)
C#:     Lodestar on .NET 10.0.12
```

<!-- markdownlint-disable MD060 -->

| operation | C# ms | Py ms | wall | C# cpu | Py cpu | cpu |
|:---|---:|---:|---:|---:|---:|---:|
| glm_negative_binomial_n1000 | 0.293 | 2.261 | 7.72x | 0.293 | 2.260 | 7.72x |
| glm_gamma_n1000 | 0.348 | 2.987 | 8.58x | 0.348 | 2.986 | 8.58x |
| glm_poisson_exposure_n1000 | 0.306 | 2.624 | 8.57x | 0.306 | 2.623 | 8.57x |
| mnlogit_n1000 | 0.643 | 10.389 | 16.15x | 0.643 | 10.388 | 16.15x |
| glm_negative_binomial_n10000 | 2.657 | 8.044 | 3.03x | 2.662 | 8.042 | 3.02x |
| glm_gamma_n10000 | 3.001 | 9.515 | 3.17x | 3.006 | 9.513 | 3.16x |
| glm_poisson_exposure_n10000 | 3.293 | 9.199 | 2.79x | 3.298 | 9.198 | 2.79x |
| mnlogit_n10000 | 6.518 | 55.472 | 8.51x | 6.525 | 55.463 | 8.50x |
| glm_negative_binomial_n100000 | 27.213 | 90.723 | 3.33x | 27.456 | 362.260 | 13.19x |
| glm_gamma_n100000 | 31.322 | 90.233 | 2.88x | 31.507 | 360.021 | 11.43x |
| glm_poisson_exposure_n100000 | 41.911 | 82.534 | 1.97x | 42.355 | 329.756 | 7.79x |
| mnlogit_n100000 | 64.751 | 525.036 | 8.11x | 64.785 | 1105.371 | 17.06x |

ratio > 1 means Lodestar is faster. cpu is the honest one on both sides:
elapsed time hides .NET's background GC threads, and numpy's BLAS
threads too -- statsmodels at 100 000 rows spends ~10x more cpu than wall.

<!-- markdownlint-enable MD060 -->

### compare-indel

_As of 2026-09-18, measured at commit `a891e078a2dc2531149eba169d905639dfedd3af`._

```text
Python: rapidfuzz 3.14.6 (py 3.12.14)
C#:     Lodestar.Text on .NET 10.0.12 (mode Utf16Unit)
```

<!-- markdownlint-disable MD060 -->

| alphabet | length | Python ns/pair | C# ns/pair | speedup (py/C#) |
|---|---:|---:|---:|:---|
| latin | 8 | 85.1 | 25.7 | 3.31x C# faster |
| latin | 32 | 124.5 | 53.3 | 2.34x C# faster |
| latin | 128 | 372.6 | 316.3 | 1.18x C# faster |
| latin | 512 | 3788.1 | 4281.3 | 1.13x Py faster |
| cjk | 8 | 98.6 | 18.3 | 5.38x C# faster |
| cjk | 32 | 182.2 | 108.6 | 1.68x C# faster |
| cjk | 128 | 1572.9 | 1049.7 | 1.50x C# faster |
| cjk | 512 | 13099.2 | 7144.1 | 1.83x C# faster |

Note: Indel is len(a)+len(b)-2*LCS on both sides, so this compares the subsequence kernels. Lodestar's is Hyyro's bit-parallel LLCS above a pattern of 8 and a rolling-row dynamic program below it (#273).

<!-- markdownlint-enable MD060 -->

### compare-levenshtein

_As of 2026-09-18, measured at commit `a891e078a2dc2531149eba169d905639dfedd3af`._

```text
Python: rapidfuzz 3.14.6 (py 3.12.14)
C#:     Lodestar.Text on .NET 10.0.12 (mode Utf16Unit)
```

<!-- markdownlint-disable MD060 -->

| alphabet | length | Python ns/pair | C# ns/pair | speedup (py/C#) |
|---|---:|---:|---:|:---|
| latin | 8 | 104.4 | 14.0 | 7.44x C# faster |
| latin | 32 | 197.7 | 98.2 | 2.01x C# faster |
| latin | 128 | 1414.2 | 747.2 | 1.89x C# faster |
| latin | 512 | 12073.6 | 10394.4 | 1.16x C# faster |
| cjk | 8 | 106.2 | 14.1 | 7.55x C# faster |
| cjk | 32 | 229.1 | 147.3 | 1.56x C# faster |
| cjk | 128 | 2346.2 | 1671.3 | 1.40x C# faster |
| cjk | 512 | 20389.0 | 15241.0 | 1.34x C# faster |

Note: Python times the realistic per-call loop; rapidfuzz's C core uses the bit-parallel Myers algorithm, so it scales better on long strings.

<!-- markdownlint-enable MD060 -->

### compare-metrics

_As of 2026-09-18, measured at commit `a891e078a2dc2531149eba169d905639dfedd3af`._

```text
Python: {'scikit-learn': '1.9.0', 'numpy': '2.5.3'} (py 3.12.14)
C#:     Lodestar on .NET 10.0.12
```

<!-- markdownlint-disable MD060 -->

| operation | C# ms | Py ms | wall | C# cpu | Py cpu | cpu |
|:---|---:|---:|---:|---:|---:|---:|
| confusion_matrix_n1000_k2 | 0.003 | 0.602 | 172.20x | 0.003 | 0.602 | 172.21x |
| accuracy_n1000_k2 | 0.000 | 0.313 | 3196.37x | 0.000 | 0.313 | 3196.38x |
| precision_recall_f1_macro_n1000_k2 | 0.004 | 1.084 | 305.88x | 0.004 | 1.084 | 305.89x |
| classification_report_n1000_k2 | 0.005 | 4.112 | 797.68x | 0.005 | 4.111 | 797.57x |
| roc_auc_binary_n1000_k2 | 0.012 | 1.212 | 98.25x | 0.012 | 1.212 | 98.18x |
| balanced_accuracy_n1000_k2 | 0.003 | 0.648 | 195.01x | 0.003 | 0.648 | 194.86x |
| matthews_n1000_k2 | 0.003 | 1.215 | 369.29x | 0.003 | 1.214 | 369.23x |
| cohen_kappa_n1000_k2 | 0.003 | 0.683 | 206.74x | 0.003 | 0.683 | 206.75x |
| mse_n1000_k2 | 0.000 | 0.170 | 417.64x | 0.000 | 0.170 | 417.64x |
| mae_n1000_k2 | 0.000 | 0.169 | 425.80x | 0.000 | 0.169 | 425.84x |
| median_ae_n1000_k2 | 0.004 | 0.183 | 47.74x | 0.004 | 0.183 | 47.73x |
| r2_n1000_k2 | 0.001 | 0.213 | 207.01x | 0.001 | 0.213 | 207.00x |
| confusion_matrix_n1000_k10 | 0.004 | 0.605 | 167.50x | 0.004 | 0.605 | 167.51x |
| accuracy_n1000_k10 | 0.000 | 0.316 | 3332.95x | 0.000 | 0.316 | 3332.91x |
| precision_recall_f1_macro_n1000_k10 | 0.004 | 1.105 | 314.74x | 0.004 | 1.105 | 314.77x |
| classification_report_n1000_k10 | 0.008 | 4.307 | 562.97x | 0.008 | 4.307 | 562.98x |
| roc_auc_ovr_macro_n1000_k10 | 0.143 | 6.364 | 44.47x | 0.143 | 6.363 | 44.48x |
| balanced_accuracy_n1000_k10 | 0.004 | 0.653 | 184.17x | 0.004 | 0.653 | 184.15x |
| matthews_n1000_k10 | 0.004 | 1.249 | 355.52x | 0.004 | 1.249 | 355.53x |
| cohen_kappa_n1000_k10 | 0.004 | 0.687 | 178.23x | 0.004 | 0.687 | 178.23x |
| mse_n1000_k10 | 0.000 | 0.167 | 411.41x | 0.000 | 0.167 | 411.37x |
| mae_n1000_k10 | 0.000 | 0.167 | 422.31x | 0.000 | 0.167 | 422.28x |
| median_ae_n1000_k10 | 0.004 | 0.178 | 47.25x | 0.004 | 0.178 | 47.25x |
| r2_n1000_k10 | 0.001 | 0.210 | 203.70x | 0.001 | 0.210 | 203.67x |
| confusion_matrix_n100000_k2 | 0.337 | 8.507 | 25.23x | 0.337 | 8.506 | 25.23x |
| accuracy_n100000_k2 | 0.009 | 2.945 | 312.29x | 0.009 | 2.945 | 312.28x |
| precision_recall_f1_macro_n100000_k2 | 0.314 | 9.797 | 31.24x | 0.314 | 9.796 | 31.24x |
| classification_report_n100000_k2 | 0.316 | 20.923 | 66.23x | 0.316 | 20.921 | 66.23x |
| roc_auc_binary_n100000_k2 | 2.215 | 22.348 | 10.09x | 2.215 | 22.346 | 10.09x |
| balanced_accuracy_n100000_k2 | 0.313 | 8.679 | 27.73x | 0.313 | 8.679 | 27.73x |
| matthews_n100000_k2 | 0.313 | 17.421 | 55.68x | 0.313 | 17.418 | 55.67x |
| cohen_kappa_n100000_k2 | 0.313 | 8.665 | 27.69x | 0.313 | 8.664 | 27.69x |
| mse_n100000_k2 | 0.037 | 0.287 | 7.79x | 0.037 | 0.287 | 7.79x |
| mae_n100000_k2 | 0.036 | 0.284 | 7.84x | 0.036 | 0.284 | 7.84x |
| median_ae_n100000_k2 | 0.444 | 1.466 | 3.30x | 0.458 | 1.466 | 3.20x |
| r2_n100000_k2 | 0.095 | 0.449 | 4.73x | 0.095 | 0.449 | 4.73x |
| confusion_matrix_n100000_k10 | 0.291 | 8.549 | 29.41x | 0.291 | 8.548 | 29.41x |
| accuracy_n100000_k10 | 0.009 | 2.953 | 333.85x | 0.009 | 2.952 | 333.83x |
| precision_recall_f1_macro_n100000_k10 | 0.291 | 10.375 | 35.64x | 0.291 | 10.373 | 35.64x |
| classification_report_n100000_k10 | 0.297 | 23.359 | 78.71x | 0.297 | 23.355 | 78.70x |
| roc_auc_ovr_macro_n100000_k10 | 22.299 | 187.054 | 8.39x | 22.298 | 187.023 | 8.39x |
| balanced_accuracy_n100000_k10 | 0.291 | 8.716 | 29.95x | 0.291 | 8.716 | 29.95x |
| matthews_n100000_k10 | 0.291 | 18.140 | 62.33x | 0.291 | 18.137 | 62.33x |
| cohen_kappa_n100000_k10 | 0.337 | 8.819 | 26.14x | 0.337 | 8.819 | 26.14x |
| mse_n100000_k10 | 0.037 | 0.285 | 7.76x | 0.037 | 0.284 | 7.76x |
| mae_n100000_k10 | 0.036 | 0.283 | 7.81x | 0.036 | 0.282 | 7.81x |
| median_ae_n100000_k10 | 0.532 | 1.463 | 2.75x | 0.520 | 1.463 | 2.82x |
| r2_n100000_k10 | 0.095 | 0.449 | 4.73x | 0.095 | 0.449 | 4.73x |
| confusion_matrix_n1000000_k2 | 3.141 | 80.687 | 25.69x | 3.141 | 80.672 | 25.68x |
| accuracy_n1000000_k2 | 0.098 | 27.136 | 276.40x | 0.098 | 27.129 | 276.37x |
| precision_recall_f1_macro_n1000000_k2 | 3.140 | 88.639 | 28.23x | 3.140 | 88.636 | 28.23x |
| classification_report_n1000000_k2 | 3.145 | 173.036 | 55.02x | 3.145 | 173.026 | 55.02x |
| roc_auc_binary_n1000000_k2 | 39.524 | 248.270 | 6.28x | 39.520 | 248.244 | 6.28x |
| balanced_accuracy_n1000000_k2 | 3.142 | 81.002 | 25.78x | 3.142 | 80.991 | 25.78x |
| matthews_n1000000_k2 | 3.142 | 163.247 | 51.96x | 3.142 | 163.230 | 51.96x |
| cohen_kappa_n1000000_k2 | 3.143 | 80.319 | 25.56x | 3.142 | 80.312 | 25.56x |
| mse_n1000000_k2 | 0.369 | 1.534 | 4.16x | 0.369 | 1.534 | 4.16x |
| mae_n1000000_k2 | 0.364 | 1.557 | 4.28x | 0.364 | 1.557 | 4.28x |
| median_ae_n1000000_k2 | 4.413 | 12.235 | 2.77x | 4.526 | 12.234 | 2.70x |
| r2_n1000000_k2 | 0.949 | 3.000 | 3.16x | 0.949 | 3.000 | 3.16x |
| confusion_matrix_n1000000_k10 | 2.909 | 80.003 | 27.50x | 2.909 | 79.968 | 27.49x |
| accuracy_n1000000_k10 | 0.097 | 26.615 | 273.03x | 0.097 | 26.610 | 273.03x |
| precision_recall_f1_macro_n1000000_k10 | 2.912 | 92.985 | 31.94x | 2.911 | 92.966 | 31.93x |
| classification_report_n1000000_k10 | 2.929 | 192.451 | 65.71x | 2.929 | 192.420 | 65.70x |
| balanced_accuracy_n1000000_k10 | 2.912 | 80.001 | 27.47x | 2.912 | 79.992 | 27.47x |
| matthews_n1000000_k10 | 2.914 | 167.504 | 57.48x | 2.914 | 167.479 | 57.47x |
| cohen_kappa_n1000000_k10 | 2.911 | 79.968 | 27.47x | 2.911 | 79.960 | 27.47x |
| mse_n1000000_k10 | 0.371 | 1.523 | 4.11x | 0.371 | 1.523 | 4.11x |
| mae_n1000000_k10 | 0.365 | 1.516 | 4.16x | 0.364 | 1.516 | 4.16x |
| median_ae_n1000000_k10 | 4.256 | 12.118 | 2.85x | 4.313 | 12.117 | 2.81x |
| r2_n1000000_k10 | 0.956 | 2.874 | 3.01x | 0.955 | 2.874 | 3.01x |

ratio > 1 means Lodestar is faster. cpu is the merge gate for this branch
(docs/guides/performance.md): every operation, every size, must be >= 1x.

<!-- markdownlint-enable MD060 -->

### compare-ols

_As of 2026-09-18, measured at commit `a891e078a2dc2531149eba169d905639dfedd3af`._

```text
Python: {'scipy': '1.18.1', 'statsmodels': '0.15.0', 'numpy': '2.5.3'} (py 3.12.14)
C#:     Lodestar on .NET 10.0.12
```

<!-- markdownlint-disable MD060 -->

| operation | C# ms | Py ms | wall | C# cpu | Py cpu | cpu |
|:---|---:|---:|---:|---:|---:|---:|
| ols_summary_n1000 | 0.039 | 1.921 | 49.80x | 0.039 | 1.921 | 49.80x |
| ols_hac_n1000 | 0.135 | 2.352 | 17.44x | 0.135 | 2.351 | 17.44x |
| ols_cluster_n1000 | 0.050 | 2.401 | 47.99x | 0.050 | 2.401 | 47.98x |
| ols_summary_n10000 | 0.357 | 8.714 | 24.38x | 0.357 | 8.713 | 24.38x |
| ols_hac_n10000 | 1.379 | 9.731 | 7.05x | 1.385 | 9.730 | 7.03x |
| ols_cluster_n10000 | 0.501 | 10.052 | 20.05x | 0.504 | 10.051 | 19.94x |
| ols_summary_n100000 | 3.574 | 82.178 | 22.99x | 3.593 | 327.892 | 91.25x |
| ols_hac_n100000 | 14.243 | 94.566 | 6.64x | 14.508 | 377.170 | 26.00x |
| ols_cluster_n100000 | 5.438 | 96.085 | 17.67x | 5.653 | 382.217 | 67.61x |

ratio > 1 means Lodestar is faster. cpu is the honest one on both sides:
elapsed time hides .NET's background GC threads, and numpy's BLAS
threads too -- statsmodels at 100 000 rows spends ~10x more cpu than wall.

<!-- markdownlint-enable MD060 -->

### compare-persistence

_As of 2026-09-18, measured at commit `a891e078a2dc2531149eba169d905639dfedd3af`._

```text
Python: {'tokenizers': '0.23.2', 'sentencepiece': '0.2.2', 'scikit-learn': '1.9.0', 'numpy': '2.5.3'} (py 3.12.14)
C#:     Lodestar on .NET 10.0.12
```

<!-- markdownlint-disable MD060 -->

| operation | C# ms | Py ms | wall | C# cpu | Py cpu | cpu | C# bytes | Py bytes |
|:---|---:|---:|---:|---:|---:|---:|---:|---:|
| vocab_txt | 4.393 | 7.643 | 1.74x | 4.547 | 7.642 | 1.68x | 228,891 | 228,891 |
| tokenizer_json_wordpiece | 9.550 | 13.582 | 1.42x | 9.787 | 13.581 | 1.39x | 706,526 | 706,526 |
| tokenizer_json_unigram | 9.844 | 37.176 | 3.78x | 10.027 | 37.170 | 3.71x | 1,990,038 | 1,990,038 |
| spiece_model | 4.249 | 23.244 | 5.47x | 4.481 | 23.241 | 5.19x | 533,084 | 533,084 |
| tfidf_save | 1.334 | 1.866 | 1.40x | 1.367 | 1.866 | 1.36x | 581,787 | 591,922 |
| tfidf_load | 3.910 | 3.275 | 0.84x | 4.073 | 3.275 | 0.80x | 581,787 | 591,922 |
| embedding_index_save | 2.975 | 1.265 | 0.43x | 3.158 | 1.265 | 0.40x | 20,589,007 | 15,360,128 |
| embedding_index_save_file | 79.491 | 76.231 | 0.96x | 8.315 | 4.072 | 0.49x | 20,589,007 | 15,360,128 |
| embedding_index_load | 3.688 | 1.313 | 0.36x | 4.119 | 1.313 | 0.32x | 20,589,007 | 15,360,128 |
| embedding_index_load_file | 4.234 | 0.865 | 0.20x | 4.549 | 0.863 | 0.19x | 20,589,007 | 15,360,128 |
| embedding_index_load_memory | 2.796 | 1.373 | 0.49x | 3.002 | 1.372 | 0.46x | 20,589,007 | 15,360,128 |
| embedding_index_ingest_npy | 1.117 | 1.422 | 1.27x | 1.305 | 1.421 | 1.09x | 15,360,128 | 15,360,128 |
| embedding_index_view_floor | 0.000 | 0.000 | 76.44x | 0.000 | 0.000 | 76.44x | 20,589,007 | 15,360,128 |
| embedding_index_save_gzip | 350.737 | 501.313 | 1.43x | 352.596 | 501.244 | 1.42x | 15,250,490 | 14,022,374 |
| embedding_index_load_gzip | 57.903 | 56.422 | 0.97x | 58.164 | 56.413 | 0.97x | 15,250,490 | 14,022,374 |

ratio > 1 means Lodestar is faster. cpu is the honest one: elapsed time
hides work .NET does on background GC threads; CPython is single-threaded.
bytes is what the row wrote or read; a results file from before #378
carries none, and the two columns then disappear rather than read zero.

<!-- markdownlint-enable MD060 -->

### compare-splitters

_As of 2026-09-18, measured at commit `a891e078a2dc2531149eba169d905639dfedd3af`._

```text
Python: {'scikit-learn': '1.9.0', 'numpy': '2.5.3'} (py 3.12.14)
C#:     Lodestar on .NET 10.0.12
```

<!-- markdownlint-disable MD060 -->

| operation | C# ms | Py ms | wall | C# cpu | Py cpu | cpu |
|:---|---:|---:|---:|---:|---:|---:|
| kfold_n10000 | 0.064 | 0.084 | 1.32x | 0.064 | 0.084 | 1.32x |
| stratified_n10000 | 0.160 | 0.650 | 4.06x | 0.160 | 0.650 | 4.06x |
| traintest_n10000 | 0.004 | 0.135 | 37.01x | 0.004 | 0.135 | 37.01x |
| kfold_n100000 | 0.919 | 2.321 | 2.53x | 1.026 | 2.321 | 2.26x |
| stratified_n100000 | 1.744 | 6.881 | 3.95x | 1.863 | 6.880 | 3.69x |
| traintest_n100000 | 0.163 | 0.294 | 1.80x | 0.164 | 0.294 | 1.80x |
| kfold_n1000000 | 7.809 | 15.666 | 2.01x | 8.252 | 15.665 | 1.90x |
| stratified_n1000000 | 18.986 | 56.574 | 2.98x | 19.885 | 56.562 | 2.84x |
| traintest_n1000000 | 0.523 | 1.703 | 3.25x | 0.613 | 1.702 | 2.78x |

ratio > 1 means Lodestar is faster. cpu is the honest one on both sides:
elapsed time hides .NET's background GC threads, and numpy's BLAS
threads too -- statsmodels at 100 000 rows spends ~10x more cpu than wall.

<!-- markdownlint-enable MD060 -->

### compare-stats

_As of 2026-09-18, measured at commit `a891e078a2dc2531149eba169d905639dfedd3af`._

```text
Python: {'scipy': '1.18.1', 'statsmodels': '0.15.0', 'numpy': '2.5.3'} (py 3.12.14)
C#:     Lodestar on .NET 10.0.12
```

<!-- markdownlint-disable MD060 -->

| operation | C# ms | Py ms | wall | C# cpu | Py cpu | cpu |
|:---|---:|---:|---:|---:|---:|---:|
| welch_t_n1000 | 0.004 | 0.483 | 137.81x | 0.004 | 0.483 | 137.81x |
| mann_whitney_n1000 | 0.024 | 0.441 | 18.12x | 0.024 | 0.441 | 18.12x |
| chi_square_n1000 | 0.000 | 0.197 | 1403.70x | 0.000 | 0.197 | 1403.66x |
| welch_t_n10000 | 0.033 | 0.517 | 15.72x | 0.033 | 0.517 | 15.72x |
| mann_whitney_n10000 | 0.383 | 2.251 | 5.88x | 0.383 | 2.251 | 5.88x |
| chi_square_n10000 | 0.001 | 0.198 | 194.41x | 0.001 | 0.198 | 194.40x |
| welch_t_n100000 | 0.328 | 0.844 | 2.57x | 0.328 | 0.844 | 2.57x |
| mann_whitney_n100000 | 4.741 | 23.870 | 5.03x | 4.740 | 23.869 | 5.04x |
| chi_square_n100000 | 0.011 | 0.212 | 18.92x | 0.011 | 0.212 | 18.92x |

ratio > 1 means Lodestar is faster. cpu is the honest one on both sides:
elapsed time hides .NET's background GC threads, and numpy's BLAS
threads too -- statsmodels at 100 000 rows spends ~10x more cpu than wall.

<!-- markdownlint-enable MD060 -->

### compare-var

_As of 2026-09-18, measured at commit `a891e078a2dc2531149eba169d905639dfedd3af`._

```text
Python: {'scipy': '1.18.1', 'statsmodels': '0.15.0', 'numpy': '2.5.3'} (py 3.12.14)
C#:     Lodestar on .NET 10.0.12
```

<!-- markdownlint-disable MD060 -->

| operation | C# ms | Py ms | wall | C# cpu | Py cpu | cpu |
|:---|---:|---:|---:|---:|---:|---:|
| var_n1000 | 0.032 | 1.953 | 60.51x | 0.032 | 1.953 | 60.50x |
| var_n10000 | 0.387 | 12.730 | 32.85x | 0.389 | 12.729 | 32.69x |
| var_n100000 | 3.389 | 119.942 | 35.39x | 3.533 | 119.934 | 33.95x |

ratio > 1 means Lodestar is faster. cpu is the honest one on both sides:
elapsed time hides .NET's background GC threads, and numpy's BLAS
threads too -- statsmodels at 100 000 rows spends ~10x more cpu than wall.

<!-- markdownlint-enable MD060 -->
