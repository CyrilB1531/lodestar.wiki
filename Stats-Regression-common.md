[Home](Home) › [Stats-Regression](Stats-Regression)

# Shared regression types — `Lodestar.Stats.Regression`

The data types more than one estimator family reads or returns: the test every family reports its
χ² and F statistics as, and the lag windows the kernel covariances weight with. Like every public
data type that carries no logic they are compiled into `Lodestar.Abstractions`
([decision 0003](0003-the-package-layout-tiers-boundaries-and-edges)) and
forwarded from here.

## Types

| Type | What it is |
| --- | --- |
| [`WaldTest`](Stats-Regression-waldtest) | A statistic, its p-value and its degrees of freedom. |
| [`KernelType`](Stats-Regression-kerneltype) | Bartlett, Parzen or quadratic spectral. |

## See also

- [Instrumental variables](Stats-Regression-iv) and [panel regression](Stats-Regression-panel), which use them.
