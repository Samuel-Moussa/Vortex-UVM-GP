# riscvISACOV integration — consolidated status

**Branch `feat/riscvisacov-coverage`. Everything below is MEASURED; every number
names the run or command it came from.** Deep detail lives in
`RISCVISACOV_STEP3_REPORT.md` (inventory + licence), `RISCVISACOV_REEVALUATION.md`
(why RV32I only, the `disass` finding, mode A/B) and `RISCVISACOV_GENERATOR.md`
(the generator and tiers 1-2). This file is the single index.

---

## 1. What this is, in one paragraph

riscvISACOV is an independent third-party RISC-V ISA functional-coverage model
(Imperas, Apache-2.0). We drive it from real Vortex retirements so that our own
covergroups are cross-checked by something we did not write. It is a **fourth,
separate coverage bank** — the three existing banks (1CL 94.72%, 2CL 94.55%,
L2/L3 93.18%) are untouched and must stay that way.

## 2. Current state

| extension | source | covergroups | status |
|---|---|---|---|
| **RV32I** | Imperas (the only one they publish) | 39 | ✅ running |
| **RV32M** | **generated** from Imperas' dvplan | 8 | ✅ running |
| **RV32Zicsr** | **generated** | 6 | ✅ running |
| **RV32F** | **generated** (26 instruction cgs; 3 `csr` cgs excluded) | 26 | ✅ running |
| Zicond, SFU, VOTE/SHFL, TCU | — | — | ❌ no third-party model exists, ever |

**Measured coverage, one kernel each, 1CL/1C/4W/4T, mode A:**

| bank | kernel | result |
|---|---|---|
| RV32I | `vecadd_lite` | 25/39 non-zero, `fence_cg` 100% |
| RV32M | `div_edge` | 5/8 non-zero, `remu_cg` 63.39% |
| RV32Zicsr | `csr_probe` | **6/6 non-zero**, `csrrci_cg` 60.62% |
| RV32F | `fpu_test` | **21/26 non-zero**, mean 26.43%, `flw_cg` 58.59% |

Every run: `TEST PASSED`, 0 UVM errors, **0 PC-lookup misses, 0 fetched-word
mismatches**.

## 3. How it works

```
kernel.elf --objdump--> PC-keyed disassembly map --.
                                                    +--> riscvISACOV covergroups
VX_commit retirement --> vortex_rvvi_shim --> rvviTrace
VX_fetch  instr word --> vx_instr_word_probe --> cross-check the map
```

**riscvISACOV keys on DISASSEMBLY TEXT, not the instruction word**
(`RISCV_coverage_base.svh:1381` does `$sscanf(disass,"%s %s %s")` and returns the
second token; `RISCV_instruction_base.svh:119` parses register numbers out of the
same string). Proven empirically: the identical retirement scored **0.00%** with
`disass="addi x5,x0,10"` and **2.55%** with `"00a00293 addi x5,x0,10"`.

That is why no new decode probe was needed — every kernel already ships a
`.dump`, and `objdump -d -M numeric,no-aliases` produces exactly the required
form. Both flags are load-bearing: `numeric` because the model tests
`ops[i].key[0]=="x"`, `no-aliases` because pseudo-instructions match no
covergroup. Vortex custom ops render as `.4byte 0x...` and correctly match
nothing.

`vx_instr_word_probe` exists to answer one question: **is the disassembly we are
scoring the binary that actually ran?** It compares the fetched word against the
map's word at each PC. This project has already been burned by a stale ELF
surviving a source change (`fft_par16`, 2026-09-01).

## 4. Files

