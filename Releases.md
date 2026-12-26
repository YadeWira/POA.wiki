# Releases

Every release is built and tested by CI on six platforms from the tag,
and published with `SHA256SUMS`
([releases](https://github.com/YadeWira/POA/releases)). What each one
writes and reads: [doc/STABILITY.md](https://github.com/YadeWira/POA/blob/main/doc/STABILITY.md).

## 0.7.1 (26/12/2026)

- Short Vorbis sounds (`poa_vorbis_decompress`, FMOD's FSB5): libpoa keeps
  its models between calls. 62 sounds of some 16 KB, one thread: 57 ms a
  call with 0.7.0, about 29 now; 202 sounds of every size, 8 threads: 127
  and about 90 ms of processor time, 328 and 271 MB at the peak.
- Ogg Vorbis, 45 files: 13% less time to extract, 8% less to compress.
  FLAC, Opus and Speex take about the same on 64 bits.
- 32-bit x86: the Linux build of 0.7.0 ran FLAC's model without vector
  instructions. A FLAC file of 3.2 MB: 23 to 25 s to compress and 20 to
  extract with 0.7.0, 6.2 and 4.6 s now; Vorbis, less than half the time;
  Opus, about a third less.
- The 32-bit x86 builds need a processor with SSE2; on an older one `poa`
  says so and stops ([[Platforms]]).
- No new format: every `.poa` is byte for byte the one 0.7.0 writes (179
  files compared on 64 bits, 136 on 32). libpoa's functions, the command
  line and the poa1 codec do not change.

## 0.7.0 (25/12/2026)

- **Format 6**: a new model for each of the five codecs. Each one rebuilds
  what the symbols mean (the picture, the spectrum, the sound, the voice)
  and predicts the next ones from it. Against 0.6.1, on the same files:

  | set | 0.6.1 | 0.7.0 | time to compress / extract |
  |---|---|---|---|
  | Vorbis, 45 files | 81.55% | 79.09% | -38% / -39% |
  | Opus, 11 files | 89.89% | 86.39% | -19% / -17% |
  | Opus speech, 20 files | 78.91% | 77.20% | -14% / -17% |
  | Theora, 13 videos | 77.00% | 67.98% | -34% / -27% |
  | Speex, 4 files | 77.62% | 75.82% | -28% / -29% |
  | FLAC, 24 files | 92.89% | 90.52% | -16% / -23% |

- FLAC audio that repeats exactly (loops) is found over the whole file:
  three such files of the corpus went from 86 to 94% to 19 to 29%.
- Vorbis takes a third less memory to extract; FLAC takes more with more
  than two channels or 24 bits (a 6-channel file of 9 MB: 127 MB instead
  of 84; a 24-bit stereo one of 10 MB: 121 instead of 88), and about the
  same for 16-bit stereo.
- Fixed: some Vorbis files whose floors (type 0) have more than 32 bits of
  amplitude stopped `poa a` with an internal error in every earlier
  release; the packets of such a stream now go as bytes.
- Known: a few synthetic or very short files come out larger than with
  0.6.1: Speex of pure tones, chords and pulses, by 1 to 6%; some FLAC, by
  up to 1%; some Vorbis files of under 20 KB, most by under 3% and one by
  12% (229 bytes).
- 0.6.1 and earlier refuse format 6 cleanly; every `.poa` and 7-Zip
  archive they wrote opens in 0.7.0. `tests/poa6` holds 24 files 0.7.0
  wrote. A file with nothing for a model is written as format 1, as
  before.
- libpoa's functions and the command line do not change; the 7-Zip
  plugin and `poa_vorbis_*` write format 6. The poa1 codec of zpaq-std
  does not change.

## 0.6.1 (23/12/2026)

- `poa a` takes about half the time for one file: a second thread checks
  the stream while it is written, when there is a thread to spare (fewer
  files than threads, or the last ones of a batch), with twice the memory
  for that file (up to about 190 MB). libpoa and the 7-Zip filter do the
  same when they are given two threads or more. A batch with more files
  than threads gains only what the next point gives.
- Opus takes about 20% less processor time to compress and to extract;
  Theora and Speex, about 8% less to compress.
- The same `.poa`, byte for byte, as 0.6.0 for every file; no new format.
  `-th 1` works as before: one thread, the check after.
- Times: [Benchmarks](Benchmarks#speed-and-memory).

## 0.6.0 (22/12/2026)

- Native **`.flac`** files, in `poa`, libpoa and the 7-Zip filter: the
  metadata, every frame and any bytes around them (ID3 tags, padding,
  cut or damaged files) come back byte for byte.
- A new model for FLAC audio, in `.flac` and in Ogg: 19 `.flac` files of
  music and voice, 16 and 24 bits (84.1 MB): 92.55%. It takes less than
  half the time of 0.5.0's to extract, and 68 MB of memory instead of 94.
- The covers of FLAC metadata (PICTURE blocks, and
  `METADATA_BLOCK_PICTURE` in the comments): a JPEG through PJA, a PNG
  through PPA, as in Vorbis and Opus.
- Fixed: a Vorbis or Opus file with two or more cover pictures was
  refused with an internal error (every release before this one).
- The `.poa` format 5, for files with FLAC; any other file is written as
  format 1, 2 or 3, byte for byte as before. 0.5.0 and earlier refuse
  format 5 cleanly. `tests/poa5` holds 4 files 0.6.0 wrote.
- poa1 (zpaq-std), libpoa's functions and the command line do not change.

## 0.5.0 (22/12/2026)

- FLAC in Ogg: a residual is coded less what adaptive filters predict from
  the residuals before it (and, in a stereo frame, from the other
  channel's). 18 Ogg FLAC files of libFLAC and ffmpeg, 126 MB: 89.55% ->
  82.68%.
- The `.poa` format 4, for files with FLAC frames; any other file is
  written as format 1, 2 or 3, byte for byte as before. 0.4.0 and earlier
  refuse format 4 cleanly. `tests/poa4` holds a file 0.5.0 wrote.
- Faster, with the same bytes: Vorbis compresses and extracts in about
  half the time of 0.4.0; Theora and Speex take 15 to 20%
  less.
- 7-Zip filter: an Ogg file with no end-of-stream page is no longer joined
  to the next one in a solid block (three such files and their copies:
  5.34 MB -> 2.73 MB).
- Fuzzed with AFL++ (`tools/fuzz`): a damaged `.poa` could decode past its
  end for a very long time or stop on an internal error; both are now
  refused at once. A Speex packet with a 16-bit field over 32767 stopped
  the compression with an error; it now goes as bytes.
- PNG covers no longer depend on PPA's test variables in the environment.
- poa1 (zpaq-std), libpoa's functions and the command line do not change.
- Known problem, in every release so far: a Vorbis or Opus file with two or
  more cover pictures is refused with an internal error (the file is not
  touched). Fixed in `main` for the next release.

## 0.4.0 (19/12/2026)

- A zpaq-std plugin: the codec **poa1** for `-sa`/`-sae`/`-sat`, Ogg files
  with Vorbis audio through POA's Vorbis model. Every block carries poa1's
  decoder in ZPAQL (33 KB), so zpaq-std without the plugin and zpaq 7.15
  extract the archive too. 45 Ogg files of the corpus, 9.6 MB: 82.7%.
  poa1 is frozen from this release ([[The zpaq-std plugin|The-zpaq-std-plugin]]).
- Each release now has `poa-<version>-zpaqstd-<platform>` (the plugin)
  and `poa-<version>-zpaqstd.tar.gz`, the sources zpaq-std vendors.
- The `.poa` format, libpoa and the command line do not change.

## 0.3.0 (19/12/2026)

- Theora video frames modelled to their symbols (block runs, modes,
  motion vectors, qi, DCT tokens, with the stream's own codebooks):
  13 corpus videos, 47.8 MB, 87.90% -> 77.00%.
- Speex packets modelled to their fields, every layer: 5 files, 6.3 MB,
  89.45% -> 77.62%.
- FLAC frames in Ogg modelled to their residuals, the CRCs worked out:
  18 Ogg FLAC files of libFLAC and ffmpeg, 126 MB, 92.83% -> 89.55%.
- The `.poa` format 3, for files with Theora, Speex or FLAC; any other
  file is written as format 1 or 2, byte for byte as before. Everything
  0.1.0 and 0.2.x wrote still extracts. `tests/poa3` holds 3 files 0.3.0
  wrote.
- libpoa: threads of one process that each code a stream no longer slow
  each other down (a global written by the Vorbis model; 16 threads cost
  three times the CPU of one, now the same; found by ytool). The filter's
  calls no longer wait 100 ms each (found by pea).
- 7-Zip with POA's plugin on a mixed folder: 77.62% -> 71.50%.

## 0.2.1 (19/12/2026)

- A file is written in the oldest format that holds it. 0.2.0 wrote
  format 2 for every file, so 0.1.0 (and libpoa 0.1.0) refused even a
  Vorbis `.poa` whose stream was format 1's. Now a file without SILK or
  hybrid Opus is format 1, byte for byte what 0.1.0 writes, and 0.1.0
  opens it; only Opus speech needs 0.2.x. What 0.2.0 wrote still opens.

## 0.2.0 (18/12/2026)

- Opus SILK and hybrid frames (speech) modelled to their symbols: the
  SILK layer as libopus 1.5.2 reads it (VAD and LBRR flags, stereo
  prediction, gains, LSFs, pitch, LTP, pulses through the shell coder,
  signs), the CELT layer of a hybrid frame from band 17; a redundant CELT
  frame as bytes. 20 speech files (WhatsApp, Discord, Telegram, the RFC
  6716 test vectors, libopus at 8 to 16 kb/s): 78.91%, against 81.80% for
  balrogg 1.7.4's default and 79.10% for its `-20`; 0.1.0 kept them as
  bytes (about 87%).
- The `.poa` format 2. Every `.poa` 0.1.0 wrote (format 1) still extracts
  byte for byte; 0.1.0 refuses format 2 cleanly (`POA_E_VERSION`).
  `tests/poa2` holds 15 files 0.2.0 wrote.
- `poa info` counts the SILK and hybrid frames
  (`opus_silk_frames_modelled`, `opus_silk_frames_as_bytes` in JSON).

## 0.1.0 (18/12/2026)

The first release.

- The command `poa` (`a`, `x`, `list`, `t`, `info`, `report`, `bench`,
  `selftest`), shaped as PJA's.
- The `.poa` format 1: the whole Ogg file in one arithmetic-coded stream,
  with its size and BLAKE3-128.
- Vorbis audio modelled to its symbols (81.55% on 45 test files, against
  83.31% for balrogg 1.7.4's default); its headers against a dictionary
  of libvorbis's setups.
- Opus CELT frames modelled to their symbols (89.97% on 11 files); SILK
  and hybrid as bytes.
- Cover art through PJA 0.9.15 (JPEG) and PPA 0.7.3 (PNG).
- FLAC, Speex, Theora and other streams: their packets through a byte
  model that predicts each from the earlier ones (13 Theora videos:
  87.90%), the Ogg pages rebuilt.
- libpoa and the 7-Zip plugin (`03 7F 50`), with `poa_vorbis_*` for Vorbis
  packets without Ogg (FMOD's FSB5).
