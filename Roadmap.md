# Roadmap (phase 2)

The port is done. These are the improvements agreed for phase 2, in execution
order. Every one keeps the archive readable by plain zpaq 7.15.

| phase | item | state |
|---|---|---|
| 2.1 | parallel fragmenter (`-turbo`) and hardware SHA | **done** (SHA-NI on x86; the ARM64 block function is pending) |
| 2.2 | exit codes (`-strict`) and `-715` | **done** |
| 2.3 | configurable integrity: `-hash`, `check`, list export/import | **done** |
| ~~2.4~~ | ~~external codecs with a ZPAQL decoder per block (`-ma`)~~ | **discarded**: zpaqII keeps only 7.15's own `-m` methods ([ADR-006](https://github.com/YadeWira/zpaqII/blob/master/docs/DECISIONS.md)) |
| 2.5 | optional platform extras (sector imaging, ADS/ACLs, ZFS, authenticated container, SFTP) | only on demand |

## Ideas for later

* ARMv8 SHA-1 (the detection is already there).
* A 32-bit Windows host build (needs FPC on Windows).
* Bit-exactness against an upstream built on Windows (today: functional
  compatibility in both directions is verified, not byte equality).
* Retention and pruning (`n`, `crop`, `purge`-style), which 7.15 lacks.

## Parked on purpose

The limitations that the forks themselves have open (SHA-1 as the fragment
identity, fast listing without storing a history, the speed of the 2016 models,
zpaq-std's Windows `hs`/`lzfse` crash, the 32-bit byte differences, the
experimental encoders, packaging and the wiki) are recorded in
[LIMITATIONS.md](https://github.com/YadeWira/zpaqII/blob/master/docs/LIMITATIONS.md)
but are not part of phase 2.

Out of scope by decision: changing the format to drop SHA-1 or to add
authenticated encryption inside the container — it would break 7.15
compatibility, which is the whole point.
