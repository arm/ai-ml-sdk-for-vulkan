# ML SDK for Vulkan® — Release Notes

---

## Unreleased

### Build, Packaging & Dependencies

- Use lld when available for Clang links of shared libraries and Python
  modules so they can consume link-time optimized objects.
- Removed the root build script's `--enable-glsl-support` option and stopped
  enabling built-in workload-library shader compilers. GLSL compilation remains
  available in Scenario Runner; `--enable-hlsl-support` enables its HLSL compiler.

## Version 2026.12.0 – *Experimental MXFP, Data-Graph Binaries & Runtime Controls*

### Highlights

- Added experimental MXFP block-scaled tensor support across conversion, VGF
  metadata, runtime resources and emulation, including paired value/E8M0 scale
  handling. Supported formats and operations vary by component; draft APIs
  and matching dependency snapshots are required.
- Updated VGF output to 0.6.0 and added experimental external data-graph binary
  support in VGF tooling, Workload Library and Scenario Runner.
- Expanded Workload Library runtime controls with per-executable code,
  specialization and push constants, shared compiled pipelines and diagnostics.
- Added Scenario Runner continuous and timed execution and automatic optimal
  tiling selection, with explicit migration guidance for existing tensor APIs.
- Replaced the Emulation Layer tensor shader GLSL round trip with direct
  SPIR-V™ lowering; see component notes for shader compatibility limitations.

### Build, Packaging & Dependencies

- **Breaking build change.** Source builds now require CMake 3.31 or later
  and Ninja 1.11 or later. Standalone documentation builds also require
  CMake 3.31 or later.
- The AlmaLinux 8 Docker image uses the CMake 3.31.x and Ninja 1.11.x series.
- Applied Scenario Runner's SPIR-V™ Tools patches before SDK components configure
  the shared dependency targets.
- Replaced root and component Python requirements files with `uv.lock` files,
  and updated Docker and CI setup to install the locked dependencies.
- Raised the minimum supported Python version from 3.10 to 3.11.
- Added CPython 3.15 to the wheel build targets.

## Version 2026.09.0 – *Workload Library, Scenario Runner Public APIs*

### Highlights

- Added the ML Workload Library for Vulkan® software component.
- Added Scenario Runner public C++ and Python APIs for constructing scenarios
  and transferring buffer, image, and tensor data in memory.
- Replaced Scenario Runner's experimental VGF Runtime with the ML Workload
  Library for Vulkan®.
- Updated the VGF file format from 0.4.3 to 0.5.0.

### Build, Packaging & Dependencies

- Raised the minimum supported Python version from 3.8 to 3.10 for the
  Emulation Layer, Model Converter, Scenario Runner, and VGF Library pip
  packages.
- Changed the SDK Docker base image from Ubuntu 24.04 to AlmaLinux 8.10.

### Tooling

- Added output comparison utility which compares reference and actual
  tensor outputs using validation metrics: rel_l2, cosine, scale_error,
  wasserstein_rel, and atol_p999

## Version 2026.06.0 – *Optical Flow, Runtime & Release Infrastructure*

### Highlights

- Added Optical Flow Task API support across Scenario Runner and Emulation
  Layer, including scenario dispatch, data graph image resources, runtime
  validation, and emulated execution.
- Added Model Converter support for embedded Bespoke ops backed by Arm®
  Experimental ML Operations, including TOSA custom-op lowering.
- Added experimental Scenario Runner VGF runtime support, including session
  handling, embedded shader dispatch, resource handling, and single-maxpool VGF
  coverage.
- Added Emulation Layer per-op profiling with GPU timestamps, serialized
  Scenario Runner report dumping, and runtime performance improvements.
- Updated SDK release infrastructure and documentation, including APK/PyPI
  packaging, release artifacts, tensor data type support docs, and the VGF
  runtime design note.

### Build & GitHub CI

- Updated the SDK Docker base image to Ubuntu 24.04.
- Added release, packaging, Artifactory, and PyPI tooling to the SDK Docker
  image.

