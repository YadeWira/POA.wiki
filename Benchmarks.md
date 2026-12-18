# Benchmarks

Measured 18/12/2026 on a Xeon E5-2697A v4 (Linux), POA 0.1.0 (the
release's code), every output extracted and compared with its input.

## Against other compressors

One file at a time, one thread (`poa a -th 1`, `poa x -th 1`), each set's
whole output against its input. balrogg 1.7.4 (commit f7f2ca7, built with
its defaults) is the other lossless recompressor of Ogg Vorbis and Opus;
`-8` is its default effort and `-20` its highest.

| set | files | size | POA 0.1.0 | balrogg `-8` | balrogg `-20` | xz `-9e` | zstd `-19` |
|---|---|---|---|---|---|---|---|
| Vorbis | 45 | 9,867,467 B | 81.55% | 83.31% | **79.65%** | 98.55% | 98.49% |
| Opus | 11 | 7,711,623 B | 89.97% | 92.58% | **87.64%** | 95.39% | 95.24% |

| seconds, compress / extract | POA 0.1.0 | balrogg `-8` | balrogg `-20` | xz `-9e` | zstd `-19` |
|---|---|---|---|---|---|
| Vorbis | 102.0 / 54.2 | 7.6 / 6.4 | 185.4 / 233.5 | 5.9 / 0.3 | 3.3 / 0.2 |
| Opus | 57.2 / 25.9 | 2.9 / 2.5 | 87.6 / 86.0 | 3.1 / 0.1 | 1.6 / 0.1 |

No tool refused a file or gave a wrong one back. POA's compress time
includes its verification (a full decode); `--no-verify` writes the same
bytes in about half the time.

**The sets.** Vorbis: 45 files, libvorbis 1.0 to 1.3.7 and aoTuV, mono to
5.1, 8 to 48 kHz, quality -1 to 10, with cover art, chained, silence and
test tones; the samples of `tests/ogg` and files of a sample corpus.
Opus: 11 files, music at 64 to 128 kb/s, speech (SILK and hybrid), tones
and a cover. The lists are in the measuring scripts' folder, not in the
repository: the corpus files are not ours to redistribute.

## By kind of file (`tests/ogg`)

| kind | result |
|---|---|
| Vorbis at normal quality (q0 to q8) | 74 to 85% |
| Vorbis q10 | 90% |
| Vorbis 5.1 | 45% |
| Vorbis with a JPEG / PNG cover | 60% / 78% |
| Opus music, 64 kb/s stereo | 93% |
| Opus speech, 16 kb/s mono | 89% |
| Speex | 95% |
| Theora with Vorbis | 72% |
| FLAC in Ogg | stored as it is |

## Against archivers

One archive of a mixed folder, 8 threads, every file extracted and
compared: 58 Ogg files of the corpus (11.6 MB of Vorbis, 7.7 MB of Opus,
6.3 MB of Speex, 47.8 MB of Theora video) and 40 other files (documents,
images, texts, programs; 24 MB). 97,331,954 bytes in all.

| | 7-Zip 25.01 + POA (`-m0=POA -m1=LZMA2:d=64m`) | 7-Zip `-mx=9` | zpaq 7.15 `-m5` |
|---|---|---|---|
| size | **75,557,530 B (77.63%)** | 78,453,748 B (80.60%) | 76,792,963 B (78.90%) |
| write / extract, s | 98.7 / 57.7 | **10.2 / 1.9** | 343.2 / 326.6 |

By kind, `poa a` against 7-Zip `-mx=9` of the same files:

| files | POA 0.1.0 | 7-Zip `-mx=9` |
|---|---|---|
| 30 Vorbis, 11.6 MB | **83.1%** | 96.8% |
| 11 Opus, 7.7 MB | **90.0%** | 94.8% |
| 4 Speex, 6.3 MB | **89.5%** | 92.8% |
| 13 Theora, 47.8 MB | **87.9%** | 89.5% |

## Speed and memory

One thread holds one file. Vorbis: about 170 KB/s to extract and 90 KB/s
to compress with verification, about 90 MB of model tables. Opus: about
290 KB/s to extract. `-th N` works on N files at once.