| file | role |
|---|---|
| `isacov/isacov_pkg.sv` | PC→disassembly map, loader, word cross-check, end-of-run report |
| `isacov/vx_instr_word_probe.sv` | passive probe bound into every `VX_fetch` |
| `isacov/vortex_rvvi_shim.sv` | bound into every `VX_commit`; drives `rvviTrace`, calls `cov.sample()` |
| `isacov/idv_stubs.sv` | 61-line `idvPkg`/`idvApiPkg` stubs |
| `isacov/isacov_dpi.c` | our implementation of `rvviRefCsrIndex` |
| `isacov/shadow/` | stub for `RISCV_coverage_vectors.svh` (shipped-but-missing) |
| `isacov/ext/coverage/` | GENERATED RV32M / RV32Zicsr / RV32F |
| `isacov/gen/gen_ext_coverage.py` | the dvplan→SystemVerilog generator |
| `isacov/gen/inst_names.txt`, `inst_formats.txt` | data the CSV does not contain |
| `isacov/gen_disass_map.sh` | objdump → map |
| `tests/kernel/csr_probe/` | new kernel: all six Zicsr forms |
| `tb/vortex_tb_top.sv` | the two binds, under `` `ifdef ISACOV `` |

**Run it:**
```
ISACOV=1 ISACOV_EXTS="RV32I RV32M RV32Zicsr RV32F" \
  EXTRA_PLUSARGS="+ISACOV +ISACOV_MODE=A +ISACOV_MAP=<map>" \
  make sim TEST=kernel_launch_test PROGRAM_NAME=<prog> ...
```
`+ISACOV_MODE=A` = lane-as-hart (default), `B` = lane 0 only.

## 5. The generator, and why it is trustworthy

Imperas publishes DV plans for **all 143** extensions and source for **one**.
`gen_ext_coverage.py` reconstructs the source from the plans, with one template
per coverage TYPE. Correctness is **proven, not asserted**:

```
$ python3 gen/gen_ext_coverage.py --ext RV32I --verify
VERIFY RV32I: BYTE-IDENTICAL to Imperas source (39 covergroups, 559 coverpoint rows);
              _init.svh also identical
```

It regenerates Imperas' 4,162-line `RV32I_coverage.svh` byte for byte. **This
check is re-run after every generator change and has caught real regressions.**

**62 of 142 dvplans need no new template** (2,094 covergroups) — but only
Zicsr mattered for Vortex. Measured across all 47 kernel ELFs: **0** atomics,
**0** `fence.i`, **0** compressed, **0** bit-manip. Quoting "62 extensions
available" would oversell it.

### Templates that are OURS, not reconstructed — state this wherever quoted

| template | validated by the RV32I diff? |
|---|---|
| ASM_COUNT, REG_ASSIGN, REG_COMPARE, REG_VALUE, REG_VALUE_SIGN, REG_VALUE_TOGGLE, REG_HAZARD, IMM_VALUE, MEM_ALIGNED | ✅ yes |
| **INSTR_DIVIDE** (RV32M) | ❌ no published source exists |
| **REG_FPVALUE, FP_RM, FP_FFLAG** (RV32F) | ❌ no published source exists |

The RV32F bins in particular are **our reading of IEEE-754 binary32**, not
Imperas'.

**IMPORTANT CORRECTION (measured 2026-09-03): none of the four unvalidated
templates is compiled in at `COVER_LEVEL_BASIC`, so NO number reported in this
document depends on one.** Verified by reading the coverpoints that actually
exist in the UCDB:

```
RV32F::fadd_s_cg -> cp_asm_count cp_fd_reg_assign cp_fs1_reg_assign cp_fs2_reg_assign
RV32I::add_cg    -> cp_asm_count cp_rd_reg_assign cp_rs1_reg_assign cp_rs2_reg_assign
                    cp_rd_sign cp_rs1_sign cp_rs2_sign cp_imm_value
