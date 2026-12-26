# POA wiki

**POA** (packOGG Algorithm) recompresses **Ogg** files (Vorbis, Opus,
FLAC, Speex, Theora) and **`.flac`** files without losing a byte: `poa a song.ogg` writes
`song.ogg.poa`, and `poa x` gives back the very file. Compressing checks
the result before writing it; extracting checks the size and a BLAKE3
hash.

| page | what it says |
|---|---|
| [[Installing]] | the release archives, checksums, macOS |
| [[Using poa|Using-poa]] | commands, switches, exit statuses |
| [[What POA handles|What-POA-handles]] | Vorbis, Opus, cover art, the rest |
| [[Benchmarks]] | against balrogg, xz, zstd and archivers |
| [[Safety and robustness|Safety-and-robustness]] | what is checked, damaged files |
| [[Reporting bugs|Reporting-bugs]] | `poa report` and what it sends |
| [[The zpaq-std plugin|The-zpaq-std-plugin]] | codec poa1: Ogg Vorbis inside zpaq archives |
| [[Library and 7-Zip|Library-and-7-Zip]] | libpoa, the 7-Zip plugin, FSB5 |
| [[Platforms]] | where it is built and tested |
| [[Building]] | from source, the tests |
| [[Source layout|Source-layout]] | which file does what |
| [[FreePascal pitfalls|FreePascal-pitfalls]] | traps met on the way |
| [[How it works|How-it-works]] | the model, in short |
| [[Releases]] | what each release brought |
| [[FAQ]] | short answers |

POA is part of the pack-algorithm family (PJA, PMPA, PRA, PPA, PAIA, PDA,
PZA, PEA): the same command, the same rule. MIT licence.
