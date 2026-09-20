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

_As of 2026-09-20, measured at commit `5ffb8e811e09fb49b19db58c1c94ed7637b15c16`._

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.4 LTS (Noble Numbat)
AMD EPYC 7763, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.401
  [Host]   : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2
  ShortRun : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method       | SampleSize | Mean        | Error      | StdDev    | Ratio | RatioSD | Gen0      | Gen1      | Gen2      | Allocated  | Alloc Ratio |
|------------- |----------- |------------:|-----------:|----------:|------:|--------:|----------:|----------:|----------:|-----------:|------------:|
| **Lodestar_Ols** | **100**        |    **83.58 μs** |   **8.407 μs** |  **0.461 μs** |  **1.00** |    **0.01** |    **4.1504** |    **0.1221** |         **-** |   **68.84 KB** |        **1.00** |
| Accord_Ols   | 100        |   265.58 μs |  32.832 μs |  1.800 μs |  3.18 |    0.02 |    2.4414 |         - |         - |      43 KB |        0.62 |
|              |            |             |            |           |       |         |           |           |           |            |             |
| **Lodestar_Ols** | **10000**      | **6,285.52 μs** | **497.437 μs** | **27.266 μs** |  **1.00** |    **0.01** | **1250.0000** | **1242.1875** | **1242.1875** | **6489.23 KB** |        **1.00** |
| Accord_Ols   | 10000      | 4,549.84 μs | 415.128 μs | 22.755 μs |  0.72 |    0.00 |  210.9375 |  187.5000 |         - | 3523.47 KB |        0.54 |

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

_As of 2026-09-20, measured at commit `5ffb8e811e09fb49b19db58c1c94ed7637b15c16`._

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.4 LTS (Noble Numbat)
AMD EPYC 7763, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.401
  [Host]   : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2
  ShortRun : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method              | SampleSize | Mean            | Error           | StdDev       | Ratio   | RatioSD | Gen0     | Gen1     | Gen2     | Allocated | Alloc Ratio |
|-------------------- |----------- |----------------:|----------------:|-------------:|--------:|--------:|---------:|---------:|---------:|----------:|------------:|
| **LodestarWelchT**      | **100**        |        **969.9 ns** |        **69.54 ns** |      **3.81 ns** |    **1.00** |    **0.00** |        **-** |        **-** |        **-** |         **-** |          **NA** |
| AccordWelchT        | 100        |     38,463.3 ns |     4,883.60 ns |    267.69 ns |   39.66 |    0.27 |        - |        - |        - |     392 B |          NA |
| LodestarMannWhitney | 100        |      7,421.8 ns |       609.71 ns |     33.42 ns |    7.65 |    0.04 |   0.5341 |        - |        - |    8944 B |          NA |
| AccordMannWhitney   | 100        |     22,471.7 ns |     1,030.38 ns |     56.48 ns |   23.17 |    0.09 |   1.3733 |   0.0305 |        - |   23336 B |          NA |
| LodestarChiSquare   | 100        |        302.5 ns |         4.74 ns |      0.26 ns |    0.31 |    0.00 |   0.0119 |        - |        - |     200 B |          NA |
| AccordChiSquare     | 100        |        213.0 ns |         3.94 ns |      0.22 ns |    0.22 |    0.00 |   0.0100 |        - |        - |     168 B |          NA |
|                     |            |                 |                 |              |         |         |          |          |          |           |             |
| **LodestarWelchT**      | **10000**      |     **37,656.8 ns** |     **2,692.75 ns** |    **147.60 ns** |   **1.000** |    **0.00** |        **-** |        **-** |        **-** |         **-** |          **NA** |
| AccordWelchT        | 10000      |    141,090.4 ns |    15,149.84 ns |    830.41 ns |   3.747 |    0.02 |        - |        - |        - |     392 B |          NA |
| LodestarMannWhitney | 10000      |  4,639,907.9 ns |   101,312.90 ns |  5,553.30 ns | 123.217 |    0.44 | 242.1875 | 242.1875 | 242.1875 |  880312 B |          NA |
| AccordMannWhitney   | 10000      | 12,481,054.0 ns | 1,082,005.79 ns | 59,308.39 ns | 331.446 |    1.77 | 234.3750 | 234.3750 | 234.3750 | 2241217 B |          NA |
| LodestarChiSquare   | 10000      |        306.8 ns |         3.93 ns |      0.22 ns |   0.008 |    0.00 |   0.0119 |        - |        - |     200 B |          NA |
| AccordChiSquare     | 10000      |        211.4 ns |        14.42 ns |      0.79 ns |   0.006 |    0.00 |   0.0100 |        - |        - |     168 B |          NA |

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

_As of 2026-09-20, measured at commit `4f685cd7fe136f1f05c542322e3fa2cee8a50d29`._

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.5 LTS (Noble Numbat)
AMD EPYC 7763, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.401
  [Host]   : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2
  ShortRun : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method                  | Mean     | Error     | StdDev   | Gen0      | Allocated |
|------------------------ |---------:|----------:|---------:|----------:|----------:|
| ChatTemplate            | 97.22 ms |  8.912 ms | 0.489 ms | 2000.0000 |   33.3 MB |
| ProseWithoutAddedTokens | 81.58 ms | 17.256 ms | 0.946 ms | 1714.2857 |  28.47 MB |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.AgglomerativeIncumbentBenchmarks-report-github

_As of 2026-09-20, measured at commit `4f685cd7fe136f1f05c542322e3fa2cee8a50d29`._

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.5 LTS (Noble Numbat)
AMD EPYC 7763, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.401
  [Host]   : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2
  ShortRun : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method                 | Rows | Method   | Mean           | Error        | StdDev      | Ratio  | RatioSD | Gen0       | Gen1       | Gen2      | Allocated    | Alloc Ratio |
|----------------------- |----- |--------- |---------------:|-------------:|------------:|-------:|--------:|-----------:|-----------:|----------:|-------------:|------------:|
| **Lodestar_Fit**           | **500**  | **average**  |     **1,892.3 μs** |     **23.42 μs** |     **1.28 μs** |   **1.00** |    **0.00** |   **248.0469** |   **248.0469** |  **248.0469** |   **1022.55 KB** |        **1.00** |
| Aglomera_GetClustering | 500  | average  |    87,332.7 μs | 20,705.02 μs | 1,134.91 μs |  46.15 |    0.52 |  3666.6667 |  1500.0000 |  833.3333 |  59880.82 KB |       58.56 |
|                        |      |          |                |              |             |        |         |            |            |           |              |             |
| **Lodestar_Fit**           | **500**  | **complete** |     **1,793.5 μs** |     **94.08 μs** |     **5.16 μs** |   **1.00** |    **0.00** |   **248.0469** |   **248.0469** |  **248.0469** |    **1022.4 KB** |        **1.00** |
| Aglomera_GetClustering | 500  | complete |    95,585.3 μs | 24,328.76 μs | 1,333.54 μs |  53.29 |    0.66 |  5000.0000 |  1800.0000 |  800.0000 |  83111.74 KB |       81.29 |
|                        |      |          |                |              |             |        |         |            |            |           |              |             |
| **Lodestar_Fit**           | **500**  | **single**   |       **785.3 μs** |     **50.15 μs** |     **2.75 μs** |   **1.00** |    **0.00** |     **0.9766** |          **-** |         **-** |     **30.34 KB** |        **1.00** |
| Aglomera_GetClustering | 500  | single   |   128,412.8 μs | 15,342.22 μs |   840.96 μs | 163.52 |    1.05 |  4750.0000 |  1750.0000 |  750.0000 |  81289.96 KB |    2,678.88 |
|                        |      |          |                |              |             |        |         |            |            |           |              |             |
| **Lodestar_Fit**           | **500**  | **ward**     |     **2,169.0 μs** |     **48.45 μs** |     **2.66 μs** |   **1.00** |    **0.00** |   **246.0938** |   **246.0938** |  **246.0938** |    **1022.4 KB** |        **1.00** |
| Aglomera_GetClustering | 500  | ward     |    73,506.2 μs |  6,647.63 μs |   364.38 μs |  33.89 |    0.15 |  3875.0000 |  1750.0000 |  875.0000 |  64191.22 KB |       62.78 |
|                        |      |          |                |              |             |        |         |            |            |           |              |             |
| **Lodestar_Fit**           | **1500** | **average**  |    **13,456.1 μs** |    **902.62 μs** |    **49.48 μs** |   **1.00** |    **0.00** |   **500.0000** |   **500.0000** |  **500.0000** |   **8925.15 KB** |        **1.00** |
| Aglomera_GetClustering | 1500 | average  | 1,720,307.0 μs | 39,013.48 μs | 2,138.46 μs | 127.85 |    0.43 | 35000.0000 | 10000.0000 | 4000.0000 | 537149.55 KB |       60.18 |
|                        |      |          |                |              |             |        |         |            |            |           |              |             |
| **Lodestar_Fit**           | **1500** | **complete** |    **12,752.4 μs** |  **2,194.83 μs** |   **120.31 μs** |   **1.00** |    **0.01** |   **500.0000** |   **500.0000** |  **500.0000** |      **8925 KB** |        **1.00** |
| Aglomera_GetClustering | 1500 | complete | 1,803,468.8 μs | 77,218.21 μs | 4,232.59 μs | 141.43 |    1.19 | 48000.0000 | 12000.0000 | 4000.0000 | 747352.87 KB |       83.74 |
|                        |      |          |                |              |             |        |         |            |            |           |              |             |
| **Lodestar_Fit**           | **1500** | **single**   |     **6,493.5 μs** |    **408.10 μs** |    **22.37 μs** |   **1.00** |    **0.00** |          **-** |          **-** |         **-** |     **89.92 KB** |        **1.00** |
| Aglomera_GetClustering | 1500 | single   | 2,973,554.3 μs | 68,652.17 μs | 3,763.06 μs | 457.93 |    1.46 | 47000.0000 | 12000.0000 | 4000.0000 | 732672.83 KB |    8,147.88 |
|                        |      |          |                |              |             |        |         |            |            |           |              |             |
| **Lodestar_Fit**           | **1500** | **ward**     |    **16,245.6 μs** |    **401.63 μs** |    **22.01 μs** |   **1.00** |    **0.00** |   **500.0000** |   **500.0000** |  **500.0000** |   **8925.01 KB** |        **1.00** |
| Aglomera_GetClustering | 1500 | ward     | 1,378,480.8 μs | 92,364.04 μs | 5,062.78 μs |  84.85 |    0.29 | 38000.0000 | 11000.0000 | 4000.0000 | 573625.83 KB |       64.27 |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.BatchEmbeddingBenchmarks-report-github

_As of 2026-09-20, measured at commit `4f685cd7fe136f1f05c542322e3fa2cee8a50d29`._

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.5 LTS (Noble Numbat)
AMD EPYC 7763, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.401
  [Host]   : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2
  ShortRun : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method             | CorpusSize | Mean       | Error       | StdDev    | Ratio | Gen0    | Gen1   | Allocated | Alloc Ratio |
|------------------- |----------- |-----------:|------------:|----------:|------:|--------:|-------:|----------:|------------:|
| **UnitLoop**           | **1**          |   **5.593 μs** |   **0.0799 μs** | **0.0044 μs** |  **1.00** |  **0.1297** |      **-** |   **2.23 KB** |        **1.00** |
| EmbedBatch         | 1          |   5.898 μs |   0.8620 μs | 0.0472 μs |  1.05 |  0.1602 |      - |   2.63 KB |        1.18 |
| EmbedBatchBucketed | 1          |   5.894 μs |   0.4588 μs | 0.0251 μs |  1.05 |  0.1602 |      - |   2.63 KB |        1.18 |
|                    |            |            |             |           |       |         |        |           |             |
| **UnitLoop**           | **8**          |  **56.289 μs** |   **2.7328 μs** | **0.1498 μs** |  **1.00** |  **1.7700** |      **-** |  **29.16 KB** |        **1.00** |
| EmbedBatch         | 8          |  20.840 μs |   1.9625 μs | 0.1076 μs |  0.37 |  1.3428 | 0.0305 |  22.19 KB |        0.76 |
| EmbedBatchBucketed | 8          |  21.441 μs |   3.0258 μs | 0.1659 μs |  0.38 |  1.3428 | 0.0305 |  22.19 KB |        0.76 |
|                    |            |            |             |           |       |         |        |           |             |
| **UnitLoop**           | **32**         | **219.777 μs** |  **11.1767 μs** | **0.6126 μs** |  **1.00** |  **6.5918** |      **-** | **109.74 KB** |        **1.00** |
| EmbedBatch         | 32         |  79.773 μs |   2.7508 μs | 0.1508 μs |  0.36 |  5.0049 | 0.1221 |  82.35 KB |        0.75 |
| EmbedBatchBucketed | 32         |  69.551 μs |   3.4703 μs | 0.1902 μs |  0.32 |  4.1504 | 0.1221 |  68.84 KB |        0.63 |
|                    |            |            |             |           |       |         |        |           |             |
| **UnitLoop**           | **128**        | **875.209 μs** | **126.9695 μs** | **6.9596 μs** |  **1.00** | **26.3672** |      **-** |  **438.9 KB** |        **1.00** |
| EmbedBatch         | 128        | 338.030 μs |  59.1166 μs | 3.2404 μs |  0.39 | 20.0195 | 2.4414 | 328.54 KB |        0.75 |
| EmbedBatchBucketed | 128        | 266.170 μs |  17.5519 μs | 0.9621 μs |  0.30 | 15.6250 | 1.9531 | 261.02 KB |        0.59 |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.BertNormalizerBenchmarks-report-github

_As of 2026-09-20, measured at commit `4f685cd7fe136f1f05c542322e3fa2cee8a50d29`._

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.5 LTS (Noble Numbat)
AMD EPYC 7763, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.401
  [Host]   : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2
  ShortRun : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method | Text     | Lowercase | Mean     | Error    | StdDev   | Gen0      | Allocated |
|------- |--------- |---------- |---------:|---------:|---------:|----------:|----------:|
| **Encode** | **Ascii**    | **False**     | **35.65 ms** | **2.935 ms** | **0.161 ms** |  **733.3333** |   **11.7 MB** |
| **Encode** | **Ascii**    | **True**      | **39.30 ms** | **1.981 ms** | **0.109 ms** |  **692.3077** |   **11.7 MB** |
| **Encode** | **Accented** | **False**     | **34.53 ms** | **2.621 ms** | **0.144 ms** |  **666.6667** |  **11.69 MB** |
| **Encode** | **Accented** | **True**      | **47.86 ms** | **8.235 ms** | **0.451 ms** | **1272.7273** |  **20.38 MB** |
| **Encode** | **Cjk**      | **False**     | **39.46 ms** | **6.942 ms** | **0.381 ms** | **1307.6923** |  **21.55 MB** |
| **Encode** | **Cjk**      | **True**      | **52.86 ms** | **3.413 ms** | **0.187 ms** | **1500.0000** |  **24.48 MB** |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.BkTreeBenchmarks-report-github

_As of 2026-09-20, measured at commit `4f685cd7fe136f1f05c542322e3fa2cee8a50d29`._

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.5 LTS (Noble Numbat)
AMD EPYC 7763, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.401
  [Host]   : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2
  ShortRun : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method             | Radius | Shape     | Mean      | Error     | StdDev   | Ratio | RatioSD | Allocated  | Alloc Ratio |
|------------------- |------- |---------- |----------:|----------:|---------:|------:|--------:|-----------:|------------:|
| **LengthFilteredScan** | **1**      | **clustered** | **134.47 ms** |  **9.714 ms** | **0.532 ms** |  **1.00** |    **0.00** |   **27.25 KB** |        **1.00** |
| TreeWithinDistance | 1      | clustered |  65.02 ms |  1.315 ms | 0.072 ms |  0.48 |    0.00 |  103.68 KB |        3.80 |
|                    |        |           |           |           |          |       |         |            |             |
| **LengthFilteredScan** | **1**      | **uniform**   | **140.89 ms** | **72.164 ms** | **3.956 ms** |  **1.00** |    **0.03** |   **23.45 KB** |        **1.00** |
| TreeWithinDistance | 1      | uniform   |  61.28 ms |  1.734 ms | 0.095 ms |  0.44 |    0.01 |  116.47 KB |        4.97 |
|                    |        |           |           |           |          |       |         |            |             |
| **LengthFilteredScan** | **2**      | **clustered** | **200.81 ms** |  **2.063 ms** | **0.113 ms** |  **1.00** |    **0.00** |  **103.44 KB** |        **1.00** |
| TreeWithinDistance | 2      | clustered | 244.63 ms | 30.523 ms | 1.673 ms |  1.22 |    0.01 |     259 KB |        2.50 |
|                    |        |           |           |           |          |       |         |            |             |
| **LengthFilteredScan** | **2**      | **uniform**   | **209.06 ms** |  **2.317 ms** | **0.127 ms** |  **1.00** |    **0.00** |   **54.65 KB** |        **1.00** |
| TreeWithinDistance | 2      | uniform   | 214.16 ms |  4.538 ms | 0.249 ms |  1.02 |    0.00 |   192.8 KB |        3.53 |
|                    |        |           |           |           |          |       |         |            |             |
| **LengthFilteredScan** | **3**      | **clustered** | **254.89 ms** | **28.011 ms** | **1.535 ms** |  **1.00** |    **0.01** |   **949.9 KB** |        **1.00** |
| TreeWithinDistance | 3      | clustered | 339.85 ms | 10.974 ms | 0.602 ms |  1.33 |    0.01 | 1377.04 KB |        1.45 |
|                    |        |           |           |           |          |       |         |            |             |
| **LengthFilteredScan** | **3**      | **uniform**   | **260.54 ms** |  **7.101 ms** | **0.389 ms** |  **1.00** |    **0.00** |  **741.56 KB** |        **1.00** |
| TreeWithinDistance | 3      | uniform   | 313.65 ms |  2.019 ms | 0.111 ms |  1.20 |    0.00 | 1152.95 KB |        1.55 |
|                    |        |           |           |           |          |       |         |            |             |
| **LengthFilteredScan** | **4**      | **clustered** | **296.51 ms** |  **8.942 ms** | **0.490 ms** |  **1.00** |    **0.00** | **5113.56 KB** |        **1.00** |
| TreeWithinDistance | 4      | clustered | 393.44 ms |  9.990 ms | 0.548 ms |  1.33 |    0.00 |  7216.2 KB |        1.41 |
|                    |        |           |           |           |          |       |         |            |             |
| **LengthFilteredScan** | **4**      | **uniform**   | **303.98 ms** |  **3.093 ms** | **0.170 ms** |  **1.00** |    **0.00** | **5514.13 KB** |        **1.00** |
| TreeWithinDistance | 4      | uniform   | 392.94 ms | 33.051 ms | 1.812 ms |  1.29 |    0.01 |  7964.5 KB |        1.44 |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.BlockedTableBenchmarks-report-github

_As of 2026-09-20, measured at commit `4f685cd7fe136f1f05c542322e3fa2cee8a50d29`._

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.5 LTS (Noble Numbat)
AMD EPYC 7763, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.401
  [Host]   : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2
  ShortRun : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method | length | Mean          | Error      | StdDev    | Allocated |
|------- |------- |--------------:|-----------:|----------:|----------:|
| **Latin**  | **1000**   |      **44.83 μs** |   **1.008 μs** |  **0.055 μs** |         **-** |
| Cjk    | 1000   |      55.93 μs |   1.062 μs |  0.058 μs |         - |
| **Latin**  | **10000**  |   **4,112.28 μs** | **422.132 μs** | **23.138 μs** |         **-** |
| Cjk    | 10000  |   6,624.45 μs | 224.978 μs | 12.332 μs |         - |
| **Latin**  | **65536**  | **185,160.65 μs** | **939.903 μs** | **51.519 μs** |         **-** |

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

_As of 2026-09-20, measured at commit `4f685cd7fe136f1f05c542322e3fa2cee8a50d29`._

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.5 LTS (Noble Numbat)
AMD EPYC 7763, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.401
  [Host]   : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2
  ShortRun : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method                 | Documents | Mean           | Error          | StdDev        | Ratio    | RatioSD | Gen0      | Gen1      | Gen2     | Allocated  | Alloc Ratio |
|----------------------- |---------- |---------------:|---------------:|--------------:|---------:|--------:|----------:|----------:|---------:|-----------:|------------:|
| **LodestarQuery**          | **1000**      |       **1.724 μs** |      **0.0664 μs** |     **0.0036 μs** |     **1.00** |    **0.00** |    **0.0248** |         **-** |        **-** |      **424 B** |        **1.00** |
| LodestarQueryMultiTerm | 1000      |       2.439 μs |      0.1024 μs |     0.0056 μs |     1.41 |    0.00 |    0.0229 |         - |        - |      424 B |        1.00 |
| LuceneQuery            | 1000      |       3.224 μs |      0.1941 μs |     0.0106 μs |     1.87 |    0.01 |    0.3128 |         - |        - |     5264 B |       12.42 |
| LodestarFromText       | 1000      |   7,876.060 μs |    718.0578 μs |    39.3592 μs | 4,567.18 |   21.45 |  984.3750 |  906.2500 | 890.6250 |  4837952 B |   11,410.26 |
| LuceneFromText         | 1000      |   7,055.090 μs |    416.2785 μs |    22.8176 μs | 4,091.12 |   13.68 |   85.9375 |   78.1250 |   7.8125 |  1375127 B |    3,243.22 |
|                        |           |                |                |               |          |         |           |           |          |            |             |
| **LodestarQuery**          | **20000**     |      **25.571 μs** |      **1.5665 μs** |     **0.0859 μs** |     **1.00** |    **0.00** |         **-** |         **-** |        **-** |      **424 B** |        **1.00** |
| LodestarQueryMultiTerm | 20000     |      39.673 μs |      1.8196 μs |     0.0997 μs |     1.55 |    0.01 |         - |         - |        - |      424 B |        1.00 |
| LuceneQuery            | 20000     |      18.980 μs |      0.3793 μs |     0.0208 μs |     0.74 |    0.00 |    0.4883 |         - |        - |     8648 B |       20.40 |
| LodestarFromText       | 20000     | 118,984.172 μs | 45,900.0547 μs | 2,515.9369 μs | 4,653.13 |   86.27 | 2200.0000 | 1200.0000 | 800.0000 | 83750594 B |  197,524.99 |
| LuceneFromText         | 20000     | 144,533.088 μs | 42,413.1829 μs | 2,324.8097 μs | 5,652.27 |   80.43 | 1250.0000 | 1000.0000 |        - | 22423360 B |   52,885.28 |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.BpeBenchmarks-report-github

