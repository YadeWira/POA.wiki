# Library and 7-Zip

libpoa is POA as a shared library with a C interface (`poa.h`), and the
same file is a 7-Zip and 7-Zip-zstd codec plugin. Each release has it for
the six platforms (`poa-VERSION-lib-*`). The reference is
[doc/LIBRARY.md](https://github.com/YadeWira/POA/blob/main/doc/LIBRARY.md).

## In 7-Zip

Put `poa.dll` (`poa.so` on Linux, `poa.dylib` on macOS; x64 for 64-bit
7-Zip, x86 for 32-bit) in the `Codecs` folder next to 7-Zip, then:

```sh
7z a -m0=POA -m1=LZMA2 music.7z music/      # 7-Zip-zstd: -m1=zstd
```

(in 7-Zip's window: **Parameters** `0=POA 1=LZMA2`). POA goes first in the
chain as a filter: in the solid block it finds each Ogg file (and, since
0.6.0, each `.flac` one), recompresses
it when it comes back byte for byte, and passes every other byte on, so
LZMA2 still sees them. Extracting needs the plugin too. The method ID is
`03 7F 50`, experimental until POA has its own (1.0.0).

## The C API

| function | what it does |
|---|---|
| `poa_compress` / `poa_decompress` | one Ogg file, or a `.flac` one (since 0.6.0), in memory -> a `.poa` (the command's format) and back |
| `poa_filter_encode` / `poa_filter_decode` | the filter over a stream of any bytes, by callbacks |
| `poa_vorbis_compress` / `poa_vorbis_decompress` | Vorbis packets without Ogg (FMOD's FSB5) -> a `.poa` and back (0.1.0) |
| `poa_free` | frees what the library returned |

Every function may be called from several threads at once; each thread
has its own model (about 60 MB while it codes Vorbis, 80 to 120 MB for a
stereo FLAC file of up to 10 MB, more with more channels). No exception leaves
the library.

```c
void *out; size_t n;
if (poa_compress(data, size, &out, &n, 1) == POA_OK) {
  /* out holds n bytes of .poa */
  poa_free(out);
}  /* POA_E_NOT_TAKEN: not Ogg or FLAC, or not smaller: keep the file as it is */
```

## Vorbis packets without Ogg

Games keep Vorbis in their own containers. FMOD's FSB5 banks hold each
sound's packets alone (a 16-bit length before each), with no pages and no
headers, and name its setup header by a CRC32. `poa_vorbis_compress`
takes one sound that way: its packets and their sizes, the channels and
rate, and the setup or just its CRC32, which POA looks up in its
dictionary of libvorbis's setups. The `.poa` is checked before it is
given, and `poa_vorbis_decompress` gives the packets back. Measured on
five banks of a game (452 sounds, 22.9 MB of Vorbis data): every sound
back, 88.4% of the data. Since 0.7.1 the library keeps its models
between calls (up to 16, about 21 MB each; 2 on 32 bits), so a short sound
no longer pays for making them: about 29 ms for one of 16 KB, half of what
0.7.0 took. Unloading the library gives them back; load it once.
