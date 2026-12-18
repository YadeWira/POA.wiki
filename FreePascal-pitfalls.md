# FreePascal pitfalls

The traps met while writing POA, each with how it showed up and the fix.
The family shares many of them (see PJA's and PPA's pages).

| trap | how it showed up | fix |
|---|---|---|
| `shr` is logical, C's `>>` on a negative number is arithmetic | CELT's bit allocation gave other numbers than libopus | `SarLongint` / `SarInt64` wherever C shifts a signed value |
| Identifiers are case-insensitive | `Ft` and `ft`, `N` and `n` from libopus's C clashed | renamed locals |
| A negative `LongInt` passed to a `LongWord` parameter | a range error under `$R+` (band -1 into a hash) | pass `Band + 1` |
| `out` parameters are not initialised | a range error in the verify step, from a record field read before it was set | `Default(T)` first |
| A dynamic array's range check in the hot loop | 12% of the Opus model's time in `fpc_dynarray_rangecheck` | the release build turns checks off in the model units only (`POA_FAST`), where every index is masked |
| A loop `for i := 0 to count - 1` with an unsigned `count` of 0 | runs 2^64 times | test `count > 0` first |
| The RTL opens standard output with the console's code page on Windows | names outside it printed as `?` | `poaconsole` (PJA's, from PAIA): `WriteConsoleW` to a console, UTF-8 elsewhere |
| A size read from a damaged stream used to allocate | 418 GB asked for before the stream was refused | every length checked against what the output can hold before allocating |
| `ln -s` in Git Bash copies instead of linking | a test of an output that is a link to its input failed on Windows | that check runs only where a link can be made |