```
The run log confirms it from the other direction: `REG_VALUE_TOGGLE - Disabled`,
`MEM_ALIGNED - Disabled`, `CSR_COMPARE - Disabled`. BASIC enables only
ASM_COUNT, INST_ILLEGAL, REG_ASSIGN, REG_VALUE_SIGN and IMM_VALUE — **all five
validated by the RV32I byte-diff.** REG_FPVALUE / FP_RM / FP_FFLAG /
INSTR_DIVIDE only become live under `COVER_LEVEL_EXTENDED`, and the caveat above
applies from that point on, not before. An earlier note in this project called
RV32F "the weakest claim in this work" — that was wrong for the reported
numbers.

## 6. Deliberate exclusions, each with a reason

* **RV32F's 3 CSR covergroups** (`csr_fcsr_cg`, `csr_fflags_cg`, `csr_frm_cg`) —
  different covergroup shape, sampled from `sample_csrs()`, and their
  `CSR_COMPARE` coverpoints need `idvRefCoverPointNext`, an **ImperasDV runtime
  API** we stub to `""`. Structurally unavailable.
* **`cp_frm`, `cr_rm_frm`, `cp_exception_flags`** — these read `rvvi.csr[]`,
  which the shim ties to zero. Emitting them would be **worse than omitting
  them**: an undriven coverpoint reliably hits its zero bin and reads as
  *covered*. That is the OBS-029/OBS-030 failure class. Recovering them means
  binding a probe on `VX_csr_data.fcsr` (`VX_csr_data.sv:81`, per-warp) and
  correlating by the uuid's core id — identified, not done.
* **`cp_rm` IS emitted and works**: it comes from the disassembly, and an omitted
  rm operand yields `dyn`, which is exactly what the RISC-V encoding means.
* **`cp_imm_value.neg` (Zicsr)** — the CSR immediate is a 5-bit *unsigned* field.
  Structurally unreachable; left honestly uncovered.

## 6b. Does the new model move bins our own model was not moving?

**Two different questions; the answers differ.**

**(a) Did the new stimulus move any of OUR bins? No — not one.** `csr_probe` was
merged into a COPY of the 1CL bank (the bank itself was not touched):

| | covergroup instances |
|---|---|
| `bank_1CL_1C_4W_4T/merged_raw.ucdb` | 19 |
| the same, merged with the `csr_probe` run | 19 |
| difference | **none — every instance identical** |

`csr_probe` covered nothing the 50-program bank was already covering: its CSR
operations were already reaching `cp_sfu_op`'s `csrrw`/`csrrs`/`csrrc` bins. The
kernel earns its place in the riscvISACOV bank, not in ours.

**(b) Do the two models share any bin at all? No — and that is the point.** Our
79 coverpoints contain **zero register-level coverage**: nothing asks which
architectural register an instruction used, what value it held, or what its
immediate was. We cover *which operation* (`cp_alu_op`, `cp_lsu_op`, `cp_sfu_op`,
`cp_fpu_op`) crossed with thread mask and warp. riscvISACOV covers *which
register, holding what, with which immediate*, per mnemonic.

Measured on one kernel (`fpu_test`, all four extensions):
**158 covergroups, 1,356 / 12,936 bins covered.** Our own model reports 99.79%
weighted on the same runs. The two are not in conflict — different denominators
over different axes — but the gap is exactly the independent perspective this
work exists to provide. ⚠ One kernel is not comparable to a 50-program bank; the
meaningful figure needs the full bank (§11).

## 6c. What the new coverpoints express, which matter, and why we lacked them

**⚠ Do NOT quote the aggregate 10.3% without this breakdown — it is dominated by
the least informative coverpoint.** Measured from the `fpu_test` UCDB (instance
counts, so each figure is double-listed by the report; the ratios are unaffected):

| coverpoint | expresses | bins | share | hit |
|---|---|---|---|---|
| `cp_*_reg_assign` | WHICH architectural register was rd/rs1/rs2/fd/fs1/fs2/fs3 | 23,612 | **92.0%** | 3-9% |
| `cp_*_sign` | operand value pos / neg / zero | 1,278 | 5.0% | ~40% |
| `cp_imm_value` | immediate pos / neg / zero | 384 | 1.5% | 37.5% |
| `cp_asm_count` | this exact MNEMONIC executed | 314 | 1.2% | 65.6% |

**Excluding `*_reg_assign`: 872/2048 = 42.6%.**

> **⚠ SUPERSEDED 2026-09-06 — this table and the 42.6% are from a single `fpu_test`
> UCDB and are kept only for the ratio argument.** After the targeted gap-hunt campaign
> (OBS-056) the measured figures on the merged gap-hunt bank
> (`cov/isacov_gaphunt/`) are:
>
> | stage | bins | coverage |
> |---|---|---|
> | raw (everything) | 1,444/6,469 | 22.32% |
> | + EUR structurally unreachable (`fence_i_cg`, `nop_cg`) | 1,444/6,467 | 22.33% (hits-invariant, gated) |
> | + EOTH `*_reg_assign` excluded | 429/516 | 83.14% (89.28% weighted) |
>
> Applied reproducibly by `scripts/isacov_exclude.do` + `apply_isacov_exclude.sh`.
> The reasoning below is unchanged and is what justifies the EOTH class.
>
> **⚠ SUPERSEDED AGAIN 2026-09-20 — round-2 gap-hunt closed most of the residual.**
> `isacov_fill` extended with forced stimulus for register/immediate-value corners
> (offset loads/stores, ALU-immediate zero/negative literals, `and`/`sltu`/`div`/
> `rem`/`fcvt.*` sign corners); re-run with `+LOCKSTEP +LOCKSTEP_LOADFEED +ISACOV`,
> merged into the SAME `cov/isacov_gaphunt/merged.ucdb`, banked (old file preserved
> as `merged_pre_round2_20260906.ucdb`):
>
> | stage | bins | coverage |
> |---|---|---|
> | raw (everything) | 1,579/6,469 | 24.41% |
> | + EUR structurally unreachable (14 new classes added this session — CSR-value field mis-wiring, branch/`jal` absolute-target parsing (OBS-068), unsigned shamt/upper-imm fields, PC-valued registers) | 1,579/6,432 | 24.55% (hits-invariant, gated) |
> | **+ EOTH `*_reg_assign` excluded — the quotable ISA-behaviour figure** | **470/481** | **97.71%** (98.78% weighted) |
>
> Validated: clean compile, `TEST PASSED` (0 UVM/RTL errors), **LOCKSTEP byte-exact**
> (10,848/10,848 pairs matched, 0 field mismatches, 0 orphans — the new stimulus
> executes identically on the DUT and SimX), ISACOV map cross-check clean (0 PC
> lookup misses, 0 word mismatches). The pipeline's own hits-invariant gate caught
> one wrong exclusion attempt live (`rv32i_lhu_cg/cp_rd_sign/neg` — 186 real hits,
> not the claimed structural zero); retracted rather than silenced, see **OBS-069**
> (open, not yet root-caused — LOCKSTEP being clean rules out a DUT defect).
> **11 bins remain honestly open**, not pursued this pass: `rv32i_blt_cg`
> `cp_rs1_sign/neg` + `cp_rs2_sign/{neg,zero}`; `rv32i_jalr_cg/cp_imm_value/{neg,pos}`
> (deliberately deferred — closing it needs a hand-assembled nonzero-offset `jalr`,
> judged not worth the risk for 2 bins); `rv32i_lbu_cg/cp_imm_value/pos`;
> `rv32i_xori_cg/cp_imm_value/zero`; four `rv32zicsr_*` register-value sign corners.
>
> **⚠ Provenance gap, disclosed rather than papered over.** `docs/coverage/
> COVERAGE_RUN_CHECKLIST_20260909.md` (2026-09-09) cites a LARGER prior measurement
> of this same file — **1,812/6,929 raw bins** (26.15%), "verified by counting
> covergroup types in `isacov_gaphunt/merged.ucdb`" — implying more stimulus was
> merged in between the 2026-09-06 freeze (1,444/6,469) and 2026-09-09. That larger
> bank is not on disk as of 2026-09-20 (UCDBs are not git-tracked) and its source
> runs could not be located or reproduced. The 97.71% figure above is a verified,
> reproducible improvement **over the 2026-09-06 baseline this session actually
> found on disk (429/516 = 83.14%)** — it is NOT confirmed to be an improvement over
> the since-lost 2026-09-09 measurement, since that bank's contents are unknown.
> Do not claim otherwise until/unless that gap is investigated.
>
> **⚠ SUPERSEDED AGAIN (same day) 2026-09-20 — round 3 closed all but 4 bins.**
> Added `blt` sign corners (warp-uniform operands, same discipline as `bge`),
> `xori`/`lbu` immediate corners, and CSR register-value sign corners via
> `mscratch` (`VX_csr_data.sv` — the one genuinely full-width read/write CSR;
> `fflags`/`frm` are sub-32-bit and can never carry a sign). Caught a real
> hazard before running: `mscratch` is a single scalar register shared by
> every thread in a core (not per-warp/per-thread), so the CSR sequence is
> gated to `tid==0` only. Merged into the same bank, banked:
>
> | stage | bins | coverage |
> |---|---|---|
> | raw (everything) | 1,664/6,469 | 25.72% |
> | + EUR structural | 1,664/6,432 | 25.87% (hits-invariant, gated) |
> | **+ EOTH `*_reg_assign` excluded** | **477/481** | **99.17%** (99.57% weighted) ⚠ SUPERSEDED 2026-09-27, see below |
>
> Validated: `TEST PASSED`, 0 UVM/RTL errors, **LOCKSTEP byte-exact**
> (11,644/11,644 matched, 0 mismatches, 0 orphans). **4 bins remain open:**
> the 2 deliberately-deferred `jalr` immediate bins, and
> `rv32zicsr_{csrrci,csrrwi}_cg/cp_rd_sign/neg` — these did NOT close despite
> `csrrsi` succeeding with the identical `mscratch`-sequencing technique.
> Root cause not found and not guessed at; LOCKSTEP being clean rules out a
> DUT correctness bug, so this is most likely a sequencing/scheduling detail
> in the generated code, not yet isolated. The provenance-gap disclosure above
> (2026-09-09's 1,812/6,929 figure) still applies unchanged.
>
> **⚠ CORRECTION 2026-09-27 — the "root cause not found" framing above is
> superseded.** The `csrrci`/`csrrwi` `cp_rd_sign/neg` open bins ARE now
> attributed to a cause: the same L1 shim sampling defect documented in
> `docs/RTL_OBSERVATIONS.md` § OBS-069 CORRECTION. **477/481 as measured. A
> shim sampling defect makes the register-value coverpoints untrustworthy.**

> **⚠ SUPERSEDED AGAIN 2026-09-27 — the shim is fixed (commit `45f3d1420`) and
> the bank is re-measured. 477/481 = 99.17% is HISTORICAL; the current figure
> is 436/479 = 91.02% (94.80% weighted).**
>
> Two independent defects in `isacov/vortex_rvvi_shim.sv` were scoring
> register-value coverpoints on wrong data:
> - **H1 (sample-timing race):** `rvviTrace`'s `x_wdata`/`x_wb` fields are
>   `wire`s driven by continuous assign; `cov.sample()` read them
>   synchronously with no scheduling point of its own, so a blocking write
>   could race the wire settling. Fixed with an unconditional `#0` between
>   the write and `cov.sample()`.
> - **H2 (cross-warp hart aliasing):** hart was keyed on `(sid, lane)` only,
>   so every warp on the same SIMD lane shared ONE row of riscvISACOV's own
>   per-hart trace queue (`traceDataQ[hart][issue]`) — a different warp's
>   retirement could silently supply another warp's "previous" operand
>   snapshot. Fixed by keying the hart on `(wid, sid, lane)` too
>   (`NHART = NUM_WARPS*NUM_THREADS`).
>
> Re-run: the full 8-program core set (`vecadd_lite`, `fpu_test`, `div_edge`,
> `csr_probe`, `sfu_masks`, `isa_probe`, `fpu_mt`, `isacov_fill`
> +LOCKSTEP+LOCKSTEP_LOADFEED), one compile, `cov/isacov_gaphunt_shimfix_20260927/`.
> Every run: TEST PASSED, 0 UVM_ERROR, ISACOV word MISMATCHES 0, lockstep
> field_mismatch{PC,rd,data,LOAD} all 0.
>
> | stage | bins | coverage | weighted |
> |---|---|---|---|
> | raw (everything) | 1,381/6,469 | 21.34% | 52.92% |
> | + EUR (structural, hits-invariant: 1,381→1,381 unchanged) | 1,381/6,430 | 21.48% | 57.03% |
> | **+ EOTH (current figure)** | **436/479** | **91.02%** | **94.80%** |
>
> `rv32i_{lbu,lhu}_cg/cp_rd_sign/neg` now independently read 0 hits (the
> 2026-09-20 EUR attempt the hits-invariant gate correctly refused, 186 hits
> then) and are EUR-excluded (zero-extending loads, architecturally
> impossible to be negative) as of this session.
>
> **45 bins changed covered-status vs the 477/481 lineage** (43 lost, 2
> gained; net −41 = 477−436, exact):
>
> | family | bins | direction | attribution |
> |---|---|---|---|
> | `cp_rd_sign` | 16 | 14 covered→0 (false positives removed); 2 (`csrrci`,`csrrwi`) 0→1 (newly correct) | **H1** |
> | `cp_rs1_sign` | 19 | all covered→0 (false positives removed) | **H2** |
> | `cp_rs2_sign` | 10 | all covered→0 (false positives removed) | **H2** |
> | `cp_imm_value` | 0 | unaffected, as predicted | — |
>
> **43 bins remain open** (down from 45 — the 2 lbu/lhu bins moved to
> excluded, not open): the 41 register-value bins above that regressed to
> honestly-0 (RV32I ALU/shift/logic `andi`,`auipc`,`or`,`ori`,`sll`,`slt`,
> `slti`,`sra`,`srl`,`xor`; branches `bge`,`blt`,`bltu`; RV32M `mul`,`mulh`,
> `mulhsu`,`mulhu`; RV32F `fcvt.s.w`,`fcvt.w.s`,`fmv.w.x`; Zicsr `csrrc`,
> `csrrw`) plus the 2 unrelated, pre-existing, deliberately-deferred
> `rv32i_jalr_cg/cp_imm_value` neg/pos bins. Full attribution and evidence:
> `docs/RTL_OBSERVATIONS.md` § OBS-069 FINAL ATTRIBUTION.
>
> **These 41 bins are not a regression** — they were never legitimately
> covered; the shim was scoring them on stale/aliased data. Closing them for
> real needs targeted stimulus or further root-causing, not a shim fix — this
> is now honest, uncovered surface, disclosed rather than hidden behind a
> defective 99.17%.

