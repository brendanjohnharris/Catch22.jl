# Changelog

## [0.9.2] - 2026-12-27

- Test data is downloaded on first use instead of during precompilation, so the package compiles and loads without a network. After server errors, each file is tried again up to 30 times (about 2.5 minutes). `Pkg.gc` keeps the data.

## [0.9.1] - 2026-12-24

- Compat: `TimeseriesFeatures` 0.8; 0.6 is no longer supported.
- With `TimeseriesFeatures` 0.8, joined feature sets keep one copy of a repeated feature (`catch22 + catch22` has 22 features, not 44). Joining features that share a name but not a function, as in `catch22 + Catch22.catch22_raw`, throws an `ArgumentError`.

## [0.9.0] - 2026-10-21

- **Breaking**: requires `catch22_jll` 1.2 (catch22 v1.2.0), whose features follow hctsa exactly; feature values change.
- **Breaking**: features take their catch22 v1 long and short names, in the C order (`CO_f1ecac` is `CO_FirstCrossing_acf_1e_pointOfCrossing`, `DN_Mean` is `DN_mean`); the old names are deprecated aliases (`Catch22.legacy_catch24_featurenames`).
- **Breaking**: no masking. A NaN that `catch22_compute` would mask is flagged in its payload: `ismasked`, `masklength`, and `applymask(F)` to reproduce the masked output.
- Short series (under three points) are no longer all NaN.
- `zᶠ` z-scores through `catch22_zscore`, so `catch22(x)` is bit for bit `catch22_compute(x)`.
- Features are bound by index rather than `dlsym`; `Libdl` and `Catch22.featuretypes` are gone.
- `DN_HistogramMode_5`/`_10`, `CO_Embed2_Dist_tau_d_expfit_meandiff` and `SC_FluctAnal_*` are 1.2 to 2.5 times slower (catch22 v1.0's hctsa definitions); `catch22(x)` as a whole is within 5% of 0.8.0.

## [0.8.0] - 2026-10-20

- **Breaking (feature values)**: requires `catch22_jll` 0.7, built from catch22 with four features corrected to match their MATLAB (_hctsa_) definitions (DynamicsAndNeuralSystems/catch22#63): `PD_PeriodicityWang_th0_01` and `IN_AutoMutualInfoStats_40_gaussian_fmmi` now return the lag (previously the lag minus one); `SB_BinaryStats_mean_longstretch1` and `SB_BinaryStats_diff_longstretch0` now return exact run lengths.
- Test data now comes from DynamicsAndNeuralSystems/catch22 (new `testData/` layout).

## [0.7.1] - 2026-08-17

- Compat: `catch22_jll` 0.6, `DimensionalData` 0.30, `TimeseriesFeatures` 0.7.
- Formatting switched to Runic; nightly CI runs.

## [0.7.0] - 2024-12-16

- Reworked internal types for type stability and performance.
- Fixed slow `Float64` conversion of non-float inputs.
- Fixed `CovarianceImage`.
- Expanded scaling and per-feature performance tests.

## [0.6.0] - 2024-12-10

- **Breaking**: updated for `TimeseriesFeatures` 0.5.

## [0.5.2] - 2024-12-09

- Fixed `DN_Mean` and `DN_Spread_Std` on non-`Float64` inputs.
- Dropped the `ProgressLogging` dependency.

## [0.5.1] - 2024-11-05

- Support for `DimensionalData` 0.29.
- Type-stability tests; docs point to the catch22 GitBook wiki.

## [0.5.0] - 2024-01-23

- `Feature`, `FeatureSet` and `FeatureArray` moved to `TimeseriesFeatures.jl` and are re-exported from here.

## [0.4.5] - 2023-10-17

- New feature: `CR_RAD`.
- Added short-name feature sets.
- Test comparing per-feature evaluation time.

## [0.4.4] - 2023-05-10

- Fixed caching of `dlopen` pointers.
- `FeatureSet`s can be evaluated over vectors of time series.

## [0.4.3] - 2022-11-09

- Fixed minor-version compat bounds.

## [0.4.2] - 2022-11-09

- Relaxed compat bounds.

## [0.4.1] - 2022-09-21

- Added `SuperFeature`s and `SuperFeatureSet`s; catch22 z-scoring now uses them.
- Added `ACF` and `PACF` super-feature sets.
- Fixed `Feature` evaluation on `DimArray`s.

## [0.4.0] - 2022-06-22

- Updated to catch22 v0.4.0.
- `DN_Mean` and `DN_Spread_Std` are now `Feature`s.
- `Feature`s and `FeatureSet`s can be constructed with keywords; improved printing.
- Test data served via Artifacts; source restructured into modules; docs published.

## [0.3.1] - 2022-06-10

- Added `catch24`.
- Indexing by feature names alone.
- Updated for the interpolated `CO_f1ecac`; removed some dependencies.

## [0.2.4] - 2022-06-05

- `DimensionalData` compat.

## [0.2.3] - 2022-06-04

- Version bump for consistency.

## [0.2.2] - 2022-05-31

- Added `covarianceimage` (loaded via `Requires` when `Plots` is available), with optional clustering, manual sorting and feature weights.
- `Feature` and `FeatureSet` evaluation preserves `DimArray` dimensions.
- Threaded feature evaluation with progress logging.

## [0.2.1] - 2021-06-24

- Guard against very short time series.
- Operations between a `FeatureSet` and a `Feature`; `AbstractFeatureArray` aliases.

## [0.2] - 2021-05-29

- Added the `Feature`, `FeatureSet` and `FeatureArray` types, with keywords, descriptions and set operations.

## [0.1] - 2021-04-20

- Initial release: `ccall` wrappers for the catch22 C library via `catch22_jll`, `DimensionalData`-backed feature matrices, feature names and descriptions, and test time series.

[0.7.1]: https://github.com/brendanjohnharris/Catch22.jl/compare/v0.7.0...v0.7.1
[0.7.0]: https://github.com/brendanjohnharris/Catch22.jl/compare/v0.6.0...v0.7.0
[0.6.0]: https://github.com/brendanjohnharris/Catch22.jl/compare/v0.5.2...v0.6.0
[0.5.2]: https://github.com/brendanjohnharris/Catch22.jl/compare/v0.5.1...v0.5.2
[0.5.1]: https://github.com/brendanjohnharris/Catch22.jl/compare/v0.5.0...v0.5.1
[0.5.0]: https://github.com/brendanjohnharris/Catch22.jl/compare/v0.4.5...v0.5.0
[0.4.5]: https://github.com/brendanjohnharris/Catch22.jl/compare/v0.4.4...v0.4.5
[0.4.4]: https://github.com/brendanjohnharris/Catch22.jl/compare/v0.4.3...v0.4.4
[0.4.3]: https://github.com/brendanjohnharris/Catch22.jl/compare/v0.4.2...v0.4.3
[0.4.2]: https://github.com/brendanjohnharris/Catch22.jl/compare/v0.4.1...v0.4.2
[0.4.1]: https://github.com/brendanjohnharris/Catch22.jl/compare/v0.4.0...v0.4.1
[0.4.0]: https://github.com/brendanjohnharris/Catch22.jl/compare/v0.3.1...v0.4.0
[0.3.1]: https://github.com/brendanjohnharris/Catch22.jl/compare/v0.2.4...v0.3.1
[0.2.4]: https://github.com/brendanjohnharris/Catch22.jl/compare/v0.2.3...v0.2.4
[0.2.3]: https://github.com/brendanjohnharris/Catch22.jl/compare/v0.2.2...v0.2.3
[0.2.2]: https://github.com/brendanjohnharris/Catch22.jl/compare/v0.2.1...v0.2.2
[0.2.1]: https://github.com/brendanjohnharris/Catch22.jl/compare/v0.2...v0.2.1
[0.2]: https://github.com/brendanjohnharris/Catch22.jl/compare/v0.1...v0.2
[0.1]: https://github.com/brendanjohnharris/Catch22.jl/releases/tag/v0.1
