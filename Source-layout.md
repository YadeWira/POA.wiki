# Source layout

| file or folder | what it does |
|---|---|
| `pas/poa.pas` | the command: arguments, jobs, threads, the committer that writes outputs |
| `pas/poaformat.pas` | the `.poa` format: the whole Ogg file in one arithmetic-coded stream (streams, packets, pages) |
| `pas/poaogg.pas` | the Ogg container (RFC 3533): pages, CRC, logical streams, packets |
| `pas/poavorbis.pas` | Vorbis I: headers, codebooks, and audio packets walked down to their symbols and written back |
| `pas/poavbmodel.pas` | the Vorbis model: contexts, three mixers and a second layer, APMs |
| `pas/poaopus.pas` | Opus: packet framing, the range coder and the CELT layer read down to its symbols (after libopus 1.5.2) |
| `pas/poaceltab.inc` | CELT's tables (made by `tools/gen_celttab.py`) |
| `pas/poaopmodel.pas` | the Opus CELT model |
| `pas/poavb6*`, `poaop6*`, `poath6*`, `poafl6*`, `poasx6*` | format 6's models of Vorbis, Opus, Theora, FLAC and Speex: a small Pascal unit each, and the model in C headers that `pas/poacore.c` includes |
| `pas/poacm.pas` | the arithmetic coder, context tables, mixers, APMs, stretch and squash |
| `pas/poaside.pas` | small models for numbers, flags and bytes |
| `pas/poadict.inc` | the Vorbis header dictionary: libvorbis's setups and vendor strings (made by `scripts/mkdict.py`) |
| `pas/poacover.pas` | cover art in comment headers: base64, `METADATA_BLOCK_PICTURE`, JPEG through PJA, PNG through PPA |
| `pas/poavpk.pas` | Vorbis packets without Ogg (FSB5) put in an Ogg stream and taken back |
| `pas/poapipe.pas` | the coded bytes from the encoder to the decoder that checks them on another thread |
| `pas/poabits.pas` | bit reading and writing as Vorbis packs them |
| `pas/poainfo*.pas` | `poa info` and `poa report`: the structure of Ogg files and `.poa` files |
| `pas/poafs.pas`, `poapack.pas`, `poastage.pas`, `poathread.pas`, `poalimits.pas`, `poacpu.pas`, `poasysinfo.pas`, `poabench.pas`, `poaselftest.pas`, `poareport.pas`, `poaconsole.pas`, `poaheap.pas`, `poablake3.pas` | the family's command machinery, from PJA (through PMPA): durable writes, threads, limits, BLAKE3, the Windows console, the library's heap |
| `pas/lib/` | libpoa: `poalib.pas`, the filter (`poafilter.c`), the 7-Zip side (`poa7z.c`), `poa.h`, the C test |
| `pas/tests/` | the unit tests and the command's checks |
| `tests/ogg/` | 43 samples, every codec |
| `tests/poa1/` to `tests/poa6/` | `.poa` files of each format, written by the release that brought it, read by every later one |
| `vendor/pja`, `vendor/ppa` | PJA 0.9.15 and PPA 0.7.3, untouched, for cover art |
| `doc/` | `CLI.md`, `LIBRARY.md`, `STABILITY.md`, libopus's license |
| `tools/`, `scripts/` | table generators, the selftest's samples, the 32-bit FreePascal, the VM kit |
