# Safety and robustness

POA's first rule: the original comes back byte for byte, or nothing is
written.

## What is checked

- **Before writing a `.poa`**, `poa a` decodes it in memory and compares
  the result with the input, byte for byte (`--no-verify` skips this; the
  bytes are the same). Since 0.6.1 this can run beside the encoder, on a
  second thread; if that check fails or cannot be made, the whole one is
  done after, before anything is written.
- **Before writing an original**, `poa x` checks its size and its
  BLAKE3-128, both stored in the `.poa` header.
- **Inside the codec**, a Vorbis packet or an Opus frame is modelled only
  if it is rebuilt exactly from the symbols read; otherwise it goes as
  bytes.
- **Outputs** are written to a temporary in the output's folder, flushed
  to the disk, then renamed: a run killed or a power cut leaves no partial
  file under the output's name. `--clean-temps` removes what an
  interrupted run left.
- An output is never the input itself, nor (on Unix) a link to it, even
  with `-f`.

## Damaged and hostile files

- Every size and count read from a `.poa` is checked against what the
  output can hold before anything is allocated; `--max-output` (256 MB by
  default) bounds what `x` will write.
- CI damages streams on every platform: libpoa's test takes some 700
  through the decoder (a byte flipped in each sample's `.poa`, about 280
  filter streams with a byte flipped or cut short, 400 damaged
  `poa_vorbis` streams), each one refused or decoded without a crash; the
  release's tag is not made unless that passes. Of the 400 `poa_vorbis`
  streams, 394 are refused and the other 6 (a byte the decoder never
  reads) give back the very same packets.
- Before 0.5.0, the decoder, the compressor and the packet interface were
  fuzzed with AFL++ (`tools/fuzz`, index checks on). What it found is
  fixed, and the 394 cases it saved are refused or decoded without a
  crash.
- On 18/12/2026, 1,200 single-bit flips over the `.poa` of 3 Vorbis
  files: every one refused, none gave a wrong file. balrogg 1.7.4 on the
  same files and flips: every one refused too.
- A `.poa` of a newer format is refused with a message saying which
  format it is: "a .poa of format 5, which this version does not read
  (it reads 1 to 4)".

## Against balrogg 1.7.4

| | POA 0.1.0 | balrogg 1.7.4 |
|---|---|---|
| bit flips: a wrong file without an error | 0 of 1,200 | 0 of 1,200 |
| check of the original stored | BLAKE3-128 and the size | CRC-32C and the size |
| decode-and-compare before writing, by default | yes | not that its documentation says |
| promise that files keep opening | yes ([STABILITY](https://github.com/YadeWira/POA/blob/main/doc/STABILITY.md)) | no |

## What POA does not do

It does not repair a damaged `.poa` (keep backups or use an archiver with
recovery records), and the hash is not a signature: it catches accidents,
not someone who changes both the file and its hash.
