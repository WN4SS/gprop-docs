# Pipeline Overview

gprop can be driven from the native desktop planner or stage by stage from the command line.

```mermaid
flowchart TD
    G[SDL3 desktop planner] --> A[aoi.wkt]
    G --> T[topology.csv]
    A --> F[fetch.py]
    F --> L[lpc.laz]
    F --> W[buildings.wkt]
    F --> D[ground.tif]
    L --> P[preproc]
    W --> P
    D --> P
    P -. optional .-> EM[error-matrix.tif]
    P --> B[buildings.csv]
    P --> R[trees.csv]
    A --> S[prop]
    T --> S
    B --> S
    R --> S
    D --> S
    EM -. optional .-> S
    PAT[antenna.pat] --> S
    S --> H[heatmap.csv]
    H --> V[heatmap.py]
    T --> V
    V --> K[HeatmapN.kmz]
```

## Stage summary

| Stage | Component | Current behavior |
|---|---|---|
| Plan | `bin/gprop` | Native SDL3 map, AOI drawing, sector placement, twin selection, simulation launch |
| Acquire | `bin/fetch.py` | OSM/Microsoft footprints plus USGS 3DEP EPT LiDAR through Python PDAL; no `--ground-only` flag in current `master` |
| Preprocess | `bin/preproc` | Assigns points to building footprints, segments roofs, clusters trees, and can optionally write a 1 m elevation-error GeoTIFF |
| Propagate | `bin/prop` | Selects free-space loss plus diffraction, extracts path parameters, and accepts an optional error raster; current `master` has a CSV writer defect |
| Visualize | `bin/heatmap.py` | Reads the first three columns from a headered RSS CSV and writes an auto-numbered KMZ |

## Two supported workflows

### Full digital-twin workflow

Fetch LiDAR and buildings, preprocess roof and tree geometry, and run `prop` with the resulting clutter files. Diffraction is selected in the latest merged coverage path; the reflection heatmap call remains disabled. An optional error matrix adds digital-twin accuracy features.

### Preliminary deployment workflow

Some older local deployment scripts used analytic antenna patterns, empty clutter files, and a flat temporary ground raster. They are not a replacement for a run from the current merged propagation source. Record the code commit and inputs with every dataset; see the [meeting update](../meeting-update-2026-12-03.md).

The repository currently contains eight deployment directories: Broome County, Canandaigua, Elmira/Chemung, Elmira Housing Authority, Fruitbelt, Geneva City Hall, Geneva Housing, and Webster.

## Coordinate systems

| Data | CRS |
|---|---|
| AOI and transmitter input | EPSG:4326 |
| LiDAR, footprints, terrain, twin geometry, and heatmap samples | EPSG:3857 |

`prop` reprojects the complete AOI geometry, preserving MultiPolygon parts and interior rings.