_As of 2026-09-20, measured at commit `4f685cd7fe136f1f05c542322e3fa2cee8a50d29`._

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.5 LTS (Noble Numbat)
AMD EPYC 7763, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.401
  [Host]   : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2
  ShortRun : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method  | Mean     | Error    | StdDev   | Ratio | Gen0      | Allocated | Alloc Ratio |
|-------- |---------:|---------:|---------:|------:|----------:|----------:|------------:|
| Unigram | 30.01 ms | 0.210 ms | 0.012 ms |  1.00 |  312.5000 |   5.43 MB |        1.00 |
| Bpe     | 81.49 ms | 3.107 ms | 0.170 ms |  2.72 | 1714.2857 |  28.47 MB |        5.24 |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.BpeScalingBenchmarks-report-github

_As of 2026-09-20, measured at commit `4f685cd7fe136f1f05c542322e3fa2cee8a50d29`._

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.5 LTS (Noble Numbat)
AMD EPYC 7763, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.401
  [Host]   : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2
  ShortRun : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method                    | Length | Mean      | Error     | StdDev   | Gen0   | Allocated |
|-------------------------- |------- |----------:|----------:|---------:|-------:|----------:|
| **BpeOnOnePathologicalToken** | **512**    |  **18.44 μs** |  **0.659 μs** | **0.036 μs** | **0.4578** |   **7.48 KB** |
| **BpeOnOnePathologicalToken** | **1024**   |  **68.26 μs** |  **9.199 μs** | **0.504 μs** | **0.8545** |  **14.53 KB** |
| **BpeOnOnePathologicalToken** | **2048**   | **174.63 μs** | **24.067 μs** | **1.319 μs** | **1.7090** |  **28.58 KB** |
| **BpeOnOnePathologicalToken** | **4096**   | **378.75 μs** | **33.836 μs** | **1.855 μs** | **3.4180** |  **56.63 KB** |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.BpeWordCacheBenchmarks-report-github

_As of 2026-09-20, measured at commit `4f685cd7fe136f1f05c542322e3fa2cee8a50d29`._

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.5 LTS (Noble Numbat)
AMD EPYC 7763, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.401
  [Host]   : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2
  ShortRun : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2

Job=ShortRun  InvocationCount=1  IterationCount=3  
LaunchCount=1  UnrollFactor=1  WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method            | Mean     | Error    | StdDev   | Allocated |
|------------------ |---------:|---------:|---------:|----------:|
| EncodeUnseenProse | 16.52 ms | 29.35 ms | 1.609 ms |    7.5 MB |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.BucketRouteDiagnostics-report-github

_As of 2026-09-20, measured at commit `4f685cd7fe136f1f05c542322e3fa2cee8a50d29`._

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.5 LTS (Noble Numbat)
AMD EPYC 7763, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.401
  [Host]   : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2
  ShortRun : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method     | Alphabet | Mean       | Error     | StdDev    | Allocated |
|----------- |--------- |-----------:|----------:|----------:|----------:|
| **DpGroup**    | **cjk**      |  **19.024 μs** |  **3.028 μs** | **0.1660 μs** |         **-** |
| MyersGroup | cjk      | 239.311 μs | 25.606 μs | 1.4036 μs |         - |
| **DpGroup**    | **latin**    |   **9.903 μs** |  **2.806 μs** | **0.1538 μs** |         **-** |
| MyersGroup | latin    | 134.721 μs |  1.368 μs | 0.0750 μs |         - |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.ClassificationReportBenchmarks-report-github

_As of 2026-09-19, measured at commit `4f685cd7fe136f1f05c542322e3fa2cee8a50d29`._

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.5 LTS (Noble Numbat)
AMD EPYC 9V74, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.401
  [Host]   : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2
  ShortRun : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method | Classes | Mean         | Error       | StdDev    | Gen0   | Gen1   | Allocated |
|------- |-------- |-------------:|------------:|----------:|-------:|-------:|----------:|
| **Report** | **10**      |     **523.0 ns** |    **171.7 ns** |   **9.41 ns** | **0.0935** |      **-** |   **1.54 KB** |
| **Report** | **1000**    | **601,144.9 ns** | **11,918.6 ns** | **653.30 ns** | **6.8359** | **0.9766** | **117.56 KB** |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.ClassifierCurveBenchmarks-report-github

_As of 2026-09-20, measured at commit `4f685cd7fe136f1f05c542322e3fa2cee8a50d29`._

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.5 LTS (Noble Numbat)
AMD EPYC 7763, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.401
  [Host]   : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2
  ShortRun : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method          | Samples | Mean     | Error    | StdDev  | Gen0     | Gen1     | Gen2     | Allocated |
|---------------- |-------- |---------:|---------:|--------:|---------:|---------:|---------:|----------:|
| Roc             | 1000000 | 137.0 ms | 14.52 ms | 0.80 ms | 750.0000 | 750.0000 | 750.0000 |  53.79 MB |
| PrecisionRecall | 1000000 | 124.3 ms |  9.60 ms | 0.53 ms | 800.0000 | 800.0000 | 800.0000 |  68.66 MB |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.ClusteringAgreementBenchmarks-report-github

_As of 2026-09-20, measured at commit `4f685cd7fe136f1f05c542322e3fa2cee8a50d29`._

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.5 LTS (Noble Numbat)
AMD EPYC 7763, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.401
  [Host]   : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2
  ShortRun : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method                         | Samples | Clusters | Mean       | Error     | StdDev    | Gen0     | Gen1     | Gen2     | Allocated  |
|------------------------------- |-------- |--------- |-----------:|----------:|----------:|---------:|---------:|---------:|-----------:|
| **AdjustedRandScore**              | **100000**  | **10**       |   **2.110 ms** | **0.1161 ms** | **0.0064 ms** |        **-** |        **-** |        **-** |   **12.07 KB** |
| MutualInformationScore         | 100000  | 10       |   2.113 ms | 0.2369 ms | 0.0130 ms |        - |        - |        - |   12.07 KB |
| AdjustedMutualInformationScore | 100000  | 10       |  20.907 ms | 0.8858 ms | 0.0486 ms | 218.7500 | 218.7500 | 218.7500 | 1031.09 KB |
| **AdjustedRandScore**              | **100000**  | **100**      |   **2.999 ms** | **0.0830 ms** | **0.0045 ms** | **210.9375** | **199.2188** | **199.2188** |  **937.61 KB** |
| MutualInformationScore         | 100000  | 100      |   3.205 ms | 0.9159 ms | 0.0502 ms | 187.5000 | 187.5000 | 187.5000 |   937.6 KB |
| AdjustedMutualInformationScore | 100000  | 100      | 183.598 ms | 1.4471 ms | 0.0793 ms | 333.3333 | 333.3333 | 333.3333 | 1745.05 KB |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.DamerauLevenshteinBenchmarks-report-github

_As of 2026-09-20, measured at commit `4f685cd7fe136f1f05c542322e3fa2cee8a50d29`._

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.5 LTS (Noble Numbat)
AMD EPYC 7763, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.401
  [Host]   : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2
  ShortRun : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method   | Length | Mean        | Error       | StdDev    | Gen0   | Allocated |
|--------- |------- |------------:|------------:|----------:|-------:|----------:|
| **Distance** | **12**     |    **951.6 ns** |     **6.90 ns** |   **0.38 ns** | **0.0496** |     **840 B** |
| **Distance** | **120**    | **63,878.0 ns** | **3,184.02 ns** | **174.53 ns** | **0.1221** |    **2128 B** |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.DbscanDimensionBenchmarks-report-github

_As of 2026-09-20, measured at commit `4f685cd7fe136f1f05c542322e3fa2cee8a50d29`._

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.5 LTS (Noble Numbat)
AMD EPYC 7763, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.401
  [Host]   : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2
  ShortRun : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method       | Shape     | Mean       | Error    | StdDev  | Ratio | RatioSD | Gen0       | Gen1      | Gen2      | Allocated | Alloc Ratio |
|------------- |---------- |-----------:|---------:|--------:|------:|--------:|-----------:|----------:|----------:|----------:|------------:|
| **Lodestar_Fit** | **10000x8x8** |   **331.1 ms** |  **2.22 ms** | **0.12 ms** |  **1.00** |    **0.00** |  **1500.0000** | **1500.0000** | **1500.0000** |  **28.69 MB** |        **1.00** |
| NumFlat_Fit  | 10000x8x8 | 2,303.3 ms | 55.20 ms | 3.03 ms |  6.96 |    0.01 | 14000.0000 | 8000.0000 | 7000.0000 | 156.31 MB |        5.45 |
|              |           |            |          |         |       |         |            |           |           |           |             |
| **Lodestar_Fit** | **5000x16x8** |   **115.9 ms** | **20.05 ms** | **1.10 ms** |  **1.00** |    **0.01** |  **1400.0000** | **1400.0000** | **1400.0000** |  **13.29 MB** |        **1.00** |
| NumFlat_Fit  | 5000x16x8 |   806.4 ms | 31.92 ms | 1.75 ms |  6.96 |    0.06 |  5000.0000 | 3000.0000 | 3000.0000 |  59.77 MB |        4.50 |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.DbscanIncumbentBenchmarks-report-github

_As of 2026-09-20, measured at commit `4f685cd7fe136f1f05c542322e3fa2cee8a50d29`._

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.5 LTS (Noble Numbat)
AMD EPYC 7763, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.401
  [Host]   : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2
  ShortRun : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method                   | Shape      | Mean        | Error      | StdDev    | Ratio | RatioSD | Gen0       | Gen1       | Gen2       | Allocated | Alloc Ratio |
|------------------------- |----------- |------------:|-----------:|----------:|------:|--------:|-----------:|-----------:|-----------:|----------:|------------:|
| **Lodestar_Fit**             | **20000x2x10** |   **871.92 ms** |  **11.955 ms** |  **0.655 ms** |  **1.00** |    **0.00** |  **2000.0000** |  **2000.0000** |  **2000.0000** | **112.13 MB** |        **1.00** |
| NumFlat_Fit              | 20000x2x10 | 6,632.16 ms | 122.088 ms |  6.692 ms |  7.61 |    0.01 | 38000.0000 | 13000.0000 | 11000.0000 | 531.86 MB |        4.74 |
| Dbscan_CalculateClusters | 20000x2x10 | 3,876.25 ms | 202.929 ms | 11.123 ms |  4.45 |    0.01 | 22000.0000 | 12000.0000 | 10000.0000 | 372.13 MB |        3.32 |
|                          |            |             |            |           |       |         |            |            |            |           |             |
| **Lodestar_Fit**             | **5000x2x5**   |    **68.34 ms** | **131.932 ms** |  **7.232 ms** |  **1.01** |    **0.13** |  **1428.5714** |  **1428.5714** |  **1428.5714** |  **14.02 MB** |        **1.00** |
| NumFlat_Fit              | 5000x2x5   |   468.55 ms |  16.337 ms |  0.895 ms |  6.91 |    0.66 |  4000.0000 |  3000.0000 |  2000.0000 |  66.59 MB |        4.75 |
| Dbscan_CalculateClusters | 5000x2x5   |   261.35 ms |   5.474 ms |  0.300 ms |  3.85 |    0.37 |  3500.0000 |  3500.0000 |  3500.0000 |   40.4 MB |        2.88 |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.DecompositionBenchmarks-report-github

_As of 2026-09-20, measured at commit `4f685cd7fe136f1f05c542322e3fa2cee8a50d29`._

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.5 LTS (Noble Numbat)
AMD EPYC 7763, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.401
  [Host]   : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2
  ShortRun : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method                                    | Mean     | Error    | StdDev   | Ratio | RatioSD |
|------------------------------------------ |---------:|---------:|---------:|------:|--------:|
| TruncatedSvd_Rank20                       | 19.07 ms | 1.462 ms | 0.080 ms |  1.00 |    0.01 |
| Nmf_Rank20                                | 95.25 ms | 9.560 ms | 0.524 ms |  4.99 |    0.03 |
| MlNet_ProjectToPrincipalComponents_Rank20 | 24.02 ms | 1.098 ms | 0.060 ms |  1.26 |    0.01 |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.DecompositionWidthBenchmarks-report-github

_As of 2026-09-19, measured at commit `4f685cd7fe136f1f05c542322e3fa2cee8a50d29`._

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.5 LTS (Noble Numbat)
AMD EPYC 9V74, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.401
  [Host]   : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2
  ShortRun : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method                     | Columns | Mean         | Error        | StdDev      | Gen0      | Gen1      | Gen2      | Allocated    |
|--------------------------- |-------- |-------------:|-------------:|------------:|----------:|----------:|----------:|-------------:|
| **TruncatedSvd_Rank20**        | **500**     |  **39,242.9 μs** |  **9,096.95 μs** |   **498.63 μs** | **3000.0000** | **3000.0000** | **3000.0000** |  **12151.28 KB** |
| TruncatedSvd_Transform     | 500     |     576.8 μs |     19.28 μs |     1.06 μs |   94.7266 |   90.8203 |   90.8203 |    390.73 KB |
| Nmf_Frobenius_Rank20       | 500     | 213,183.9 μs | 38,712.75 μs | 2,121.98 μs | 4000.0000 | 4000.0000 | 4000.0000 |   18141.1 KB |
| Nmf_KullbackLeibler_Rank20 | 500     | 270,352.9 μs | 37,870.26 μs | 2,075.80 μs | 4000.0000 | 4000.0000 | 4000.0000 |  18596.11 KB |
| **TruncatedSvd_Rank20**        | **20000**   | **221,915.8 μs** | **12,421.14 μs** |   **680.84 μs** | **2666.6667** | **2666.6667** | **2666.6667** | **105766.49 KB** |
| TruncatedSvd_Transform     | 20000   |   1,555.0 μs |    444.60 μs |    24.37 μs |  496.0938 |  496.0938 |  496.0938 |   3437.86 KB |
| Nmf_Frobenius_Rank20       | 20000   | 787,174.7 μs | 38,520.97 μs | 2,111.46 μs | 5000.0000 | 5000.0000 | 5000.0000 | 156850.65 KB |
| Nmf_KullbackLeibler_Rank20 | 20000   | 686,807.6 μs | 21,504.76 μs | 1,178.75 μs | 5000.0000 | 5000.0000 | 5000.0000 | 157305.66 KB |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.DoubleMetaphoneBenchmarks-report-github

_As of 2026-09-20, measured at commit `4f685cd7fe136f1f05c542322e3fa2cee8a50d29`._

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.5 LTS (Noble Numbat)
AMD EPYC 7763, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.401
  [Host]   : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2
  ShortRun : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method | Mean     | Error    | StdDev  | Gen0    | Allocated |
|------- |---------:|---------:|--------:|--------:|----------:|
| Encode | 281.5 μs | 14.68 μs | 0.80 μs | 29.7852 |  488.6 KB |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.EmbeddingSearchBenchmarks-report-github

_As of 2026-09-20, measured at commit `4f685cd7fe136f1f05c542322e3fa2cee8a50d29`._

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.5 LTS (Noble Numbat)
AMD EPYC 7763, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.401
  [Host]   : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2
  ShortRun : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method      | Count  | Mean       | Error    | StdDev   | Allocated |
|------------ |------- |-----------:|---------:|---------:|----------:|
| **SearchTop10** | **10000**  |   **524.4 μs** | **205.3 μs** | **11.26 μs** |   **1.63 KB** |
| **SearchTop10** | **100000** | **8,041.2 μs** | **905.9 μs** | **49.65 μs** |   **1.64 KB** |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.EmbeddingSearchHelpersBenchmarks-report-github

_As of 2026-09-20, measured at commit `4f685cd7fe136f1f05c542322e3fa2cee8a50d29`._

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.5 LTS (Noble Numbat)
AMD EPYC 7763, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.401
  [Host]   : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2
  ShortRun : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method              | Rows   | Mean        | Error        | StdDev      | Gen0     | Gen1     | Gen2     | Allocated    |
|-------------------- |------- |------------:|-------------:|------------:|---------:|---------:|---------:|-------------:|
| **FromBlockNormalized** | **1000**   |    **672.3 μs** |     **28.06 μs** |     **1.54 μs** | **249.0234** | **249.0234** | **249.0234** |   **1500.18 KB** |
| MmrSelect100        | 1000   |  7,080.8 μs |     50.38 μs |     2.76 μs |        - |        - |        - |     21.02 KB |
| **FromBlockNormalized** | **100000** | **58,548.9 μs** | **21,276.68 μs** | **1,166.25 μs** | **222.2222** | **222.2222** | **222.2222** | **150000.24 KB** |
| MmrSelect100        | 100000 |  7,166.9 μs |    157.06 μs |     8.61 μs |        - |        - |        - |     21.02 KB |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.EncoderIncumbentBenchmarks-report-github

_As of 2026-09-20, measured at commit `4f685cd7fe136f1f05c542322e3fa2cee8a50d29`._

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.5 LTS (Noble Numbat)
AMD EPYC 7763, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.401
  [Host]     : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2
  Job-QECRQW : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2
  ShortRun   : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2

