# How it works

1. **Split the Ogg file** into pages and gaps, and the pages into logical
   streams and their packets (`poaogg`).
2. **Read each packet down to what its codec coded.** A Vorbis audio
   packet becomes its symbols: the mode, the floor's values, the residue's
   partition classes and codebook entries (`poavorbis`). An Opus CELT
   frame becomes its energies, allocation decisions, angles and pulse
   vectors, read with libopus's range decoder and bit allocation
   (`poaopus`). Each is written back from those symbols and compared:
   only what comes back bit for bit is modelled.
3. **Rebuild what the symbols mean** (since 0.7.0), in integers: a Theora
   frame's picture, an Opus frame's spectrum, a FLAC frame's samples, the
   excitation of a Speex voice, the Vorbis packets most like this one.
   Then **model and code**: each symbol is a few binary decisions, each
   predicted by what was rebuilt and by context tables (the band, the
   position, the same place before, the neighbours), mixed by sets of
   learnt weights, refined by APMs, and coded with one arithmetic coder
   (`poavb6`, `poaop6`, `poath6`, `poafl6`, `poasx6`; the older models,
   for older `.poa` files, in `poavbmodel` and the others). The original
   coder's own probabilities are one of the inputs. Headers go against a
   dictionary of libvorbis's setups; cover art through PJA or PPA; the
   rest as bytes.
4. **The pages** are rebuilt from the packets: only their segment count,
   flags, granule position, sequence number and CRC state are coded, each
   against a prediction.
5. **Verify**: `poa a` decodes the whole stream and compares it with the
   input before writing.
6. **Wrap**: the `.poa` header holds the format version, the original's
   size and its BLAKE3-128, which `poa x` checks.

The model uses integers only, so every platform writes the same bytes.
The format is in `pas/poaformat.pas`'s header and
[doc/STABILITY.md](https://github.com/YadeWira/POA/blob/main/doc/STABILITY.md).
