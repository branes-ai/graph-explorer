# Session: Restore Linux and Windows builds after dependency drift

- **Date:** 2026-12-03
- **PRs:** [#2](https://github.com/branes-ai/graph-explorer/pull/2) (merged `d9b8f251`),
  [#3](https://github.com/branes-ai/graph-explorer/pull/3) (merged `c8e620d2`)

## Problem
The project no longer built. The vendored erhe sources (`src/erhe`) had not changed; the
breakage came from the toolchain and from dependencies pulled by CPM from floating refs.

## Root causes
| Symptom | Cause | Platform |
|---|---|---|
| `Compatibility with CMake < 3.5 has been removed` (MathGeoLib) | CMake 4.x dropped support for old `cmake_minimum_required` | all |
| `'string'/'optional' in namespace 'std' does not name a type`, `'find_if' is not a member of 'std'` | GCC 15's libstdc++ no longer includes these headers transitively | Linux (GCC 15.2) |
| `cannot find -ltbb` linking `libgeogram` | geogram `pull_requests` branch picked up upstream `45991754` (2026-04), which does `target_link_libraries(geogram tbb)` on Linux regardless of `GEOGRAM_WITH_TBB` | Linux |
| `C4996: 'GEO::transform_point': use operators and vec3/4 conversions` → C2220 | Newer geogram deprecates `transform_point`; erhe targets build with `/W4 /WX` (`cmake/msvc.cmake`) | Windows (MSVC) |

`domain_flow` (tracked on `main`) was checked and builds fine against its latest commits.

## Changes
- **PR #2:** missing includes in `timer.hpp`, `pin.cpp`, `frame_controller.hpp`;
  `set(CMAKE_POLICY_VERSION_MINIMUM 3.5)`; geogram pinned to `daf9e192`, with
  `GEO_NO_PARALLEL_STL` defined PUBLIC on the `geogram` target and `tbb` removed from its
  `LINK_LIBRARIES` / `INTERFACE_LINK_LIBRARIES`; `src/explorer/.gitignore` now lists
  `graph-explorer`.
- **PR #3:** file-local `transform_point_homogeneous()` in
  `erhe_geometry/geometry.cpp` (`M * vec4(p, 1)`, divided by `w`) replacing three
  `GEO::transform_point` calls.

## Dead end
Pinning geogram back to its May 2025 commit (`654b5448`, matching this repo's last
activity) avoided the tbb link but broke ~80 translation units: the vendored erhe relies on
newer geogram APIs (`vecng` initializer-list constructors, `mat4f * vec4f`). Keeping the
current geogram and neutralizing the tbb dependency was the right approach.

## Side findings
- The explorer executable is written into `src/explorer/` by design
  (`CMAKE_RUNTIME_OUTPUT_DIRECTORY ${CMAKE_CURRENT_SOURCE_DIR}`, copied from the editor so
  relative `res/` paths work). It appeared in `git status` because `src/explorer/.gitignore`
  was copied verbatim from the editor and never listed the explorer binary, including after
  the `explorer` → `graph-explorer` rename in `4f6025c4`.

## Verification
- Linux: clean configure plus full Release build, Ninja, GCC 15.2.0, CMake 4.2.1. All 1642
  targets build; `ldd graph-explorer` shows no libtbb.
- Windows: VS2022 preset build passed (run by the user after PR #3).
- Not run: Clang, or launching the applications.

## Environment notes
Building on a fresh Ubuntu host needs X11/Wayland/GL development packages, for example
`xorg-dev libgl-dev libudev-dev libwayland-dev libxkbcommon-dev libegl-dev`. These were
installed on the build machine during this session.

## Follow-ups
- ~~Pin the remaining floating CPM refs.~~ Done in a follow-up: `concurrentqueue`,
  MathGeoLib, harfbuzz and `cpp-terminal` are pinned to commits. `domain_flow` deliberately
  keeps tracking `main` so the explorer picks up its changes as they land.
- There is no CI build; the only PR check is CodeRabbit. A Linux and Windows build workflow
  would have caught this drift early.
