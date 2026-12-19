# The zpaq-std plugin

Since 0.4.0, POA has a plugin for
[zpaq-std](https://github.com/YadeWira/zpaq-std) with one codec, **poa1**,
for its codecs for specific formats (`-sa`, `-sae`, `-sat`).

## What it takes

Ogg files with **Vorbis** audio, whose other streams POA keeps as bytes
(Skeleton, Kate, unknown codecs). Each audio packet is read to its symbols
and coded with POA's Vorbis model; the pages are rebuilt from the packets.
Files with Opus, FLAC, Speex or Theora streams are not taken: zpaq-std
compresses them as `-m`/`-ma` say. POA's own format and libpoa (7-Zip) do
take them.

Cover art travels as bytes in poa1 (POA's own format recompresses it).

## Install

From a release, `poa-<version>-zpaqstd-<platform>`: put `codecs/poa.so`
(`poa.dll`, `poa32.dll` for a 32-bit zpaq-std, `poa.dylib`) in the
`codecs` folder next to zpaq-std.

```
zpaq-std a music.zpaq music/ -sae:poa:poa1
zpaq-std a test.zpaq music/ -sat:poa:poa1    # every block decoded twice and compared
zpaq-std x music.zpaq                        # with or without the plugin
```

## Without the plugin

Every block carries poa1's decoder in ZPAQL (33 KB), so zpaq-std without
the plugin, and zpaq 7.15, extract the archive. It is slow: about 65 KB/s
(zpaq 7.15, 56 MB in 851 s). zpaq-std puts several small files poa1 takes
into one block (up to 4 MB), so the decoder travels once.

## Numbers

zpaq-std 2.23.0 `-sat`, 19/12/2026:

| set | original | poa1 |
|---|---|---|
| POA's 21 Vorbis test files | 968 KB | 85.3% |
| 45 Ogg files of the corpus | 9.6 MB | 82.7% |
| one 21-minute file (libvorbis q10) | 56.4 MB | 76.8% |

poa1 compresses at about 200 KB/s.

## Frozen

poa1's stream, the files it takes and its decoder do not change: every
zpaq archive carries the decoder that reads it. A better model is a new
codec name, and poa1 stays in the plugin.

Details: [doc/ZPAQSTD.md](https://github.com/YadeWira/POA/blob/main/doc/ZPAQSTD.md).
