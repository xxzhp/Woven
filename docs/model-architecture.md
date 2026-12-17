# Woven Model Architecture: Initial Source Code Analysis

## 1. Project

This document records my source-code analysis of [Woven](https://github.com/CNCLgithub/Woven), a computational model for visual perception of soft objects.

The goal is to understand how the project uses a physics-based generative model and sequential probabilistic inference to infer latent physical properties from visual observations.

Original paper:

Bi et al. (2025). *Computational models reveal that intuitive physics underlies visual processing of soft objects*. Nature Communications.

## 2. Main execution pipeline

The initial source-code inspection identifies the following execution flow:

1. `src/exp_basic.jl`: Configures the experiment, loads observations, and calls `run()`.
2. `src/model/inference.jl`: Constructs latent-variable extractors, simulation parameters, and a `SequentialQuery`.
3. `src/model/particle_filter.jl`: Defines the custom `ClothParticleFilter` and its SMC step.
4. `sequential_monte_carlo(...)`: Runs sequential inference and receives the result output path.

## 3. Experiment entry point: `exp_basic.jl`

The inspected configuration includes:

- `num_particles = 20`
- `total_masks = 3`
- `init_frame_num = 1`
- `TOTAL_INFER_ITERATIONS = 1`

The script loads initial states and observations through `load_observations(...)`, then calls:

`run(num_particles, init_state_dict, observations_dict, total_masks, init_frame_num, bb_map)`

The script also contains directory-cleanup operations using recursive `rm(...)`. These should be checked carefully before running experiments.

## 4. Inference construction: `inference.jl`

### 4.1 Tracked latent variables

The `LatentMap` specifies three quantities to extract from model traces:

- `cloth_mass`
- `cloth_stiffness`
- `ext_force`

The extraction functions access the model return value at time index `t` and reshape each scalar into a `(1, 1, 1)` array.

### 4.2 Sequential query

For each scene, `run()` constructs a `Gen_Compose.SequentialQuery` using:

- The latent-variable map.
- The generative model `gm_cloth`.
- Initial model arguments.
- A choice map for constraints.
- Model arguments for each observation time step.
- The observation sequence.

This connects the generative model with the sequential observations.

### 4.3 Particle filter configuration

The inspected code creates:

`ClothParticleFilter(num_particles, num_particles / 2, nothing)`

With 20 particles, the constructor receives `20`, `10.0`, and `nothing`.

The exact interpretation of the second parameter must be verified against the `resample!` implementation.

## 5. Custom particle filter: `particle_filter.jl`

### 5.1 Structure

`ClothParticleFilter` is a subtype of `Gen_Compose.AbstractParticleFilter`.

Its fields are:

- `particles::Int64`
- `ess::Float64`
- `rejuvenation::Union{Function, Nothing}`

### 5.2 SMC step

The custom `smc_step!` method performs the following operations:

1. Reads the time index from `query.args[1]`.
2. Calls `Gen_Compose.resample!(proc, state)`.
3. Calls `Gen.particle_filter_step!(...)` with the query arguments and observations.
4. Calls `Gen_Compose.rejuvenate!(proc, state)`.
5. Returns `nothing`.

The local variable `time` is assigned but not subsequently used in the inspected method.

### 5.3 Rejuvenation

The `rejuvenate!` method currently prints a message.

A Metropolis-Hastings update using:

`Gen.select(:cloth_mass, :cloth_stiffness)`

appears in commented-out code. Therefore, the inspected implementation does not currently execute this MH update.

The commented code selects mass and stiffness, but does not select external force.

## 6. Current understanding

The inspected code shows that Woven organizes inference around:

- A generative model for cloth.
- Latent physical variables including mass, stiffness, and external force.
- Sequential observations.
- A custom particle filter integrated with Gen and Gen_Compose.

This provides an initial source-level picture of how physical properties are tracked through sequential probabilistic inference.

## 7. Questions for further investigation

The following points remain to be verified from additional source code:

1. How does `gm_cloth` generate cloth states and observations?
2. What are the prior distributions of mass, stiffness, and external force?
3. How are observation likelihoods and particle weights calculated?
4. How does `Gen_Compose.resample!` use the `ess` field?
5. What is the exact meaning of `UnknownChange()` in this context?
6. How are simulation results produced and stored?
7. Why is the MH rejuvenation implementation commented out?

## 8. Reproduction status

This document records an initial source-code analysis, not a completed reproduction.

Environment setup, dependency verification, GPU simulation, and experimental results will be documented separately as they are verified.
