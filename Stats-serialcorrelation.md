> **Development build.** This page describes `main`, not a released package.
> The latest published Lodestar.Stats is **0.5.0** — read [its documentation](Stats-0.5.0-hypothesis-testing).

[Home](Home) › [Stats](Stats)

# SerialCorrelation has moved

`SerialCorrelation` and its four companion types ship in `Lodestar.Stats.TimeSeries` from that
package's first release, and never shipped in a `Lodestar.Stats` release. The namespace did not
change, so a `using Lodestar.Stats.TimeSeries;` compiles as it did; only the package reference does.

The reference lives at [`SerialCorrelation`](Stats-TimeSeries-serialcorrelation).
This page stays because an accepted decision record links here, and a decision record is not edited.
