# Building

FreePascal 3.2.2 and a C compiler (gcc or clang, for the vendored PJA's
and PPA's C parts); no libraries. python3 only to regenerate tables.

```sh
./build.sh                       # build/poa (release) and build/tests/* (every check on)
sh pas/lib/build.sh build/lib    # libpoa: poa.so / poa.dll / poa.dylib, also the 7-Zip plugin
sh .github/test.sh               # what CI runs: every test below
```

`build.sh` builds the vendored PPA's and PJA's C first (`build/c`), then
`poa` at `-O3` with the models' range checks off (`POA_FAST`; every index
there is masked), and the tests at `-O1` with range and overflow checks on.

## Cross-compiling

```sh
FPC="fpc -Pi386" CC="gcc -m32" ./build.sh build32                    # 32-bit Linux
FPC="fpc -Twin64 -Px86_64" CC=x86_64-w64-mingw32-gcc sh pas/lib/build.sh build/w64
```

`scripts/fpc-i386.sh DIR` sets up a 32-bit FreePascal on a 64-bit Linux,
as CI's linux-x86 job does.

## The tests

| test | what it checks |
|---|---|
| `test_blake3` | BLAKE3 against the official vectors |
| `test_side` | the small models: random numbers, flags and bytes back |
| `test_ogg` | every page of every sample written back the same; packets reassembled |
| `test_vorbis` | every Vorbis audio packet read down to its symbols and written back bit for bit |
| `test_vbmodel` | the Vorbis model: every packet coded and decoded back |
| `test_opus` | every CELT frame read and re-encoded the same |
| `test_opmodel` | the Opus model: every frame coded and decoded back |
| `pas/tests/cli.sh` | 32 checks of the command: names, `-f`, an output that is its input, exit statuses, JSON |
| `poa selftest` | the samples inside the binary |
| `pas/tests/corpus.sh` | the round trip of every sample in `tests/ogg` |
| `tests/poa1` | the `.poa` files 0.1.0 wrote extract byte for byte |
| `pas/lib/test_lib.c` | libpoa from C: compress, decompress, threads, the filter with any read size, a newer version refused, 250+ damaged streams refused or decoded without a crash, `poa_vorbis_*` |
| 7-Zip | an archive with the plugin, every sample back (Linux x64) |

CI runs all of them on six platforms and compares the SHA-256 of every
sample's `.poa` across them ([[Platforms]]).
