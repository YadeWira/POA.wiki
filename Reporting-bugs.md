# Reporting bugs

POA checks everything it writes, so a bug usually shows as a file stored
as it is that should have been recompressed, a `.poa` that does not
extract, or a run that ends with **"This is a bug in POA"** (exit status
3). Any of those is worth an issue.

## The short way

```sh
poa report song.ogg -o report.txt
```

That writes a plain-text report and prints a link. Open the link: it is a
[new issue](https://github.com/YadeWira/POA/issues/new?template=bug_report.yml)
with the report already pasted in. Add what you ran, what it printed and
what you expected, and submit. No file to blame? `poa report` alone gives
the part about POA and the machine.

## What a report contains

- **POA**: version, format version, the commit it was built from, the
  build date, the FreePascal version, the target.
- **The machine**: the system, the processor's name, how many processors
  and threads.
- **The command line**, with every path cut to the file's name.
- **The file**: its BLAKE3-128 hash, its size, and its structure as
  `poa info` gives it: pages, CRCs that do not match, gaps, each logical
  stream (codec, pages, packets, bytes), and what POA does with it.

## What it does not contain

No audio, no comment header text (titles, artists), no cover art, no
folder names. With `--with-file`, a copy of the file is put beside the
report as `poa-report-NAME`, to attach only if you choose to.

## Before reporting

- `poa t FILE.poa`: does it extract and verify?
- `poa selftest`: does the binary work on this machine?
- Speed: `poa bench FILE` and `--stats` say where the time goes.