LaunchCount=1
```

<!-- markdownlint-disable MD060 -->

| Method                          | Job        | InvocationCount | IterationCount | RunStrategy | UnrollFactor | WarmupCount | RowCount | Mean         | Error        | StdDev       | Ratio | RatioSD | Gen0     | Gen1     | Gen2     | Allocated  | Alloc Ratio |
|-------------------------------- |----------- |---------------- |--------------- |------------ |------------- |------------ |--------- |-------------:|-------------:|-------------:|------:|--------:|---------:|---------:|---------:|-----------:|------------:|
| **Lodestar_OneHot**                 | **Job-QECRQW** | **1**               | **20**             | **Throughput**  | **1**            | **5**           | **1000**     |    **202.29 μs** |    **18.374 μs** |    **20.423 μs** |  **1.01** |    **0.13** |        **-** |        **-** |        **-** |  **166.08 KB** |        **1.00** |
| Lodestar_Ordinal                | Job-QECRQW | 1               | 20             | Throughput  | 1            | 5           | 1000     |    188.30 μs |    15.569 μs |    15.989 μs |  0.94 |    0.11 |        - |        - |        - |   17.53 KB |        0.11 |
| Lodestar_Impute                 | Job-QECRQW | 1               | 20             | Throughput  | 1            | 5           | 1000     |    265.21 μs |    19.711 μs |    21.909 μs |  1.32 |    0.16 |        - |        - |        - |   93.25 KB |        0.56 |
| MlNet_OneHotEncoding_Fit        | Job-QECRQW | 1               | 20             | Throughput  | 1            | 5           | 1000     |    410.44 μs |    22.043 μs |    24.500 μs |  2.05 |    0.22 |        - |        - |        - |   34.19 KB |        0.21 |
| MlNet_OneHotEncoding_Read       | Job-QECRQW | 1               | 20             | Throughput  | 1            | 5           | 1000     |  1,704.98 μs |   105.415 μs |   117.168 μs |  8.50 |    0.95 |        - |        - |        - |  340.08 KB |        2.05 |
| MlNet_ReplaceMissingValues_Read | Job-QECRQW | 1               | 20             | Throughput  | 1            | 5           | 1000     |  1,253.53 μs |    45.326 μs |    48.499 μs |  6.25 |    0.60 |        - |        - |        - |  312.41 KB |        1.88 |
|                                 |            |                 |                |             |              |             |          |              |              |              |       |         |          |          |          |            |             |
| Lodestar_OneHot                 | ShortRun   | Default         | 3              | Default     | 16           | 3           | 1000     |    161.68 μs |    27.384 μs |     1.501 μs |  1.00 |    0.01 |  49.8047 |  49.8047 |  49.8047 |  165.37 KB |        1.00 |
| Lodestar_Ordinal                | ShortRun   | Default         | 3              | Default     | 16           | 3           | 1000     |     67.48 μs |     6.705 μs |     0.368 μs |  0.42 |    0.00 |   0.9766 |        - |        - |   16.81 KB |        0.10 |
| Lodestar_Impute                 | ShortRun   | Default         | 3              | Default     | 16           | 3           | 1000     |     24.00 μs |     4.852 μs |     0.266 μs |  0.15 |    0.00 |   5.6458 |   0.1526 |        - |   92.53 KB |        0.56 |
| MlNet_OneHotEncoding_Fit        | ShortRun   | Default         | 3              | Default     | 16           | 3           | 1000     |    959.74 μs | 2,369.686 μs |   129.890 μs |  5.94 |    0.70 |  59.5703 |   7.8125 |        - |  986.36 KB |        5.96 |
| MlNet_OneHotEncoding_Read       | ShortRun   | Default         | 3              | Default     | 16           | 3           | 1000     |  1,049.17 μs |   732.301 μs |    40.140 μs |  6.49 |    0.22 |  31.2500 |   7.8125 |        - |  566.21 KB |        3.42 |
| MlNet_ReplaceMissingValues_Read | ShortRun   | Default         | 3              | Default     | 16           | 3           | 1000     |    280.11 μs |    21.103 μs |     1.157 μs |  1.73 |    0.02 |  18.5547 |  18.0664 |        - |   293.2 KB |        1.77 |
|                                 |            |                 |                |             |              |             |          |              |              |              |       |         |          |          |          |            |             |
| **Lodestar_OneHot**                 | **Job-QECRQW** | **1**               | **20**             | **Throughput**  | **1**            | **5**           | **20000**    |  **4,427.58 μs** |   **241.157 μs** |   **247.650 μs** |  **1.00** |    **0.08** |        **-** |        **-** |        **-** | **3283.27 KB** |        **1.00** |
| Lodestar_Ordinal                | Job-QECRQW | 1               | 20             | Throughput  | 1            | 5           | 20000    |  3,527.79 μs |   246.729 μs |   253.372 μs |  0.80 |    0.07 |        - |        - |        - |  314.41 KB |        0.10 |
| Lodestar_Impute                 | Job-QECRQW | 1               | 20             | Throughput  | 1            | 5           | 20000    |  1,335.83 μs |    36.975 μs |    39.562 μs |  0.30 |    0.02 |        - |        - |        - | 1843.77 KB |        0.56 |
| MlNet_OneHotEncoding_Fit        | Job-QECRQW | 1               | 20             | Throughput  | 1            | 5           | 20000    |  4,473.55 μs |    85.511 μs |    83.983 μs |  1.01 |    0.06 |        - |        - |        - |   33.91 KB |        0.01 |
| MlNet_OneHotEncoding_Read       | Job-QECRQW | 1               | 20             | Throughput  | 1            | 5           | 20000    | 18,464.13 μs | 4,212.176 μs | 4,681.822 μs |  4.18 |    1.06 |        - |        - |        - |  531.36 KB |        0.16 |
| MlNet_ReplaceMissingValues_Read | Job-QECRQW | 1               | 20             | Throughput  | 1            | 5           | 20000    | 11,403.50 μs | 2,266.935 μs | 2,425.595 μs |  2.58 |    0.56 |        - |        - |        - |  430.88 KB |        0.13 |
|                                 |            |                 |                |             |              |             |          |              |              |              |       |         |          |          |          |            |             |
| Lodestar_OneHot                 | ShortRun   | Default         | 3              | Default     | 16           | 3           | 20000    |  3,417.47 μs | 1,242.245 μs |    68.092 μs |  1.00 |    0.02 | 992.1875 | 992.1875 | 992.1875 | 3290.89 KB |        1.00 |
| Lodestar_Ordinal                | ShortRun   | Default         | 3              | Default     | 16           | 3           | 20000    |  3,007.35 μs |    57.456 μs |     3.149 μs |  0.88 |    0.02 |  89.8438 |  89.8438 |  89.8438 |  314.43 KB |        0.10 |
| Lodestar_Impute                 | ShortRun   | Default         | 3              | Default     | 16           | 3           | 20000    |    663.44 μs |   406.211 μs |    22.266 μs |  0.19 |    0.01 | 331.0547 | 331.0547 | 331.0547 | 1846.04 KB |        0.56 |
| MlNet_OneHotEncoding_Fit        | ShortRun   | Default         | 3              | Default     | 16           | 3           | 20000    |  1,547.43 μs | 1,123.622 μs |    61.590 μs |  0.45 |    0.02 |  29.2969 |   5.8594 |        - |  510.02 KB |        0.15 |
| MlNet_OneHotEncoding_Read       | ShortRun   | Default         | 3              | Default     | 16           | 3           | 20000    |  4,281.37 μs | 2,088.858 μs |   114.497 μs |  1.25 |    0.04 |  31.2500 |  15.6250 |        - |   568.5 KB |        0.17 |
| MlNet_ReplaceMissingValues_Read | ShortRun   | Default         | 3              | Default     | 16           | 3           | 20000    |  2,587.85 μs |   238.633 μs |    13.080 μs |  0.76 |    0.01 |  27.3438 |  11.7188 |        - |  450.63 KB |        0.14 |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.FilteredVectorSearchBenchmarks-report-github

_As of 2026-09-20, measured at commit `4f685cd7fe136f1f05c542322e3fa2cee8a50d29`._

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.5 LTS (Noble Numbat)
AMD EPYC 7763, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.401
  [Host]   : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2
  ShortRun : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method          | Records | Mean        | Error       | StdDev    | Gen0     | Gen1     | Gen2    | Allocated   |
|---------------- |-------- |------------:|------------:|----------:|---------:|---------:|--------:|------------:|
| **FilteredTop10**   | **10000**   |    **477.7 μs** |   **235.18 μs** |  **12.89 μs** |        **-** |        **-** |       **-** |      **7.2 KB** |
| Unfiltered      | 10000   |    522.9 μs |    65.21 μs |   3.57 μs |        - |        - |       - |      2.8 KB |
| HybridSelective | 10000   |  2,798.2 μs |   298.37 μs |  16.35 μs | 144.5313 | 121.0938 | 58.5938 |  2577.95 KB |
| HybridBroad     | 10000   |  4,404.1 μs | 1,017.12 μs |  55.75 μs | 164.0625 | 125.0000 | 62.5000 |  3221.08 KB |
| **FilteredTop10**   | **100000**  |  **9,887.7 μs** | **1,277.54 μs** |  **70.03 μs** |        **-** |        **-** |       **-** |     **7.21 KB** |
| Unfiltered      | 100000  |  7,716.9 μs |   851.78 μs |  46.69 μs |        - |        - |       - |      2.8 KB |
| HybridSelective | 100000  | 39,824.2 μs | 4,169.65 μs | 228.55 μs | 230.7692 | 153.8462 |       - | 23470.98 KB |
| HybridBroad     | 100000  | 57,289.1 μs | 1,896.92 μs | 103.98 μs | 222.2222 | 111.1111 |       - | 29359.82 KB |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.FuzzBenchmarks-report-github

_As of 2026-09-20, measured at commit `4f685cd7fe136f1f05c542322e3fa2cee8a50d29`._

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.5 LTS (Noble Numbat)
AMD EPYC 7763, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.401
  [Host]   : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2
  ShortRun : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method         | Mean        | Error     | StdDev   | Ratio | RatioSD | Gen0   | Allocated | Alloc Ratio |
|--------------- |------------:|----------:|---------:|------:|--------:|-------:|----------:|------------:|
| Ratio          |    98.66 ns |  4.540 ns | 0.249 ns |  1.00 |    0.00 |      - |         - |          NA |
| PartialRatio   |   749.11 ns | 40.626 ns | 2.227 ns |  7.59 |    0.03 |      - |         - |          NA |
| TokenSortRatio |   834.39 ns | 30.759 ns | 1.686 ns |  8.46 |    0.02 | 0.0668 |    1120 B |          NA |
| TokenSetRatio  |   944.88 ns | 37.648 ns | 2.064 ns |  9.58 |    0.03 | 0.0534 |     896 B |          NA |
| WRatio         | 1,201.64 ns | 67.991 ns | 3.727 ns | 12.18 |    0.04 | 0.0668 |    1120 B |          NA |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.FuzzCodePointBenchmarks-report-github

_As of 2026-09-20, measured at commit `4f685cd7fe136f1f05c542322e3fa2cee8a50d29`._

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.5 LTS (Noble Numbat)
AMD EPYC 7763, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.401
  [Host]   : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2
  ShortRun : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method                    | Mean               | Error             | StdDev          | Ratio  | RatioSD | Gen0    | Gen1    | Allocated | Alloc Ratio |
|-------------------------- |-------------------:|------------------:|----------------:|-------:|--------:|--------:|--------:|----------:|------------:|
| Ratio_RepeatedEmoji       |  2,019,994.0156 ns |   250,373.0143 ns |  13,723.7898 ns |  1.000 |    0.01 |  7.8125 |       - |  160508 B |        1.00 |
| TokenSortRatio_EmojiWords |    642,859.0540 ns |    34,529.1663 ns |   1,892.6601 ns |  0.318 |    0.00 | 35.1563 | 12.6953 |  602665 B |        3.75 |
| WRatio_ProseAndOneEmoji   |  1,086,869.9434 ns |   127,680.2297 ns |   6,998.5843 ns |  0.538 |    0.00 | 42.9688 | 15.6250 |  720569 B |        4.49 |
| Ratio_DistinctAstral      | 69,248,929.9167 ns | 1,966,515.7554 ns | 107,791.3647 ns | 34.283 |    0.21 |       - |       - |  510798 B |        3.18 |
| WRatio_EmptyOperand       |          0.0405 ns |         0.0060 ns |       0.0003 ns |  0.000 |    0.00 |       - |       - |         - |        0.00 |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.FuzzIncumbentBenchmarks-report-github

_As of 2026-09-20, measured at commit `4f685cd7fe136f1f05c542322e3fa2cee8a50d29`._

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.5 LTS (Noble Numbat)
AMD EPYC 7763, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.401
  [Host]   : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2
  ShortRun : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method     | Operation     | Mean         | Error      | StdDev    | Ratio | RatioSD | Gen0   | Allocated | Alloc Ratio |
|----------- |-------------- |-------------:|-----------:|----------:|------:|--------:|-------:|----------:|------------:|
| **Lodestar**   | **Ratio**         |     **99.03 ns** |   **3.719 ns** |  **0.204 ns** |  **1.00** |    **0.00** |      **-** |         **-** |          **NA** |
| FuzzySharp | Ratio         |    205.00 ns |   6.962 ns |  0.382 ns |  2.07 |    0.00 | 0.0048 |      80 B |          NA |
|            |               |              |            |           |       |         |        |           |             |
| **Lodestar**   | **PartialRatio**  |    **748.72 ns** |   **7.762 ns** |  **0.425 ns** |  **1.00** |    **0.00** |      **-** |         **-** |          **NA** |
| FuzzySharp | PartialRatio  | 10,084.30 ns | 671.913 ns | 36.830 ns | 13.47 |    0.04 |      - |     160 B |          NA |
|            |               |              |            |           |       |         |        |           |             |
| **Lodestar**   | **TokenSetRatio** |  **1,001.01 ns** | **199.151 ns** | **10.916 ns** |  **1.00** |    **0.01** | **0.0534** |     **896 B** |        **1.00** |
| FuzzySharp | TokenSetRatio |  2,077.40 ns |  27.328 ns |  1.498 ns |  2.08 |    0.02 | 0.1144 |    1944 B |        2.17 |
|            |               |              |            |           |       |         |        |           |             |
| **Lodestar**   | **WRatio**        |  **1,157.61 ns** |  **49.866 ns** |  **2.733 ns** |  **1.00** |    **0.00** | **0.0668** |    **1120 B** |        **1.00** |
| FuzzySharp | WRatio        |  4,746.24 ns | 314.919 ns | 17.262 ns |  4.10 |    0.02 | 0.1831 |    3096 B |        2.76 |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.HouseholderQrBenchmarks-report-github

_As of 2026-09-19, measured at commit `4f685cd7fe136f1f05c542322e3fa2cee8a50d29`._

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.5 LTS (Noble Numbat)
AMD EPYC 9V74, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.401
  [Host]   : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2
  ShortRun : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method      | Rows  | Mean      | Error     | StdDev    | Gen0     | Gen1     | Gen2     | Allocated |
|------------ |------ |----------:|----------:|----------:|---------:|---------:|---------:|----------:|
| **Householder** | **2000**  |  **1.557 ms** | **0.4008 ms** | **0.0220 ms** | **277.3438** | **267.5781** | **250.0000** |   **1.38 MB** |
| **Householder** | **20000** | **17.100 ms** | **0.4438 ms** | **0.0243 ms** | **968.7500** | **968.7500** | **968.7500** |  **13.74 MB** |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.IndelBenchmarks-report-github

_As of 2026-09-20, measured at commit `4f685cd7fe136f1f05c542322e3fa2cee8a50d29`._

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.5 LTS (Noble Numbat)
AMD EPYC 7763, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.401
  [Host]   : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2
  ShortRun : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method                     | Length | Mean        | Error      | StdDev    | Ratio | RatioSD | Allocated | Alloc Ratio |
|--------------------------- |------- |------------:|-----------:|----------:|------:|--------:|----------:|------------:|
| **Distance_Utf16**             | **8**      |    **26.39 ns** |   **0.159 ns** |  **0.009 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Distance_CodePoint         | 8      |    42.77 ns |   0.536 ns |  0.029 ns |  1.62 |    0.00 |         - |          NA |
| NormalizedSimilarity_Utf16 | 8      |    27.38 ns |   0.173 ns |  0.009 ns |  1.04 |    0.00 |         - |          NA |
| SubsequenceLength_Utf16    | 8      |    26.28 ns |   0.220 ns |  0.012 ns |  1.00 |    0.00 |         - |          NA |
|                            |        |             |            |           |       |         |           |             |
| **Distance_Utf16**             | **12**     |    **28.08 ns** |   **0.553 ns** |  **0.030 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Distance_CodePoint         | 12     |    41.48 ns |   0.309 ns |  0.017 ns |  1.48 |    0.00 |         - |          NA |
| NormalizedSimilarity_Utf16 | 12     |    28.74 ns |   3.219 ns |  0.176 ns |  1.02 |    0.01 |         - |          NA |
| SubsequenceLength_Utf16    | 12     |    28.24 ns |   3.184 ns |  0.175 ns |  1.01 |    0.01 |         - |          NA |
|                            |        |             |            |           |       |         |           |             |
| **Distance_Utf16**             | **16**     |    **30.27 ns** |   **7.540 ns** |  **0.413 ns** |  **1.00** |    **0.02** |         **-** |          **NA** |
| Distance_CodePoint         | 16     |    44.71 ns |   0.638 ns |  0.035 ns |  1.48 |    0.02 |         - |          NA |
| NormalizedSimilarity_Utf16 | 16     |    31.70 ns |   1.345 ns |  0.074 ns |  1.05 |    0.01 |         - |          NA |
| SubsequenceLength_Utf16    | 16     |    30.53 ns |   2.632 ns |  0.144 ns |  1.01 |    0.01 |         - |          NA |
|                            |        |             |            |           |       |         |           |             |
| **Distance_Utf16**             | **20**     |    **34.67 ns** |   **4.517 ns** |  **0.248 ns** |  **1.00** |    **0.01** |         **-** |          **NA** |
| Distance_CodePoint         | 20     |    47.47 ns |   5.730 ns |  0.314 ns |  1.37 |    0.01 |         - |          NA |
| NormalizedSimilarity_Utf16 | 20     |    35.41 ns |   0.938 ns |  0.051 ns |  1.02 |    0.01 |         - |          NA |
| SubsequenceLength_Utf16    | 20     |    33.14 ns |   3.652 ns |  0.200 ns |  0.96 |    0.01 |         - |          NA |
|                            |        |             |            |           |       |         |           |             |
| **Distance_Utf16**             | **24**     |    **58.00 ns** |   **6.862 ns** |  **0.376 ns** |  **1.00** |    **0.01** |         **-** |          **NA** |
| Distance_CodePoint         | 24     |    62.40 ns |   6.213 ns |  0.341 ns |  1.08 |    0.01 |         - |          NA |
| NormalizedSimilarity_Utf16 | 24     |    56.88 ns |   2.425 ns |  0.133 ns |  0.98 |    0.01 |         - |          NA |
| SubsequenceLength_Utf16    | 24     |    61.92 ns |   7.128 ns |  0.391 ns |  1.07 |    0.01 |         - |          NA |
|                            |        |             |            |           |       |         |           |             |
| **Distance_Utf16**             | **32**     |    **65.94 ns** |   **0.613 ns** |  **0.034 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Distance_CodePoint         | 32     |    70.16 ns |   0.244 ns |  0.013 ns |  1.06 |    0.00 |         - |          NA |
| NormalizedSimilarity_Utf16 | 32     |    65.04 ns |   1.831 ns |  0.100 ns |  0.99 |    0.00 |         - |          NA |
| SubsequenceLength_Utf16    | 32     |    61.22 ns |   2.778 ns |  0.152 ns |  0.93 |    0.00 |         - |          NA |
|                            |        |             |            |           |       |         |           |             |
| **Distance_Utf16**             | **128**    |   **407.55 ns** |  **42.451 ns** |  **2.327 ns** |  **1.00** |    **0.01** |         **-** |          **NA** |
| Distance_CodePoint         | 128    |   416.87 ns |   9.214 ns |  0.505 ns |  1.02 |    0.01 |         - |          NA |
| NormalizedSimilarity_Utf16 | 128    |   406.02 ns |   0.961 ns |  0.053 ns |  1.00 |    0.00 |         - |          NA |
| SubsequenceLength_Utf16    | 128    |   394.13 ns |  23.050 ns |  1.263 ns |  0.97 |    0.01 |         - |          NA |
|                            |        |             |            |           |       |         |           |             |
| **Distance_Utf16**             | **512**    | **4,485.32 ns** |  **29.748 ns** |  **1.631 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Distance_CodePoint         | 512    | 4,821.80 ns |  11.580 ns |  0.635 ns |  1.08 |    0.00 |         - |          NA |
| NormalizedSimilarity_Utf16 | 512    | 4,268.94 ns | 301.762 ns | 16.541 ns |  0.95 |    0.00 |         - |          NA |
| SubsequenceLength_Utf16    | 512    | 4,553.58 ns | 501.240 ns | 27.475 ns |  1.02 |    0.01 |         - |          NA |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.IndelCodePointBenchmarks-report-github

_As of 2026-09-20, measured at commit `4f685cd7fe136f1f05c542322e3fa2cee8a50d29`._

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.5 LTS (Noble Numbat)
AMD EPYC 7763, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.401
  [Host]   : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2
  ShortRun : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method             | Length | Mean        | Error       | StdDev    | Ratio | RatioSD | Allocated | Alloc Ratio |
|------------------- |------- |------------:|------------:|----------:|------:|--------:|----------:|------------:|
| **Distance_CodePoint** | **20**     |    **390.7 ns** |    **27.39 ns** |   **1.50 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Distance_Utf16     | 20     |    191.5 ns |     7.65 ns |   0.42 ns |  0.49 |    0.00 |         - |          NA |
|                    |        |             |             |           |       |         |           |             |
| **Distance_CodePoint** | **128**    |  **2,370.3 ns** |    **18.68 ns** |   **1.02 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Distance_Utf16     | 128    |  4,848.7 ns |    43.94 ns |   2.41 ns |  2.05 |    0.00 |         - |          NA |
|                    |        |             |             |           |       |         |           |             |
| **Distance_CodePoint** | **512**    | **13,458.4 ns** |   **300.60 ns** |  **16.48 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Distance_Utf16     | 512    | 36,478.1 ns | 8,362.69 ns | 458.39 ns |  2.71 |    0.03 |         - |          NA |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.KMeansFitIncumbentBenchmarks-report-github

_As of 2026-09-20, measured at commit `4f685cd7fe136f1f05c542322e3fa2cee8a50d29`._

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.5 LTS (Noble Numbat)
AMD EPYC 7763, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.401
  [Host]   : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2
  ShortRun : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method           | Shape       | Mean         | Error        | StdDev      | Ratio | RatioSD | Gen0   | Gen1   | Allocated | Alloc Ratio |
|----------------- |------------ |-------------:|-------------:|------------:|------:|--------:|-------:|-------:|----------:|------------:|
| **Lodestar_Fit**     | **10000x16x16** |   **6,715.8 μs** |    **191.94 μs** |    **10.52 μs** |  **1.00** |    **0.00** | **7.8125** |      **-** | **162.63 KB** |        **1.00** |
| NumFlat_Fit      | 10000x16x16 |  39,373.9 μs |  6,893.77 μs |   377.87 μs |  5.86 |    0.05 |      - |      - |  10.39 KB |        0.06 |
| MetaNumerics_Fit | 10000x16x16 |  83,490.4 μs |  1,013.54 μs |    55.56 μs | 12.43 |    0.02 |      - |      - |  41.95 KB |        0.26 |
|                  |             |              |              |             |       |         |        |        |           |             |
| **Lodestar_Fit**     | **10000x2x8**   |     **689.7 μs** |     **18.50 μs** |     **1.01 μs** |  **1.00** |    **0.00** | **8.7891** | **0.9766** | **156.73 KB** |        **1.00** |
| NumFlat_Fit      | 10000x2x8   |   4,803.8 μs |    142.32 μs |     7.80 μs |  6.96 |    0.01 |      - |      - |      3 KB |        0.02 |
| MetaNumerics_Fit | 10000x2x8   |   2,967.4 μs |    138.23 μs |     7.58 μs |  4.30 |    0.01 |      - |      - |  39.57 KB |        0.25 |
|                  |             |              |              |             |       |         |        |        |           |             |
| **Lodestar_Fit**     | **50000x8x32**  |  **34,471.4 μs** |  **1,153.62 μs** |    **63.23 μs** |  **1.00** |    **0.00** |      **-** |      **-** | **787.83 KB** |        **1.00** |
| NumFlat_Fit      | 50000x8x32  | 443,290.0 μs | 15,937.77 μs |   873.60 μs | 12.86 |    0.03 |      - |      - |  16.29 KB |        0.02 |
| MetaNumerics_Fit | 50000x8x32  | 743,115.8 μs | 38,448.68 μs | 2,107.50 μs | 21.56 |    0.06 |      - |      - | 199.91 KB |        0.25 |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.KMeansLloydIncumbentBenchmarks-report-github

_As of 2026-09-20, measured at commit `4f685cd7fe136f1f05c542322e3fa2cee8a50d29`._

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.5 LTS (Noble Numbat)
AMD EPYC 7763, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.401
  [Host]   : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2
  ShortRun : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method         | Shape       | Mean       | Error     | StdDev    | Ratio | RatioSD | Allocated | Alloc Ratio |
|--------------- |------------ |-----------:|----------:|----------:|------:|--------:|----------:|------------:|
| **Lodestar_Lloyd** | **10000x16x16** |   **8.709 ms** | **0.4918 ms** | **0.0270 ms** |  **1.00** |    **0.00** |   **88.7 KB** |        **1.00** |
| NumFlat_Lloyd  | 10000x16x16 |  16.637 ms | 0.0951 ms | 0.0052 ms |  1.91 |    0.01 |   13.6 KB |        0.15 |
|                |             |            |           |           |       |         |           |             |
| **Lodestar_Lloyd** | **10000x2x8**   |  **33.611 ms** | **2.9595 ms** | **0.1622 ms** |  **1.00** |    **0.01** |  **98.96 KB** |        **1.00** |
| NumFlat_Lloyd  | 10000x2x8   | 113.124 ms | 5.4749 ms | 0.3001 ms |  3.37 |    0.02 |  96.47 KB |        0.97 |
|                |             |            |           |           |       |         |           |             |
| **Lodestar_Lloyd** | **50000x8x32**  |  **84.423 ms** | **2.4241 ms** | **0.1329 ms** |  **1.00** |    **0.00** |  **410.3 KB** |        **1.00** |
| NumFlat_Lloyd  | 50000x8x32  | 207.078 ms | 8.2909 ms | 0.4545 ms |  2.45 |    0.01 |  36.47 KB |        0.09 |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.LcsGateBenchmarks-report-github

_As of 2026-09-20, measured at commit `4f685cd7fe136f1f05c542322e3fa2cee8a50d29`._

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.5 LTS (Noble Numbat)
AMD EPYC 7763, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.401
  [Host]   : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2
  ShortRun : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method     | Band | Mean         | Error        | StdDev    | Ratio | RatioSD | Allocated | Alloc Ratio |
|----------- |----- |-------------:|-------------:|----------:|------:|--------:|----------:|------------:|
| **Dp**         | **8**    |    **130.96 ns** |     **2.617 ns** |  **0.143 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Kernel     | 8    |     55.90 ns |     2.069 ns |  0.113 ns |  0.43 |    0.00 |         - |          NA |
| Dp_Cjk     | 8    |    132.02 ns |     2.500 ns |  0.137 ns |  1.01 |    0.00 |         - |          NA |
| Kernel_Cjk | 8    |     97.75 ns |     1.640 ns |  0.090 ns |  0.75 |    0.00 |         - |          NA |
|            |      |              |              |           |       |         |           |             |
| **Dp**         | **12**   |    **215.88 ns** |     **1.922 ns** |  **0.105 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Kernel     | 12   |     62.90 ns |     3.155 ns |  0.173 ns |  0.29 |    0.00 |         - |          NA |
| Dp_Cjk     | 12   |    224.19 ns |   179.381 ns |  9.832 ns |  1.04 |    0.04 |         - |          NA |
| Kernel_Cjk | 12   |    109.38 ns |     4.079 ns |  0.224 ns |  0.51 |    0.00 |         - |          NA |
|            |      |              |              |           |       |         |           |             |
| **Dp**         | **14**   |    **281.58 ns** |   **222.175 ns** | **12.178 ns** |  **1.00** |    **0.05** |         **-** |          **NA** |
| Kernel     | 14   |     67.40 ns |     0.544 ns |  0.030 ns |  0.24 |    0.01 |         - |          NA |
| Dp_Cjk     | 14   |    281.46 ns |   275.715 ns | 15.113 ns |  1.00 |    0.06 |         - |          NA |
| Kernel_Cjk | 14   |    114.67 ns |     0.793 ns |  0.043 ns |  0.41 |    0.02 |         - |          NA |
|            |      |              |              |           |       |         |           |             |
| **Dp**         | **16**   |    **366.48 ns** |    **88.168 ns** |  **4.833 ns** |  **1.00** |    **0.02** |         **-** |          **NA** |
| Kernel     | 16   |     71.89 ns |     4.520 ns |  0.248 ns |  0.20 |    0.00 |         - |          NA |
| Dp_Cjk     | 16   |    357.72 ns |   174.751 ns |  9.579 ns |  0.98 |    0.03 |         - |          NA |
| Kernel_Cjk | 16   |    119.89 ns |     1.661 ns |  0.091 ns |  0.33 |    0.00 |         - |          NA |
|            |      |              |              |           |       |         |           |             |
| **Dp**         | **18**   |    **433.31 ns** |     **6.738 ns** |  **0.369 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Kernel     | 18   |     73.92 ns |     2.368 ns |  0.130 ns |  0.17 |    0.00 |         - |          NA |
| Dp_Cjk     | 18   |    461.34 ns |    15.184 ns |  0.832 ns |  1.06 |    0.00 |         - |          NA |
| Kernel_Cjk | 18   |    125.15 ns |    41.529 ns |  2.276 ns |  0.29 |    0.00 |         - |          NA |
|            |      |              |              |           |       |         |           |             |
| **Dp**         | **20**   |    **766.41 ns** |   **372.756 ns** | **20.432 ns** |  **1.00** |    **0.03** |         **-** |          **NA** |
| Kernel     | 20   |     78.98 ns |     1.068 ns |  0.059 ns |  0.10 |    0.00 |         - |          NA |
| Dp_Cjk     | 20   |    772.41 ns |     2.442 ns |  0.134 ns |  1.01 |    0.02 |         - |          NA |
| Kernel_Cjk | 20   |    127.78 ns |     5.431 ns |  0.298 ns |  0.17 |    0.00 |         - |          NA |
|            |      |              |              |           |       |         |           |             |
| **Dp**         | **24**   |    **971.18 ns** |   **382.100 ns** | **20.944 ns** |  **1.00** |    **0.03** |         **-** |          **NA** |
| Kernel     | 24   |     86.03 ns |     0.764 ns |  0.042 ns |  0.09 |    0.00 |         - |          NA |
| Dp_Cjk     | 24   |  1,004.17 ns |    23.580 ns |  1.293 ns |  1.03 |    0.02 |         - |          NA |
| Kernel_Cjk | 24   |    140.88 ns |     2.795 ns |  0.153 ns |  0.15 |    0.00 |         - |          NA |
|            |      |              |              |           |       |         |           |             |
| **Dp**         | **32**   |  **1,532.99 ns** |   **246.952 ns** | **13.536 ns** |  **1.00** |    **0.01** |         **-** |          **NA** |
| Kernel     | 32   |    105.38 ns |     2.342 ns |  0.128 ns |  0.07 |    0.00 |         - |          NA |
| Dp_Cjk     | 32   |  1,580.19 ns |   145.491 ns |  7.975 ns |  1.03 |    0.01 |         - |          NA |
| Kernel_Cjk | 32   |    165.73 ns |     4.709 ns |  0.258 ns |  0.11 |    0.00 |         - |          NA |
|            |      |              |              |           |       |         |           |             |
| **Dp**         | **48**   |  **3,103.78 ns** |    **19.477 ns** |  **1.068 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Kernel     | 48   |    134.41 ns |     3.188 ns |  0.175 ns |  0.04 |    0.00 |         - |          NA |
| Dp_Cjk     | 48   |  3,586.63 ns |   923.294 ns | 50.609 ns |  1.16 |    0.01 |         - |          NA |
| Kernel_Cjk | 48   |    240.32 ns |     0.918 ns |  0.050 ns |  0.08 |    0.00 |         - |          NA |
|            |      |              |              |           |       |         |           |             |
| **Dp**         | **64**   |  **6,088.18 ns** | **1,427.547 ns** | **78.249 ns** |  **1.00** |    **0.02** |         **-** |          **NA** |
| Kernel     | 64   |    164.29 ns |     7.869 ns |  0.431 ns |  0.03 |    0.00 |         - |          NA |
| Dp_Cjk     | 64   |  5,097.76 ns |   679.307 ns | 37.235 ns |  0.84 |    0.01 |         - |          NA |
| Kernel_Cjk | 64   |    295.16 ns |     9.764 ns |  0.535 ns |  0.05 |    0.00 |         - |          NA |
|            |      |              |              |           |       |         |           |             |
| **Dp**         | **96**   | **12,411.62 ns** |   **812.759 ns** | **44.550 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Kernel     | 96   |    345.19 ns |     4.133 ns |  0.227 ns |  0.03 |    0.00 |         - |          NA |
| Dp_Cjk     | 96   | 12,463.31 ns | 1,179.148 ns | 64.633 ns |  1.00 |    0.01 |         - |          NA |
| Kernel_Cjk | 96   |    957.38 ns |   122.517 ns |  6.716 ns |  0.08 |    0.00 |         - |          NA |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.LevenshteinBenchmarks-report-github

_As of 2026-09-20, measured at commit `4f685cd7fe136f1f05c542322e3fa2cee8a50d29`._

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.5 LTS (Noble Numbat)
AMD EPYC 7763, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.401
  [Host]   : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2
  ShortRun : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method                     | Length | Mean         | Error      | StdDev    | Ratio | RatioSD | Allocated | Alloc Ratio |
|--------------------------- |------- |-------------:|-----------:|----------:|------:|--------:|----------:|------------:|
| **Distance_Utf16**             | **8**      |     **24.96 ns** |   **0.093 ns** |  **0.005 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Distance_Utf16_Cjk         | 8      |     24.70 ns |   0.127 ns |  0.007 ns |  0.99 |    0.00 |         - |          NA |
| Distance_CodePoint         | 8      |    119.27 ns |   1.204 ns |  0.066 ns |  4.78 |    0.00 |         - |          NA |
| NormalizedSimilarity_Utf16 | 8      |     25.02 ns |   0.956 ns |  0.052 ns |  1.00 |    0.00 |         - |          NA |
|                            |        |              |            |           |       |         |           |             |
| **Distance_Utf16**             | **64**     |    **276.64 ns** |   **6.026 ns** |  **0.330 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Distance_Utf16_Cjk         | 64     |    376.16 ns | 237.076 ns | 12.995 ns |  1.36 |    0.04 |         - |          NA |
| Distance_CodePoint         | 64     |    668.94 ns |  11.425 ns |  0.626 ns |  2.42 |    0.00 |         - |          NA |
| NormalizedSimilarity_Utf16 | 64     |    276.08 ns |   5.741 ns |  0.315 ns |  1.00 |    0.00 |         - |          NA |
|                            |        |              |            |           |       |         |           |             |
| **Distance_Utf16**             | **128**    |    **900.57 ns** |   **3.070 ns** |  **0.168 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Distance_Utf16_Cjk         | 128    |  2,009.63 ns | 203.962 ns | 11.180 ns |  2.23 |    0.01 |         - |          NA |
| Distance_CodePoint         | 128    |  1,646.95 ns |  91.326 ns |  5.006 ns |  1.83 |    0.00 |         - |          NA |
| NormalizedSimilarity_Utf16 | 128    |    902.08 ns |  29.548 ns |  1.620 ns |  1.00 |    0.00 |         - |          NA |
|                            |        |              |            |           |       |         |           |             |
| **Distance_Utf16**             | **512**    | **10,998.53 ns** | **142.048 ns** |  **7.786 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Distance_Utf16_Cjk         | 512    | 16,663.68 ns | 187.770 ns | 10.292 ns |  1.52 |    0.00 |         - |          NA |
| Distance_CodePoint         | 512    | 13,496.94 ns | 573.420 ns | 31.431 ns |  1.23 |    0.00 |         - |          NA |
| NormalizedSimilarity_Utf16 | 512    | 11,063.23 ns | 306.131 ns | 16.780 ns |  1.01 |    0.00 |         - |          NA |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.LevenshteinCodePointBenchmarks-report-github

_As of 2026-09-20, measured at commit `4f685cd7fe136f1f05c542322e3fa2cee8a50d29`._

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.5 LTS (Noble Numbat)
AMD EPYC 7763, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.401
  [Host]   : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2
  ShortRun : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method             | Length | Distinct | Mean         | Error        | StdDev      | Ratio | RatioSD | Allocated | Alloc Ratio |
|------------------- |------- |--------- |-------------:|-------------:|------------:|------:|--------:|----------:|------------:|
| **Distance_CodePoint** | **16**     | **32**       |     **338.6 ns** |     **18.88 ns** |     **1.03 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Distance_Utf16     | 16     | 32       |     235.6 ns |      5.72 ns |     0.31 ns |  0.70 |    0.00 |         - |          NA |
|                    |        |          |              |              |             |       |         |           |             |
| **Distance_CodePoint** | **16**     | **512**      |     **339.1 ns** |      **9.25 ns** |     **0.51 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Distance_Utf16     | 16     | 512      |     241.7 ns |      5.55 ns |     0.30 ns |  0.71 |    0.00 |         - |          NA |
|                    |        |          |              |              |             |       |         |           |             |
| **Distance_CodePoint** | **24**     | **32**       |     **421.8 ns** |      **0.63 ns** |     **0.03 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Distance_Utf16     | 24     | 32       |     322.5 ns |      9.48 ns |     0.52 ns |  0.76 |    0.00 |         - |          NA |
|                    |        |          |              |              |             |       |         |           |             |
| **Distance_CodePoint** | **24**     | **512**      |     **418.4 ns** |     **49.38 ns** |     **2.71 ns** |  **1.00** |    **0.01** |         **-** |          **NA** |
| Distance_Utf16     | 24     | 512      |     325.8 ns |      2.77 ns |     0.15 ns |  0.78 |    0.00 |         - |          NA |
|                    |        |          |              |              |             |       |         |           |             |
| **Distance_CodePoint** | **32**     | **32**       |     **503.6 ns** |     **73.63 ns** |     **4.04 ns** |  **1.00** |    **0.01** |         **-** |          **NA** |
| Distance_Utf16     | 32     | 32       |     409.5 ns |     54.33 ns |     2.98 ns |  0.81 |    0.01 |         - |          NA |
|                    |        |          |              |              |             |       |         |           |             |
| **Distance_CodePoint** | **32**     | **512**      |     **503.0 ns** |     **37.04 ns** |     **2.03 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Distance_Utf16     | 32     | 512      |     411.2 ns |      6.66 ns |     0.37 ns |  0.82 |    0.00 |         - |          NA |
|                    |        |          |              |              |             |       |         |           |             |
| **Distance_CodePoint** | **40**     | **32**       |     **595.9 ns** |      **7.03 ns** |     **0.39 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Distance_Utf16     | 40     | 32       |   1,306.7 ns |     22.90 ns |     1.26 ns |  2.19 |    0.00 |         - |          NA |
|                    |        |          |              |              |             |       |         |           |             |
| **Distance_CodePoint** | **40**     | **512**      |     **609.1 ns** |     **91.87 ns** |     **5.04 ns** |  **1.00** |    **0.01** |         **-** |          **NA** |
| Distance_Utf16     | 40     | 512      |   1,297.3 ns |     46.46 ns |     2.55 ns |  2.13 |    0.02 |         - |          NA |
|                    |        |          |              |              |             |       |         |           |             |
| **Distance_CodePoint** | **128**    | **32**       |   **1,894.3 ns** |     **56.00 ns** |     **3.07 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Distance_Utf16     | 128    | 32       |   5,645.3 ns |  1,027.41 ns |    56.32 ns |  2.98 |    0.03 |         - |          NA |
|                    |        |          |              |              |             |       |         |           |             |
| **Distance_CodePoint** | **128**    | **512**      |   **1,928.4 ns** |    **190.50 ns** |    **10.44 ns** |  **1.00** |    **0.01** |         **-** |          **NA** |
| Distance_Utf16     | 128    | 512      |   5,332.0 ns |    550.38 ns |    30.17 ns |  2.77 |    0.02 |         - |          NA |
|                    |        |          |              |              |             |       |         |           |             |
| **Distance_CodePoint** | **512**    | **32**       |  **14,791.8 ns** |    **296.16 ns** |    **16.23 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Distance_Utf16     | 512    | 32       |  64,141.0 ns |  2,840.06 ns |   155.67 ns |  4.34 |    0.01 |         - |          NA |
|                    |        |          |              |              |             |       |         |           |             |
| **Distance_CodePoint** | **512**    | **512**      | **451,978.1 ns** | **73,098.45 ns** | **4,006.77 ns** |  **1.00** |    **0.01** |         **-** |          **NA** |
| Distance_Utf16     | 512    | 512      |  58,535.4 ns |    626.86 ns |    34.36 ns |  0.13 |    0.00 |         - |          NA |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.LevenshteinIncumbentBenchmarks-report-github

_As of 2026-09-20, measured at commit `4f685cd7fe136f1f05c542322e3fa2cee8a50d29`._

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.5 LTS (Noble Numbat)
AMD EPYC 7763, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.401
  [Host]   : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2
  ShortRun : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method               | Length | Mean          | Error         | StdDev       | Ratio | RatioSD | Gen0   | Allocated | Alloc Ratio |
|--------------------- |------- |--------------:|--------------:|-------------:|------:|--------:|-------:|----------:|------------:|
| **Lodestar**             | **8**      |      **24.77 ns** |      **1.637 ns** |     **0.090 ns** |  **1.00** |    **0.00** |      **-** |         **-** |          **NA** |
| Fastenshtein         | 8      |      79.01 ns |      8.119 ns |     0.445 ns |  3.19 |    0.02 | 0.0033 |      56 B |          NA |
| Quickenshtein        | 8      |      82.50 ns |      0.870 ns |     0.048 ns |  3.33 |    0.01 |      - |         - |          NA |
| F23_StringSimilarity | 8      |     176.33 ns |      9.874 ns |     0.541 ns |  7.12 |    0.03 | 0.0076 |     128 B |          NA |
|                      |        |               |               |              |       |         |        |           |             |
| **Lodestar**             | **64**     |     **275.21 ns** |      **3.048 ns** |     **0.167 ns** |  **1.00** |    **0.00** |      **-** |         **-** |          **NA** |
| Fastenshtein         | 64     |   6,160.68 ns |  1,211.446 ns |    66.403 ns | 22.39 |    0.21 | 0.0153 |     280 B |          NA |
| Quickenshtein        | 64     |   1,357.31 ns |    201.678 ns |    11.055 ns |  4.93 |    0.03 |      - |         - |          NA |
| F23_StringSimilarity | 64     |  11,065.22 ns |    813.894 ns |    44.612 ns | 40.21 |    0.14 | 0.0305 |     576 B |          NA |
|                      |        |               |               |              |       |         |        |           |             |
| **Lodestar**             | **512**    |  **10,970.50 ns** |     **58.460 ns** |     **3.204 ns** |  **1.00** |    **0.00** |      **-** |         **-** |          **NA** |
| Fastenshtein         | 512    | 387,100.03 ns | 27,175.996 ns | 1,489.608 ns | 35.29 |    0.12 |      - |    2072 B |          NA |
| Quickenshtein        | 512    |  38,101.10 ns |  2,024.298 ns |   110.959 ns |  3.47 |    0.01 |      - |         - |          NA |
| F23_StringSimilarity | 512    | 716,633.29 ns | 66,464.881 ns | 3,643.164 ns | 65.32 |    0.29 |      - |    4161 B |          NA |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.MetaNumericsPcaBenchmarks-report-github

_As of 2026-09-20, measured at commit `4f685cd7fe136f1f05c542322e3fa2cee8a50d29`._

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.5 LTS (Noble Numbat)
AMD EPYC 7763, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.401
  [Host]   : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2
  ShortRun : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method                          | Shape   | Mean          | Error         | StdDev     | Ratio  | RatioSD | Gen0     | Gen1     | Gen2     | Allocated   | Alloc Ratio |
|-------------------------------- |-------- |--------------:|--------------:|-----------:|-------:|--------:|---------:|---------:|---------:|------------:|------------:|
| **Lodestar_ExplainedVarianceRatio** | **2000x10** |     **129.64 μs** |     **14.143 μs** |   **0.775 μs** |   **1.00** |    **0.01** |        **-** |        **-** |        **-** |     **2.38 KB** |        **1.00** |
| MetaNumerics_VarianceFraction   | 2000x10 |  92,748.66 μs |  3,014.775 μs | 165.250 μs | 715.46 |    3.87 | 833.3333 | 833.3333 | 833.3333 | 31413.37 KB |   13,226.68 |
|                                 |         |               |               |            |        |         |          |          |          |             |             |
| **Lodestar_ExplainedVarianceRatio** | **2000x50** |   **3,073.54 μs** |    **318.931 μs** |  **17.482 μs** |   **1.00** |    **0.01** |        **-** |        **-** |        **-** |    **42.07 KB** |        **1.00** |
| MetaNumerics_VarianceFraction   | 2000x50 | 422,242.56 μs | 12,540.039 μs | 687.362 μs | 137.38 |    0.70 |        - |        - |        - | 32054.48 KB |      762.01 |
|                                 |         |               |               |            |        |         |          |          |          |             |             |
| **Lodestar_ExplainedVarianceRatio** | **200x10**  |      **22.75 μs** |      **5.726 μs** |   **0.314 μs** |   **1.00** |    **0.02** |   **0.1221** |        **-** |        **-** |     **2.38 KB** |        **1.00** |
| MetaNumerics_VarianceFraction   | 200x10  |     851.67 μs |     22.158 μs |   1.215 μs |  37.44 |    0.45 |  99.6094 |  99.6094 |  99.6094 |   329.71 KB |      138.82 |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.MetricsBenchmarks-report-github

_As of 2026-09-20, measured at commit `4f685cd7fe136f1f05c542322e3fa2cee8a50d29`._

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.5 LTS (Noble Numbat)
AMD EPYC 7763, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.401
  [Host]   : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2
  ShortRun : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method         | Samples | Classes | Mean           | Error         | StdDev       | Gen0   | Allocated |
|--------------- |-------- |-------- |---------------:|--------------:|-------------:|-------:|----------:|
| **Matrix**         | **1000**    | **2**       |     **4,262.4 ns** |     **400.30 ns** |     **21.94 ns** | **0.0153** |     **376 B** |
| MatrixWeighted | 1000    | 2       |     7,210.7 ns |     280.08 ns |     15.35 ns | 0.0153 |     376 B |
| AccuracyScore  | 1000    | 2       |       123.1 ns |       0.89 ns |      0.05 ns |      - |         - |
| F1Macro        | 1000    | 2       |     4,507.7 ns |     157.26 ns |      8.62 ns | 0.0305 |     536 B |
| Report         | 1000    | 2       |     7,111.6 ns |      38.62 ns |      2.12 ns | 0.3128 |    5344 B |
| **Matrix**         | **1000**    | **10**      |     **4,596.6 ns** |     **274.99 ns** |     **15.07 ns** | **0.0763** |    **1312 B** |
| MatrixWeighted | 1000    | 10      |     7,479.7 ns |     313.44 ns |     17.18 ns | 0.0763 |    1312 B |
| AccuracyScore  | 1000    | 10      |       123.1 ns |       0.58 ns |      0.03 ns |      - |         - |
| F1Macro        | 1000    | 10      |     5,519.6 ns |     548.78 ns |     30.08 ns | 0.0992 |    1728 B |
| Report         | 1000    | 10      |    11,537.5 ns |   5,075.49 ns |    278.20 ns | 0.7324 |   12336 B |
| **Matrix**         | **100000**  | **2**       |   **439,135.8 ns** |  **52,648.55 ns** |  **2,885.84 ns** |      **-** |     **376 B** |
| MatrixWeighted | 100000  | 2       |   852,911.8 ns |   9,196.15 ns |    504.07 ns |      - |     377 B |
| AccuracyScore  | 100000  | 2       |    12,146.5 ns |     425.68 ns |     23.33 ns |      - |         - |
| F1Macro        | 100000  | 2       |   460,298.8 ns |   7,939.93 ns |    435.21 ns |      - |     536 B |
| Report         | 100000  | 2       |   462,509.7 ns |  20,281.93 ns |  1,111.72 ns |      - |    5368 B |
| **Matrix**         | **100000**  | **10**      |   **492,381.3 ns** |  **15,498.71 ns** |    **849.54 ns** |      **-** |    **1313 B** |
| MatrixWeighted | 100000  | 10      |   926,297.4 ns |  14,618.02 ns |    801.26 ns |      - |    1313 B |
| AccuracyScore  | 100000  | 10      |    12,074.2 ns |     103.41 ns |      5.67 ns |      - |         - |
| F1Macro        | 100000  | 10      |   492,338.3 ns |   6,954.51 ns |    381.20 ns |      - |    1729 B |
| Report         | 100000  | 10      |   500,641.0 ns |  32,937.05 ns |  1,805.39 ns |      - |   12681 B |
| **Matrix**         | **1000000** | **2**       | **4,603,282.5 ns** | **264,409.49 ns** | **14,493.18 ns** |      **-** |     **382 B** |
| MatrixWeighted | 1000000 | 2       | 8,273,975.5 ns | 473,745.46 ns | 25,967.59 ns |      - |     388 B |
| AccuracyScore  | 1000000 | 2       |   120,142.4 ns |   2,208.63 ns |    121.06 ns |      - |         - |
| F1Macro        | 1000000 | 2       | 4,762,539.8 ns | 199,327.70 ns | 10,925.82 ns |      - |     542 B |
| Report         | 1000000 | 2       | 4,613,290.4 ns | 361,784.15 ns | 19,830.61 ns |      - |    5390 B |
| **Matrix**         | **1000000** | **10**      | **4,907,109.9 ns** | **104,799.27 ns** |  **5,744.40 ns** |      **-** |    **1318 B** |
| MatrixWeighted | 1000000 | 10      | 9,437,398.1 ns |  81,983.30 ns |  4,493.78 ns |      - |    1324 B |
| AccuracyScore  | 1000000 | 10      |   119,942.7 ns |   4,808.95 ns |    263.59 ns |      - |         - |
| F1Macro        | 1000000 | 10      | 4,913,918.9 ns |  83,543.40 ns |  4,579.30 ns |      - |    1734 B |
| Report         | 1000000 | 10      | 4,927,812.1 ns | 128,700.24 ns |  7,054.49 ns |      - |   12726 B |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.MetricsIncumbentBenchmarks-report-github

_As of 2026-09-20, measured at commit `4f685cd7fe136f1f05c542322e3fa2cee8a50d29`._

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.5 LTS (Noble Numbat)
AMD EPYC 7763, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.401
  [Host]   : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2
  ShortRun : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method   | Samples | Request       | Mean          | Error         | StdDev       | Ratio    | RatioSD | Gen0     | Gen1     | Gen2     | Allocated  | Alloc Ratio |
|--------- |-------- |-------------- |--------------:|--------------:|-------------:|---------:|--------:|---------:|---------:|---------:|-----------:|------------:|
| **Lodestar** | **100000**  | **Bundle**        |   **7,969.06 μs** |    **558.815 μs** |    **30.631 μs** |     **1.00** |    **0.00** |        **-** |        **-** |        **-** |     **1080 B** |        **1.00** |
| MlNet    | 100000  | Bundle        |  34,066.14 μs |    665.310 μs |    36.468 μs |     4.27 |    0.01 | 600.0000 | 600.0000 | 600.0000 |  5089622 B |    4,712.61 |
|          |         |               |               |               |              |          |         |          |          |          |            |             |
| **Lodestar** | **100000**  | **AccuracyAlone** |      **11.23 μs** |      **1.520 μs** |     **0.083 μs** |     **1.00** |    **0.01** |        **-** |        **-** |        **-** |          **-** |          **NA** |
| MlNet    | 100000  | AccuracyAlone |  34,420.96 μs |  1,196.899 μs |    65.606 μs | 3,064.15 |   20.30 | 600.0000 | 600.0000 | 600.0000 |  5090157 B |          NA |
|          |         |               |               |               |              |          |         |          |          |          |            |             |
| **Lodestar** | **1000000** | **Bundle**        |  **97,268.64 μs** | **49,827.303 μs** | **2,731.203 μs** |     **1.00** |    **0.03** |        **-** |        **-** |        **-** |          **-** |          **NA** |
| MlNet    | 1000000 | Bundle        | 220,529.97 μs |  1,975.140 μs |   108.264 μs |     2.27 |    0.05 |        - |        - |        - | 23232104 B |          NA |
|          |         |               |               |               |              |          |         |          |          |          |            |             |
| **Lodestar** | **1000000** | **AccuracyAlone** |     **108.12 μs** |     **11.438 μs** |     **0.627 μs** |     **1.00** |    **0.01** |        **-** |        **-** |        **-** |          **-** |          **NA** |
| MlNet    | 1000000 | AccuracyAlone | 221,194.73 μs |  5,576.900 μs |   305.689 μs | 2,045.92 |   10.55 |        - |        - |        - | 23228104 B |          NA |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.MultiClassRocAucBenchmarks-report-github

_As of 2026-09-19, measured at commit `4f685cd7fe136f1f05c542322e3fa2cee8a50d29`._

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.5 LTS (Noble Numbat)
AMD EPYC 9V74, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.401
  [Host]   : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2
  ShortRun : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method    | Samples | Mean        | Error      | StdDev   | Allocated |
|---------- |-------- |------------:|-----------:|---------:|----------:|
| **OneVsRest** | **100000**  |    **32.45 ms** |   **0.624 ms** | **0.034 ms** |     **538 B** |
| OneVsOne  | 100000  |    82.80 ms |   2.146 ms | 0.118 ms |  801865 B |
| **OneVsRest** | **1000000** |   **482.30 ms** | **169.645 ms** | **9.299 ms** |         **-** |
| OneVsOne  | 1000000 | 1,082.33 ms |  70.443 ms | 3.861 ms | 8003648 B |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.MultilabelConfusionMatrixBenchmarks-report-github

_As of 2026-09-20, measured at commit `4f685cd7fe136f1f05c542322e3fa2cee8a50d29`._

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.5 LTS (Noble Numbat)
AMD EPYC 7763, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.401
  [Host]   : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2
  ShortRun : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method           | Rows   | Mean      | Error      | StdDev    | Gen0      | Gen1      | Gen2     | Allocated   |
|----------------- |------- |----------:|-----------:|----------:|----------:|----------:|---------:|------------:|
| PerLabel         | 100000 |  6.847 ms |  0.0091 ms | 0.0005 ms |         - |         - |        - |     6.28 KB |
| PerLabelWeighted | 100000 | 11.388 ms |  0.5324 ms | 0.0292 ms |         - |         - |        - |     6.28 KB |
| PerSample        | 100000 | 55.051 ms | 11.4316 ms | 0.6266 ms | 2555.5556 | 2444.4444 | 777.7778 | 31250.62 KB |
| PerClass         | 100000 |  4.516 ms |  0.1068 ms | 0.0059 ms |         - |         - |        - |     6.43 KB |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.MyersGateBenchmarks-report-github

_As of 2026-09-20, measured at commit `4f685cd7fe136f1f05c542322e3fa2cee8a50d29`._

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.5 LTS (Noble Numbat)
AMD EPYC 7763, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.401
  [Host]   : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2
  ShortRun : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method     | Band | Mean         | Error        | StdDev     | Ratio | RatioSD | Allocated | Alloc Ratio |
|----------- |----- |-------------:|-------------:|-----------:|------:|--------:|----------:|------------:|
| **Dp**         | **4**    |     **74.01 ns** |     **1.655 ns** |   **0.091 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Kernel     | 4    |     73.50 ns |     0.458 ns |   0.025 ns |  0.99 |    0.00 |         - |          NA |
| Dp_Cjk     | 4    |     74.33 ns |     2.780 ns |   0.152 ns |  1.00 |    0.00 |         - |          NA |
| Kernel_Cjk | 4    |     73.77 ns |     0.654 ns |   0.036 ns |  1.00 |    0.00 |         - |          NA |
|            |      |              |              |            |       |         |           |             |
| **Dp**         | **6**    |    **103.65 ns** |     **1.633 ns** |   **0.090 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Kernel     | 6    |     79.37 ns |     2.602 ns |   0.143 ns |  0.77 |    0.00 |         - |          NA |
| Dp_Cjk     | 6    |    104.41 ns |     3.832 ns |   0.210 ns |  1.01 |    0.00 |         - |          NA |
| Kernel_Cjk | 6    |    129.75 ns |     2.502 ns |   0.137 ns |  1.25 |    0.00 |         - |          NA |
|            |      |              |              |            |       |         |           |             |
| **Dp**         | **8**    |    **156.84 ns** |     **5.083 ns** |   **0.279 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Kernel     | 8    |     92.91 ns |     1.388 ns |   0.076 ns |  0.59 |    0.00 |         - |          NA |
| Dp_Cjk     | 8    |    156.60 ns |    25.185 ns |   1.380 ns |  1.00 |    0.01 |         - |          NA |
| Kernel_Cjk | 8    |    179.59 ns |     2.403 ns |   0.132 ns |  1.15 |    0.00 |         - |          NA |
|            |      |              |              |            |       |         |           |             |
| **Dp**         | **10**   |    **197.56 ns** |     **3.045 ns** |   **0.167 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Kernel     | 10   |    101.58 ns |     2.042 ns |   0.112 ns |  0.51 |    0.00 |         - |          NA |
| Dp_Cjk     | 10   |    197.01 ns |     5.774 ns |   0.317 ns |  1.00 |    0.00 |         - |          NA |
| Kernel_Cjk | 10   |    149.92 ns |     1.282 ns |   0.070 ns |  0.76 |    0.00 |         - |          NA |
|            |      |              |              |            |       |         |           |             |
| **Dp**         | **12**   |    **253.06 ns** |   **128.647 ns** |   **7.052 ns** |  **1.00** |    **0.03** |         **-** |          **NA** |
| Kernel     | 12   |    110.27 ns |     5.882 ns |   0.322 ns |  0.44 |    0.01 |         - |          NA |
| Dp_Cjk     | 12   |    247.78 ns |    84.853 ns |   4.651 ns |  0.98 |    0.03 |         - |          NA |
| Kernel_Cjk | 12   |    161.79 ns |     9.425 ns |   0.517 ns |  0.64 |    0.02 |         - |          NA |
|            |      |              |              |            |       |         |           |             |
| **Dp**         | **16**   |    **408.90 ns** |     **7.970 ns** |   **0.437 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Kernel     | 16   |    132.06 ns |    20.526 ns |   1.125 ns |  0.32 |    0.00 |         - |          NA |
| Dp_Cjk     | 16   |    422.54 ns |   226.951 ns |  12.440 ns |  1.03 |    0.03 |         - |          NA |
| Kernel_Cjk | 16   |    179.26 ns |     0.422 ns |   0.023 ns |  0.44 |    0.00 |         - |          NA |
|            |      |              |              |            |       |         |           |             |
| **Dp**         | **24**   |    **834.02 ns** |   **123.647 ns** |   **6.777 ns** |  **1.00** |    **0.01** |         **-** |          **NA** |
| Kernel     | 24   |    162.14 ns |    22.033 ns |   1.208 ns |  0.19 |    0.00 |         - |          NA |
| Dp_Cjk     | 24   |    841.36 ns |     4.596 ns |   0.252 ns |  1.01 |    0.01 |         - |          NA |
| Kernel_Cjk | 24   |    224.43 ns |     0.272 ns |   0.015 ns |  0.27 |    0.00 |         - |          NA |
|            |      |              |              |            |       |         |           |             |
| **Dp**         | **32**   |  **1,449.79 ns** |    **26.900 ns** |   **1.474 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Kernel     | 32   |    198.47 ns |    33.056 ns |   1.812 ns |  0.14 |    0.00 |         - |          NA |
| Dp_Cjk     | 32   |  1,462.00 ns |   117.320 ns |   6.431 ns |  1.01 |    0.00 |         - |          NA |
| Kernel_Cjk | 32   |    268.91 ns |     1.429 ns |   0.078 ns |  0.19 |    0.00 |         - |          NA |
|            |      |              |              |            |       |         |           |             |
| **Dp**         | **48**   |  **3,304.54 ns** |    **59.125 ns** |   **3.241 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Kernel     | 48   |    271.05 ns |     9.057 ns |   0.496 ns |  0.08 |    0.00 |         - |          NA |
| Dp_Cjk     | 48   |  3,440.49 ns | 1,083.469 ns |  59.389 ns |  1.04 |    0.02 |         - |          NA |
| Kernel_Cjk | 48   |    354.45 ns |    19.122 ns |   1.048 ns |  0.11 |    0.00 |         - |          NA |
|            |      |              |              |            |       |         |           |             |
| **Dp**         | **64**   |  **6,336.28 ns** |   **201.547 ns** |  **11.047 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Kernel     | 64   |    342.83 ns |     4.316 ns |   0.237 ns |  0.05 |    0.00 |         - |          NA |
| Dp_Cjk     | 64   |  6,623.32 ns | 2,770.151 ns | 151.841 ns |  1.05 |    0.02 |         - |          NA |
| Kernel_Cjk | 64   |    445.14 ns |     3.432 ns |   0.188 ns |  0.07 |    0.00 |         - |          NA |
|            |      |              |              |            |       |         |           |             |
| **Dp**         | **96**   | **14,030.58 ns** | **3,164.015 ns** | **173.430 ns** |  **1.00** |    **0.02** |         **-** |          **NA** |
| Kernel     | 96   |    743.90 ns |     6.342 ns |   0.348 ns |  0.05 |    0.00 |         - |          NA |
| Dp_Cjk     | 96   | 14,073.17 ns | 1,316.511 ns |  72.162 ns |  1.00 |    0.01 |         - |          NA |
| Kernel_Cjk | 96   |  1,524.67 ns |   278.443 ns |  15.262 ns |  0.11 |    0.00 |         - |          NA |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.OsaBenchmarks-report-github

_As of 2026-09-20, measured at commit `4f685cd7fe136f1f05c542322e3fa2cee8a50d29`._

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.5 LTS (Noble Numbat)
AMD EPYC 7763, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.401
  [Host]   : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2
  ShortRun : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method             | Length | Mean         | Error        | StdDev     | Ratio | RatioSD | Allocated | Alloc Ratio |
|------------------- |------- |-------------:|-------------:|-----------:|------:|--------:|----------:|------------:|
| **Distance_Utf16**     | **8**      |     **39.85 ns** |     **3.868 ns** |   **0.212 ns** |  **1.00** |    **0.01** |         **-** |          **NA** |
| Distance_CodePoint | 8      |    124.07 ns |     1.217 ns |   0.067 ns |  3.11 |    0.01 |         - |          NA |
|                    |        |              |              |            |       |         |           |             |
| **Distance_Utf16**     | **32**     |    **144.89 ns** |     **2.686 ns** |   **0.147 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Distance_CodePoint | 32     |  1,476.38 ns |   519.482 ns |  28.475 ns | 10.19 |    0.17 |         - |          NA |
|                    |        |              |              |            |       |         |           |             |
| **Distance_Utf16**     | **64**     |    **322.00 ns** |     **6.829 ns** |   **0.374 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Distance_CodePoint | 64     |  8,803.42 ns | 3,380.965 ns | 185.322 ns | 27.34 |    0.50 |         - |          NA |
|                    |        |              |              |            |       |         |           |             |
| **Distance_Utf16**     | **128**    | **50,160.09 ns** |   **835.931 ns** |  **45.820 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Distance_CodePoint | 128    | 47,484.41 ns | 8,743.990 ns | 479.288 ns |  0.95 |    0.01 |         - |          NA |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.PartialFitBenchmarks-report-github

_As of 2026-09-20, measured at commit `4f685cd7fe136f1f05c542322e3fa2cee8a50d29`._

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.5 LTS (Noble Numbat)
AMD EPYC 7763, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.401
  [Host]   : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2
  ShortRun : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method                | RowCount | BatchCount | Mean        | Error      | StdDev    | Ratio | Gen0   | Allocated | Alloc Ratio |
|---------------------- |--------- |----------- |------------:|-----------:|----------:|------:|-------:|----------:|------------:|
| **WholeFit**              | **10000**    | **10**         |   **341.76 μs** |  **20.371 μs** |  **1.117 μs** |  **1.00** |      **-** |     **808 B** |        **1.00** |
| BatchedFit            | 10000    | 10         |   456.31 μs |  30.435 μs |  1.668 μs |  1.34 |      - |    3680 B |        4.55 |
| SparseFit             | 10000    | 10         |    76.90 μs |  11.696 μs |  0.641 μs |  0.23 |      - |     704 B |        0.87 |
| DenseFitOfTheSameData | 10000    | 10         |   479.32 μs |   9.377 μs |  0.514 μs |  1.40 |      - |     784 B |        0.97 |
|                       |          |            |             |            |           |       |        |           |             |
| **WholeFit**              | **10000**    | **100**        |   **368.44 μs** |  **18.913 μs** |  **1.037 μs** |  **1.00** |      **-** |     **808 B** |        **1.00** |
| BatchedFit            | 10000    | 100        |   730.74 μs |  23.562 μs |  1.292 μs |  1.98 | 1.9531 |   36801 B |       45.55 |
| SparseFit             | 10000    | 100        |    77.09 μs |   5.170 μs |  0.283 μs |  0.21 |      - |     704 B |        0.87 |
| DenseFitOfTheSameData | 10000    | 100        |   470.93 μs |  15.105 μs |  0.828 μs |  1.28 |      - |     784 B |        0.97 |
|                       |          |            |             |            |           |       |        |           |             |
| **WholeFit**              | **100000**   | **10**         | **3,671.15 μs** |  **76.769 μs** |  **4.208 μs** |  **1.00** |      **-** |     **811 B** |        **1.00** |
| BatchedFit            | 100000   | 10         | 4,261.63 μs | 199.266 μs | 10.922 μs |  1.16 |      - |    3686 B |        4.55 |
| SparseFit             | 100000   | 10         | 1,724.87 μs | 123.168 μs |  6.751 μs |  0.47 |      - |     705 B |        0.87 |
| DenseFitOfTheSameData | 100000   | 10         | 4,771.60 μs | 157.290 μs |  8.622 μs |  1.30 |      - |     790 B |        0.97 |
|                       |          |            |             |            |           |       |        |           |             |
| **WholeFit**              | **100000**   | **100**        | **3,430.97 μs** |  **64.493 μs** |  **3.535 μs** |  **1.00** |      **-** |     **811 B** |        **1.00** |
| BatchedFit            | 100000   | 100        | 5,068.59 μs | 924.145 μs | 50.655 μs |  1.48 |      - |   36806 B |       45.38 |
| SparseFit             | 100000   | 100        | 1,709.10 μs |  79.775 μs |  4.373 μs |  0.50 |      - |     705 B |        0.87 |
| DenseFitOfTheSameData | 100000   | 100        | 4,811.64 μs | 268.515 μs | 14.718 μs |  1.40 |      - |     790 B |        0.97 |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.PartialRatioLongNeedleBenchmarks-report-github

_As of 2026-09-20, measured at commit `4f685cd7fe136f1f05c542322e3fa2cee8a50d29`._

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.5 LTS (Noble Numbat)
AMD EPYC 7763, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.401
  [Host]   : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2
  ShortRun : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method      | NeedleLength | Mean         | Error     | StdDev    | Allocated |
|------------ |------------- |-------------:|----------:|----------:|----------:|
| **Embedded**    | **65**           |    **10.521 μs** | **0.0629 μs** | **0.0034 μs** |         **-** |
| EqualLength | 65           |     2.916 μs | 0.1089 μs | 0.0060 μs |         - |
| **Embedded**    | **128**          |    **39.281 μs** | **0.6733 μs** | **0.0369 μs** |         **-** |
| EqualLength | 128          |     5.341 μs | 0.1608 μs | 0.0088 μs |         - |
| **Embedded**    | **512**          | **1,350.657 μs** | **4.3281 μs** | **0.2372 μs** |         **-** |
| EqualLength | 512          |    44.810 μs | 0.5890 μs | 0.0323 μs |         - |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.PartitionValidityBenchmarks-report-github

_As of 2026-09-20, measured at commit `4f685cd7fe136f1f05c542322e3fa2cee8a50d29`._

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.5 LTS (Noble Numbat)
AMD EPYC 7763, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.401
  [Host]   : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2
  ShortRun : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method                | Samples | Mean     | Error    | StdDev   | Gen0     | Gen1     | Gen2     | Allocated |
|---------------------- |-------- |---------:|---------:|---------:|---------:|---------:|---------:|----------:|
| DaviesBouldinScore    | 1000000 | 10.35 ms | 1.775 ms | 0.097 ms | 140.6250 | 140.6250 | 140.6250 |   3.82 MB |
| CalinskiHarabaszScore | 1000000 | 15.21 ms | 1.031 ms | 0.057 ms | 140.6250 | 140.6250 | 140.6250 |   3.82 MB |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.PersistenceBenchmarks-report-github

_As of 2026-09-20, measured at commit `4f685cd7fe136f1f05c542322e3fa2cee8a50d29`._

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.5 LTS (Noble Numbat)
AMD EPYC 7763, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.401
  [Host]   : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2
  ShortRun : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method                 | Mean      | Error     | StdDev    | Gen0     | Gen1     | Gen2     | Allocated   |
|----------------------- |----------:|----------:|----------:|---------:|---------:|---------:|------------:|
| VocabTxt               |  4.144 ms | 4.1331 ms | 0.2266 ms | 109.3750 | 101.5625 |  31.2500 |  3711.63 KB |
| TokenizerJsonWordPiece | 11.136 ms | 1.7445 ms | 0.0956 ms | 187.5000 | 171.8750 |  46.8750 |  5852.45 KB |
| TokenizerJsonUnigram   | 12.422 ms | 0.2288 ms | 0.0125 ms |  78.1250 |  62.5000 |  15.6250 |  4748.81 KB |
| SpieceModel            |  3.916 ms | 1.8716 ms | 0.1026 ms | 109.3750 | 101.5625 |  31.2500 |   3440.1 KB |
| TfidfSave              |  1.655 ms | 0.1719 ms | 0.0094 ms |  21.4844 |  15.6250 |  15.6250 |  2137.05 KB |
| TfidfLoad              |  4.254 ms | 0.1325 ms | 0.0073 ms |  85.9375 |  78.1250 |  23.4375 |  2930.51 KB |
| EmbeddingIndexSave     |  4.067 ms | 0.2756 ms | 0.0151 ms | 187.5000 | 187.5000 | 187.5000 | 20349.83 KB |
| EmbeddingIndexLoad     |  5.274 ms | 0.4327 ms | 0.0237 ms | 171.8750 | 132.8125 | 109.3750 | 16094.43 KB |
| EmbeddingIndexSaveFile | 49.818 ms | 8.7439 ms | 0.4793 ms |        - |        - |        - |   323.49 KB |
| EmbeddingIndexLoadGzip | 71.026 ms | 2.1294 ms | 0.1167 ms |        - |        - |        - | 16095.21 KB |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.PrecompiledNormalizerBenchmarks-report-github

_As of 2026-09-20, measured at commit `4f685cd7fe136f1f05c542322e3fa2cee8a50d29`._

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.5 LTS (Noble Numbat)
AMD EPYC 7763, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.401
  [Host]   : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2
  ShortRun : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method             | Mean     | Error    | StdDev   | Gen0     | Allocated |
|------------------- |---------:|---------:|---------:|---------:|----------:|
| NormalizeDocuments | 13.48 ms | 0.712 ms | 0.039 ms | 171.8750 |   2.75 MB |
| EncodeDocuments    | 58.25 ms | 2.321 ms | 0.127 ms | 444.4444 |   8.19 MB |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.PrincipalComponentVarianceBenchmarks-report-github

_As of 2026-09-20, measured at commit `4f685cd7fe136f1f05c542322e3fa2cee8a50d29`._

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.5 LTS (Noble Numbat)
AMD EPYC 7763, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.401
  [Host]   : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2
  ShortRun : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method                     | Shape   | Mean         | Error      | StdDev    | Ratio | Gen0     | Gen1     | Gen2     | Allocated | Alloc Ratio |
|--------------------------- |-------- |-------------:|-----------:|----------:|------:|---------:|---------:|---------:|----------:|------------:|
| **Lodestar_ExplainedVariance** | **100x200** |  **9,106.26 μs** | **157.254 μs** |  **8.620 μs** |  **1.00** |  **46.8750** |  **46.8750** |  **46.8750** | **318.28 KB** |        **1.00** |
| NumFlat_Pca                | 100x200 | 14,764.75 μs | 325.466 μs | 17.840 μs |  1.62 | 187.5000 | 187.5000 | 187.5000 | 628.54 KB |        1.97 |
|                            |         |              |            |           |       |          |          |          |           |             |
| **Lodestar_ExplainedVariance** | **2000x10** |    **131.58 μs** |   **7.331 μs** |  **0.402 μs** |  **1.00** |        **-** |        **-** |        **-** |   **2.38 KB** |        **1.00** |
| NumFlat_Pca                | 2000x10 |    197.54 μs |  14.861 μs |  0.815 μs |  1.50 |        - |        - |        - |   1.94 KB |        0.82 |
|                            |         |              |            |           |       |          |          |          |           |             |
| **Lodestar_ExplainedVariance** | **2000x50** |  **2,782.61 μs** |  **91.313 μs** |  **5.005 μs** |  **1.00** |        **-** |        **-** |        **-** |  **42.07 KB** |        **1.00** |
| NumFlat_Pca                | 2000x50 |  2,683.89 μs | 162.362 μs |  8.900 μs |  0.96 |        - |        - |        - |  40.07 KB |        0.95 |
|                            |         |              |            |           |       |          |          |          |           |             |
| **Lodestar_ExplainedVariance** | **200x10**  |     **22.50 μs** |   **0.488 μs** |  **0.027 μs** |  **1.00** |   **0.1221** |        **-** |        **-** |   **2.38 KB** |        **1.00** |
| NumFlat_Pca                | 200x10  |     25.54 μs |   0.780 μs |  0.043 μs |  1.14 |   0.0916 |        - |        - |   1.94 KB |        0.82 |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.ProcessExtractBenchmarks-report-github

_As of 2026-09-20, measured at commit `4f685cd7fe136f1f05c542322e3fa2cee8a50d29`._

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.5 LTS (Noble Numbat)
AMD EPYC 7763, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.401
  [Host]   : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2
  ShortRun : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method     | Limit | Mean     | Error     | StdDev    | Ratio | Allocated | Alloc Ratio |
|----------- |------ |---------:|----------:|----------:|------:|----------:|------------:|
| **Extract**    | **1**     | **6.878 ms** | **0.1493 ms** | **0.0082 ms** |  **1.00** |     **118 B** |        **1.00** |
| ExtractOne | 1     | 6.728 ms | 0.4556 ms | 0.0250 ms |  0.98 |         - |        0.00 |
|            |       |          |           |           |       |           |             |
| **Extract**    | **5**     | **6.912 ms** | **0.0672 ms** | **0.0037 ms** |  **1.00** |     **214 B** |        **1.00** |
| ExtractOne | 5     | 6.738 ms | 0.3464 ms | 0.0190 ms |  0.97 |         - |        0.00 |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.QgramBenchmarks-report-github

_As of 2026-09-20, measured at commit `4f685cd7fe136f1f05c542322e3fa2cee8a50d29`._

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.5 LTS (Noble Numbat)
AMD EPYC 7763, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.401
  [Host]   : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2
  ShortRun : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method            | Q | Mean     | Error     | StdDev    | Gen0   | Allocated |
|------------------ |-- |---------:|----------:|----------:|-------:|----------:|
| **JaccardSimilarity** | **1** | **4.779 μs** | **1.1582 μs** | **0.0635 μs** | **0.0076** |     **192 B** |
| **JaccardSimilarity** | **3** | **5.851 μs** | **0.3769 μs** | **0.0207 μs** | **0.0076** |     **192 B** |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.RankingMetricsBenchmarks-report-github

_As of 2026-09-20, measured at commit `4f685cd7fe136f1f05c542322e3fa2cee8a50d29`._

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.5 LTS (Noble Numbat)
AMD EPYC 7763, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.401
  [Host]   : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2
  ShortRun : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method                            | Rows   | Mean      | Error     | StdDev    | Gen0    | Gen1    | Gen2    | Allocated |
|---------------------------------- |------- |----------:|----------:|----------:|--------:|--------:|--------:|----------:|
| NdcgTieAveraged                   | 100000 | 36.898 ms | 0.6249 ms | 0.0343 ms |       - |       - |       - |  800349 B |
| NdcgIgnoringTies                  | 100000 | 34.444 ms | 0.5303 ms | 0.0291 ms |       - |       - |       - |  800345 B |
| DcgTieAveraged                    | 100000 | 21.822 ms | 1.0782 ms | 0.0591 ms |       - |       - |       - |  800215 B |
| ReciprocalRankScore               | 100000 | 17.991 ms | 0.2049 ms | 0.0112 ms |       - |       - |       - |         - |
| CoverageErrorScore                | 100000 |  5.870 ms | 0.0423 ms | 0.0023 ms | 15.6250 | 15.6250 | 15.6250 |  800271 B |
| LabelRankingAveragePrecisionScore | 100000 | 53.039 ms | 0.3736 ms | 0.0205 ms |       - |       - |       - |         - |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.RatcliffObershelpBenchmarks-report-github

_As of 2026-09-20, measured at commit `4f685cd7fe136f1f05c542322e3fa2cee8a50d29`._

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.5 LTS (Noble Numbat)
AMD EPYC 7763, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.401
  [Host]   : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2
  ShortRun : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method                   | Length | Mean         | Error       | StdDev    | Ratio | RatioSD | Allocated | Alloc Ratio |
|------------------------- |------- |-------------:|------------:|----------:|------:|--------:|----------:|------------:|
| **Similarity_Containment**   | **64**     |     **371.4 ns** |    **24.39 ns** |   **1.34 ns** |  **1.00** |    **0.00** |         **-** |          **NA** |
| Similarity_NearDuplicate | 64     |   6,018.1 ns |   194.85 ns |  10.68 ns | 16.20 |    0.06 |         - |          NA |
|                          |        |              |             |           |       |         |           |             |
| **Similarity_Containment**   | **512**    |  **23,181.7 ns** | **3,899.06 ns** | **213.72 ns** |  **1.00** |    **0.01** |         **-** |          **NA** |
| Similarity_NearDuplicate | 512    | 674,569.5 ns | 1,715.46 ns |  94.03 ns | 29.10 |    0.23 |         - |          NA |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.RegressionMetricsBenchmarks-report-github

_As of 2026-09-20, measured at commit `4f685cd7fe136f1f05c542322e3fa2cee8a50d29`._

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.5 LTS (Noble Numbat)
AMD EPYC 7763, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.401
  [Host]   : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2
  ShortRun : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method   | Samples | Mean        | Error      | StdDev    | Gen0     | Gen1     | Gen2     | Allocated |
|--------- |-------- |------------:|-----------:|----------:|---------:|---------:|---------:|----------:|
| **Mse**      | **100000**  |    **42.75 μs** |  **25.732 μs** |  **1.410 μs** |        **-** |        **-** |        **-** |         **-** |
| Mae      | 100000  |    42.12 μs |   3.070 μs |  0.168 μs |        - |        - |        - |         - |
| R2Score  | 100000  |   109.84 μs |   4.194 μs |  0.230 μs |        - |        - |        - |      64 B |
| MedianAe | 100000  |   514.32 μs | 200.937 μs | 11.014 μs | 199.2188 | 199.2188 | 199.2188 |  800186 B |
| **Mse**      | **1000000** |   **424.83 μs** | **135.165 μs** |  **7.409 μs** |        **-** |        **-** |        **-** |         **-** |
| Mae      | 1000000 |   421.11 μs |  10.751 μs |  0.589 μs |        - |        - |        - |         - |
| R2Score  | 1000000 | 1,095.31 μs |  23.432 μs |  1.284 μs |        - |        - |        - |      65 B |
| MedianAe | 1000000 | 5,826.90 μs |  61.622 μs |  3.378 μs | 320.3125 | 320.3125 | 320.3125 | 8000269 B |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.RobustScalerSparseBenchmarks-report-github

_As of 2026-09-20, measured at commit `4f685cd7fe136f1f05c542322e3fa2cee8a50d29`._

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.5 LTS (Noble Numbat)
AMD EPYC 7763, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.401
  [Host]   : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2
  ShortRun : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method | Shape        | Mean     | Error    | StdDev   | Gen0    | Gen1    | Gen2    | Allocated |
|------- |------------- |---------:|---------:|---------:|--------:|--------:|--------:|----------:|
| **Fit**    | **2000x2000x20** | **27.65 ms** | **1.754 ms** | **0.096 ms** | **93.7500** | **93.7500** | **93.7500** |  **375.3 KB** |
| **Fit**    | **500x20000x5**  | **43.73 ms** | **1.652 ms** | **0.091 ms** |       **-** |       **-** |       **-** | **492.47 KB** |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.ScalerIncumbentBenchmarks-report-github

_As of 2026-09-20, measured at commit `4f685cd7fe136f1f05c542322e3fa2cee8a50d29`._

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.5 LTS (Noble Numbat)
AMD EPYC 7763, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.401
  [Host]     : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2
  Job-BMEHAV : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2
  ShortRun   : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2

LaunchCount=1
```

