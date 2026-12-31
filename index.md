# ewingGIS

Ecological spatial GIS layer for
[`ewing`](https://github.com/byandell-syseth/ewing), providing:

- Offline landscape site bundles (`inst/extdata/isle_royale/`) consumed
  from
  [`byandell-envsys/watershed`](https://github.com/byandell-envsys/watershed).
- Ecological habitat suitability scoring and hexagonal-grid spatial
  overlays (`habitat.R`).
- Event-driven spatial predator-prey simulations with local hex-neighbor
  dispersal
  ([`init_ecosystem_sim()`](https://byandell-syseth.github.io/ewingGIS/reference/ecosystem_sim.md),
  [`run_ecosystem_sim()`](https://byandell-syseth.github.io/ewingGIS/reference/ecosystem_sim.md),
  [`init_isle_royale_sim()`](https://byandell-syseth.github.io/ewingGIS/reference/isle_royale_sim.md)).

## Installation

``` r

pak::pak("byandell-syseth/ewingGIS")
```
