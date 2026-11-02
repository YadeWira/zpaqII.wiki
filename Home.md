# zpaqII

**zpaqII is a concept: the spiritual successor to zpaq.**

Not a fork and not a wrapper. It starts as a from-scratch reimplementation of
zpaq 7.15 — Pascal host, C core, x86-64 assembly in the hot paths — with
**bit-exact compatibility** with the original as the acceptance criterion, and
then carries the archiver forward on its own, keeping every archive readable by
plain zpaq 7.15.

The idea came from this encode.su thread: <https://encode.su/threads/4387-zpaq2>

## What that means in practice

* **Bit-exact first.** A `.zpaq` written by zpaqII is byte-identical to the one
  zpaq 7.15 writes for the same input, options and thread count, and the other
  way round. That is checked against the real upstream binary on every commit.
* **Then forward.** New behaviour is opt-in and never changes the format, so a
  plain zpaq can still read everything: a parallel fragmenter, hardware SHA-1,
  stricter exit codes, and digest lists that travel inside the archive.
* **The oracle is the program, not the manual.** Where the 7.15 source has a
  quirk (runs of identical bytes merged, a fragment boundary at EOF, an
  attribute encoding per platform), the port reproduces the quirk.

## Status

| area | state |
|---|---|
| codec: SHA-1/256, AES-CTR, scrypt, ZPAQL VM + JIT, predictor, coder, LZ77/BWT | done, bit-exact |
| host: journaling add/list/extract, all 7.15 options, console output, exit codes | done, bit-exact |
| speed | at or above upstream: `add` 200 MB random `-m1` 1.5 s vs 2.8 s |
| phase 2 | parallel fragmenter, hardware SHA-1, `-strict`/`-715`, `-hash`/`check` |
| platforms | Linux x86-64/arm64/i386, Windows x86-64 (real VM), Windows x86 core, macOS arm64 |

## Install and use

```sh
make           # C core + tests
make host      # the archiver
make test      # differential tests against upstream 7.15
make matrix    # full bit-exact matrix (add/extract, both directions)
```

Usage is zpaq's:

```sh
zpaqii add backup.zpaq ~/docs -m2
zpaqii extract backup.zpaq -to /tmp/out
zpaqii list backup.zpaq -summary 10
```

Our extensions (see [[Extensions]]):

```sh
zpaqii add backup.zpaq ~/docs -hash      # store a digest list inside
zpaqii check backup.zpaq                 # verify everything, write nothing
```

## Documentation

* [PLAN.md](https://github.com/YadeWira/zpaqII/blob/master/docs/PLAN.md) — stages and acceptance criteria
* [ROADMAP.md](https://github.com/YadeWira/zpaqII/blob/master/docs/ROADMAP.md) — phase 2
* [PORTABILITY.md](https://github.com/YadeWira/zpaqII/blob/master/docs/PORTABILITY.md) — targets and CI
* [LIMITATIONS.md](https://github.com/YadeWira/zpaqII/blob/master/docs/LIMITATIONS.md) — what zpaq still cannot do
* [JIT.md](https://github.com/YadeWira/zpaqII/blob/master/docs/JIT.md) — how the ZPAQL and predictor JITs work

License: Unlicense, same as upstream.