<!-- markdownlint-disable MD060 -->

| Method                            | Job        | InvocationCount | IterationCount | RunStrategy | UnrollFactor | WarmupCount | RowCount | Mean         | Error        | StdDev       | Ratio | RatioSD | Gen0     | Gen1     | Gen2     | Allocated  | Alloc Ratio |
|---------------------------------- |----------- |---------------- |--------------- |------------ |------------- |------------ |--------- |-------------:|-------------:|-------------:|------:|--------:|---------:|---------:|---------:|-----------:|------------:|
| **Lodestar_MinMax**                   | **Job-BMEHAV** | **1**               | **20**             | **Throughput**  | **1**            | **5**           | **1000**     |    **114.46 μs** |     **2.475 μs** |     **2.541 μs** |  **1.00** |    **0.03** |        **-** |        **-** |        **-** |   **79.59 KB** |        **1.00** |
| Lodestar_MaxAbs                   | Job-BMEHAV | 1               | 20             | Throughput  | 1            | 5           | 1000     |    105.02 μs |     0.451 μs |     0.422 μs |  0.92 |    0.02 |        - |        - |        - |   79.14 KB |        0.99 |
| Lodestar_Robust                   | Job-BMEHAV | 1               | 20             | Throughput  | 1            | 5           | 1000     |  2,256.38 μs |    30.746 μs |    35.407 μs | 19.72 |    0.53 |        - |        - |        - |  157.51 KB |        1.98 |
| Lodestar_Standard                 | Job-BMEHAV | 1               | 20             | Throughput  | 1            | 5           | 1000     |    157.91 μs |    19.099 μs |    20.436 μs |  1.38 |    0.18 |        - |        - |        - |   79.66 KB |        1.00 |
| MlNet_NormalizeMinMax_Fit         | Job-BMEHAV | 1               | 20             | Throughput  | 1            | 5           | 1000     |    423.55 μs |    12.587 μs |    14.495 μs |  3.70 |    0.15 |        - |        - |        - |     9.3 KB |        0.12 |
| MlNet_NormalizeMinMax_Read        | Job-BMEHAV | 1               | 20             | Throughput  | 1            | 5           | 1000     |  2,267.16 μs |    79.990 μs |    85.588 μs | 19.82 |    0.85 |        - |        - |        - |  306.27 KB |        3.85 |
| MlNet_NormalizeRobustScaling_Read | Job-BMEHAV | 1               | 20             | Throughput  | 1            | 5           | 1000     |  6,600.30 μs |   113.148 μs |   121.067 μs | 57.69 |    1.63 |        - |        - |        - |   449.6 KB |        5.65 |
|                                   |            |                 |                |             |              |             |          |              |              |              |       |         |          |          |          |            |             |
| Lodestar_MinMax                   | ShortRun   | Default         | 3              | Default     | 16           | 3           | 1000     |     43.18 μs |     6.948 μs |     0.381 μs |  1.00 |    0.01 |   4.7607 |        - |        - |   78.87 KB |        1.00 |
| Lodestar_MaxAbs                   | ShortRun   | Default         | 3              | Default     | 16           | 3           | 1000     |     41.36 μs |     8.801 μs |     0.482 μs |  0.96 |    0.01 |   4.7607 |        - |        - |    78.4 KB |        0.99 |
| Lodestar_Robust                   | ShortRun   | Default         | 3              | Default     | 16           | 3           | 1000     |    457.68 μs |    16.121 μs |     0.884 μs | 10.60 |    0.08 |   9.2773 |        - |        - |  156.79 KB |        1.99 |
| Lodestar_Standard                 | ShortRun   | Default         | 3              | Default     | 16           | 3           | 1000     |     56.75 μs |     3.387 μs |     0.186 μs |  1.31 |    0.01 |   4.7607 |        - |        - |   78.71 KB |        1.00 |
| MlNet_NormalizeMinMax_Fit         | ShortRun   | Default         | 3              | Default     | 16           | 3           | 1000     |  1,546.31 μs | 4,399.273 μs |   241.139 μs | 35.81 |    4.84 |  83.4961 |   7.3242 |        - |  1366.2 KB |       17.32 |
| MlNet_NormalizeMinMax_Read        | ShortRun   | Default         | 3              | Default     | 16           | 3           | 1000     |    987.59 μs |   585.682 μs |    32.103 μs | 22.87 |    0.67 |  39.0625 |   1.9531 |        - |  630.74 KB |        8.00 |
| MlNet_NormalizeRobustScaling_Read | ShortRun   | Default         | 3              | Default     | 16           | 3           | 1000     |  1,619.91 μs | 2,471.966 μs |   135.497 μs | 37.51 |    2.73 |  35.1563 |        - |        - |  614.67 KB |        7.79 |
|                                   |            |                 |                |             |              |             |          |              |              |              |       |         |          |          |          |            |             |
| **Lodestar_MinMax**                   | **Job-BMEHAV** | **1**               | **20**             | **Throughput**  | **1**            | **5**           | **20000**    |  **1,546.51 μs** |    **32.049 μs** |    **36.907 μs** |  **1.00** |    **0.03** |        **-** |        **-** |        **-** | **1563.68 KB** |       **1.000** |
| Lodestar_MaxAbs                   | Job-BMEHAV | 1               | 20             | Throughput  | 1            | 5           | 20000    |  1,343.40 μs |    18.187 μs |    20.214 μs |  0.87 |    0.02 |        - |        - |        - | 1563.52 KB |       1.000 |
| Lodestar_Robust                   | Job-BMEHAV | 1               | 20             | Throughput  | 1            | 5           | 20000    | 15,444.83 μs |    53.015 μs |    56.725 μs |  9.99 |    0.24 |        - |        - |        - | 3126.26 KB |       1.999 |
| Lodestar_Standard                 | Job-BMEHAV | 1               | 20             | Throughput  | 1            | 5           | 20000    |  1,859.99 μs |    23.569 μs |    26.197 μs |  1.20 |    0.03 |        - |        - |        - | 1564.03 KB |       1.000 |
| MlNet_NormalizeMinMax_Fit         | Job-BMEHAV | 1               | 20             | Throughput  | 1            | 5           | 20000    |  6,811.10 μs |    56.455 μs |    60.407 μs |  4.41 |    0.11 |        - |        - |        - |     9.3 KB |       0.006 |
| MlNet_NormalizeMinMax_Read        | Job-BMEHAV | 1               | 20             | Throughput  | 1            | 5           | 20000    | 16,928.66 μs | 2,071.700 μs | 2,385.772 μs | 10.95 |    1.53 |        - |        - |        - |  455.55 KB |       0.291 |
| MlNet_NormalizeRobustScaling_Read | Job-BMEHAV | 1               | 20             | Throughput  | 1            | 5           | 20000    | 32,184.32 μs | 2,325.548 μs | 2,584.841 μs | 20.82 |    1.70 |        - |        - |        - | 4169.42 KB |       2.666 |
|                                   |            |                 |                |             |              |             |          |              |              |              |       |         |          |          |          |            |             |
| Lodestar_MinMax                   | ShortRun   | Default         | 3              | Default     | 16           | 3           | 20000    |  1,224.66 μs |   942.001 μs |    51.634 μs |  1.00 |    0.05 | 332.0313 | 332.0313 | 332.0313 | 1564.24 KB |        1.00 |
| Lodestar_MaxAbs                   | ShortRun   | Default         | 3              | Default     | 16           | 3           | 20000    |  1,198.76 μs |   702.214 μs |    38.491 μs |  0.98 |    0.04 | 332.0313 | 332.0313 | 332.0313 | 1562.98 KB |        1.00 |
| Lodestar_Robust                   | ShortRun   | Default         | 3              | Default     | 16           | 3           | 20000    | 14,435.96 μs |   246.372 μs |    13.504 μs | 11.80 |    0.42 | 890.6250 | 890.6250 | 890.6250 | 3126.11 KB |        2.00 |
| Lodestar_Standard                 | ShortRun   | Default         | 3              | Default     | 16           | 3           | 20000    |  1,564.56 μs |   469.575 μs |    25.739 μs |  1.28 |    0.05 | 332.0313 | 332.0313 | 332.0313 |  1563.3 KB |        1.00 |
| MlNet_NormalizeMinMax_Fit         | ShortRun   | Default         | 3              | Default     | 16           | 3           | 20000    |  1,246.18 μs |   961.737 μs |    52.716 μs |  1.02 |    0.05 |  19.5313 |   3.9063 |        - |  345.85 KB |        0.22 |
| MlNet_NormalizeMinMax_Read        | ShortRun   | Default         | 3              | Default     | 16           | 3           | 20000    |  4,785.95 μs | 5,438.021 μs |   298.076 μs |  3.91 |    0.25 |  31.2500 |        - |        - |  532.56 KB |        0.34 |
| MlNet_NormalizeRobustScaling_Read | ShortRun   | Default         | 3              | Default     | 16           | 3           | 20000    | 19,734.17 μs | 1,660.869 μs |    91.038 μs | 16.13 |    0.58 | 250.0000 | 125.0000 |        - | 4204.02 KB |        2.69 |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.SentencePieceBpeLineageBenchmarks-report-github

