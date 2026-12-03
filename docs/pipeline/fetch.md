# Step 2 — Download data

**Goal:** Download the terrain, LiDAR, and building data for the area you planned in [Step 1](gui.md). You need `aoi.wkt`, network access, and the [acquisition dependencies](../reference/python_deps.md).

`fetch.py` reads an EPSG:4326 AOI WKT from standard input, obtains building footprints, locates intersecting USGS 3DEP Entwine datasets, and uses the Python `pdal` package to create terrain and point-cloud inputs.

## Full acquisition

```bash
python3 bin/fetch.py < aoi.wkt
```

| File | Description |
|---|---|
| `buildings.wkt` | OSM footprints plus non-overlapping Microsoft footprints, projected to EPSG:3857 |
| `lpc.laz` | Clipped, compressed non-ground LiDAR with noise and returns below 2 m removed |
| `ground.tif` | 1 m bare-earth raster from classification 2 returns, with holes filled |

The active filters for `lpc.laz` retain points matching:

```text
Classification != 2 && Classification != 7 && Classification != 18 && HeightAboveGround >= 2
```

## Implementation details

- The script reads EPT project URLs from the USGS project-boundary catalog.
- The AOI is projected to EPSG:3857 before clipping.
- `pdal.Pipeline` executes the point-cloud and raster pipelines through the Python bindings.
- `gdal_fillnodata` writes a temporary `ground-filled.tif`, which then replaces `ground.tif`.
- The current `master` script has no `--ground-only` option. Ground-only extraction is work on other branches, not this entry point.

!!! warning
    The script requires network access to OpenStreetMap, Microsoft building footprints, and the USGS 3DEP catalog and EPT endpoints. The current final PDAL filter writes back to `lpc.laz` while reading it; see the proposed [`fix/pdal-filter-overwrite`](https://github.com/WN4SS/gprop/tree/fix/pdal-filter-overwrite) repair before relying on a fresh acquisition.

## Check before continuing

For the full workflow, confirm `lpc.laz`, `buildings.wkt`, and `ground.tif` were created in your working directory. Review any incomplete LiDAR coverage warning before moving on.

<div class="step-links" markdown>
[← Plan your area](gui.md)
[Next: Build the digital twin →](preproc.md)
</div>
