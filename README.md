<div align="center">

# UVM Verification Environment for the Vortex RISC-V GPGPU

**SIMT-aware functional verification of the [Vortex](https://github.com/vortexgpgpu/vortex) open-source GPU,
checked against its SimX C++ model by per-instruction lockstep and end-state equivalence.**

[![Methodology](https://img.shields.io/badge/UVM-1.2-1f6feb?style=flat-square)](https://www.accellera.org/downloads/standards/uvm)
[![ISA](https://img.shields.io/badge/RISC--V-RV32IMAF-283272?style=flat-square&logo=riscv&logoColor=white)](https://riscv.org/)
[![Simulator](https://img.shields.io/badge/QuestaSim-2021.2-2da44e?style=flat-square)](https://eda.sw.siemens.com/en-US/ic/questa/)
[![Golden model](https://img.shields.io/badge/Golden%20model-SimX%20(DPI--C)-8957e5?style=flat-square)](https://github.com/vortexgpgpu/vortex)

[Overview](#overview) · [Quick start](#quick-start) · [Architecture](#architecture) · [Results](#results) · [Findings](#findings) · [Limits](#scope-and-limits) · [Documentation](#documentation)

</div>

---

## Overview

The RISC-V verification stack (UVM, RVVI, riscv-dv, Spike, riscvISACOV) models a single scalar
hart. It has no notion of a warp, a thread mask, a reconvergence stack, memory coalescing or
scratchpad bank contention, which are the things that make a GPU a GPU. This project builds on
that stack and adds the SIMT layer:

- **An original UVM 1.2 environment**: agents, scoreboard, coverage collector, DPI bridge and
  passive SIMT probes. Only the riscv-dv generator is taken from `core-v-verif`, not its testbench.
- **Two independent checking layers**: byte-exact end-state equivalence and per-instruction lockstep.
- **`simtgen`**, a SIMT-aware random kernel generator.
- **One configuration set** (`CLUSTERS`, `CORES`, `WARPS`, `THREADS`) shared by RTL, golden model,
  testbench and coverage exclusions.

| | |
|---|---|
| Simulator | QuestaSim 2021.2_1 (licensed) |
| Host | Ubuntu 22.04 (WSL2) |
| Primary configuration | 1 cluster, 1 core, 4 warps, 4 threads, RV32IMAF |
| Memory interface | AXI4 (primary), native cache-line bus (alternate) |
| Stimulus | native kernels, riscv-dv, `simtgen`, POCL (OpenCL C) |

## Quick start

**Prerequisites:** QuestaSim 2021.2 or later, a RISC-V GCC/LLVM toolchain, a C++17 compiler, Git LFS.

```bash
git clone --recurse-submodules https://github.com/Samuel-Moussa/Vortex-UVM-GP.git
```

A fresh checkout needs one-time setup inside `Vortex/`:

```bash
cd Vortex && ./configure && make config
cp third_party/hardfloat/source/RISCV/HardFloat_specialize.v* third_party/hardfloat/source/
make -C kernel
```

Then run from `Vortex/sim/uvmsim/`:

```bash
# Build SimX, compile RTL + UVM, simulate one kernel
make sim TEST=kernel_launch_test PROGRAM_NAME=vecadd_lite TIMEOUT=50000

# Re-run without recompiling
make sim-only TEST=kernel_launch_test PROGRAM_NAME=vecadd_lite

# With per-instruction lockstep
LOCKSTEP=1 LOCKSTEP_LOADFEED=1 make sim TEST=kernel_launch_test PROGRAM_NAME=vecadd_lite

# Fault-injection guards: each one injects an error and must detect it
make sim TEST=negative_result_test        PROGRAM_NAME=vecadd_lite
make sim TEST=negative_dropped_store_test PROGRAM_NAME=vecadd_lite

# Regression: all programs, lockstep on, then the guard phase
bash scripts/run_suite.sh                      # SUITE_ONLY_GUARDS=1 for the guards alone

make help                                      # all targets and options
```

Each run writes a transcript, a pass/fail summary and a coverage database under `results/`.

## Architecture

```
 program (ELF) ──▶ Vortex DUT (RTL) ──▶ AXI4 / mem bus ──▶ memory model
      │              │  ▲                      ▲
      │              │  └── host · dcr · status · axi · mem  (UVM agents)
      │              ▼
      │        scoreboard ◀── retirement + end state
      │              ▲
      └────▶ SimX golden model (DPI-C)

 passive bound probes ──▶ SIMT functional coverage
```

**Checking**

1. **End-state equivalence.** Final memory and console are compared byte-exact in both directions,
   so a store that the DUT dropped is also reported.
2. **Per-instruction lockstep.** Each retirement is compared per active lane (PC, destination
   register, value). The scalar base-ISA subset is cross-checked offline against Spike.

Both checkers have permanent fault-injection tests: a checker that has never failed is not
trusted. A run with zero memory comparisons is reported as *liveness-only*, not as equivalence.

**Coverage probes** are bound into the RTL and only observe: divergence depth, warp scheduling,
instruction class, memory coalescing, scratchpad and register-bank conflicts, cache events,
register hazards, instruction-buffer occupancy, branch outcome and memory arbitration.
See [`docs/coverage/Coverage_Model_Reference.md`](docs/coverage/Coverage_Model_Reference.md).

**`simtgen`** generates race-free, seeded, configuration-independent C kernels on two axes,
*divergence* and *memory access pattern*. Correctness comes from the same SimX comparison, so the
kernels need no self-check. See
[`docs/GENERATOR_SCOPING_DECISION.md`](docs/GENERATOR_SCOPING_DECISION.md).

## Results

Coverage is reported per configuration and never merged across configurations.

| Configuration | Runs | Failed | Total | Covergroup bins | Conditions | Toggles |
|---|---:|---:|---:|---:|---:|---:|
| 1CL/1C/4W/4T | 51 | 0 | **94.72%** | 370/377 (98.14%) | 90.41% | 83.34% |
| 2CL/2C/4W/4T | 110 | 0 | **94.29%** | 1513/1620 (93.39%) | 88.86% | 81.31% |
| 2CL/2C/4W/4T + L2 + L3 (cache subset) | 7 | 0 | **85.10%** | 1087/1680 (64.70%) | 69.35% | 78.86% |

Two of the 51 single-core runs (`hello`, `fibonacci`) are liveness-only. Source and method: [`docs/coverage/SIGN_20260911.md`](docs/coverage/SIGN_20260911.md). These banks
predate the four newest probes (instruction buffer, branch, register bank, memory arbiter).

**ISA coverage** (riscvISACOV, RV32IMF + Zicsr + Zifencei), measured separately on an 8-program
set: **436/479 behaviour bins, 91.02%** (94.80% weighted). This model is scalar and says nothing
about SIMT behaviour. Details:
[`docs/riscvisacov/RISCVISACOV_STATUS.md`](docs/riscvisacov/RISCVISACOV_STATUS.md).

**Exclusions are machine-gated.** Waivers are generated per configuration from elaborated RTL
parameters, each with a `file:line` citation, and the merge fails if a waiver changes any covered
bin count.

**Constrained-random limit.** A 10-seed sweep over 9 riscv-dv profiles (90 extra programs) all
passed and added no coverage beyond +0.06% toggle: scalar programs cannot reach the SIMT axis.
That result is why `simtgen` exists.

## Findings

All RTL and testbench findings, with evidence, disposition and retractions, are in
[`docs/RTL_OBSERVATIONS.md`](docs/RTL_OBSERVATIONS.md). Selected:

| ID | Finding | Status |
|---|---|---|
| R10 | A reset relay register is never reset, so reset is unknown for one cycle behind every relay | fixed here |
| R1 | `JALR` does not clear the target LSB (RISC-V specification deviation) | present upstream when reported |
| R2 | A stall watchdog computed as `1**N` never scales with cache depth | fixed here and upstream |
| OBS-014 | Hardware `fsqrt.s` differs from IEEE 754 by 1 ULP | documented |
| OBS-060 | A 0% coverage bin was a defect in the probe, not a stimulus gap | fixed |
| OBS-062 | No exception, trap or interrupt datapath exists | architectural boundary |
| OBS-069 | The ISA coverage adapter scored register values on wrong data | fixed |

## Repository layout

```
Vortex/                 submodule: Vortex RTL, SimX and the environment
  sim/uvmsim/           the verification environment (this project)
    tb/                 top, interfaces, binds, SIMT probes
    uvm_env/            agents, scoreboard, coverage, SimX DPI bridge
    uvm_tests/          test library
    scripts/            build, run, regression, coverage merge, simtgen
vortex_uvm_env/         coverage banks and run results (not tracked)
core-v-verif/           submodule: riscv-dv infrastructure (OpenHW Group)
docs/                   plans, findings, coverage reports, papers
```

## Scope and limits

This is front-end functional verification of an RTL model. It is not a sign-off flow.

- **Not covered:** gate-level simulation, timing, DFT, CDC/RDC analysis, lint, low power, formal
  verification, X-propagation and randomized reset.
- **Reference independence:** SimX is maintained together with the RTL, so a shared
  misunderstanding is invisible. Spike covers only the scalar base ISA; SIMT behaviour has no
  independent reference.
- **Regression status:** the full suite with lockstep and the guard phase has not yet completed a
  run, so no bank has been taken with lockstep on.
- **Multi-cluster lockstep** still shows residual mismatches on some kernels and is not a pass
  criterion.
- **Weak coherence:** Vortex caches are flush-only, so fenceless cross-cluster programs have no
  defined result.
- **Modified DUT:** the RTL is upstream `7a52ee5` plus local fixes and bring-up changes.
- **Superseded numbers:** ISA coverage figures of 83.14% and 99.17%, including in paper drafts,
  were measured before the OBS-069 fix.

## Documentation

| Document | Content |
|---|---|
| [`docs/VERIFICATION_PLAN_v2.md`](docs/VERIFICATION_PLAN_v2.md) | strategy, testcases, coverage goals, sign-off criteria |
| [`docs/RTL_OBSERVATIONS.md`](docs/RTL_OBSERVATIONS.md) | findings register |
| [`docs/INDUSTRIAL_TRANSFORMATION_PLAN.md`](docs/INDUSTRIAL_TRANSFORMATION_PLAN.md) | current status and next steps |
| [`docs/coverage/SIGN_20260911.md`](docs/coverage/SIGN_20260911.md) | merged sign-off report |
| [`docs/RISCV_DV_GUIDE.md`](docs/RISCV_DV_GUIDE.md) | constrained-random pipeline |
| [`docs/INTERFACE_MAPPING.md`](docs/INTERFACE_MAPPING.md) | RTL interface to UVM agent mapping |
| [`docs/paper/`](docs/paper/) | paper sources |

## Authorship and license

Verification environment, coverage model, lockstep flow, RTL investigations, `simtgen` and papers
by **Samuel Moussa**; earlier team members contributed to bring-up and are credited in the commit
history. Graduation project at Minia University, Faculty of Engineering (2026), sponsored by
Seamless Waves (Insspectrum).

The Vortex RTL and SimX are distributed under their upstream Apache-2.0 license; see
[`Vortex/LICENSE`](Vortex/LICENSE).