_As of 2026-09-20, measured at commit `4f685cd7fe136f1f05c542322e3fa2cee8a50d29`._

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.5 LTS (Noble Numbat)
AMD EPYC 7763, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.401
  [Host]   : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2
  ShortRun : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method          | Model   | Mean     | Error   | StdDev  | Gen0      | Allocated |
|---------------- |-------- |---------:|--------:|--------:|----------:|----------:|
| **EncodeDocuments** | **Llama2**  | **136.4 ms** | **4.51 ms** | **0.25 ms** | **2250.0000** |  **37.05 MB** |
| **EncodeDocuments** | **Mistral** | **131.6 ms** | **5.43 ms** | **0.30 ms** | **2250.0000** |  **37.03 MB** |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.SilhouetteBenchmarks-report-github

_As of 2026-09-20, measured at commit `4f685cd7fe136f1f05c542322e3fa2cee8a50d29`._

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.5 LTS (Noble Numbat)
AMD EPYC 7763, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.401
  [Host]   : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2
  ShortRun : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method    | Samples | Mean      | Error    | StdDev   | Gen0    | Gen1    | Gen2    | Allocated |
|---------- |-------- |----------:|---------:|---------:|--------:|--------:|--------:|----------:|
| **PerSample** | **2000**    |  **27.29 ms** | **0.478 ms** | **0.026 ms** | **31.2500** | **31.2500** | **31.2500** | **148.75 KB** |
| **PerSample** | **5000**    | **182.54 ms** | **7.845 ms** | **0.430 ms** |       **-** |       **-** |       **-** |  **371.6 KB** |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.SimilaritySketchBenchmarks-report-github

