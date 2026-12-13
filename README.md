# RGB Vegetation Condition Analysis

An Aerial Analytics Platform plugin that reads visible vegetation condition from standard RGB drone
imagery, without a multispectral sensor. It reports vigour classes, yellowing (chlorosis) and
browning (necrosis), and can split the result into zones or plots.

- **Plugin ID:** `vegetation-condition-analysis`
- **Version:** 1.2.1
- **Runtime:** Rust binary (`bin/main`), no Python

## Install

1. Download `vegetation-condition-analysis-1.2.1-<os>-<arch>.zip` from the
   [release page](https://github.com/Lambdasz/Aerial-Plugin-Vegetation-Condition-Analysis/releases/tag/v1.2.1).
2. In the app, open **Plugin Manager**, choose **Install plugin**, and pick the ZIP.
3. Run the health check; the plugin should report *healthy*.

## What it does

The plugin uses a continuous VARI grid over the canopy, then classifies each pixel as vigorous,
moderate or severe stress. Yellowing and browning are counted separately. Parameters include the
mask source (`mask_source`, `mask_path`, `module4_method`, `module4_threshold`), the ExG and
brightness filters, the two vigour thresholds, the yellowing hue and saturation range, the browning
ratio, `grid_size` and `plots`.

Results include the class shares, colour statistics (RGB and HSL), a condition map, zonation and a
per-plot comparison. Image bounds follow the shared order: `image_bounds`, AOI, app footprint
(`metadata.bounds`), GPS plus GSD.

## Command line

```bash
./bin/main --healthcheck
./bin/main --input payload.yaml --output result.yaml
```

## Build from source

This repository holds the plugin source used for the release. Build it from an
[Aerial Analytics Platform](https://github.com/Lambdasz/Aerial-Analytics-Platform) checkout: the
crate uses the shared `crates/aap-geo` crate and the `rgb-vegetation-detection` crate next to it, so
a clone of this repository alone cannot build.

```bash
git clone https://github.com/Lambdasz/Aerial-Analytics-Platform.git
cd Aerial-Analytics-Platform
npm run plugins:build
```

## License

GNU General Public License v3.0 or later. See [LICENSE.md](LICENSE.md).
