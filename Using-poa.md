# Using poa

```
poa a [options] FILE...     compress:  song.ogg -> song.ogg.poa, talk.opus -> talk.opus.poa
poa x [options] FILE...     extract:   song.ogg.poa -> song.ogg
poa list FILE...            what each .poa holds: original size, stored size, hash
poa t FILE...               test each .poa: extract and verify in memory, write nothing
poa info FILE...            the structure of each file, and what POA does with it
poa report [FILE]           a bug report (no audio, no comment text) and a link to open an issue
poa bench FILE...           how fast this machine runs a, a --no-verify and x on them
poa selftest                the samples inside the binary
poa --version, poa -V       the build and the system
```

The command is shaped as PJA's: the same commands, switches, writes and
exit statuses, so a script for one works for the other. The reference is
[doc/CLI.md](https://github.com/YadeWira/POA/blob/main/doc/CLI.md).

## Examples

```sh
poa a song.ogg                      # song.ogg.poa next to it
poa a *.ogg *.opus --output-dir=packed
poa x packed/*.poa -o restored/     # back, into another folder
poa list packed/*.poa               # sizes and hashes, without extracting
poa t packed/*.poa                  # check them without writing anything
poa a -th 2 music/*.ogg             # at most two files at once
poa info talk.opus                  # what is inside, and what POA does with it
poa a --json *.ogg > out.jsonl      # one JSON object a file, then a summary
```

**Names.** A `.poa` does not store the original's extension: `a` appends
`.poa` to the whole name and `x` removes it. A name that does not end in
`.poa` gets `.out` when extracted.

On Windows `poa` expands `*` and `?` itself (`cmd` leaves that to each
program), and reads and prints names in Unicode: a name such as
`señal 動画.ogg` works on any console.

## Switches

| switch | what it does |
|---|---|
| `-o PATH` | output name with one input; a directory if it exists or ends in `/` |
| `--output-dir=DIR` | output directory |
| `-f`, `--force` | replace an existing output (only with something that verified); never the input itself |
| `-th N`, `--threads=N` | files worked on at once, the largest first; by default the processors, up to 8. A file is coded on one thread; since 0.6.1 `a` checks it on a second one meanwhile, if there is one to spare. The `.poa` is the same bytes whatever the threads |
| `--no-verify` | `a`: skip decompressing the stream before writing (about twice as fast; the `.poa` is the same bytes) |
| `--max-output=SIZE` | `x`, `t`: refuse an original declared above SIZE (`256M` by default; `0` = no limit) |
| `--keep-corrupt` | `x`: keep an output that does not verify as `NAME.corrupt` |
| `-n`, `--dry-run` | do everything but write |
| `--no-sync` | do not wait for each output to reach the disk before it takes its name |
| `--clean-temps` | `a`, `x`: delete the temporaries an interrupted run left (only POA's, older than an hour, whose process is gone) |
| `-q`, `--quiet` | only errors |
| `--stats` | `a`, `x`, `t`: where each file's time went |
| `--json` | `a`, `x`, `t`, `info`, `list`: one JSON object a line for each file, then a summary |
| `--cpu=plain` | accepted for the family's scripts: POA has one code path |
| `--` | everything after it is a file, even if it starts with a dash |

## What to expect

- Nothing is overwritten without `-f`, and an output is never the input
  itself (nor, on Unix, a link to it).
- A file POA does not make smaller is stored as it is: 30 bytes larger
  than the original.
- A file that is not Ogg (no Ogg page in it) is refused with exit 1.

## Exit statuses

| status | when |
|---|---|
| 0 | every file went through (`info`: a file POA refuses is an answer too) |
| 1 | a file failed: not Ogg or not a `.poa`, damaged, unreadable or unwritable |
| 2 | usage error |
| 3 | a bug in POA: the run ends with "This is a bug in POA. Please run: poa report FILE ..." |
| 130, 143, 129, 141 | ended by SIGINT, SIGTERM, SIGHUP or SIGPIPE, after deleting its temporaries |
