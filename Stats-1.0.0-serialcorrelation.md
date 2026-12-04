> **Lodestar.Stats 1.0.0.** This page is frozen at that release. Read [the current documentation](Stats) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home)

# SerialCorrelation has moved

`SerialCorrelation` and its four companion types ship in `Lodestar.Stats.TimeSeries` from that
package's first release, and never shipped in a `Lodestar.Stats` release. The namespace did not
change, so a `using Lodestar.Stats.TimeSeries;` compiles as it did; only the package reference does.

The reference lives at [`SerialCorrelation`](Stats-TimeSeries-serialcorrelation).
This page stays because an accepted decision record links here, and a decision record is not edited.
