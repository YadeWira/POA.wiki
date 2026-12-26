# Platforms

| OS | Architectures | State |
|---|---|---|
| Linux | x86-64 | built and tested in CI, libpoa and the 7-Zip plugin included; developed here |
| Linux | arm64 | built and tested in CI on ARM runners; streams byte-identical to x86-64 |
| Linux | x86 (32-bit) | built and tested in CI; streams byte-identical to x86-64 |
| macOS | arm64 (Apple silicon) | built and tested in CI only, not tried on a real Mac; streams byte-identical to x86-64 |
| Windows | x64 | built (clang, MinGW-w64) and tested in CI; 0.1.0 also checked in Windows 7 SP1 and Windows 10 VMs |
| Windows | x86 | built (gcc, MinGW-w64) and tested in CI; 0.1.0 also checked in Windows XP SP3, Windows 7 SP1 and Windows 10 VMs |

On every platform CI (`.github/workflows/ci.yml`, running
`.github/test.sh`) builds the command, the unit tests and libpoa, and:

- runs the unit tests on the samples of `tests/ogg` (pages, Vorbis and
  Opus read and written back, both models coded and decoded);
- runs the command's 32 checks (`pas/tests/cli.sh`), `poa selftest`, the
  round trip of every sample, and a name in UTF-8 (`señal 動画.ogg`);
- extracts the 60 `.poa` files earlier releases and this one wrote
  (`tests/poa1/` to `tests/poa6/`), byte for byte;
- runs libpoa's C test (`pas/lib/test_lib.c`): threads, the filter, the
  `poa_vorbis_*` functions, and some 700 damaged streams;
- on Linux x86-64, an archive through 7-Zip with the plugin.

Each platform writes the SHA-256 of every sample's `.poa`; the last job,
`determinism`, fails unless the six lists are the same: a `.poa` made on
one platform opens on any other, with any number of threads.

## Windows

On 18/12/2026, before 0.1.0 was published, the Windows binaries CI built
from commit 81bf00d (the release's code) were run in VMs with 7-Zip 25.01:
Windows 10 (x64 and x86), Windows 7 SP1 (x64 and x86) and Windows XP SP3
(x86). On each: `poa --version` and `poa selftest`; `poa a`, `t` and `x`
of 8 samples (Vorbis mono, 5.1 and chained, Opus, Speex, Theora), every
one back; the 13 `.poa` files of `tests/poa1` extracted byte for byte;
`-th 1` writing the same `.poa` as several threads; libpoa's C test
against `poa.dll` (96 checks, 0 failures); and 7-Zip with `poa.dll` in its
`Codecs` folder (`03 7F 50` listed, an archive of the samples written,
tested and extracted, every file back). Everything passed. On 21/12/2026,
before 0.5.0, the same kit (9 samples, the 32 reference files, 104 checks
of libpoa) passed on the same five systems, with CI's binaries of commit
e617b0b (0.5.0's code but for the version number). On 22/12/2026, before
0.6.0, again (11 samples, a native FLAC file and one with two covers
among them; the 36 reference files; 114 checks of libpoa), with CI's
binaries of commit 934c025 (0.6.0's code but for the version number).
On 23/12/2026, before 0.6.1, the same kit, with CI's binaries of commit
04c3014 (0.6.1's code but for the version number).
On 25/12/2026, before 0.7.0, again (the reference files of format 6 among
them), with CI's binaries of commit c0b2a49 (0.7.0's code but for the
version number).
On 26/12/2026, before 0.7.1, again (114 checks of libpoa), with CI's
binaries of commit 3bdace9, the release's own.
The kit is
`scripts/vm-kit.sh` and `scripts/vm-test.bat`.

## Requirements

- Linux: glibc 2.34 or later (the newest symbol the binaries ask for).
- macOS: Apple silicon; the binaries are not signed
  ([[Installing]]).
- Windows: see above; the console shows any Unicode name (`poaconsole`).
- 32-bit x86, Linux and Windows: a processor with SSE2 (Pentium 4, Athlon 64
  or later) since 0.7.1. On an older one `poa` says so and stops; 0.7.0 ran
  there, slowly.
