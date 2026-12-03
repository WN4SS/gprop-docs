# CLI Reference

## Desktop planner

```bash
cd bin
./gprop
```

The native SDL3 application uses relative helper paths and should be launched from `bin/`.

## Data acquisition

```bash
python3 bin/fetch.py < aoi.wkt
```

The current merged script has no command-line flags. It reads the AOI WKT from standard input.

## Preprocessing

```bash
./bin/preproc <lpc.laz> <buildings.wkt> <ground.tif> [--error-matrix [output.tif]]
```

Outputs are written to the current directory. `--error-matrix` adds a 1 m roof/tree elevation-error GeoTIFF; its default name is `error-matrix.tif`.

## Propagation

```bash
OMP_NUM_THREADS=8 ./bin/prop \
  <topology.csv> <antenna.pat> <aoi.wkt> \
  <buildings.csv> <trees.csv> <ground.tif> [error-matrix.tif]
```

`heatmap.csv` and `comparison.csv` are written to the current directory. The optional last input supplies elevation-error values along the chosen path. The current model selection is compiled into `prop/prop.c`; there is no model-selection command-line flag. The CSV writer on current `master` needs repair before a fresh training-data run (see the [meeting update](../meeting-update-2026-12-03.md)).

## KMZ generation

```bash
python3 bin/heatmap.py [options]
```

| Option | Default |
|---|---:|
| `--csv` | `heatmap3.csv` |
| `--cell` | `0.8` |
| `--sigma` | `5.0` |
| `--alpha` | `0.60` |
| `--min_weight` | `0.02` |
| `--outdir` | `.` |
| `--cmap` | `turbo` |
| `--topology_csv` | `topology.csv` |
| `--antenna_length_m` | `300` |
| `--arrow_head_m` | `25` |
| `--arrow_head_angle_deg` | `25` |
| `--antenna_line_width` | `80` |
| `--antenna_label_scale` | `2.0` |
| `--map_preview` | disabled |

## Batch preliminary coverage

```bash
python3 run_temporary_coverage.py
python3 generate_map_previews.py
```

The first command rewrites coverage outputs and final AOIs under `deployments/`. The second writes site-level PNG previews under `heatmaps/`.
