# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Fixed
- Build with GCC 15 / newer libstdc++: added missing standard includes (`<string>` in
  `erhe_time/timer.hpp`, `<algorithm>` in `erhe_graph/pin.cpp`, `<optional>` in
  `explorer/scene/frame_controller.hpp`). (#2)
- Linux link failure `cannot find -ltbb`: upstream geogram (since `45991754`, 2026-04)
  unconditionally links libtbb on Linux for its parallel STL, ignoring
  `GEOGRAM_WITH_TBB OFF`. geogram is now built with `GEO_NO_PARALLEL_STL` and the forced
  `tbb` link dependency is stripped. (#2)
- Configure failure with CMake 4.x for dependencies declaring
  `cmake_minimum_required` < 3.5 (e.g. MathGeoLib): set `CMAKE_POLICY_VERSION_MINIMUM 3.5`. (#2)
- MSVC build failure (C4996 under `/W4 /WX`): replaced the now-deprecated
  `GEO::transform_point` in `erhe_geometry/geometry.cpp` with a local helper of identical
  semantics. (#3)

### Changed
- geogram is pinned to commit `daf9e192` (head of `tksuoran/geogram` `pull_requests`)
  instead of tracking the floating branch. (#2)
- concurrentqueue, MathGeoLib, harfbuzz and cpp-terminal are pinned to commits instead of
  floating branches. domain_flow intentionally keeps tracking `main`. (#4)
- `src/explorer/.gitignore` now ignores the `graph-explorer` executable, which the build
  writes into `src/explorer/`. (#2)
