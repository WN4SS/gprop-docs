# Step 4 — Run the simulation

**Goal:** Produce a grid of predicted received signal strengths. You need the digital twin from [Step 3](preproc.md), the planned topology, and an antenna pattern.

`prop` loads transmitters, an antenna pattern, the AOI, digital-twin clutter, and terrain. It evaluates the strongest received signal at each 5 m sample inside the AOI.

## Run

The executable also reads `drive_test.csv` from the working directory. If you have no drive-test measurements, create an empty file only if one is absent; this command preserves existing data:

```bash
touch drive_test.csv
```

```bash
OMP_NUM_THREADS=8 ./bin/prop \
  topology.csv antenna.pat aoi.wkt buildings.csv trees.csv ground.tif

# Optional: also sample the digital-twin elevation-error raster along paths
OMP_NUM_THREADS=8 ./bin/prop \
  topology.csv antenna.pat aoi.wkt buildings.csv trees.csv ground.tif error-matrix.tif
```

| Position | Input |
|---|---|
| 1 | Headerless 8-column `topology.csv` |
| 2 | 541-line antenna `.pat` file |
| 3 | EPSG:4326 Polygon or MultiPolygon AOI |
| 4 | `buildings.csv` |
| 5 | `trees.csv` |
| 6 | `ground.tif` |
| 7 (optional) | Digital-twin elevation-error GeoTIFF from `preproc --error-matrix` |

## Active heatmap model

The latest merged `gen_heatmap` path selects:

```text
RSS = transmit power
      - free-space path loss
      - diffraction loss
      + directional antenna gain
```

- Grid spacing: 5 m
- Receiver height: ground elevation + 2 m
- Transmitter height: configured height + local surface elevation
- Result per cell: maximum RSS across all sectors
- Diffraction loss: calculated for each transmitter-to-receiver path
- Reflection heatmap: implemented but its call is commented out

For the strongest transmitter at each receiver, the code also extracts path distances, vertical angle, Fresnel/edge information, and optional mean/maximum error-matrix values. These are input parameters for later model training, not additional terms in the RSS equation.

The repository also contains log-distance, alpha-beta, and reflection implementations, but the current coverage call selects the free-space model and diffraction.

## AOI and terrain handling

The entire GEOS geometry is projected from EPSG:4326 to EPSG:3857, preserving every MultiPolygon component and interior ring. Ground raster indices are clamped using the raster dimensions. Buildings and trees are indexed in 10 m tiles for obstruction queries.

## Outputs

| File | Description |
|---|---|
| `heatmap.csv` | Intended to include a header and per-cell RSS plus extracted path parameters in EPSG:3857 |
| `comparison.csv` | Absolute difference against `drive_test.csv`, when that file supplies samples |

`heatmap.csv` is always written to the current working directory. The executable currently also calls the drive-test comparison path, so provide an empty or valid `drive_test.csv` in the working directory.

The comparison routine is a separate drive-test path. Its error values should not be interpreted as a full validation of the coverage grid without checking that the model settings and measurements match.

!!! warning "CSV writer on current master"
    The current `prop/prop.c` writer has malformed `fprintf` arguments and a header that does not match the intended full parameter row. Repair and rebuild it before generating new training CSVs. The [December 3 update](../meeting-update-2026-12-03.md) tracks this limitation.

## Check before continuing

After the writer is repaired, confirm the header and every data row have the same field count. Keep `topology.csv` available for the antenna arrows in the next step.

<div class="step-links" markdown>
[← Build the digital twin](preproc.md)
[Next: Export your coverage map →](heatmap.md)
</div>