### Tooling, Docker & Dependencies

- Updated Python and toolchain dependencies, including tosa-tools 2026.05.0.
- Improved Model Converter maintenance with i64-to-i32 narrowing, simplified
  tests, and refreshed LLVM patch integration.

## Version 2026.03.0 – *Datatype & Dispatch Expansion*

### Highlights

- Added BF16 and FP8 (`fp8e4m3`, `fp8e5m2`) support across the SDK stack, including Model Converter, Scenario Runner,
    and Emulation Layer
- Added SPIR-V™ only data graph dispatch and DXC-based HLSL shader support to
    Scenario Runner.
- Updated VGF Library decoder and encoder code with verification, logging, and
    memory-management changes.

### Build & Github CI

- Updated pre-commit hooks and dependency baselines used by build, lint, and
    validation workflows.
- Updated cross-repo CMake helper patterns and packaging flow.
- Fixed CI override handling for fork repositories.

### Tooling, Docker & Dependencies

- Refined component build toggles and package outputs, including shared-library
    options where supported.
- Updated script/CLI behavior and dependency guidance for local setup and CI.
- Updated Pillow version and corrected SBOM entries for `tosa-tools`
    dependencies.

### Documentation & Tutorials

- Updated component documentation with new workflow and format-coverage details,
    including Scenario Runner format notes and dependency guidance.
- Clarified usage details and corrected path/instruction issues across README
    and tutorial content.

### Bug Fixes

- Fixed GitHub override handling for forked repositories in CI.
- Fixed broken Model Converter and `tooling-requirements` path references in
    documentation.

## Version 2025.12.0 – *Expanded Platform & CI Coverage*


### Highlights

- Linux AArch64 builds now supported end-to-end, including native
    builds and AArch64 Docker images.
- Windows® and Darwin coverage moved into CI using shared workflows and
    gated tests.
- Build tooling consolidated around ci_build.sh for determinism and
    improved diagnostics.

### Build & Github CI

- Added reusable workflows: trigger, manifest-build, and topic builds,
    with concurrency limits and multi-component checks.
- Manifest overrides handled safely to avoid config drift.
- Github CI workflows for Linux, Windows® and Darwin.
- Added ci_build.sh with debug tracing, faster repo sync, updated
    package commands, and Ninja as the default CMake generator.

### Tooling, Docker & Dependencies

- Expanded Linux AArch64 support and published refreshed Docker images.
- Images include sccache, tosa_tools, wget, and an updated FlatBuffers
    toolchain.
- Synced tooling versions across components; added
    tooling-requirements.txt and documented pip requirements.
- Refreshed SBOM data and adopted usage of `REUSE.toml`.

### Documentation & Tutorials

- Added end-to-end ONNX and VGF execution tutorials and refreshed
    walkthroughs (basic, Sobel, ExecuTorch) with install guidance and
    limitations.
- Updated platform support docs, README layout, and diagrams to match
    the expanded device matrix.

### Bug Fixes

- Fixed top-level `build --install` packaging failures in the SDK build flow.

### Supported Platforms

The following platform combinations are supported:

- Linux - AArch64 and x86-64
- Windows® - x86-64
- Darwin - AArch64 via MoltenVK (experimental)
- Android™ - AArch64 (experimental)

## Version 2025.10.0 – *Initial Public Release*

## Overview

The ML SDK for Vulkan® helps integrate and deploy new ML extensions for Vulkan®.
It targets portability and hardware acceleration, using these extensions
and SPIR-V™ additions:

- `VK_ARM_data_graph`
- `VK_ARM_tensors`
- `SPV_ARM_graph`
- `SPV_ARM_tensors`

These are aligned with the **TOSA 1.x spec** for consistent operator semantics
across vendors. The SDK comprises four main components:

- **VGF Library**
- **Model Converter**
- **Scenario Runner**
- **Emulation Layer**

Please refer to the single components release notes for more details.

## Platform Support

The following platform combinations are supported:

- Linux - X86-64
- Windows® - X86-64

---
