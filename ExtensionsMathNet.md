> **Development build.** This page describes `main`, not a released package.
> The latest published Lodestar.Extensions.MathNet is **1.0.0** — read [its documentation](ExtensionsMathNet-1.0.0-Lodestar.Extensions.MathNet).

# ExtensionsMathNet

## Start here

- [Lodestar.Extensions.MathNet](ExtensionsMathNet-Lodestar.Extensions.MathNet)
- [Performance — Lodestar.Extensions.MathNet](ExtensionsMathNet-performance)

## Namespaces

- [Matrix conversion — `Lodestar.Extensions.MathNet`](ExtensionsMathNet-conversion) — One type, [`MathNetInterop`](ExtensionsMathNet-mathnetinterop): it converts a `CsrMatrix` to and from Math.NET Numerics' sparse matrix, so a caller who already holds Math.NET types can reach [`Lodestar.Decomposition`](Decomposition-factorization) and the sparse vectorizers without rebuilding a matrix cell by cell.

