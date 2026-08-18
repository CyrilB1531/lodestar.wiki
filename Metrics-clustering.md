> **Development build.** This page describes `main`, not a released package.
> The latest published Lodestar.Metrics is **0.2.0** — read [its documentation](Metrics-0.2.0-accuracy).

# Clustering metrics — `Lodestar.Metrics`

You clustered some samples and you have a reference partition to compare against — labels from a
human, from an earlier model, or from a dataset that came with them. Every type on this page scores
how well the two partitions agree, and none of them cares what the clusters are *called*: swapping
the names of two clusters changes nothing, which is exactly what separates these from the
classification metrics.

They disagree on what "agree" means, and the disagreement is the reason there are five.

- **Corrected for chance or not.** Split every sample into a cluster of its own and
  [`Homogeneity`](Metrics-homogeneity) scores a perfect `1`, because every cluster does hold
  one class. [`AdjustedRand`](Metrics-adjustedrand) scores `0` on the same input, because that
  is what random labelling achieves. When a clustering looks suspiciously good, this is the pair to
  read together.
- **Symmetric or not.** [`Homogeneity`](Metrics-homogeneity) and
  [`Completeness`](Metrics-completeness) are the same measurement with the two labellings
  exchanged, and they pull in opposite directions: splitting raises one and merging raises the
  other. [`VMeasure`](Metrics-vmeasure) is their harmonic mean, for when you want one number.

**The degenerate cases answer surprisingly, and it is deliberate.** An empty input scores `1` on
every metric here — agreeing about nothing is agreeing — and so does a single sample. Two
independent partitions of four samples score `-0.5` on `AdjustedRand`, not `0`: the correction for
chance is a subtraction, and it can go below zero. Every one of those numbers is scikit-learn's,
measured against 1.9.0 and frozen in the oracle corpus rather than reasoned about.

| Type | What it measures |
| --- | --- |
| [`AdjustedRand`](Metrics-adjustedrand) | How many pairs of samples the two partitions agree about, minus what chance would give. |
| [`RandIndex`](Metrics-randindex) | The same pair count as `AdjustedRand`, uncorrected for chance. |
| [`MutualInformation`](Metrics-mutualinformation) | Shared information between the two labellings, unnormalised and in nats. |
| [`PairConfusionMatrix`](Metrics-pairconfusionmatrix) | The four pair counts `AdjustedRand` and `RandIndex` are both built from. |
| [`AdjustedMutualInformation`](Metrics-adjustedmutualinformation) | Shared information between the two labellings, minus what chance would give — the one to use across different cluster counts. |
| [`FowlkesMallows`](Metrics-fowlkesmallows) | The geometric mean of pair precision and pair recall, uncorrected for chance. |
| [`Completeness`](Metrics-completeness) | Whether every sample of one class landed in the same cluster. |
| [`Homogeneity`](Metrics-homogeneity) | Whether each cluster holds samples of a single class. |
| [`Silhouette`](Metrics-silhouette) | How well each sample sits in its own cluster rather than the nearest other one — no reference partition needed. |
| [`NormalizedMutualInformation`](Metrics-normalizedmutualinformation) | How much knowing one labelling tells you about the other, scaled into `[0, 1]`. |
| [`VMeasure`](Metrics-vmeasure) | Homogeneity and completeness as one number, their harmonic mean. |
