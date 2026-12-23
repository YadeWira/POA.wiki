# What POA handles

POA takes any file that holds Ogg pages: `.ogg`, `.oga`, `.opus`, `.spx`,
`.ogv`, and Ogg streams with bytes around them. Whatever the codec inside,
the Ogg container is rebuilt byte for byte from its packets: a page costs a
few bits (its segment count, flags, granule position, sequence number and
CRC, each against a prediction), and the lacing is never stored.

Since 0.6.0 it takes native `.flac` files too, with whatever is around
the stream (an ID3 tag before or after it, padding, damaged frames).

## Modelled (0.6.1)

| what | how | test samples |
|---|---|---|
| **Vorbis** audio packets, every channel layout and rate | read down to their symbols (floor and residue values, codebook entries) and coded with a context-mixing model | 74 to 90% of the file at normal quality; silence and test tones 7 to 37% |
| Vorbis header packets | the setup against a dictionary of the setups libvorbis writes, the comment header's vendor strings too | a setup of 4 to 8 KB costs a few bytes |
| **Opus CELT** frames (music, CELT-only modes) | read down to their symbols (energies, angles, pulses) with libopus 1.5.2's bit allocation, and coded with a context-mixing model; each frame is re-encoded and compared first | 92 to 98% of real music; a packet equal to an earlier one is a reference (tones 6 to 10%) |
| **Opus SILK and hybrid** frames (speech; since 0.2.0) | the SILK layer read down to its symbols (gains, LSFs, pitch, LTP, pulses, signs, the LBRR copies too), a hybrid frame's CELT layer from band 17; the same model; each frame re-encoded and compared first | 65 to 94% of the file; 20 speech files: 78.91% |
| **Theora** video frames (since 0.3.0) | read down to their symbols (coded block runs, macro block modes, motion vectors, block qi, DCT tokens) with the codebooks of the stream's setup header (as libtheora 1.2 reads them), and coded with a context-mixing model; each frame re-encoded and compared first | 13 corpus videos, 47.8 MB: 77.00% (0.2.x: 87.90%; 7-Zip `-mx=9`: 89.5%) |
| **Speex** packets (since 0.3.0) | read down to their fields (LSP, pitch, gains, codebook indices, in-band messages, the wideband layers) with the mode of the stream's header (as libspeex 1.2 reads them), and coded with a context-mixing model | 5 files, 6.3 MB: 77.62% (0.2.x: 89.45%) |
| **FLAC** frames, in Ogg (since 0.3.0) and in `.flac` files (since 0.6.0) | read down to their fields and residuals (RFC 9639), the CRCs worked out rather than stored; each residual less what adaptive filters predict from the ones before it (since 0.5.0), through a context-mixing model with a match model for repeated audio | 19 `.flac` files of music and voice, 84.1 MB: 92.55% (CD music 86 to 94%, 24 bits 97 to 99%); repeated or synthetic audio far lower |
| **Cover art** in comment headers (`METADATA_BLOCK_PICTURE`) of Vorbis and Opus, and in FLAC metadata (since 0.6.0) | taken out of its base64; a JPEG through [PJA](https://github.com/YadeWira/PJA) 0.9.15's codec, a PNG through [PPA](https://github.com/YadeWira/PPA) 0.7.3's | a file with a 17.6 KB JPEG cover: 60% |

## As bytes (0.6.1)

Their packets go through a byte model (contexts of the last 1 to 3 bytes,
and a match model over every byte coded so far in the file, so a packet
is predicted from the earlier ones), and the Ogg pages around them are
still rebuilt:

- A redundant CELT frame at the end of a SILK or hybrid frame (a mode
  switch).
- A Theora frame, Speex packet or FLAC frame that does not come back
  exact from its symbols (none in the test sets).
- Skeleton, Kate and other streams.

`poa info FILE` says what POA does with each file: how many Vorbis
packets, Opus CELT, SILK and hybrid frames, Theora frames, Speex packets
and FLAC frames it models, and how many packets go as bytes.

## Odd files

Pages with a wrong CRC, a stream cut short (its last packet never ends),
bytes between pages or after the end, several logical streams one after
another (chained files) or interleaved (Theora with Vorbis): all taken and
given back as they are. A file with no Ogg page that is not FLAC either
is refused.

## Every case is checked

A packet or frame is modelled only if it is rebuilt exactly
from what was read; otherwise it goes as bytes. And `poa a` decompresses
the whole `.poa` and compares it with the input before writing it, so a
case the model gets wrong can only cost size, never the file. The test
sets: the 29 samples in `tests/ogg` on every CI platform, and 58 Ogg
files of a sample corpus (Vorbis 1.0 to 1.3.7 and other encoders, Opus,
Speex, Theora).

## Without Ogg

libpoa's `poa_vorbis_compress` (since 0.1.0) takes Vorbis packets the way
game containers keep them, without pages or headers (FMOD's FSB5 banks):
see [[Library and 7-Zip|Library-and-7-Zip]].