_As of 2026-09-20, measured at commit `4f685cd7fe136f1f05c542322e3fa2cee8a50d29`._

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.5 LTS (Noble Numbat)
AMD EPYC 7763, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.401
  [Host]   : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2
  ShortRun : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method               | Documents | Permutations | Mean       | Error      | StdDev    | Ratio | Gen0      | Gen1      | Gen2     | Allocated    | Alloc Ratio |
|--------------------- |---------- |------------- |-----------:|-----------:|----------:|------:|----------:|----------:|---------:|-------------:|------------:|
| **ExactPairwise**        | **500**       | **64**           |  **51.348 ms** |  **1.4122 ms** | **0.0774 ms** |  **1.00** |  **400.0000** |         **-** |        **-** |   **8152.42 KB** |        **1.00** |
| SketchThenVerify     | 500       | 64           |  11.907 ms |  0.4671 ms | 0.0256 ms |  0.23 |  171.8750 |  156.2500 |  78.1250 |   2492.48 KB |        0.31 |
| SignaturesOnly       | 500       | 64           |   8.633 ms |  0.5642 ms | 0.0309 ms |  0.17 |   15.6250 |         - |        - |    304.74 KB |        0.04 |
| AffineSignaturesOnly | 500       | 64           |   7.003 ms |  0.4935 ms | 0.0270 ms |  0.14 |   15.6250 |         - |        - |    305.28 KB |        0.04 |
| FingerprintsOnly     | 500       | 64           |  10.351 ms |  1.0539 ms | 0.0578 ms |  0.20 |   15.6250 |         - |        - |     429.7 KB |        0.05 |
|                      |           |              |            |            |           |       |           |           |          |              |             |
| **ExactPairwise**        | **500**       | **128**          |  **51.108 ms** |  **0.9033 ms** | **0.0495 ms** |  **1.00** |  **400.0000** |         **-** |        **-** |   **8152.42 KB** |        **1.00** |
| SketchThenVerify     | 500       | 128          |  13.875 ms |  0.7754 ms | 0.0425 ms |  0.27 |  312.5000 |  312.5000 | 218.7500 |   4538.23 KB |        0.56 |
| SignaturesOnly       | 500       | 128          |  10.360 ms |  0.9466 ms | 0.0519 ms |  0.20 |   15.6250 |         - |        - |    429.73 KB |        0.05 |
| AffineSignaturesOnly | 500       | 128          |   7.069 ms |  0.3112 ms | 0.0171 ms |  0.14 |   23.4375 |         - |        - |    430.78 KB |        0.05 |
| FingerprintsOnly     | 500       | 128          |  10.382 ms |  2.1916 ms | 0.1201 ms |  0.20 |   15.6250 |         - |        - |     429.7 KB |        0.05 |
|                      |           |              |            |            |           |       |           |           |          |              |             |
| **ExactPairwise**        | **2000**      | **64**           | **886.032 ms** | **29.2243 ms** | **1.6019 ms** |  **1.00** | **7000.0000** |         **-** |        **-** | **126360.09 KB** |       **1.000** |
| SketchThenVerify     | 2000      | 64           |  46.280 ms |  4.7334 ms | 0.2595 ms |  0.05 |  818.1818 |  818.1818 | 454.5455 |  10165.84 KB |       0.080 |
| SignaturesOnly       | 2000      | 64           |  34.168 ms |  1.8193 ms | 0.0997 ms |  0.04 |   66.6667 |         - |        - |   1218.84 KB |       0.010 |
| AffineSignaturesOnly | 2000      | 64           |  32.693 ms |  1.9358 ms | 0.1061 ms |  0.04 |   62.5000 |         - |        - |   1219.38 KB |       0.010 |
| FingerprintsOnly     | 2000      | 64           |  42.100 ms |  0.7266 ms | 0.0398 ms |  0.05 |   83.3333 |         - |        - |   1718.79 KB |       0.014 |
|                      |           |              |            |            |           |       |           |           |          |              |             |
| **ExactPairwise**        | **2000**      | **128**          | **884.703 ms** | **38.3633 ms** | **2.1028 ms** |  **1.00** | **7000.0000** |         **-** |        **-** | **126360.09 KB** |        **1.00** |
| SketchThenVerify     | 2000      | 128          |  62.855 ms | 20.8547 ms | 1.1431 ms |  0.07 | 1500.0000 | 1500.0000 | 750.0000 |  18494.61 KB |        0.15 |
| SignaturesOnly       | 2000      | 128          |  46.376 ms |  0.9879 ms | 0.0542 ms |  0.05 |   90.9091 |         - |        - |   1718.85 KB |        0.01 |
| AffineSignaturesOnly | 2000      | 128          |  28.098 ms |  0.3159 ms | 0.0173 ms |  0.03 |   93.7500 |         - |        - |   1719.86 KB |        0.01 |
| FingerprintsOnly     | 2000      | 128          |  41.770 ms |  0.1946 ms | 0.0107 ms |  0.05 |   83.3333 |         - |        - |   1718.81 KB |        0.01 |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.SplitterIncumbentBenchmarks-report-github

