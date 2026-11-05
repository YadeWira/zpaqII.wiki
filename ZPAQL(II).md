# ZPAQL(II)

The ZPAQL engine of zpaqII: **same instruction set, same semantics, new
engine**. The name is documentation only — the bytecode, the archives and the
behaviour are zpaq 7.15's.

## The contract

1. Same bytecode, same results, including the quirks reproduced on purpose
   (runs of identical `X<>A` merged by `oplen()`, `swap(U8&)` keeping the high
   24 bits of `a`, an error when `pc` leaves the program).
2. Archives we write still run on 7.15: no opcode was added or changed.
3. The observable state is the struct: registers, flags, memory and output are
   written back at the end of a run.

## The engine

* **Interpreter** (`zq_zpaql_run_interp`): one loop, `a b c d f pc` in locals,
  one dispatch per instruction; the state is written back at `HALT`.
* **One-step reference** (`zq_zpaql_execute`): the old per-instruction stepper,
  kept so the differential test can compare against it.
* **JIT** (x86-64 only): see `docs/JIT.md` in the repo.
* **`zdis`**: disassembler and static verifier (`make zdis`, then
  `zdis -m x4` or `zdis file.conf`).

## Measured

30 MB of text, extraction, `taskset -c 7`, min of 3, interpreter-only build:

| archive | before | now | speed-up |
|---|---|---|---|
| `-m1` | 2.49 s | **1.12 s** | 2.2× |
| `-m2` | 2.02 s | **0.88 s** | 2.3× |
| `-m4` | 14.20 s | **11.76 s** | 1.2× |
| `-m5` | 116.98 s | **104.66 s** | 1.1× |

`-m1`/`-m2` are the ZPAQL-heavy methods (LZ77 and E8E9 live in the PCOMP);
`-m4`/`-m5` are predictor-bound.  ARM64, Windows and `NOJIT` builds are where
this shows, since x86-64 uses the JIT.

## Verification

`make test-zpaqldif` runs the reference stepper and the new loop side by side
on the 26 real configs of the E2 manifest plus ten method configs and compares
registers, flags, pc, H, M, R and the output after **every** input byte:
36 configs, 0 failures.

## Next

Native fast paths for recognised PCOMPs (the LZ77/BWT/E8E9 postprocessors of
7.15's own methods), JIT batching,
superinstructions, a compile cache, and W^X for the generated code page.