### `cp_asm_count` — important, and a real granularity gain over our model

Our `cp_alu_op` bins on the RTL's `op_type`, and `VX_decode.sv:159-165` gives
`addi` the **same** `op_type` as `add` (`use_imm` is a separate op_arg). So our
model has **14 ALU bins where the ISA has 39 instructions** — it cannot
distinguish `add`/`addi`, `slt`/`slti`, `srl`/`srli`, `and`/`andi`. riscvISACOV
can. On top of that our ALU bins are contaminated by OBS-049.

### `cp_*_sign` and `cp_imm_value` — important, and we had nothing at all

Operand sign drives comparators, arithmetic-vs-logical shift, divide sign
handling, branch outcomes, immediate sign-extension and negative address offsets.
**None of our 79 coverpoints looks at an operand value.**

### `cp_*_reg_assign` — weak for THIS design, and should not be chased

Vortex's register file is a banked RAM with uniform indexing: `x5` vs `x6` is
structurally symmetric, there is no per-index logic to break, and address-bus
toggle coverage already exercises the decode. Worse, **which register gets
allocated is a property of the COMPILER, not the DUT** — reaching `x28` requires
manufacturing register pressure, which verifies nothing about the hardware. It is
standard in CPU DV (OpenHW), and it is 92% of this denominator, which is exactly
why the aggregate number must not be quoted bare.

