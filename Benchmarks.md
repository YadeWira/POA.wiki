# Benchmarks

POA 0.5.0, measured 21/12/2026 on a Xeon E5-2697A v4 (Linux), every
output extracted and compared with its input. The sets below and the
archive ran at the same time, each on its own cores, every tool alike.
The figures by kind of file are 0.3.0's (19/12/2026) for all but FLAC:
0.5.0 writes the same bytes for them, and so does 0.6.0 for every file
without FLAC.

## Against other compressors

One file at a time, one thread (`poa a -th 1`, `poa x -th 1`), each set's
whole output against its input. balrogg 1.7.4 (commit f7f2ca7, built with
its defaults) is the other lossless recompressor of Ogg Vorbis and Opus;
`-8` is its default effort and `-20` its highest.

| set | files | size | POA 0.5.0 | balrogg `-8` | balrogg `-20` | xz `-9e` | zstd `-19` |
|---|---|---|---|---|---|---|---|
| Vorbis | 45 | 9,867,467 B | 81.55% | 83.31% | **79.65%** | 98.55% | 98.49% |
| Opus | 11 | 7,711,623 B | 89.89% | 92.58% | **87.64%** | 95.39% | 95.24% |
| Opus speech | 20 | 1,768,600 B | **78.91%** | 81.80% | 79.10% | 90.45% | 89.95% |

| seconds, compress / extract | POA | balrogg `-8` | balrogg `-20` | xz `-9e` | zstd `-19` |
|---|---|---|---|---|---|
| Vorbis | 55.3 / 29.4 | 6.3 / 6.4 | 178.9 / 203.9 | 4.6 / 0.5 | 2.2 / 0.2 |
| Opus | 43.6 / 18.4 | 2.6 / 2.3 | 83.0 / 83.4 | 2.8 / 0.1 | 1.5 / 0.1 |
| Opus speech | 13.2 / 6.2 | 1.3 / 1.2 | 12.6 / 11.4 | 1.4 / 0.1 | 0.5 / 0.1 |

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
| write / extract, s | 82.5 / 32.8 | **10.4 / 1.8** | 307.0 / 328.2 |

(0.3.0's plugin wrote the same size in 130.8 s and extracted it in 49.4.)

By kind, `poa a` against 7-Zip `-mx=9` of the same files:

| files | POA | 7-Zip `-mx=9` |
|---|---|---|
| 30 Vorbis, 11.6 MB | **83.1%** | 96.8% |
| 11 Opus, 7.7 MB | **90.0%** | 94.8% |
| 4 Speex, 6.3 MB | **77.6%** | 92.8% |
| 13 Theora, 47.8 MB | **77.0%** | 89.5% |

## FLAC (0.6.0)

19 `.flac` files (libFLAC 1.4.3 and 1.5.0, ffmpeg, flake, CUETools;
music and voice, 44.1 to 192 kHz, 16 and 24 bits; 84.1 MB), measured
22/12/2026, each one extracted and compared: **92.55%**.

| kind | result |
|---|---|
| CD music, 16-bit stereo | 86 to 94% |
| voice, 16-bit mono | 86% |
| 24 bits, 48 and 96 kHz | 97 to 98% |
| 24 bits, 192 kHz | 99% |
| small files with a cover | 75 to 77% |

(Releases before 0.6.0 gave a figure of 82.7% for Ogg FLAC; those 18
files had long repeated and synthetic parts, easier than real music.)

## Speed and memory

One thread holds one file. Vorbis: about 330 KB/s to extract and 180 KB/s
to compress with verification, about 90 MB of model tables. Opus: about
420 KB/s to extract (0.6.1: about 20% faster). `-th N` works on N files at
once; since 0.6.1 a thread with no file left checks another's while it is
coded.

0.6.1 against 0.6.0, one file at a time with the default threads, whole
command, the binaries of each release, 23/12/2026 (14 files; the same
`.poa` from both; both ran side by side on a machine with other work, load
average 17 on 64 threads: compare the columns, not the times with other
tables):

| files | compress, 0.6.0 | compress, 0.6.1 | extract, 0.6.0 | extract, 0.6.1 |
|---|---|---|---|---|
| Vorbis (3) | 40.0 s | 21.4 s | 21.2 s | 20.6 s |
| Opus, music (3) | 28.4 s | 13.3 s | 12.2 s | 9.4 s |
| Opus, speech (2) | 3.1 s | 1.6 s | 1.3 s | 1.2 s |
| Theora (2) | 27.8 s | 16.3 s | 12.2 s | 11.7 s |
| Speex (2) | 1.7 s | 1.0 s | 0.9 s | 0.8 s |
| FLAC (2) | 6.7 s | 3.9 s | 3.0 s | 3.1 s |
