> **Lodestar.Gpu 1.0.0.** This page is frozen at that release. Read [the current documentation](Gpu) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home) › [GPU kernels](Gpu-1.0.0-compute)

# DeviceSparseMatrix

A CSR matrix held on the accelerator across many products.

<!-- docs-declaration -->

```csharp
public sealed class DeviceSparseMatrix : IDisposable
```

**Example** — the shape a caller writes.

```csharp
using Lodestar.Gpu.Compute;

using var context = GpuContext.Create(preferCpu: true);
using var matrix = DeviceSparseMatrix.Upload(
    context, [0, 1, 2], [0, 1], [2.0, 3.0], rowCount: 2, columnCount: 2);

int rows = matrix.RowCount;  // => 2
int stored = matrix.NonZeroCount;  // => 2
```

**Members** — one page each.

| Member | What it does |
| --- | --- |
| [`DeviceSparseMatrix.Upload`](Gpu-1.0.0-devicesparsematrix-upload) | Uploads a CSR matrix to the accelerator |
| [`DeviceSparseMatrix.Dispose`](Gpu-1.0.0-devicesparsematrix-dispose) | Frees the three device buffers |

**Properties** — `RowCount`, `ColumnCount` and `NonZeroCount`.

**Remarks** — the three CSR arrays are taken as **spans rather than as a `CsrMatrix`**. This
package could take one now: it references `Lodestar.Abstractions`, which declares `CsrMatrix`, since
[#1142](https://github.com/CyrilB1531/lodestar/issues/1142). Spans upload arrays a caller already
holds without building a matrix first, and a caller holding a `CsrMatrix` passes its
`RowPointers`, `ColumnIndices` and `Values` directly.

Double precision, because `CsrMatrix` is. A consumer card runs FP64 at a fraction of FP32, and
the kernel clears its gate anyway — it is bound by memory bandwidth rather than by the
double-precision units, which is the one prediction this package got wrong in the kernel's favour.

**Applies to** — net10.0, netstandard2.1.

**See also** — [`TiledSparseDenseProduct`](Gpu-1.0.0-tiledsparsedenseproduct),
[the namespace index](Gpu-1.0.0-compute).
