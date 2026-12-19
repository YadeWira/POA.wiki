# What POA handles

POA takes any file that holds Ogg pages: `.ogg`, `.oga`, `.opus`, `.spx`,
`.ogv`, and Ogg streams with bytes around them. Whatever the codec inside,
the Ogg container is rebuilt byte for byte from its packets: a page costs a
few bits (its segment count, flags, granule position, sequence number and
CRC, each against a prediction), and the lacing is never stored.

## Modelled (0.2.0)

| what | how | test samples |
|---|---|---|
| **Vorbis** audio packets, every channel layout and rate | read down to their symbols (floor and residue values, codebook entries) and coded with a context-mixing model | 74 to 90% of the file at normal quality; silence and test tones 7 to 37% |
| Vorbis header packets | the setup against a dictionary of the setups libvorbis writes, the comment header's vendor strings too | a setup of 4 to 8 KB costs a few bytes |
| **Opus CELT** frames (music, CELT-only modes) | read down to their symbols (energies, angles, pulses) with libopus 1.5.2's bit allocation, and coded with a context-mixing model; each frame is re-encoded and compared first | 92 to 98% of real music; a packet equal to an earlier one is a reference (tones 6 to 10%) |
| **Opus SILK and hybrid** frames (speech; since 0.2.0) | the SILK layer read down to its symbols (gains, LSFs, pitch, LTP, pulses, signs, the LBRR copies too), a hybrid frame's CELT layer from band 17; the same model; each frame re-encoded and compared first | 65 to 94% of the file; 20 speech files: 78.91% |
| **Cover art** in comment headers (`METADATA_BLOCK_PICTURE`), Vorbis and Opus | taken out of its base64; a JPEG through [PJA](https://github.com/YadeWira/PJA) 0.9.15's codec, a PNG through [PPA](https://github.com/YadeWira/PPA) 0.7.3's | a file with a 17.6 KB JPEG cover: 60% |

## As bytes (0.2.0)

Their packets go through a byte model (contexts of the last 1 to 3 bytes,
and a match model over every byte coded so far in the file, so a packet
is predicted from the earlier ones), and the Ogg pages around them are
still rebuilt:

- A redundant CELT frame at the end of a SILK or hybrid frame (a mode
  switch).
- FLAC in Ogg: about 100% (stored as it is when POA does not make it
  smaller).
- Speex: 89 to 95% (4 corpus files: 89.45%; 7-Zip `-mx=9`: 92.8%).
- Theora video: 13 corpus videos, 47.8 MB: 87.90% (7-Zip `-mx=9`:
  89.5%); its Vorbis audio is modelled.
- Skeleton, Kate and other streams.

`poa info FILE` says what POA does with each file: how many Vorbis
packets, Opus CELT frames and SILK and hybrid frames it models and how
many packets go as bytes.

## Odd files

Pages with a wrong CRC, a stream cut short (its last packet never ends),
bytes between pages or after the end, several logical streams one after
another (chained files) or interleaved (Theora with Vorbis): all taken and
given back as they are. A file with no Ogg page is refused.

## Every case is checked

A Vorbis packet or Opus frame is modelled only if it is rebuilt exactly
from what was read; otherwise it goes as bytes. And `poa a` decompresses
the whole `.poa` and compares it with the input before writing it, so a
case the model gets wrong can only cost size, never the file. The test
sets: the 27 samples in `tests/ogg` on every CI platform, and 58 Ogg
files of a sample corpus (Vorbis 1.0 to 1.3.7 and other encoders, Opus,
Speex, Theora).

## Without Ogg

libpoa's `poa_vorbis_compress` (since 0.1.0) takes Vorbis packets the way
game containers keep them, without pages or headers (FMOD's FSB5 banks):
see [[Library and 7-Zip|Library-and-7-Zip]].
