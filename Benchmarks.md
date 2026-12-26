# Benchmarks

POA 0.7.0, measured 25/12/2026 on a Xeon E5-2697A v4 (Linux, turbo off),
every output extracted and compared with its input. Several measurements
ran at once, each on its own cores, with other work on the machine (load
average 11 to 17 on 64 threads), every tool alike.

## Against other compressors

One file at a time, one thread (`poa a -th 1`, `poa x -th 1`), each set's
whole output against its input. balrogg 1.7.4 (commit f7f2ca7, built with
its defaults) is the other lossless recompressor of Ogg Vorbis and Opus;
`-8` is its default effort and `-20` its highest.

| set | files | size | POA 0.7.0 | balrogg `-8` | balrogg `-20` | xz `-9e` | zstd `-19` |
|---|---|---|---|---|---|---|---|
| Vorbis | 45 | 9,867,467 B | **79.09%** | 83.31% | 79.65% | 98.55% | 98.49% |
| Opus | 11 | 7,711,623 B | **86.39%** | 92.58% | 87.64% | 95.39% | 95.24% |
| Opus speech | 20 | 1,768,600 B | **77.20%** | 81.80% | 79.10% | 90.45% | 89.95% |

| seconds, compress / extract | POA | balrogg `-8` | balrogg `-20` | xz `-9e` | zstd `-19` |
|---|---|---|---|---|---|
| Vorbis | 38.4 / 19.4 | 6.9 / 6.6 | 191.3 / 187.4 | 4.8 / 0.3 | 2.2 / 0.1 |
| Opus | 33.0 / 13.9 | 2.7 / 2.5 | 90.5 / 87.4 | 2.9 / 0.1 | 1.4 / 0.0 |
| Opus speech | 10.3 / 4.5 | 1.1 / 1.0 | 12.5 / 11.9 | 1.4 / 0.1 | 0.6 / 0.1 |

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

## Against 0.6.1

The same files and the same moment, one thread:

| set | files | size | 0.6.1 | 0.7.0 | compress / extract, 0.6.1 | compress / extract, 0.7.0 |
|---|---|---|---|---|---|---|
| Vorbis | 45 | 9,867,467 B | 81.55% | 79.09% | 61.6 / 31.8 s | 38.4 / 19.4 s |
| Opus | 11 | 7,711,623 B | 89.89% | 86.39% | 40.5 / 16.7 s | 33.0 / 13.9 s |
| Opus speech | 20 | 1,768,600 B | 78.91% | 77.20% | 12.0 / 5.4 s | 10.3 / 4.5 s |
| Theora | 13 | 47,754,775 B | 77.00% | 67.98% | 231.3 / 103.6 s | 153.4 / 75.4 s |
| Speex | 4 | 6,319,281 B | 77.62% | 75.82% | 19.4 / 9.1 s | 14.0 / 6.5 s |
| FLAC | 24 | 79,350,138 B | 92.89% | 90.52% | 121.2 / 54.2 s | 102.1 / 41.7 s |

## By kind of file (`tests/ogg`)

| kind | result |
|---|---|
| Vorbis at normal quality (q-1 to q8) | 73 to 84% |
| Vorbis q10 | 89% |
| Vorbis 5.1 | 46% |
| Vorbis with a JPEG / PNG cover | 60% / 78% |
| Opus music, 64 kb/s stereo | 89% |
| Opus speech, 16 kb/s mono | 81% |
| Opus SILK stereo / hybrid, with LBRR | 82% / 91% |
| Speex | 82% |
| Theora with Vorbis | 48% |
| FLAC in Ogg, a short mono sample | 97% |

## Against archivers

One archive of a mixed folder, 8 threads, every file extracted and
compared: 58 Ogg files of the corpus (11.6 MB of Vorbis, 7.7 MB of Opus,
6.3 MB of Speex, 47.8 MB of Theora video) and 40 other files (documents,
images, texts, programs; 24 MB). 97,331,954 bytes in all.

| | 7-Zip 25.01 + POA (`-m0=POA -m1=LZMA2:d=64m`) | 7-Zip `-mx=9` | zpaq 7.15 `-m5` |
|---|---|---|---|
| size | **64,163,003 B (65.92%)** | 78,453,748 B (80.60%) | 76,792,963 B (78.90%) |
| write / extract, s | 102.0 / 39.1 | **20.4 / 2.5** | 417.5 / 326.5 |

By kind, 0.7.0's `poa a` against 7-Zip `-mx=9` of the same files:

| files | POA | 7-Zip `-mx=9` |
|---|---|---|
| 30 Vorbis, 11.6 MB | **76.6%** | 96.8% |
| 11 Opus, 7.7 MB | **86.4%** | 94.8% |
| 4 Speex, 6.3 MB | **75.8%** | 92.8% |
| 13 Theora, 47.8 MB | **68.0%** | 89.5% |

## FLAC

24 `.flac` files (libFLAC, ffmpeg, flake, CUETools; music and voice, 22.05
to 192 kHz, 8, 16 and 24 bits; 79.4 MB), 14 of them never used to tune the
model: **90.52%** (0.6.1: 92.89%). By file: 16-bit music 85 to 97%,
24 bits at 48 and 96 kHz 87 to 96%, 192 kHz 99%; a drier or synthetic
sound, less.

Three files of the corpus are a passage repeated for two or three
minutes; they are left out of that figure, since the model finds every
repeat: 19%, 20% and 29% (0.6.1: 94%, 86% and 94%).

## Speed and memory

One thread holds one file. Vorbis: about 510 KB/s to extract and 260 KB/s
to compress with verification; Opus, about 550 and 230 KB/s. `-th N` works
on N files at once; a thread with no file left checks another's while it
is coded.

Peak memory of the command, one thread, one file:

| file | 0.6.1, compress / extract | 0.7.0, compress / extract |
|---|---|---|
| Vorbis, 3.3 MB | 94 / 86 MB | 66 / 58 MB |
| Opus, 2.6 MB | 72 / 67 MB | 53 / 49 MB |
| Speex, 5.9 MB | 97 / 86 MB | 91 / 85 MB |
| Theora, 10 MB | 161 / 151 MB | 128 / 99 MB |
| FLAC, 6 channels, 9.1 MB | 94 / 84 MB | 136 / 127 MB |
