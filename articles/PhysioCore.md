# PhysioCore: using the data model through the compatibility layer

## What this package is

`PhysioCore` is a **compatibility package**. The shared data model it
used to implement – the `PhysioExperiment` S4 class and the containers
for multiple streams, repeated sessions and cohorts – now lives in the
[PhysioExperiment](https://github.com/x-biosignal/PhysioExperiment)
package. `PhysioCore` re-exports that public interface unchanged, so
that existing code written against it keeps working, including `S4`
objects that were saved while the classes were defined here.

Everything shown below therefore works identically whether you attach
`PhysioCore` (as here) or `PhysioExperiment`. **New code should depend
on `PhysioExperiment` directly;** this vignette exists so that users of
the older package name can see the core workflow in one place.

``` r

library(PhysioCore)
#> Loading required package: PhysioExperiment
```

## Build a PhysioExperiment

A `PhysioExperiment` holds one or more assays shaped as time x channels,
plus a sampling rate. We create a small synthetic three-channel
recording – no files, no downloads.

``` r

set.seed(1)
sig <- matrix(rnorm(500 * 3), nrow = 500, ncol = 3)   # 500 samples, 3 channels
pe <- PhysioExperiment(assays = list(raw = sig), samplingRate = 250)
pe
#> class: PhysioExperiment
#> dim: 500 x 3 
#> assays(1): raw
#> samplingRate: 250 Hz
#> channels(3): Ch1, Ch2, Ch3
```

## Core accessors

The fundamental properties are reached through accessor functions rather
than slots:

``` r

samplingRate(pe)   # Hz
#> [1] 250
nChannels(pe)      # number of channels
#> [1] 3
duration(pe)       # seconds
#> [1] 2
head(timeIndex(pe)) # time vector for the samples
#> [1] 0.000 0.004 0.008 0.012 0.016 0.020
channelNames(pe)    # auto-generated names, until you set your own
#> [1] "Ch1" "Ch2" "Ch3"
```

Channels are named `Ch1`, `Ch2`, … by default. Rename them with the
replacement form of
[`channelNames()`](https://x-biosignal.github.io/PhysioCore/reference/PhysioCore-reexports.md):

``` r

channelNames(pe) <- c("Fz", "Cz", "Pz")
channelNames(pe)
#> [1] "Fz" "Cz" "Pz"
```

## Channel management

Select or drop channels by name; the returned object is a
`PhysioExperiment`:

``` r

front <- pickChannels(pe, c("Fz", "Cz"))
channelNames(front)
#> [1] "Fz" "Cz"

no_pz <- dropChannels(pe, "Pz")
channelNames(no_pz)
#> [1] "Fz" "Cz"
```

## Events

Experimental markers (stimuli, responses, …) are attached with
[`addEvents()`](https://x-biosignal.github.io/PhysioCore/reference/PhysioCore-reexports.md)
and read back with
[`getEvents()`](https://x-biosignal.github.io/PhysioCore/reference/PhysioCore-reexports.md):

``` r

pe <- addEvents(pe, onset = c(0.5, 1.2, 1.9), duration = 0.1, type = "stimulus")
nEvents(pe)
#> [1] 3
getEvents(pe)
#> PhysioEvents with 3 events
#> Event types: stimulus 
#>   onset duration     type value
#> 1   0.5      0.1 stimulus      
#> 2   1.2      0.1 stimulus      
#> 3   1.9      0.1 stimulus
```

## Extract a time window

[`extractWindow()`](https://x-biosignal.github.io/PhysioCore/reference/PhysioCore-reexports.md)
cuts a segment by time in seconds:

``` r

seg <- extractWindow(pe, tmin = 0, tmax = 0.5)
dim(seg)
#> [1] 126   3
```

## Summarize and check for gaps

``` r

summary(pe)
#>   channel       min      max         mean       sd      median
#> 1      Fz -3.008049 3.810277  0.022644089 1.011928 -0.03677830
#> 2      Cz -2.996949 3.055742 -0.045940373 1.057304 -0.02125687
#> 3      Pz -3.253220 3.639574 -0.002988453 1.009642 -0.05359054
naSummary(pe)
#>   assay n_na n_total pct_na
#> 1   raw    0    1500      0
```

## Where to go next

`PhysioCore` adds nothing beyond this re-exported surface. For the full
data model – including the multi-stream, longitudinal and cohort
containers – and for signal I/O, preprocessing and analysis, see the
dedicated packages:

| Package            | Purpose                                             |
|--------------------|-----------------------------------------------------|
| `PhysioExperiment` | the data model (depend on this in new code)         |
| `PhysioIO`         | reading/writing files and databases                 |
| `PhysioPreprocess` | filtering, referencing, resampling, ICA             |
| `PhysioAnalysis`   | spectral/time-frequency analysis, statistics, plots |

    #> R version 4.6.2 (2026-10-29)
    #> Platform: x86_64-pc-linux-gnu
    #> Running under: Ubuntu 26.04.1 LTS
    #> 
    #> Matrix products: default
    #> BLAS:   /usr/lib/x86_64-linux-gnu/openblas-pthread/libblas.so.3 
    #> LAPACK: /usr/lib/x86_64-linux-gnu/openblas-pthread/libopenblasp-r0.3.32.so;  LAPACK version 3.12.0
    #> 
    #> locale:
    #>  [1] LC_CTYPE=C.UTF-8       LC_NUMERIC=C           LC_TIME=C.UTF-8       
    #>  [4] LC_COLLATE=C.UTF-8     LC_MONETARY=C.UTF-8    LC_MESSAGES=C.UTF-8   
    #>  [7] LC_PAPER=C.UTF-8       LC_NAME=C              LC_ADDRESS=C          
    #> [10] LC_TELEPHONE=C         LC_MEASUREMENT=C.UTF-8 LC_IDENTIFICATION=C   
    #> 
    #> time zone: UTC
    #> tzcode source: system (glibc)
    #> 
    #> attached base packages:
    #> [1] stats     graphics  grDevices utils     datasets  methods   base     
    #> 
    #> other attached packages:
    #> [1] PhysioCore_1.2.0       PhysioExperiment_2.4.1
    #> 
    #> loaded via a namespace (and not attached):
    #>  [1] Matrix_1.7-6                jsonlite_2.1.0             
    #>  [3] compiler_4.6.2              SummarizedExperiment_1.42.0
    #>  [5] Biobase_2.72.0              GenomicRanges_1.64.0       
    #>  [7] jquerylib_0.1.4             systemfonts_1.3.6          
    #>  [9] IRanges_2.46.0              Seqinfo_1.2.0              
    #> [11] textshaping_1.1.0           yaml_2.3.12                
    #> [13] fastmap_1.2.0               lattice_0.23-1             
    #> [15] XVector_0.52.0              R6_2.6.1                   
    #> [17] S4Arrays_1.12.1             generics_0.1.4             
    #> [19] MultiAssayExperiment_1.38.0 knitr_1.53                 
    #> [21] BiocGenerics_0.58.1         DelayedArray_0.38.2        
    #> [23] desc_1.4.3                  MatrixGenerics_1.24.0      
    #> [25] bslib_0.12.0                rlang_1.3.0                
    #> [27] cachem_1.1.0                xfun_0.64                  
    #> [29] fs_2.1.0                    sass_0.5.0                 
    #> [31] otel_0.3.0                  SparseArray_1.12.3         
    #> [33] cli_3.6.6                   pkgdown_2.2.1              
    #> [35] digest_0.6.39               grid_4.6.2                 
    #> [37] lifecycle_1.0.5             S4Vectors_0.50.3           
    #> [39] evaluate_1.0.5              ragg_1.6.0                 
    #> [41] abind_1.4-8                 stats4_4.6.2               
    #> [43] rmarkdown_2.33              matrixStats_1.6.0          
    #> [45] tools_4.6.2                 htmltools_0.5.9
