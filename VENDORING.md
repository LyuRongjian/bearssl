# Webglance vendor snapshot: BearSSL 0.6

This repository is a source mirror used by
[webglance](https://github.com/LyuRongjian/webglance). It is not the upstream
development repository.

- Upstream: <https://bearssl.org/> (official Git and `bearssl-0.6.tar.gz`)
- Version: 0.6
- Webglance consumes only `src/hash/sha2small.c` and `src/hash/sha2big.c`.
- Local changes: removed the empty `build/` directory and the tracked
  `T0Comp.exe` test artifact. Source files are otherwise unchanged.
- License: MIT; see `LICENSE.txt`.

The pin is recorded in the parent repository's `deps/VERSIONS.md` and
`.gitmodules`.