### Why our model did not have any of this

1. **It was NOT an observability limit.** `dispatch_t` already carries `rd`,
   `rs1_data`, `rs2_data` and `rs3_data` (`VX_gpu_pkg.sv:635-649`), and
   `vx_instr_probe` is already bound at `VX_dispatch`. The data was under the
   probe the whole time; we sampled `op_type`, `tmask` and `wis` and ignored the
   rest. Adding operand-sign coverage to our own model is a small edit, not a new
   probe.
2. **A different question was being asked.** Our model was built to answer *"did
   we exercise the microarchitecture"* — caches, stalls, divergence, warp
   scheduling, AXI. riscvISACOV comes from CPU DV, where the ISA **is** the spec,
   and asks *"did we exercise the instruction space"*.
3. **The methodology made it feel redundant, and that was the mistake.** Operand
   values are already checked by end-state equivalence and per-instruction
   lockstep against SimX, so value *correctness* was covered. But **checking is
   not covering**: lockstep proves the values we did produce were right; it says
   nothing about whether we ever tried a negative operand, a zero divisor, or a
   negative immediate. That distinction is the real lesson from this work.

## 7. Findings this work produced

**OBS-049 — `op_type` is overloaded across ALU sub-types.** `EX_ALU` carries four
disjoint opcode namespaces in one field, keyed by `xtype`
(`VX_gpu_pkg.sv:205-209`), and our `cp_alu_op` does not qualify on it, so
`vote.all`, `mul` and `beq` all increment the **`add`** bin. **VOTE/SHFL have no
coverage of their own anywhere.** No reported number is invalidated (every
colliding code has a real arithmetic producer), but per-instruction counts are
not attributable. OPEN — see `RTL_OBSERVATIONS.md`.

