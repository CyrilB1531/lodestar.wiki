> **Lodestar.Cluster 1.0.0.** This page is frozen at that release. Read [the current documentation](Cluster) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home)

# Partitioning — `Lodestar.Cluster`

Three ways to group samples into clusters, each at scikit-learn parity. [`KMeans`](Cluster-1.0.0-kmeans) partitions samples into `k` clusters by Lloyd's
algorithm, at `sklearn.cluster.KMeans(algorithm="lloyd")` parity.
[`Dbscan`](Cluster-1.0.0-dbscan) finds however many dense regions there are and leaves the rest
as noise, at `sklearn.cluster.DBSCAN` parity.
[`AgglomerativeClustering`](Cluster-1.0.0-agglomerativeclustering) builds a merge tree bottom-up
and cuts it at a count or a height, at `sklearn.cluster.AgglomerativeClustering` parity.

**The difference is what each is told.** k-means is told a cluster count and puts every sample in
one; DBSCAN is told how dense a region has to be, and a sample in none of them is labelled `-1`
rather than forced into the nearest. Agglomerative clustering is told nothing until the tree is
built: one fit holds every merge, and a count or a height only decides where to cut.

**Spans in, arrays out, row-major** — the shape [`Lodestar.Metrics`](Metrics-clustering)
already uses. `Labels` feeds its silhouette, adjusted Rand, AMI and V-measure without being
reshaped, which is the whole reason this package was cheap to make credible: the scoring half
shipped first.

## The starting centres are an input

k-means begins with a choice, and a choice drawn from a generator is not reproducible across two
libraries. [`KMeansOptions.InitialCentres`](Cluster-1.0.0-kmeansoptions) takes the centres
themselves, and when they are given they replace the choice entirely — the move
[`decisions/0004`](0004-what-is-written-here-and-what-is-delegated) made for Ω. That is what
lets the oracle corpus compare every centre, label and inertia rather than comparing distributions.

Left alone, k-means++ chooses them with this package's own generator. `Seed` reproduces a run of
Lodestar and never a run of scikit-learn, and nothing frozen depends on it.

## One measured divergence

A sample exactly equidistant from two centres takes the **lowest-indexed** one here.
[`decisions/0007`](0007-the-deliberate-divergences)
has the two configurations that send the reference's choice both ways, and why neither rule
reproduces both.

## Types

| Type | What it is |
| --- | --- |
| [`KMeans`](Cluster-1.0.0-kmeans) | The fitted clustering: centres, labels, inertia, iterations. |
| [`KMeansOptions`](Cluster-1.0.0-kmeansoptions) | Where the fit starts, and when it stops. |
| [`Dbscan`](Cluster-1.0.0-dbscan) | The fitted density clustering: labels, core samples, cluster count. |
| [`AgglomerativeClustering`](Cluster-1.0.0-agglomerativeclustering) | The fitted merge tree and its cut: labels, children, merge heights. |
| [`Linkage`](Cluster-1.0.0-linkage) | How the distance between two clusters is measured: Ward, complete, average or single. |

## One answer that depends on row order

A border sample two DBSCAN clusters can both reach joins whichever is **grown first**, which is the
one whose lowest-indexed core sample comes first — measured against the reference on four orderings
of one point set. Sorting a matrix can therefore change it, and nothing else in this package does.
[`Dbscan.Fit`](Cluster-1.0.0-dbscan-fit) states it where a caller will read it.

## Two answers that depend on more than the data

**Agglomerative labels are numbered by the reference's heap, not by first appearance**, so two
fits that agree on every cluster can still name them differently — compare clusterings with an
adjusted Rand index. And **where two merges are equally near, the reference's order decides the
tree**; it is reproduced exactly, down to the floating-point order of the distance update.
[`AgglomerativeClustering`](Cluster-1.0.0-agglomerativeclustering) states both.

## See also

- [Clustering metrics](Metrics-clustering) — how to score what comes out.
- [Python → C# equivalence](equivalence).
