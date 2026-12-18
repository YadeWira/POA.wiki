# Releases

Every release is built and tested by CI on six platforms from the tag,
and published with `SHA256SUMS`
([releases](https://github.com/YadeWira/POA/releases)). What each one
writes and reads: [doc/STABILITY.md](https://github.com/YadeWira/POA/blob/main/doc/STABILITY.md).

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
