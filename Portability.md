# Platforms

Targets, all of them tested somewhere real:

| platform | state |
|---|---|
| Linux x86-64 | reference: full differential suite against upstream 7.15 |
| Linux arm64 | full suite in CI (no JIT there: the interpreter is byte-identical) |
| Linux i386 | core and unit tests (`gcc -m32`), E1 identical to the oracle |
| Windows x86-64 (7+) | `zpaqii.exe` + `zqcore.dll`, run in a Windows 10 VM: archives written there extract with 7.15 on Linux and vice versa |
| Windows x86 (7+) | core and tests in a Windows 7 SP1 VM; the 32-bit host needs FPC on Windows |
| macOS arm64 | core and host build, E1–E4b against the oracle in CI; the CLI faketime tests do not run (no `LD_PRELOAD`) |

The JIT is compiled only for x86-64 outside Windows/macOS: it emits System V
x86-64 machine code. Everywhere else the ZPAQL interpreter and the portable
predictor are used, and they produce the same output — the JIT is a speed
feature, never a correctness one.

## Building

| command | what |
|---|---|
| `make`, `make test` | Linux x86-64 |
| `make cross` | core for x86-64, i386, arm64 (qemu) and both mingw targets |
| `make win64` | `build/win64/zpaqii.exe` + `zqcore.dll` |
| `make win32` | 32-bit core, tests and DLL |

## Continuous integration

Six jobs on every push: `linux-x86_64` and `linux-arm64` (full suite, oracle
cloned and built in the job), `cross` (arm64 under qemu, mingw x64/x86),
`cross-i386`, `windows-wine` (add/extract roundtrip with the cross-built exe)
and `macos-arm64` (oracle-based core tests).

The reference oracle is always built with `-DNOJIT`: upstream's own JIT emits
x86-64 and dies on an ARM runner.
