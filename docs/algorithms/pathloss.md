# Path-Loss Models

The propagation engine implements three base models. Model choice is currently made in `prop/prop.c`, not through a CLI option.

## Current active model

The latest merged heatmap selects free-space loss and calculates diffraction loss.

The active link budget is:

$$RSS = P_{tx} - L_{FSPL} - L_{diffraction} + G_{directional}$$

The strongest sector value is retained for each receiver cell. The current CSV writer defect described in the [meeting update](../meeting-update-2026-12-03.md) must be repaired before new output is generated.

## Log-distance model

The engine also implements log-distance loss with exponent `n`:

$$L = L_{FSPL}(1\,m) + 10n\log_{10}(d)$$

## Free-space path loss

$$L_{FSPL} = 20\log_{10}\left(\frac{4\pi d f}{c}\right)$$

Distance is three-dimensional in metres and frequency is in hertz.

## Alpha-beta

$$L = 10\alpha\log_{10}(d) + \beta + 10\log_{10}\left(\frac{f}{1\,GHz}\right)$$

Log-distance and alpha-beta are available in code but are not selected by the latest merged coverage loop.

## Directional antenna gain

$$G = G_{max} + H[\theta] + V[\phi]$$

The horizontal and vertical attenuation tables come from the 541-line pattern file. The engine combines them with sector azimuth, downtilt, and boresight gain from `topology.csv`.
