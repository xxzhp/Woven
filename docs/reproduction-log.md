# Woven Reproduction Project

## 1. Project Overview

This repository documents my reproduction and research study of Woven.

Original repository:  
https://github.com/CNCLgithub/Woven

Paper:  
*Computational models reveal that intuitive physics underlies visual processing of soft objects.*

Authors: Wen Bi, A. D. Shah, K. W. Wong, B. J. Scholl, and I. Yildirim.  
Nature Communications, 2025.  
DOI: https://doi.org/10.1038/s41467-025-61458-x

## 2. Research Objectives

- Understand the physical generative model of Woven.
- Reproduce the original experiments.
- Study probabilistic inference and Sequential Monte Carlo (SMC).
- Investigate potential extensions for visual representation learning and physical state estimation.

## 3. Reproduction Progress

| Milestone | Status |
|---|---|
| Fork original repository | Completed |
| Clone source code to GPU server | Completed |
| GPU development environment | Created |
| Inspect original runtime environment | Completed |
| Extract original Singularity image (SIF) | Completed |
| Convert original runtime environment to Docker | Completed |
| Restore Julia 1.5.3 environment | Completed |
| Restore core Julia dependencies | Completed |
| Test Gen and Gen_Compose | Passed |
| Test core Julia dependencies | Passed |
| Load Woven ClothGen module | Passed |
| Complete all optional dependency builds | Pending |
| Verify Python runtime integration | Pending |
| FleX runtime and GPU simulation test | Pending |
| FleX compilation (if required) | Pending |
| Run original experiments | Pending |

## 4. Environment

### Host Platform

- Platform: Zenith GPU
- GPU: NVIDIA A100-SXM4-80GB (1 GPU)
- Operating system: Ubuntu 20.04.6 LTS
- NVIDIA Driver: 535.129.03
- Host CUDA compatibility reported by `nvidia-smi`: 12.5
- Docker: 24.0.9

### Reproduction Container

- Container image: `woven:ubuntu16.04-julia1.5.3`
- Container operating system: Ubuntu 16.04.7 LTS
- Julia: 1.5.3
- Container CUDA runtime: CUDA 9.0
- GPU passthrough: Verified successfully

Note: The original runtime image was extracted from the author's SIF image and converted into a Docker image. The container environment differs from the host operating system.

### Julia Dependencies

The original `Project.toml` and `Manifest.toml` were retained.

The following core packages have been successfully loaded:

- Gen 0.3.5
- Gen_Compose 0.1.0
- Distributions 0.23.11
- ReverseDiff 1.9.0
- FileIO 1.4.5
- GeometryBasics 0.3.5
- Distances 0.10.3
- Formatting 0.4.2
- JSON 0.21.2
- Reexport 0.2.0

The complete list of direct dependencies is recorded in `Project.toml`.

## 5. Environment Restoration Notes

- Downloaded the original runtime image and verified its SHA256 checksum against the published checksum.
- Inspected the SIF image descriptor table and identified its SquashFS filesystem.
- Extracted the original filesystem and converted it into a Docker-compatible environment.
- Recovered the historical source trees for Gen 0.3.5 and Gen_Compose 0.1.0 using the tree hashes recorded in the original Manifest.
- Restored Julia package dependencies using the original project environment.
- Verified that the original `Manifest.toml` remained unchanged.
- Successfully loaded both `Gen` and `Gen_Compose`.
- Successfully loaded the Woven `ClothGen` module from `src/cloth_gen.jl`.

Some optional package builds, including GUI-related packages and Gurobi, have not yet been fully configured. These will be addressed only when required by the reproduction workflow.

## 6. Experiment Records

### Initial Runtime and Core Module Test

**Result: Passed**

Executed:

```julia
using Gen
using Gen_Compose
using Distributions
using FileIO
using GeometryBasics
using Distances
using Formatting
using JSON
using Reexport
using ReverseDiff

println("CORE_DEPENDENCIES_OK")
```

Output:

```text
CORE_DEPENDENCIES_OK
```

Loaded the Woven core module:

```julia
include("src/cloth_gen.jl")
println("WOVEN_CORE_MODULE_LOADED")
```

Output:

```text
WOVEN_CORE_MODULE_LOADED
```

This confirms that the core Julia dependencies and the Woven `ClothGen` module can be loaded successfully. Full experiment execution and physical simulation remain to be verified.

## 7. Next Steps

1. Verify Python integration through PyCall.
2. Inspect the data and simulation paths required by the original experiments.
3. Verify FleX runtime compatibility with the host GPU driver.
4. Run a minimal generative model test.
5. Execute the original experiments.
6. Record reproduction results and investigate possible extensions.

## 8. Research Notes

This project is both a reproduction effort and a study of probabilistic generative modeling, intuitive physics, and visual perception.

All modifications, environment changes, experiment results, and reproduction issues will be documented progressively.
