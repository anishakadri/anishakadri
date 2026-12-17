# Solaris

*A multi-agent simulation of the sentient ocean from Stanisław Lem's* Solaris*, pairing a deterministic Python reference model with an interactive browser prototype.*

2026 · In progress · Research / Simulation · Multi-Agent Systems · Python, NumPy, pytest, HTML5 Canvas / WebGL2 · Private repository

## What it is

Solaris is a physics and multi-agent simulation built in two phases as an interactive companion to an essay on Lem's novel. Phase 1 models planetary orbital stability and tides around two suns as standalone renders in Blender (with a planned Houdini comparison). Phase 2 models the ocean itself (its calm resting surface, persistent local activity, and imperfect mimicry of nearby objects, called mimoids) as a multi-agent system decoupled from any game engine, paired with an interactive browser scene targeting `>= 60 FPS`.

The two phases share only the setting; none of Phase 1's code carries into Phase 2. Desktop game engines were dropped in favour of browser rendering so readers can inspect and poke the ocean directly on the page without a binary download.

## Architecture & modelling

The codebase separates headless simulation and evaluation from rendering. A deterministic Python reference package (`src/solaris_ocean`) owns the update rules, JSON parameter configs, stability checks, `pytest` suite, and sweep charts. A standalone HTML5 Canvas / JavaScript build (`web/solaris_swarm.html`, with zero external runtime dependencies) mirrors the dynamics in a `Uint32Array` pixel buffer with live touch pokes, a `0x–8x` speed slider, snapshot rewind, and a toggleable diagnostics console.

Phase 2 progressed through two formulations built on local rules:

- **Toroidal grid model (`src/solaris_ocean`):** Each cell on a wrapped `ny x nx` grid acts as an agent representing a patch of ocean surface, carrying six state variables: wave height `h`, vertical velocity `w`, Barkley excitable medium activation `u` and recovery `v`, mimic height `m`, and an `age` counter tracking nearby objects. Each tick combines three local rules: a damped stochastic wave equation for rest, Barkley reaction-diffusion for curling spirals, and offset sampling scheduled by `age` with decaying diffusion for mimoid formation. Every rule reads only the cell, its four orthogonal neighbours, its coordinates, a local RNG or cell hash, and read-only object inputs. A unit test (`tests/test_ocean.py`) enforces zero global reductions inside `step()`, keeping the model portable to compute shaders; global measurements (roughness, phase singularity spiral cores, and normalised RMS fidelity) live strictly in `metrics.py`. CFL and diffusion stability bounds are validated on config load.
- **Discrete colloidal swarm (`src/solaris_ocean/swarm.py`):** To replace mechanical reaction-diffusion patterns with active matter in the browser, the second formulation simulates 19,000 initial granules (scaling up to 24,000 via upwelling replenishment) on a 128 x 128 field grid (`scale = 4.0`, 512 x 512 world). Each granule steers via three feelers (`trail + ghost_field - nonlinear_crowding_repel`), aligns its heading with the 3x3 neighbourhood flow field, slides tangentially along a weathered spaceship ruin (`hull_mask`), recycles at open viewport boundaries, and responds to a 600-tick agitation cycle driven by the two suns and point pressure pokes.

## Parameter sweeps & verification

Both formulations are verified through automated tests and parameter sweeps across multiple seeds rather than visual inspection alone.

- **Grid model (23 passing tests; 64 x 64 sweeps across 3 seeds, 17 s total):** Disturbances settle in 20–150 simulated minutes depending on damping, with resting roughness rising from ~0.03 at damping `0.2` to ~0.09 at `0.02`. Spirals emerge within ~150 minutes from a random initial stir; spiral core count rises from 0 at excitability `a = 0.55` to ~22 at `a = 0.95`, while stronger coupling yields fewer, larger swirls (~15 cores at `D = 0.25`, falling to ~1 at `D = 4`). Mimoid fidelity sits near `0.25` during swelling, holds at `0.82` when mature, and returns toward 0 in decay; setting exaggeration to `1.5` caps mature fidelity near `0.6` and produces a brief secondary peak during decay as the oversized copy shrinks through the true object height.
- **Swarm model (44 passing tests across `tests/`, including 10 swarm unit, acceptance, and chart tests; 96 x 96 sweeps in 17.3 s):** With the ghost field off, resting mean excitement stays below `0.1` (~0.033), roughness holds near `0.89`, and open boundaries prevent edge clumping (`edge_mean <= 1.6 * interior_mean`). On the default 128 x 128 grid, granules encircle `>= 65%` of the ruin perimeter without border buildup. Across `repel_weight` in `[0.05, 0.70]`, `bud_asymmetry` holds at `0.21–0.22` (density in the ghost region `> 1.4x` open ocean). Raising `align_weight` from `0.0` to `1.1` increases 3x3 `cluster_coherence` monotonically from `0.37` to `0.76` (at default `0.45`) and `0.88` (`1.1`). A touch poke at `t = 30` (318 granules affected on 96 x 96) spikes mean excitement from `0.033` to `0.063` and heals to `0.037` within 180 ticks.

## Engineering lessons

Keeping a headless, deterministic Python reference separate from the renderer speeds up debugging emergent systems. Fast sweeps expose phase transitions (such as swirl coarsening under stronger coupling and monotonic murmuration coherence) and catch 'looks plausible' failure modes before any time goes into tuning shaders or pixel buffers.

Enforcing structural invariants in tests also prevents silent drift: checking for zero global reductions in `step()` and validating CFL/diffusion limits at load time keeps model changes portable across engines. Metric parity between Python and JavaScript requires explicit checks: the browser diagnostics console initially computed coherence within a single cell, which read artificially high for cells containing one granule, until it was aligned to the 3x3 neighbourhood coherence used in `swarm.py`.

## Limits & next step

The grid model scripts mimoid stages and offsets through local age schedules rather than discovering them through edge signals passed between neighbours; its spirals also rely on an initial random stir (quiet starts produce rings) and look more regular than Lem's alien ocean. The swarm build still needs human review in a live browser for frame rate and visual feel – confirming that resting motion looks alive rather than like 'boiling water' and that the colloidal bud reads clearly as an echo of the ruin.

The next phase moves from fixed local rules to a reinforcement learning simulation. In Lem's novel, the ocean already learned to stabilise Solaris in an unstable orbit around two suns; framing the ocean as an RL agent opens two questions to test directly: how a learned control policy maintains orbital stability, and whether surface mimicry emerges as exploration or active learning under a reward signal. Phase 1 orbital renders, lighting from the two suns, interactive offerings, and the novel's later formations (symmetriads, asymmetriads, memory replicas) remain open on the roadmap.