**FP writebacks were silently dropped by our shim.** `commit_t.rd` is a *unified*
register number, `(reg_type << 5) | idx` (`VX_gpu_pkg.sv:910`). `32'b1 << rd`
sets no bit past 31 and `x_wdata[rd]` is an out-of-range write SystemVerilog
discards. Fixed; proven by new counters — `fpu_test` reports **`fp_wb=36`**,
previously structurally 0. Without this fix RV32F would have read 0% and looked
like a stimulus gap.

**SIMT lane diversity buys no ISA-coverage bins.** Mode A (4,581 lane samples)
and mode B (1,677) cover the **identical bin set** on `vecadd_lite`; only hit
counts move. At `COVER_LEVEL_BASIC` every coverpoint is a function of (mnemonic,
register *numbers*, value sign) and all of those are identical across a warp's
lanes by construction. **This quantifies the limit of any ISA coverage model on a
GPU** and is the strongest argument that the third-party model and our own SIMT
model are complementary, not redundant. Report both numbers.

**Static image ≠ dynamic execution, in both directions.** On `fft_par16`: the
static walk reaches *more mnemonics* (cold code) but scores *lower per
covergroup* than a dynamic run (less operand diversity). Only the dynamic figure
is a verification result. Used deliberately as a diagnostic: `div_edge`'s
`mulhu_cg` is 54.91% statically and **0% dynamically**, which proves the three
zero RV32M covergroups are a stimulus gap, not a generator failure.