_As of 2026-09-20, measured at commit `4f685cd7fe136f1f05c542322e3fa2cee8a50d29`._

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.5 LTS (Noble Numbat)
AMD EPYC 7763, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.401
  [Host]   : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2
  ShortRun : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method                          | SampleCount | Mean          | Error        | StdDev      | Ratio | RatioSD | Gen0     | Gen1     | Gen2     | Allocated  | Alloc Ratio |
|-------------------------------- |------------ |--------------:|-------------:|------------:|------:|--------:|---------:|---------:|---------:|-----------:|------------:|
| **Lodestar_KFold**                  | **10000**       |     **90.233 μs** |    **17.849 μs** |   **0.9784 μs** |  **1.00** |    **0.01** |  **16.6016** |   **6.5918** |        **-** |  **273.94 KB** |        **1.00** |
| Lodestar_StratifiedKFold        | 10000       |    203.682 μs |    21.047 μs |   1.1536 μs |  2.26 |    0.02 |  19.0430 |   4.6387 |        - |  313.53 KB |        1.14 |
| Lodestar_TrainTest              | 10000       |      4.805 μs |     1.733 μs |   0.0950 μs |  0.05 |    0.00 |   2.3880 |   0.2594 |        - |   39.14 KB |        0.14 |
| MlNet_CrossValidationSplit      | 10000       |    330.891 μs |    40.707 μs |   2.2313 μs |  3.67 |    0.04 |   2.4414 |   0.9766 |        - |   40.55 KB |        0.15 |
| MlNet_CrossValidationSplit_Read | 10000       |  6,047.319 μs |   242.247 μs |  13.2784 μs | 67.02 |    0.64 |   7.8125 |        - |        - |  149.06 KB |        0.54 |
| MlNet_TrainTestSplit            | 10000       |     62.159 μs |     1.488 μs |   0.0816 μs |  0.69 |    0.01 |   0.7324 |   0.2441 |        - |   12.55 KB |        0.05 |
| MlNet_TrainTestSplit_Read       | 10000       |  1,101.435 μs |   134.823 μs |   7.3901 μs | 12.21 |    0.13 |   1.9531 |        - |        - |   34.26 KB |        0.13 |
|                                 |             |               |              |             |       |         |          |          |          |            |             |
| **Lodestar_KFold**                  | **100000**      |  **1,103.268 μs** |   **109.451 μs** |   **5.9994 μs** |  **1.00** |    **0.01** | **445.3125** | **433.5938** | **421.8750** | **2738.21 KB** |       **1.000** |
| Lodestar_StratifiedKFold        | 100000      |  2,326.110 μs |   158.503 μs |   8.6881 μs |  2.11 |    0.01 | 617.1875 | 601.5625 | 593.7500 | 3130.73 KB |       1.143 |
| Lodestar_TrainTest              | 100000      |     82.091 μs |    92.695 μs |   5.0809 μs |  0.07 |    0.00 |  54.1992 |  54.1992 |  54.1992 |  391.15 KB |       0.143 |
| MlNet_CrossValidationSplit      | 100000      |    319.009 μs |    24.562 μs |   1.3463 μs |  0.29 |    0.00 |   2.4414 |   0.4883 |        - |   40.55 KB |       0.015 |
| MlNet_CrossValidationSplit_Read | 100000      | 44,105.951 μs | 2,099.146 μs | 115.0613 μs | 39.98 |    0.21 |        - |        - |        - |  148.79 KB |       0.054 |
| MlNet_TrainTestSplit            | 100000      |     64.198 μs |     1.696 μs |   0.0930 μs |  0.06 |    0.00 |   0.7324 |   0.2441 |        - |   12.55 KB |       0.005 |
| MlNet_TrainTestSplit_Read       | 100000      |  7,821.041 μs |   613.227 μs |  33.6130 μs |  7.09 |    0.04 |        - |        - |        - |   34.18 KB |       0.012 |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.StopWordBenchmarks-report-github

_As of 2026-09-20, measured at commit `4f685cd7fe136f1f05c542322e3fa2cee8a50d29`._

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.5 LTS (Noble Numbat)
AMD EPYC 7763, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.401
  [Host]   : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2
  ShortRun : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method               | Documents | Mean      | Error     | StdDev    | Ratio | Gen0     | Gen1     | Gen2     | Allocated  | Alloc Ratio |
|--------------------- |---------- |----------:|----------:|----------:|------:|---------:|---------:|---------:|-----------:|------------:|
| **Count**                | **200**       |  **4.776 ms** | **0.2955 ms** | **0.0162 ms** |  **1.00** | **109.3750** | **109.3750** | **109.3750** | **1366.79 KB** |        **1.00** |
| CountWithStopWords   | 200       |  4.298 ms | 0.2334 ms | 0.0128 ms |  0.90 |  39.0625 |  15.6250 |        - |  725.83 KB |        0.53 |
| Hashing              | 200       |  4.836 ms | 0.6061 ms | 0.0332 ms |  1.01 |  70.3125 |  70.3125 |  70.3125 | 1051.16 KB |        0.77 |
| HashingWithStopWords | 200       |  4.494 ms | 0.3073 ms | 0.0168 ms |  0.94 |  31.2500 |  15.6250 |        - |   591.9 KB |        0.43 |
|                      |           |           |           |           |       |          |          |          |            |             |
| **Count**                | **1000**      | **15.564 ms** | **0.5958 ms** | **0.0327 ms** |  **1.00** | **812.5000** | **812.5000** | **812.5000** | **5880.49 KB** |        **1.00** |
| CountWithStopWords   | 1000      | 13.741 ms | 0.2812 ms | 0.0154 ms |  0.88 | 375.0000 | 375.0000 | 375.0000 | 3155.02 KB |        0.54 |
| Hashing              | 1000      | 16.359 ms | 0.9094 ms | 0.0498 ms |  1.05 | 656.2500 | 562.5000 | 562.5000 | 4793.27 KB |        0.82 |
| HashingWithStopWords | 1000      | 14.980 ms | 0.7981 ms | 0.0437 ms |  0.96 | 265.6250 | 265.6250 | 265.6250 | 2633.78 KB |        0.45 |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.TextRankBenchmarks-report-github

_As of 2026-09-20, measured at commit `4f685cd7fe136f1f05c542322e3fa2cee8a50d29`._

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.5 LTS (Noble Numbat)
AMD EPYC 7763, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.401
  [Host]   : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2
  ShortRun : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method  | Words | Mean      | Error      | StdDev   | Gen0      | Gen1      | Allocated |
|-------- |------ |----------:|-----------:|---------:|----------:|----------:|----------:|
| **Extract** | **2000**  |  **14.61 ms** |   **2.906 ms** | **0.159 ms** |  **187.5000** |  **125.0000** |   **3.13 MB** |
| **Extract** | **8000**  | **328.25 ms** | **181.856 ms** | **9.968 ms** | **2000.0000** | **1000.0000** |  **35.34 MB** |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.TokenizerIncumbentBenchmarks-report-github

_As of 2026-09-20, measured at commit `4f685cd7fe136f1f05c542322e3fa2cee8a50d29`._

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.5 LTS (Noble Numbat)
AMD EPYC 7763, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.401
  [Host]   : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2
  ShortRun : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method       | Model         | Mean      | Error     | StdDev   | Ratio | RatioSD | Gen0      | Allocated | Alloc Ratio |
|------------- |-------------- |----------:|----------:|---------:|------:|--------:|----------:|----------:|------------:|
| **Lodestar**     | **WordPiece**     |  **21.23 ms** |  **0.763 ms** | **0.042 ms** |  **1.00** |    **0.00** |  **531.2500** |   **8.71 MB** |        **1.00** |
| MlTokenizers | WordPiece     |  53.03 ms |  8.927 ms | 0.489 ms |  2.50 |    0.02 |  200.0000 |   3.55 MB |        0.41 |
|              |               |           |           |          |       |         |           |           |             |
| **Lodestar**     | **SentencePiece** |  **44.21 ms** |  **4.297 ms** | **0.236 ms** |  **1.00** |    **0.01** |  **333.3333** |   **5.44 MB** |        **1.00** |
| MlTokenizers | SentencePiece |  54.85 ms |  1.021 ms | 0.056 ms |  1.24 |    0.01 |  100.0000 |   3.09 MB |        0.57 |
|              |               |           |           |          |       |         |           |           |             |
| **Lodestar**     | **ByteLevelBpe**  |  **80.89 ms** |  **2.469 ms** | **0.135 ms** |  **1.00** |    **0.00** | **1714.2857** |  **28.47 MB** |        **1.00** |
| MlTokenizers | ByteLevelBpe  | 233.57 ms | 18.412 ms | 1.009 ms |  2.89 |    0.01 | 3666.6667 |  59.08 MB |        2.08 |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.TopKAccuracyBenchmarks-report-github

_As of 2026-09-20, measured at commit `4f685cd7fe136f1f05c542322e3fa2cee8a50d29`._

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.5 LTS (Noble Numbat)
AMD EPYC 7763, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.401
  [Host]   : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2
  ShortRun : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method | Classes | Mean     | Error    | StdDev   | Allocated |
|------- |-------- |---------:|---------:|---------:|----------:|
| **TopTwo** | **10**      | **12.25 ms** | **0.044 ms** | **0.002 ms** |         **-** |
| **TopTwo** | **100**     | **82.81 ms** | **0.555 ms** | **0.030 ms** |         **-** |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.VectorMathBenchmarks-report-github

_As of 2026-09-20, measured at commit `4f685cd7fe136f1f05c542322e3fa2cee8a50d29`._

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.5 LTS (Noble Numbat)
AMD EPYC 7763, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.401
  [Host]   : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2
  ShortRun : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method | Dim  | Mean      | Error    | StdDev   | Ratio | Allocated | Alloc Ratio |
|------- |----- |----------:|---------:|---------:|------:|----------:|------------:|
| **Dot**    | **384**  |  **47.50 ns** | **2.648 ns** | **0.145 ns** |  **1.00** |         **-** |          **NA** |
| L2Norm | 384  |  48.24 ns | 0.882 ns | 0.048 ns |  1.02 |         - |          NA |
|        |      |           |          |          |       |           |             |
| **Dot**    | **768**  |  **95.42 ns** | **0.557 ns** | **0.031 ns** |  **1.00** |         **-** |          **NA** |
| L2Norm | 768  |  92.53 ns | 2.420 ns | 0.133 ns |  0.97 |         - |          NA |
|        |      |           |          |          |       |           |             |
| **Dot**    | **1024** | **123.80 ns** | **1.980 ns** | **0.109 ns** |  **1.00** |         **-** |          **NA** |
| L2Norm | 1024 | 122.30 ns | 0.754 ns | 0.041 ns |  0.99 |         - |          NA |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.VectorizerBenchmarks-report-github

_As of 2026-09-20, measured at commit `4f685cd7fe136f1f05c542322e3fa2cee8a50d29`._

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.5 LTS (Noble Numbat)
AMD EPYC 7763, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.401
  [Host]   : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2
  ShortRun : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method                | Documents | Mean      | Error     | StdDev    | Ratio | RatioSD | Gen0      | Gen1      | Gen2      | Allocated   | Alloc Ratio |
|---------------------- |---------- |----------:|----------:|----------:|------:|--------:|----------:|----------:|----------:|------------:|------------:|
| **Count**                 | **200**       |  **2.290 ms** | **0.1836 ms** | **0.0101 ms** |  **1.00** |    **0.01** |   **15.6250** |   **11.7188** |         **-** |      **303 KB** |        **1.00** |
| Tfidf                 | 200       |  2.311 ms | 0.0935 ms | 0.0051 ms |  1.01 |    0.00 |   19.5313 |   15.6250 |         - |   332.14 KB |        1.10 |
| CountBigrams          | 200       |  2.730 ms | 0.1171 ms | 0.0064 ms |  1.19 |    0.01 |   35.1563 |   23.4375 |         - |   590.34 KB |        1.95 |
| CountCharWordBoundary | 200       |  2.110 ms | 0.1665 ms | 0.0091 ms |  0.92 |    0.00 |  382.8125 |  382.8125 |  382.8125 |   1685.7 KB |        5.56 |
| Hashing               | 200       |  2.303 ms | 0.0774 ms | 0.0042 ms |  1.01 |    0.00 |   11.7188 |    7.8125 |         - |   233.65 KB |        0.77 |
|                       |           |           |           |           |       |         |           |           |           |             |             |
| **Count**                 | **1000**      |  **4.395 ms** | **0.6249 ms** | **0.0343 ms** |  **1.00** |    **0.01** |  **109.3750** |  **109.3750** |  **109.3750** |  **1280.03 KB** |        **1.00** |
| Tfidf                 | 1000      |  4.485 ms | 0.2535 ms | 0.0139 ms |  1.02 |    0.01 |  140.6250 |  140.6250 |  140.6250 |  1424.43 KB |        1.11 |
| CountBigrams          | 1000      |  6.591 ms | 0.2030 ms | 0.0111 ms |  1.50 |    0.01 |  390.6250 |  390.6250 |  390.6250 |   2291.9 KB |        1.79 |
| CountCharWordBoundary | 1000      | 12.897 ms | 0.2005 ms | 0.0110 ms |  2.93 |    0.02 | 1046.8750 | 1015.6250 | 1015.6250 | 12022.21 KB |        9.39 |
| Hashing               | 1000      |  4.392 ms | 0.3347 ms | 0.0183 ms |  1.00 |    0.01 |   70.3125 |   70.3125 |   70.3125 |  1015.48 KB |        0.79 |

<!-- markdownlint-enable MD060 -->

### Lodestar.Text.Benchmarks.VectorizerIncumbentBenchmarks-report-github

_As of 2026-09-20, measured at commit `4f685cd7fe136f1f05c542322e3fa2cee8a50d29`._

```text
BenchmarkDotNet v0.14.0, Ubuntu 24.04.5 LTS (Noble Numbat)
AMD EPYC 7763, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.401
  [Host]   : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2
  ShortRun : .NET 10.0.12 (10.0.1226.42308), X64 RyuJIT AVX2

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```

<!-- markdownlint-disable MD060 -->

| Method   | Documents | Mean       | Error      | StdDev     | Ratio | RatioSD | Gen0       | Gen1       | Gen2       | Allocated | Alloc Ratio |
|--------- |---------- |-----------:|-----------:|-----------:|------:|--------:|-----------:|-----------:|-----------:|----------:|------------:|
| **Lodestar** | **200**       |   **5.335 ms** |   **6.913 ms** |  **0.3789 ms** |  **1.00** |    **0.09** |   **140.6250** |   **140.6250** |   **140.6250** |   **2.01 MB** |        **1.00** |
| MlNet    | 200       |  65.730 ms | 306.167 ms | 16.7820 ms | 12.36 |    2.83 |  7500.0000 |  7500.0000 |  7500.0000 |  28.27 MB |       14.09 |
|          |           |            |            |            |       |         |            |            |            |           |             |
| **Lodestar** | **1000**      |  **19.244 ms** |   **5.465 ms** |  **0.2996 ms** |  **1.00** |    **0.02** |  **1500.0000** |  **1500.0000** |  **1500.0000** |   **9.17 MB** |        **1.00** |
| MlNet    | 1000      | 371.049 ms | 130.026 ms |  7.1271 ms | 19.28 |    0.41 | 78000.0000 | 78000.0000 | 78000.0000 | 324.41 MB |       35.36 |

<!-- markdownlint-enable MD060 -->

### compare-glm

_As of 2026-09-20, measured at commit `4f685cd7fe136f1f05c542322e3fa2cee8a50d29`._

```text
Python: {'scipy': '1.18.1', 'statsmodels': '0.15.0', 'numpy': '2.5.3'} (py 3.12.14)
C#:     Lodestar on .NET 10.0.12
```

<!-- markdownlint-disable MD060 -->

| operation | C# ms | Py ms | wall | C# cpu | Py cpu | cpu |
|:---|---:|---:|---:|---:|---:|---:|
| glm_negative_binomial_n1000 | 0.404 | 3.308 | 8.19x | 0.404 | 3.307 | 8.19x |
| glm_gamma_n1000 | 0.488 | 4.112 | 8.42x | 0.488 | 4.111 | 8.42x |
| glm_poisson_exposure_n1000 | 0.401 | 3.876 | 9.68x | 0.401 | 3.876 | 9.68x |
| mnlogit_n1000 | 0.840 | 17.879 | 21.29x | 0.840 | 17.876 | 21.28x |
| glm_negative_binomial_n10000 | 3.598 | 14.013 | 3.89x | 3.606 | 14.012 | 3.89x |
| glm_gamma_n10000 | 4.134 | 12.959 | 3.13x | 4.142 | 12.958 | 3.13x |
| glm_poisson_exposure_n10000 | 4.336 | 12.944 | 2.99x | 4.343 | 12.942 | 2.98x |
| mnlogit_n10000 | 8.494 | 97.296 | 11.45x | 8.500 | 97.290 | 11.45x |
| glm_negative_binomial_n100000 | 36.620 | 134.691 | 3.68x | 36.837 | 537.635 | 14.60x |
| glm_gamma_n100000 | 42.312 | 151.317 | 3.58x | 42.536 | 604.938 | 14.22x |
| glm_poisson_exposure_n100000 | 55.468 | 128.203 | 2.31x | 55.984 | 511.818 | 9.14x |
| mnlogit_n100000 | 84.955 | 926.104 | 10.90x | 85.114 | 1665.520 | 19.57x |

ratio > 1 means Lodestar is faster. cpu is the honest one on both sides:
elapsed time hides .NET's background GC threads, and numpy's BLAS
threads too -- statsmodels at 100 000 rows spends ~10x more cpu than wall.

<!-- markdownlint-enable MD060 -->

