# Benchmarks

Measured 18/12/2026 on a Xeon E5-2697A v4 (Linux), every output
extracted and compared with its input. Sizes are POA 0.2.0's. The times are
0.1.0's, on a quiet machine (0.2.0 keeps its Vorbis and CELT code), but
the speech set's, timed with 0.2.0 on a busier machine, every tool alike.
The Theora, Speex and FLAC figures and the archive with 7-Zip + POA are
0.3.0's (19/12/2026), the first release that models them.

## Against other compressors

One file at a time, one thread (`poa a -th 1`, `poa x -th 1`), each set's
whole output against its input. balrogg 1.7.4 (commit f7f2ca7, built with
its defaults) is the other lossless recompressor of Ogg Vorbis and Opus;
`-8` is its default effort and `-20` its highest.

| set | files | size | POA 0.2.0 | balrogg `-8` | balrogg `-20` | xz `-9e` | zstd `-19` |
|---|---|---|---|---|---|---|---|
| Vorbis | 45 | 9,867,467 B | 81.55% | 83.31% | **79.65%** | 98.55% | 98.49% |
| Opus | 11 | 7,711,623 B | 89.89% | 92.58% | **87.64%** | 95.39% | 95.24% |
| Opus speech | 20 | 1,768,600 B | **78.91%** | 81.80% | 79.10% | 90.45% | 89.95% |

| seconds, compress / extract | POA | balrogg `-8` | balrogg `-20` | xz `-9e` | zstd `-19` |
|---|---|---|---|---|---|
| Vorbis | 102.0 / 54.2 | 7.6 / 6.4 | 185.4 / 233.5 | 5.9 / 0.3 | 3.3 / 0.2 |
| Opus | 57.2 / 25.9 | 2.9 / 2.5 | 87.6 / 86.0 | 3.1 / 0.1 | 1.6 / 0.1 |
| Opus speech | 20.7 / 8.1 | 1.4 / 1.2 | 12.3 / 12.8 | 1.5 / 0.1 | 0.5 / 0.1 |

No tool refused a file or gave a wrong one back. POA's compress time
includes its verification (a full decode); `--no-verify` writes the same
bytes in about half the time.

**The sets.** Vorbis: 45 files, libvorbis 1.0 to 1.3.7 and aoTuV, mono to
5.1, 8 to 48 kHz, quality -1 to 10, with cover art, chained, silence and
test tones; the samples of `tests/ogg` and files of a sample corpus.
Opus: 11 files, music at 64 to 128 kb/s, speech (SILK and hybrid), tones
and a cover. Opus speech: 20 files, SILK and hybrid (WhatsApp, Discord
and Telegram voice notes, the RFC 6716 test vectors 02 to 06 and 12,
libopus at 8 to 16 kb/s, 20 and 60 ms, mono and stereo). The lists are
in the measuring scripts' folder, not in the
repository: the corpus files are not ours to redistribute.

## By kind of file (`tests/ogg`)

| kind | result |
|---|---|
| Vorbis at normal quality (q0 to q8) | 74 to 85% |
| Vorbis q10 | 90% |
| Vorbis 5.1 | 45% |
| Vorbis with a JPEG / PNG cover | 60% / 78% |
| Opus music, 64 kb/s stereo | 93% |
| Opus speech, 16 kb/s mono | 83% (0.1.0: 89%) |
| Opus SILK stereo / hybrid, with LBRR | 86% / 91% |
| Speex | 82% (0.2.x: 95%) |
| Theora with Vorbis | 54% (0.2.x: 72%) |
| FLAC in Ogg, a short mono sample | 98% (0.2.x: stored as it is) |

## Against archivers

One archive of a mixed folder, 8 threads, every file extracted and
compared: 58 Ogg files of the corpus (11.6 MB of Vorbis, 7.7 MB of Opus,
6.3 MB of Speex, 47.8 MB of Theora video) and 40 other files (documents,
images, texts, programs; 24 MB). 97,331,954 bytes in all.

| | 7-Zip 25.01 + POA (`-m0=POA -m1=LZMA2:d=64m`) | 7-Zip `-mx=9` | zpaq 7.15 `-m5` |
|---|---|---|---|
| size | **69,594,360 B (71.50%)** | 78,453,748 B (80.60%) | 76,792,963 B (78.90%) |
| write / extract, s | 130.8 / 49.4 | **10.2 / 1.9** | 343.2 / 326.6 |

(7-Zip + POA with 0.3.0's plugin; 0.2.0's gave 75,550,629 B, 77.62%.)

By kind, `poa a` against 7-Zip `-mx=9` of the same files:

| files | POA | 7-Zip `-mx=9` |
|---|---|---|
| 30 Vorbis, 11.6 MB | **83.1%** | 96.8% |
| 11 Opus, 7.7 MB | **90.0%** | 94.8% |
| 4 Speex, 6.3 MB | **77.6%** | 92.8% |
| 13 Theora, 47.8 MB | **77.0%** | 89.5% |
| 18 Ogg FLAC, 126 MB | **89.6%** | not measured |

## Speed and memory

One thread holds one file. Vorbis: about 170 KB/s to extract and 90 KB/s
to compress with verification, about 90 MB of model tables. Opus: about
290 KB/s to extract. `-th N` works on N files at once.