## 8. Four silent failures hit — none announced itself

Recording these because each produced a **passing run that measured nothing**:

1. **File-scope `bind` is dropped.** It lands in a `$unit` nothing instantiates;
   Questa never elaborates it. First integration run passed with *zero* `[ISACOV]`
   output. Fixed by putting the binds inside `vortex_tb_top`, which also keeps it
   the single elaboration top.
2. **`+define+COVER_RV32Zicsr` was ignored** — the gating macros are ALL-CAPS
   (`COVER_RV32ZICSR`) while the include filenames stay mixed-case. Compile
   succeeded, run passed, no covergroups existed. `compile.sh` now uppercases;
   the log's `// RV32ZICSR - Enabled` is the check.
3. **The dvplan parser mis-attributed non-instruction covergroups.** Only
   `instruction` headers were recognised, so RV32F's three `csr_*_cg` coverpoints
   were grafted onto whichever instruction covergroup came last (`fsw_cg`) —
   17 CSR coverpoints on a store. Fixed; skipped covergroups are now printed.
4. **`get_gpr_reg` on an FP register halts the run** with
   `get_gpr_reg(f8) not found gpr`. Not silent, but the *cause* was: a template
   edit that appeared to apply had not. Caught because RV32F read 0.00%.

Plus one non-silent trap worth recording: **a C++ DPI will not load into
QuestaSim 2021.2** (`GLIBCXX_3.4.29 not found` — it ships gcc-7.4's libstdc++).
`isacov_dpi.c` is deliberately plain C with no libstdc++ dependency.

## 9. The ImperasDV question

| | licence |
|---|---|
| riscvOVPsim **model source** | Apache-2.0, genuinely open |
| riscvOVPsim **simulator binary** | OVP Fixed Platform Kits — free, no modification/redistribution, expires |
| **ImperasDV** (the DV product) | commercial; Imperas acquired by Synopsys, 2023 |

RVVI declares **66** `import "DPI-C"` functions, all supplied by ImperasDV.
QuestaSim does not complain at elaboration — it aborts on first call, and crt0
issues a `csrrs` before `main()`. **Exactly one is on our path**:
`rvviRefCsrIndex`, called from `add_csr()` (`RISCV_instruction_base.svh:490`).

It is a **pure name-to-number decoder**, so we implemented it
(`isacov/isacov_dpi.c`): standard names by table, `mhpmcounterN` parsed, hex
literals converted (how every Vortex GPU CSR is spelled), unrecognised returns
**-1** rather than a plausible wrong number. It makes no architectural decision
and cannot affect a verdict. **Implementing `rvviRefCsr*Value*` would be a
different matter and we have not.**

Obtaining the free riscvOVPsim would **not** unlock the `CSR_COMPARE`
coverpoints — those need the ImperasDV *runtime*, not the ISS. And we would not
want it: we already have a golden reference in per-instruction lockstep (SimX).

## 10. Regression status — the bank is untouched

* default build (no `ISACOV=1`): **9,915 cycles, 0 errors**
* `ISACOV=1` build without `+ISACOV`: **9,915 cycles, 0 errors, zero `[ISACOV]` output**
* `negative_result_test` and `negative_dropped_store_test`: **both still fire at `0x800075d8`**
* the three existing coverage banks: **not regenerated, not merged, not opened**

## 11. Not done, and why

* **`csr_probe` is NOT in `run_suite.sh`.** Adding it changes bank composition,
  and the banks are frozen for the defence deck. Samuel's call.
* **The 50-program riscvISACOV bank** (the fourth UCDB) is not built — it is
  ~50 runs and needs costing first.
* **`cp_frm` / `cp_exception_flags`** need an `fcsr` probe (§6).
* **OBS-049's fix** (split `cp_alu_op` by `xtype`, creating VOTE/SHFL coverage)
  changes `instr_class_cg_alu`'s denominator, so it needs its own bank.
* **RV64 / vector / bit-manip / atomics** — not executed by Vortex; skipped
  deliberately, measured not assumed.
