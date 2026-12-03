# Meeting update — December 3, 2026

This page separates changes in the latest fetched `WN4SS/gprop` **master** (`60cf87b`, November 10) from work still on separate branches. It records repository state, not a new simulation result.

## In `master`

- **Digital-twin accuracy:** `preproc` can write a 1 m GeoTIFF error matrix for modeled roof and tree points with `--error-matrix [output.tif]`. Ground-class points are filtered from `lpc.laz`, so unmeasured ground remains NoData in this raster.
- **Propagation inputs:** `prop` accepts an optional error-matrix GeoTIFF and calculates mean and maximum digital-twin error along the selected transmitter-to-receiver path. The propagation code also extracts building, foliage, and free-space distances; vertical angular separation; and diffraction edge information.
- **Diffraction parameters:** the Group 2 first, last, and dominant edges, Fresnel values, and building/foliage edge counts were merged in PR #25.
- **Heatmap CSV:** a header was added in the Alvi work merged in PR #23. The [file-format reference](reference/formats.md) lists the intended columns.

!!! warning "Current build issue"
    The `master` version of `prop/prop.c` contains a malformed `fprintf` argument list in the heatmap CSV writer. The documented columns describe the intended data, but a new simulation build or CSV export must be checked after that code is repaired. No fresh simulation was run to validate these meeting notes.

## On separate branches

These changes are **not part of `master`** and must not be described as completed production behavior.

| Work | Branch | Proposed change |
|---|---|---|
| Repository and tree handling | [`bob-restructure`](https://github.com/WN4SS/gprop/tree/bob-restructure) | Moves the simulator's native source layout and changes tree/twin processing. It requires separate documentation once merged. |
| Inline documentation | [`codex/inline-code-documentation`](https://github.com/WN4SS/gprop/tree/codex/inline-code-documentation) | Adds maintainer comments across `prop/`, `bin/`, `docs/`, and `gui/`. |
| Diffraction metadata | [`feature/diffraction-input-metadata`](https://github.com/WN4SS/gprop/tree/feature/diffraction-input-metadata) | Revises Fresnel/edge metadata output while retaining error columns. |
| Tree canopies | [`feature/diamond-tree-canopies`](https://github.com/WN4SS/gprop/tree/feature/diamond-tree-canopies) | Uses diamond canopy volumes in preprocessing and propagation. |
| Focused repairs | [`fix/*` branches](https://github.com/WN4SS/gprop/branches) | Individual proposed fixes cover input validation, GUI behavior, LiDAR, diffraction, geometry, heatmap export, and build failures. Review each branch before merging; they are not a single released patch set. |

## Before training or presenting new results

1. Choose the exact code branch and record its commit SHA alongside each generated dataset.
2. Repair and build the heatmap CSV writer, then verify a sample row has the same number of fields as its header.
3. Record whether an error matrix was supplied. Its NoData cells are not measured ground accuracy.
4. Regenerate Broome County, Elmira, and Geneva outputs from the chosen code revision before treating them as one comparable training set.

Source: [gprop repository](https://github.com/WN4SS/gprop) and the branches linked above. Branch status was checked on December 3, 2026.