### compare-indel

_As of 2026-09-20, measured at commit `4f685cd7fe136f1f05c542322e3fa2cee8a50d29`._

```text
Python: rapidfuzz 3.14.6 (py 3.12.14)
C#:     Lodestar.Text on .NET 10.0.12 (mode Utf16Unit)
```

<!-- markdownlint-disable MD060 -->

| alphabet | length | Python ns/pair | C# ns/pair | speedup (py/C#) |
|---|---:|---:|---:|:---|
| latin | 8 | 115.6 | 27.8 | 4.15x C# faster |
| latin | 32 | 181.0 | 88.9 | 2.04x C# faster |
| latin | 128 | 470.5 | 419.7 | 1.12x C# faster |
| latin | 512 | 4446.6 | 4864.9 | 1.09x Py faster |
| cjk | 8 | 147.4 | 27.8 | 5.31x C# faster |
| cjk | 32 | 337.6 | 221.6 | 1.52x C# faster |
| cjk | 128 | 1934.8 | 1377.1 | 1.40x C# faster |
| cjk | 512 | 14825.3 | 8826.9 | 1.68x C# faster |

Note: Indel is len(a)+len(b)-2*LCS on both sides, so this compares the subsequence kernels. Lodestar's is Hyyro's bit-parallel LLCS above a pattern of 8 and a rolling-row dynamic program below it (#273).

<!-- markdownlint-enable MD060 -->

### compare-levenshtein

_As of 2026-09-20, measured at commit `4f685cd7fe136f1f05c542322e3fa2cee8a50d29`._

```text
Python: rapidfuzz 3.14.6 (py 3.12.14)
C#:     Lodestar.Text on .NET 10.0.12 (mode Utf16Unit)
```

<!-- markdownlint-disable MD060 -->

| alphabet | length | Python ns/pair | C# ns/pair | speedup (py/C#) |
|---|---:|---:|---:|:---|
| latin | 8 | 146.6 | 18.4 | 7.97x C# faster |
| latin | 32 | 280.8 | 157.9 | 1.78x C# faster |
| latin | 128 | 1669.8 | 845.4 | 1.98x C# faster |
| latin | 512 | 13954.5 | 10807.3 | 1.29x C# faster |
| cjk | 8 | 163.8 | 17.9 | 9.17x C# faster |
| cjk | 32 | 389.1 | 288.0 | 1.35x C# faster |
| cjk | 128 | 2846.4 | 2036.4 | 1.40x C# faster |
| cjk | 512 | 23560.7 | 17747.3 | 1.33x C# faster |

Note: Python times the realistic per-call loop; rapidfuzz's C core uses the bit-parallel Myers algorithm, so it scales better on long strings.

<!-- markdownlint-enable MD060 -->

### compare-metrics

_As of 2026-09-20, measured at commit `4f685cd7fe136f1f05c542322e3fa2cee8a50d29`._

```text
Python: {'scikit-learn': '1.9.0', 'numpy': '2.5.3'} (py 3.12.14)
C#:     Lodestar on .NET 10.0.12
```

<!-- markdownlint-disable MD060 -->

| operation | C# ms | Py ms | wall | C# cpu | Py cpu | cpu |
|:---|---:|---:|---:|---:|---:|---:|
| confusion_matrix_n1000_k2 | 0.007 | 0.971 | 142.40x | 0.007 | 0.971 | 142.40x |
| accuracy_n1000_k2 | 0.000 | 0.513 | 3848.23x | 0.000 | 0.513 | 3847.96x |
| precision_recall_f1_macro_n1000_k2 | 0.005 | 1.746 | 360.42x | 0.005 | 1.746 | 360.40x |
| classification_report_n1000_k2 | 0.007 | 6.637 | 931.52x | 0.007 | 6.636 | 931.52x |
| roc_auc_binary_n1000_k2 | 0.015 | 1.909 | 124.89x | 0.015 | 1.909 | 124.84x |
| balanced_accuracy_n1000_k2 | 0.004 | 1.038 | 235.26x | 0.004 | 1.038 | 235.27x |
| matthews_n1000_k2 | 0.004 | 1.954 | 439.89x | 0.004 | 1.954 | 439.85x |
| cohen_kappa_n1000_k2 | 0.004 | 1.087 | 243.20x | 0.004 | 1.086 | 243.15x |
| mse_n1000_k2 | 0.000 | 0.303 | 619.04x | 0.000 | 0.303 | 618.99x |
| mae_n1000_k2 | 0.000 | 0.302 | 627.96x | 0.000 | 0.302 | 627.77x |
| median_ae_n1000_k2 | 0.005 | 0.311 | 66.23x | 0.005 | 0.311 | 66.24x |
| r2_n1000_k2 | 0.001 | 0.363 | 302.00x | 0.001 | 0.363 | 302.00x |
| confusion_matrix_n1000_k10 | 0.007 | 0.970 | 134.26x | 0.007 | 0.970 | 134.26x |
| accuracy_n1000_k10 | 0.000 | 0.515 | 3807.02x | 0.000 | 0.515 | 3806.84x |
| precision_recall_f1_macro_n1000_k10 | 0.006 | 1.763 | 304.96x | 0.006 | 1.763 | 304.98x |
| classification_report_n1000_k10 | 0.011 | 6.799 | 592.74x | 0.011 | 6.799 | 592.75x |
| roc_auc_ovr_macro_n1000_k10 | 0.524 | 9.712 | 18.52x | 0.524 | 9.712 | 18.52x |
| balanced_accuracy_n1000_k10 | 0.006 | 1.033 | 181.88x | 0.006 | 1.033 | 181.87x |
| matthews_n1000_k10 | 0.005 | 1.973 | 362.92x | 0.005 | 1.973 | 362.93x |
| cohen_kappa_n1000_k10 | 0.006 | 1.078 | 181.61x | 0.006 | 1.078 | 181.61x |
| mse_n1000_k10 | 0.000 | 0.298 | 605.16x | 0.000 | 0.298 | 605.17x |
| mae_n1000_k10 | 0.000 | 0.297 | 610.56x | 0.000 | 0.297 | 610.55x |
| median_ae_n1000_k10 | 0.005 | 0.308 | 64.73x | 0.005 | 0.308 | 64.73x |
| r2_n1000_k10 | 0.001 | 0.360 | 299.61x | 0.001 | 0.360 | 299.61x |
| confusion_matrix_n100000_k2 | 0.670 | 10.667 | 15.92x | 0.670 | 10.666 | 15.92x |
| accuracy_n100000_k2 | 0.012 | 3.740 | 307.26x | 0.012 | 3.740 | 307.24x |
| precision_recall_f1_macro_n100000_k2 | 0.459 | 12.223 | 26.61x | 0.459 | 12.222 | 26.61x |
| classification_report_n100000_k2 | 0.462 | 26.682 | 57.70x | 0.462 | 26.681 | 57.71x |
| roc_auc_binary_n100000_k2 | 3.492 | 26.308 | 7.53x | 3.492 | 26.307 | 7.53x |
| balanced_accuracy_n100000_k2 | 0.459 | 10.733 | 23.37x | 0.459 | 10.733 | 23.37x |
| matthews_n100000_k2 | 0.459 | 21.398 | 46.66x | 0.459 | 21.396 | 46.66x |
| cohen_kappa_n100000_k2 | 0.460 | 10.770 | 23.44x | 0.460 | 10.770 | 23.44x |
| mse_n100000_k2 | 0.045 | 0.440 | 9.70x | 0.045 | 0.440 | 9.70x |
| mae_n100000_k2 | 0.045 | 0.434 | 9.66x | 0.045 | 0.434 | 9.66x |
| median_ae_n100000_k2 | 0.585 | 1.788 | 3.06x | 0.606 | 1.788 | 2.95x |
| r2_n100000_k2 | 0.110 | 0.662 | 6.04x | 0.110 | 0.662 | 6.04x |
| confusion_matrix_n100000_k10 | 0.484 | 10.672 | 22.06x | 0.484 | 10.669 | 22.05x |
| accuracy_n100000_k10 | 0.012 | 3.743 | 313.27x | 0.012 | 3.743 | 313.29x |
| precision_recall_f1_macro_n100000_k10 | 0.492 | 12.887 | 26.18x | 0.492 | 12.886 | 26.18x |
| classification_report_n100000_k10 | 0.499 | 29.384 | 58.91x | 0.499 | 29.382 | 58.91x |
| roc_auc_ovr_macro_n100000_k10 | 34.248 | 211.936 | 6.19x | 34.248 | 211.911 | 6.19x |
| balanced_accuracy_n100000_k10 | 0.492 | 10.739 | 21.84x | 0.492 | 10.739 | 21.84x |
| matthews_n100000_k10 | 0.492 | 22.105 | 44.95x | 0.492 | 22.103 | 44.94x |
| cohen_kappa_n100000_k10 | 0.691 | 10.788 | 15.60x | 0.691 | 10.787 | 15.60x |
| mse_n100000_k10 | 0.045 | 0.441 | 9.74x | 0.045 | 0.441 | 9.74x |
| mae_n100000_k10 | 0.045 | 0.435 | 9.72x | 0.045 | 0.435 | 9.72x |
| median_ae_n100000_k10 | 0.578 | 1.786 | 3.09x | 0.617 | 1.786 | 2.90x |
| r2_n100000_k10 | 0.109 | 0.661 | 6.04x | 0.109 | 0.661 | 6.04x |
| confusion_matrix_n1000000_k2 | 4.595 | 99.312 | 21.61x | 4.595 | 99.280 | 21.61x |
| accuracy_n1000000_k2 | 0.120 | 32.853 | 272.76x | 0.120 | 32.853 | 272.76x |
| precision_recall_f1_macro_n1000000_k2 | 4.593 | 107.236 | 23.35x | 4.593 | 107.227 | 23.34x |
| classification_report_n1000000_k2 | 4.595 | 208.752 | 45.43x | 4.595 | 208.749 | 45.43x |
| roc_auc_binary_n1000000_k2 | 44.855 | 285.790 | 6.37x | 44.855 | 285.764 | 6.37x |
| balanced_accuracy_n1000000_k2 | 4.595 | 100.121 | 21.79x | 4.595 | 100.116 | 21.79x |
| matthews_n1000000_k2 | 4.596 | 200.354 | 43.60x | 4.595 | 200.335 | 43.59x |
| cohen_kappa_n1000000_k2 | 4.595 | 99.695 | 21.69x | 4.595 | 99.687 | 21.69x |
| mse_n1000000_k2 | 0.453 | 2.214 | 4.89x | 0.453 | 2.214 | 4.89x |
| mae_n1000000_k2 | 0.449 | 2.068 | 4.60x | 0.449 | 2.067 | 4.60x |
| median_ae_n1000000_k2 | 5.410 | 14.051 | 2.60x | 5.503 | 14.050 | 2.55x |
| r2_n1000000_k2 | 1.093 | 3.516 | 3.22x | 1.093 | 3.516 | 3.22x |
| confusion_matrix_n1000000_k10 | 4.883 | 99.817 | 20.44x | 4.883 | 99.792 | 20.44x |
| accuracy_n1000000_k10 | 0.119 | 32.987 | 276.32x | 0.119 | 32.977 | 276.27x |
| precision_recall_f1_macro_n1000000_k10 | 4.890 | 114.049 | 23.32x | 4.890 | 114.044 | 23.32x |
| classification_report_n1000000_k10 | 4.875 | 233.990 | 48.00x | 4.874 | 233.972 | 48.00x |
| balanced_accuracy_n1000000_k10 | 4.894 | 100.814 | 20.60x | 4.893 | 100.806 | 20.60x |
| matthews_n1000000_k10 | 4.889 | 205.813 | 42.10x | 4.888 | 205.809 | 42.10x |
| cohen_kappa_n1000000_k10 | 4.892 | 98.948 | 20.23x | 4.892 | 98.937 | 20.22x |
| mse_n1000000_k10 | 0.443 | 2.200 | 4.97x | 0.443 | 2.200 | 4.97x |
| mae_n1000000_k10 | 0.448 | 2.180 | 4.87x | 0.448 | 2.180 | 4.87x |
| median_ae_n1000000_k10 | 5.917 | 14.187 | 2.40x | 6.090 | 14.185 | 2.33x |
| r2_n1000000_k10 | 1.111 | 3.696 | 3.33x | 1.111 | 3.696 | 3.33x |

ratio > 1 means Lodestar is faster. cpu is the merge gate for this branch
(docs/guides/performance.md): every operation, every size, must be >= 1x.

<!-- markdownlint-enable MD060 -->

### compare-ols

_As of 2026-09-20, measured at commit `4f685cd7fe136f1f05c542322e3fa2cee8a50d29`._

```text
Python: {'scipy': '1.18.1', 'statsmodels': '0.15.0', 'numpy': '2.5.3'} (py 3.12.14)
C#:     Lodestar on .NET 10.0.12
```

<!-- markdownlint-disable MD060 -->

| operation | C# ms | Py ms | wall | C# cpu | Py cpu | cpu |
|:---|---:|---:|---:|---:|---:|---:|
| ols_summary_n1000 | 0.046 | 3.002 | 64.96x | 0.046 | 3.002 | 64.96x |
| ols_hac_n1000 | 0.167 | 3.523 | 21.04x | 0.167 | 3.522 | 21.04x |
| ols_cluster_n1000 | 0.061 | 3.551 | 58.01x | 0.061 | 3.551 | 58.01x |
| ols_summary_n10000 | 0.432 | 11.430 | 26.45x | 0.432 | 11.430 | 26.45x |
| ols_hac_n10000 | 1.705 | 12.682 | 7.44x | 1.713 | 12.681 | 7.40x |
| ols_cluster_n10000 | 0.595 | 12.990 | 21.84x | 0.599 | 12.989 | 21.70x |
| ols_summary_n100000 | 4.260 | 110.430 | 25.92x | 4.281 | 440.711 | 102.95x |
| ols_hac_n100000 | 17.157 | 122.201 | 7.12x | 17.523 | 488.081 | 27.85x |
| ols_cluster_n100000 | 6.433 | 125.651 | 19.53x | 6.611 | 501.297 | 75.82x |

ratio > 1 means Lodestar is faster. cpu is the honest one on both sides:
elapsed time hides .NET's background GC threads, and numpy's BLAS
threads too -- statsmodels at 100 000 rows spends ~10x more cpu than wall.

<!-- markdownlint-enable MD060 -->

### compare-persistence

_As of 2026-09-20, measured at commit `4f685cd7fe136f1f05c542322e3fa2cee8a50d29`._

```text
Python: {'tokenizers': '0.23.2', 'sentencepiece': '0.2.2', 'scikit-learn': '1.9.0', 'numpy': '2.5.3'} (py 3.12.14)
C#:     Lodestar on .NET 10.0.12
```

<!-- markdownlint-disable MD060 -->

| operation | C# ms | Py ms | wall | C# cpu | Py cpu | cpu | C# bytes | Py bytes |
|:---|---:|---:|---:|---:|---:|---:|---:|---:|
| vocab_txt | 5.274 | 10.124 | 1.92x | 5.437 | 10.123 | 1.86x | 228,891 | 228,891 |
| tokenizer_json_wordpiece | 12.704 | 17.147 | 1.35x | 13.180 | 17.147 | 1.30x | 706,526 | 706,526 |
| tokenizer_json_unigram | 13.709 | 37.276 | 2.72x | 14.159 | 37.272 | 2.63x | 1,990,038 | 1,990,038 |
| spiece_model | 5.009 | 28.183 | 5.63x | 5.277 | 28.180 | 5.34x | 533,084 | 533,084 |
| tfidf_save | 1.597 | 2.473 | 1.55x | 1.614 | 2.473 | 1.53x | 581,787 | 591,922 |
| tfidf_load | 4.754 | 3.965 | 0.83x | 4.976 | 3.965 | 0.80x | 581,787 | 591,922 |
| embedding_index_save | 4.065 | 1.386 | 0.34x | 4.256 | 1.386 | 0.33x | 20,589,007 | 15,360,128 |
| embedding_index_save_file | 49.459 | 36.578 | 0.74x | 9.722 | 5.018 | 0.52x | 20,589,007 | 15,360,128 |
| embedding_index_load | 5.245 | 1.354 | 0.26x | 5.550 | 1.354 | 0.24x | 20,589,007 | 15,360,128 |
| embedding_index_load_file | 5.884 | 0.910 | 0.15x | 6.210 | 0.909 | 0.15x | 20,589,007 | 15,360,128 |
| embedding_index_load_memory | 4.193 | 1.347 | 0.32x | 4.452 | 1.347 | 0.30x | 20,589,007 | 15,360,128 |
| embedding_index_ingest_npy | 1.321 | 1.341 | 1.02x | 1.580 | 1.341 | 0.85x | 15,360,128 | 15,360,128 |
| embedding_index_view_floor | 0.000 | 0.001 | 99.92x | 0.000 | 0.001 | 99.92x | 20,589,007 | 15,360,128 |
| embedding_index_save_gzip | 410.117 | 554.300 | 1.35x | 410.092 | 554.266 | 1.35x | 15,250,490 | 14,022,374 |
| embedding_index_load_gzip | 70.184 | 66.429 | 0.95x | 70.664 | 66.425 | 0.94x | 15,250,490 | 14,022,374 |

ratio > 1 means Lodestar is faster. cpu is the honest one: elapsed time
hides work .NET does on background GC threads; CPython is single-threaded.
bytes is what the row wrote or read; a results file from before #378
carries none, and the two columns then disappear rather than read zero.

<!-- markdownlint-enable MD060 -->

### compare-splitters

_As of 2026-09-20, measured at commit `4f685cd7fe136f1f05c542322e3fa2cee8a50d29`._

```text
Python: {'scikit-learn': '1.9.0', 'numpy': '2.5.3'} (py 3.12.14)
C#:     Lodestar on .NET 10.0.12
```

<!-- markdownlint-disable MD060 -->

| operation | C# ms | Py ms | wall | C# cpu | Py cpu | cpu |
|:---|---:|---:|---:|---:|---:|---:|
| kfold_n10000 | 0.088 | 0.113 | 1.29x | 0.088 | 0.113 | 1.29x |
| stratified_n10000 | 0.192 | 0.860 | 4.49x | 0.192 | 0.860 | 4.49x |
| traintest_n10000 | 0.004 | 0.230 | 52.56x | 0.004 | 0.230 | 52.56x |
| kfold_n100000 | 1.234 | 2.570 | 2.08x | 1.365 | 2.569 | 1.88x |
| stratified_n100000 | 2.201 | 7.715 | 3.51x | 2.324 | 7.714 | 3.32x |
| traintest_n100000 | 0.204 | 0.395 | 1.94x | 0.205 | 0.395 | 1.93x |
| kfold_n1000000 | 13.808 | 18.617 | 1.35x | 15.039 | 18.616 | 1.24x |
| stratified_n1000000 | 22.478 | 62.671 | 2.79x | 23.285 | 62.656 | 2.69x |
| traintest_n1000000 | 0.718 | 1.998 | 2.78x | 0.845 | 1.997 | 2.36x |

ratio > 1 means Lodestar is faster. cpu is the honest one on both sides:
elapsed time hides .NET's background GC threads, and numpy's BLAS
threads too -- statsmodels at 100 000 rows spends ~10x more cpu than wall.

<!-- markdownlint-enable MD060 -->

### compare-stats

_As of 2026-09-20, measured at commit `4f685cd7fe136f1f05c542322e3fa2cee8a50d29`._

```text
Python: {'scipy': '1.18.1', 'statsmodels': '0.15.0', 'numpy': '2.5.3'} (py 3.12.14)
C#:     Lodestar on .NET 10.0.12
```

<!-- markdownlint-disable MD060 -->

| operation | C# ms | Py ms | wall | C# cpu | Py cpu | cpu |
|:---|---:|---:|---:|---:|---:|---:|
| welch_t_n1000 | 0.004 | 0.819 | 203.86x | 0.004 | 0.819 | 203.86x |
| mann_whitney_n1000 | 0.028 | 0.744 | 26.21x | 0.028 | 0.744 | 26.21x |
| chi_square_n1000 | 0.000 | 0.342 | 1525.82x | 0.000 | 0.342 | 1525.83x |
| welch_t_n10000 | 0.038 | 0.873 | 23.23x | 0.038 | 0.873 | 23.23x |
| mann_whitney_n10000 | 0.767 | 2.809 | 3.66x | 0.767 | 2.809 | 3.66x |
| chi_square_n10000 | 0.001 | 0.348 | 264.08x | 0.001 | 0.348 | 264.08x |
| welch_t_n100000 | 0.375 | 1.239 | 3.30x | 0.375 | 1.239 | 3.30x |
| mann_whitney_n100000 | 8.091 | 27.790 | 3.43x | 8.090 | 27.788 | 3.43x |
| chi_square_n100000 | 0.014 | 0.367 | 26.72x | 0.014 | 0.367 | 26.72x |

ratio > 1 means Lodestar is faster. cpu is the honest one on both sides:
elapsed time hides .NET's background GC threads, and numpy's BLAS
threads too -- statsmodels at 100 000 rows spends ~10x more cpu than wall.

<!-- markdownlint-enable MD060 -->

### compare-var

_As of 2026-09-20, measured at commit `4f685cd7fe136f1f05c542322e3fa2cee8a50d29`._

```text
Python: {'scipy': '1.18.1', 'statsmodels': '0.15.0', 'numpy': '2.5.3'} (py 3.12.14)
C#:     Lodestar on .NET 10.0.12
```

<!-- markdownlint-disable MD060 -->

| operation | C# ms | Py ms | wall | C# cpu | Py cpu | cpu |
|:---|---:|---:|---:|---:|---:|---:|
| var_n1000 | 0.043 | 2.648 | 62.14x | 0.043 | 2.648 | 62.13x |
| var_n10000 | 0.484 | 17.614 | 36.37x | 0.487 | 17.612 | 36.13x |
| var_n100000 | 4.275 | 159.561 | 37.33x | 4.455 | 383.304 | 86.04x |

ratio > 1 means Lodestar is faster. cpu is the honest one on both sides:
elapsed time hides .NET's background GC threads, and numpy's BLAS
threads too -- statsmodels at 100 000 rows spends ~10x more cpu than wall.

<!-- markdownlint-enable MD060 -->
