# Arslan Multi-Level Parcellation Atlas

Brain atlas for the Arslan multi-level parcellation of the cerebral
cortex using resting-state fMRI with 50 regions. Contains both 2D
polygon geometry for
[`ggseg::geom_brain()`](https://ggsegverse.github.io/ggseg/reference/ggbrain.html)
and 3D vertex indices for
[`ggseg3d::ggseg3d()`](https://ggsegverse.github.io/ggseg3d/reference/ggseg3d.html).

## Usage

``` r
arslan()
```

## Value

A
[ggseg.formats::ggseg_atlas](https://ggsegverse.github.io/ggseg.formats/reference/ggseg_atlas.html)
object (cortical).

## References

Arslan, S., & Rueckert, D. (2015, October). Multi-level parcellation of
the cerebral cortex using resting-state fMRI. In International
Conference on Medical Image Computing and Computer-Assisted Intervention
(pp. 47-54). Springer, Cham.
[doi:10.1007/978-3-319-24574-4_6](https://doi.org/10.1007/978-3-319-24574-4_6)

## Examples

``` r
arslan()
#> 
#> ── arslan ggseg atlas ──────────────────────────────────────────────────────────
#> Type: cortical
#> Regions: 25
#> Hemispheres: left, right
#> Views: inferior, medial, lateral, superior
#> Palette: ✔
#> Rendering: ✔ ggseg
#> ✔ ggseg3d (vertices)
#> ────────────────────────────────────────────────────────────────────────────────
#>    hemi region           label      display
#> 1  left      1  lh_LH_region_1  LH Region 1
#> 2  left      2  lh_LH_region_2  LH Region 2
#> 3  left      3  lh_LH_region_3  LH Region 3
#> 4  left      4  lh_LH_region_4  LH Region 4
#> 5  left      5  lh_LH_region_5  LH Region 5
#> 6  left      6  lh_LH_region_6  LH Region 6
#> 7  left      7  lh_LH_region_7  LH Region 7
#> 8  left      8  lh_LH_region_8  LH Region 8
#> 9  left      9  lh_LH_region_9  LH Region 9
#> 10 left     10 lh_LH_region_10 LH Region 10
#> ... with 40 more rows
if (FALSE) plot(arslan()) # \dontrun{}
```
