# FAQ

**Is it really lossless?**
Yes, to the byte, not just the audio. `poa x` gives back the very file you
compressed: pages, CRCs, comments and all. `poa a` checks it before
writing, and `poa x` checks the size and a BLAKE3 hash before writing.

**Can I open a `.poa` made on another computer?**
Yes. The streams are the same bytes on Linux, macOS and Windows, 32 or 64
bits, with any number of threads; CI compares them on all six platforms
([[Platforms]]).

**What if a file is not one POA understands?**
A file with Ogg pages always goes through: what POA cannot model goes as
bytes, and a file it does not make smaller is stored as it is (30 bytes
larger). A file with no Ogg page is refused (exit 1). `poa info FILE` says
what POA does with it ([[What POA handles|What-POA-handles]]).

**What happens with a damaged `.poa`?**
`poa x` refuses it and writes nothing; with `--keep-corrupt` the output
that does not verify stays as `NAME.corrupt`. POA does not repair a
`.poa`: keep backups.

**Threads?**
`-th N` works on N files at once (8 at most by default). One file is coded
on one thread; since 0.6.1 `poa a` checks it on a second one meanwhile, if
there is one to spare. The `.poa` is the same whatever the threads.

**Why is it slower than the encoder?**
Its context models cost as much to decode as to code: about 330 KB/s of
Vorbis to extract on one thread, and half that to compress (which also
extracts, to verify; since 0.6.1 on a second thread, which takes about
half the time). For many files, use the threads.

**Is it the successor of an older tool?**
No: POA is new, with its own format. It does not read balrogg's files nor
any other tool's.

**Encryption?**
No. Encrypt the `.poa` with a tool made for that.

**macOS won't open it?**
The binaries are not signed: `xattr -d com.apple.quarantine poa`
([[Installing]]).

**How do I report a bug?**
`poa report FILE -o report.txt`, then open the link it prints
([[Reporting bugs|Reporting-bugs]]).
