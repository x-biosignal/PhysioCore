# PhysioCore: Compatibility Layer for the PhysioExperiment Data Model

Compatibility package. The shared data model that used to live here –
the `PhysioExperiment` class and the containers for multiple streams,
repeated sessions and cohorts – now lives in the PhysioExperiment
package. Every public symbol is re-exported from there unchanged, so
that [`library(PhysioCore)`](https://github.com/x-biosignal/PhysioCore),
`PhysioCore::fn()` and `S4` objects saved while the classes were defined
here all keep working. New code should depend on PhysioExperiment
directly.

## Constructors and containers

[`PhysioExperiment()`](https://x-biosignal.github.io/PhysioCore/reference/PhysioCore-reexports.md),
[`PhysioEvents()`](https://x-biosignal.github.io/PhysioCore/reference/PhysioCore-reexports.md),
[`MultiPhysioExperiment()`](https://x-biosignal.github.io/PhysioCore/reference/PhysioCore-reexports.md),
[`MultiRatePhysioExperiment()`](https://x-biosignal.github.io/PhysioCore/reference/PhysioCore-reexports.md),
[`PhysioLongitudinal()`](https://x-biosignal.github.io/PhysioCore/reference/PhysioCore-reexports.md),
[`PhysioCohort()`](https://x-biosignal.github.io/PhysioCore/reference/PhysioCore-reexports.md).

## Core accessors

[`samplingRate()`](https://x-biosignal.github.io/PhysioCore/reference/PhysioCore-reexports.md),
[`nChannels()`](https://x-biosignal.github.io/PhysioCore/reference/PhysioCore-reexports.md),
[`duration()`](https://x-biosignal.github.io/PhysioCore/reference/PhysioCore-reexports.md),
[`timeIndex()`](https://x-biosignal.github.io/PhysioCore/reference/PhysioCore-reexports.md),
[`channelNames()`](https://x-biosignal.github.io/PhysioCore/reference/PhysioCore-reexports.md),
[`defaultAssay()`](https://x-biosignal.github.io/PhysioCore/reference/PhysioCore-reexports.md).

## Channels, events and windows

Channels
[`pickChannels()`](https://x-biosignal.github.io/PhysioCore/reference/PhysioCore-reexports.md),
[`dropChannels()`](https://x-biosignal.github.io/PhysioCore/reference/PhysioCore-reexports.md),
[`renameChannels()`](https://x-biosignal.github.io/PhysioCore/reference/PhysioCore-reexports.md),
[`setChannelTypes()`](https://x-biosignal.github.io/PhysioCore/reference/PhysioCore-reexports.md),
[`setChannelUnits()`](https://x-biosignal.github.io/PhysioCore/reference/PhysioCore-reexports.md),
[`getChannelsByType()`](https://x-biosignal.github.io/PhysioCore/reference/PhysioCore-reexports.md);
events
[`addEvents()`](https://x-biosignal.github.io/PhysioCore/reference/PhysioCore-reexports.md),
[`getEvents()`](https://x-biosignal.github.io/PhysioCore/reference/PhysioCore-reexports.md),
[`removeEvents()`](https://x-biosignal.github.io/PhysioCore/reference/PhysioCore-reexports.md),
[`nEvents()`](https://x-biosignal.github.io/PhysioCore/reference/PhysioCore-reexports.md),
[`timeToSamples()`](https://x-biosignal.github.io/PhysioCore/reference/PhysioCore-reexports.md),
[`samplesToTime()`](https://x-biosignal.github.io/PhysioCore/reference/PhysioCore-reexports.md);
windows and combination
[`extractWindow()`](https://x-biosignal.github.io/PhysioCore/reference/PhysioCore-reexports.md),
[`cbindPhysio()`](https://x-biosignal.github.io/PhysioCore/reference/PhysioCore-reexports.md),
[`rbindPhysio()`](https://x-biosignal.github.io/PhysioCore/reference/PhysioCore-reexports.md).

## Missing data, provenance and statistics

NA handling
[`checkNA()`](https://x-biosignal.github.io/PhysioCore/reference/PhysioCore-reexports.md),
[`replaceNA()`](https://x-biosignal.github.io/PhysioCore/reference/PhysioCore-reexports.md),
[`naSummary()`](https://x-biosignal.github.io/PhysioCore/reference/PhysioCore-reexports.md);
provenance
[`provenance()`](https://x-biosignal.github.io/PhysioCore/reference/PhysioCore-reexports.md),
[`withProvenance()`](https://x-biosignal.github.io/PhysioCore/reference/PhysioCore-reexports.md),
[`logStep()`](https://x-biosignal.github.io/PhysioCore/reference/PhysioCore-reexports.md);
reliability and effect-size statistics
[`icc()`](https://x-biosignal.github.io/PhysioCore/reference/PhysioCore-reexports.md),
[`sem()`](https://x-biosignal.github.io/PhysioCore/reference/PhysioCore-reexports.md),
[`mdc()`](https://x-biosignal.github.io/PhysioCore/reference/PhysioCore-reexports.md),
[`cohensD()`](https://x-biosignal.github.io/PhysioCore/reference/PhysioCore-reexports.md),
[`blandAltman()`](https://x-biosignal.github.io/PhysioCore/reference/PhysioCore-reexports.md).

## Where to go next

This package adds no functionality of its own; see the PhysioExperiment
documentation for the behaviour of every symbol above, and prefer
depending on PhysioExperiment in new code. A short orientation is in
[`vignette("PhysioCore", package = "PhysioCore")`](https://x-biosignal.github.io/PhysioCore/articles/PhysioCore.md).

## See also

Useful links:

- <https://github.com/x-biosignal/PhysioCore>

- <https://x-biosignal.r-universe.dev/PhysioCore>

- <https://x-biosignal.github.io/PhysioCore/>

- Report bugs at <https://github.com/x-biosignal/PhysioCore/issues>

## Author

**Maintainer**: Yusuke Matsui <mail.to.matsui@gmail.com>

## Examples

``` r
# Everything works through the re-exported foundation API:
set.seed(1)
sig <- matrix(rnorm(500 * 3), nrow = 500, ncol = 3)
pe <- PhysioExperiment(assays = list(raw = sig), samplingRate = 250)
channelNames(pe) <- c("Fz", "Cz", "Pz")
samplingRate(pe)
#> [1] 250
nChannels(pe)
#> [1] 3
duration(pe)
#> [1] 2
pe <- addEvents(pe, onset = c(0.5, 1.2), duration = 0.1, type = "stimulus")
nEvents(pe)
#> [1] 2
seg <- extractWindow(pe, tmin = 0, tmax = 0.5)
dim(seg)
#> [1] 126   3
```
