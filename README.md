# Vegetation Condition Analysis

RGB vegetation condition analysis plugin (Module 6) for the Aerial Analytics Platform. It assesses visible vegetation condition from standard drone RGB imagery, with no NIR or multispectral sensor. The output covers VARI green intensity, canopy colour statistics, vigorous/moderate/severe condition classes, yellowing (chlorosis) and browning (necrosis) percentages, plus zonation and per-plot comparison. The plugin links directly to Module 4 (`rgb-vegetation-detection`) and follows the unified `plugin.yaml` contract of Module 2.

- **Plugin ID:** `vegetation-condition-analysis`
- **Category:** `vegetation`
- **Runtime:** Rust binary (`bin/main`)
- **Platform module:** Module 6

[![Rust](https://img.shields.io/badge/Rust-2021-8B0000?style=for-the-badge&logo=rust&logoColor=white)](https://rust-lang.org/)
[![VARI](https://img.shields.io/badge/Index-VARI-D2691E?style=for-the-badge&logo=leaflet&logoColor=white)](https://en.wikipedia.org/wiki/Vegetation_index)
[![Module 6](https://img.shields.io/badge/Module-6-8B0000?style=for-the-badge&logo=leaflet&logoColor=white)](https://github.com/Lambdasz/Aerial-Analytics-Platform)
[![Release](https://img.shields.io/github/v/release/Lambdasz/Aerial-Plugin-Vegetation-Condition-Analysis?style=for-the-badge&color=D2691E&label=release)](https://github.com/Lambdasz/Aerial-Plugin-Vegetation-Condition-Analysis/releases)
[![License: GPL-3.0](https://img.shields.io/badge/License-GPL--3.0-8B0000?style=for-the-badge&logo=opensourceinitiative&logoColor=white)](LICENSE.md)

## Table of Contents

<!-- prettier-ignore-start -->
<!-- TOC -->
* [Vegetation Condition Analysis](#vegetation-condition-analysis)
  * [Table of Contents](#table-of-contents)
  * [Architecture](#architecture)
  * [Project Structure](#project-structure)
  * [Build](#build)
  * [Run](#run)
  * [Tests](#tests)
  * [Sibling Plugins](#sibling-plugins)
  * [Copyright & License](#copyright--license)
  * [Contributors](#contributors)
<!-- TOC -->
<!-- prettier-ignore-end -->

## Architecture

Functional core, imperative shell, organised as models, utils, domain, views and controllers:

- `src/models/` — immutable constants, `PluginError` (`thiserror`), domain value objects (`NormalizedRgb`, `BinaryMask`, `ConditionClass`), spatial types, and borrow-context wrappers with pure `.fold()` accumulators (`VariAccumulator`, `SpectralMeanVarianceAccumulator`, `ConditionAccumulator`, `PlotAccumulator`).
- `src/utils/` — shared pure math (`round6`, `safe_percentage`, `sortable_f64_key`), RGB↔HSL and spectral pixel formulas (`VARI`, `RBVI`, `ExG`), and YAML/JSON parameter parsers.
- `src/domain/` — pure algorithms M6.0–M6.7: the Module 4 `rgb_vegetation` adapter (`auto`, `module4`, `file`), a continuous VARI grid, RGB/HSL canopy statistics, three-tier classification, chlorosis, necrosis, GSD and bounds georeferencing through Module 4 with a functional ray-casting test, the zonation grid, plot ranking, and the end-to-end `analyze_vegetation_scene`.
- `src/views/` — pure presentation projections without disk I/O: YAML result and `PROGRESS:` formatters, GeoJSON `FeatureCollection` builders, RGBA mask and map projectors, and the 2×3 comparative PNG renderer.
- `src/controllers/` — CLI parsing (`cli_controller`), the Module 2 YAML execution path with stdout progress (`plugin_controller`), and a thin filesystem boundary (`io_adapter`).
- `tests/` — unit and YAML contract integration tests kept outside `src/` (no `mut`, argument arity ≤ 2).

## Project Structure

| Path                    | Purpose                                                                                                                                                   |
| :---------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `plugin.yaml`           | Unified Module 2 contract: identity, runtime (`bin/main`), `--healthcheck`, parameters (`auto`/`module4`/`file`), metrics and artifacts                   |
| `Cargo.toml`            | Rust crate linking the `rgb-vegetation-detection` crate, `image`, `serde`, `serde_yaml`, `serde_json` and `thiserror`                                     |
| `clippy.toml`           | Enforces a fixed parameter arity (`too-many-arguments-threshold = 2`)                                                                                     |
| `rustfmt.toml`          | Rust formatting rules (`edition = "2021"`, `max_width = 100`)                                                                                             |
| `src/`                  | MVC functional library plus the `main` and `experiment` binaries                                                                                           |
| `src/contract_check.rs` | Pure input checks shared by the RGB plugins (an identical copy in each): payload parameters against the embedded `plugin.yaml`, and rejection of JPEGs whose picture is incomplete |
| `tests/`                | Standalone unit and YAML contract integration test suite                                                                                                  |

The `rgb-vegetation-detection` crate is a sibling repository, so check out both before you build:

```bash
git clone https://github.com/Lambdasz/Aerial-Plugin-RGB-Vegetation-Detection ../rgb-vegetation-detection
```

## Build

### Linux / macOS

```bash
cargo build --release
mkdir -p bin
cp target/release/main bin/
```

### Windows (PowerShell)

```powershell
cargo build --release
New-Item -ItemType Directory -Force -Path bin | Out-Null
Copy-Item target\release\main.exe bin\main.exe -Force
```

## Run

```bash
# Module 2 healthcheck and execution mode (YAML payload -> YAML result)
./bin/main --healthcheck
./bin/main --input payload.yaml --output result.yaml

# Optional batch experiment runner (2x3 panels, RGBA masks, and a summary CSV)
cargo run --release --bin experiment -- --images ../Module-6-Experiment/assets --out /tmp/m6_out
```

## Tests

```bash
cargo fmt --check
cargo clippy --all-targets -- -D warnings -D clippy::too_many_arguments
cargo test
```

## Sibling Plugins

- [RGB Vegetation Detection](https://github.com/Lambdasz/Aerial-Plugin-RGB-Vegetation-Detection)
- [RGB Land-Cover Classification](https://github.com/Lambdasz/Aerial-Plugin-RGB-Landcover-Classification)
- [Vegetation Coverage Analytics](https://github.com/Lambdasz/Aerial-Plugin-Vegetation-Coverage-Analytics)
- [Tree Detection](https://github.com/Lambdasz/Aerial-Plugin-Tree-Detection)
- [Plugin Template](https://github.com/Lambdasz/Aerial-Plugin-Template)

## Copyright & License

Copyright © 2026 Lambdaz.

This plugin is licensed under the GNU General Public License v3.0 or later. See [LICENSE.md](LICENSE.md).

## Contributors

<p>
  <a href="https://github.com/muhammadzaini213" title="muhammadzaini213"><img src="https://avatars.githubusercontent.com/u/163093916?s=64&v=4" width="48" height="48" alt="muhammadzaini213"></a>
</p>

Everyone who contributed to this plugin is listed in its [contributors graph](https://github.com/Lambdasz/Aerial-Plugin-Vegetation-Condition-Analysis/graphs/contributors). Platform-wide credits are in the [organization profile](https://github.com/Lambdasz) and the [platform repository](https://github.com/Lambdasz/Aerial-Analytics-Platform/graphs/contributors).
