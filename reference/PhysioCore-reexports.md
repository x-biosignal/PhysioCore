# Objects exported from other packages

These objects are imported from PhysioExperiment and re-exported here so
that code written against PhysioCore keeps working. See the
PhysioExperiment documentation for their behaviour.

## Examples

``` r
# Re-exported unchanged from PhysioExperiment, so old PhysioCore code runs:
sig <- matrix(rnorm(400 * 2), nrow = 400, ncol = 2)
pe <- PhysioExperiment(assays = list(raw = sig), samplingRate = 200)
samplingRate(pe)
#> [1] 200
nChannels(pe)
#> [1] 2
```
