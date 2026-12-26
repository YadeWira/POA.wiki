# Installing

Every [release](https://github.com/YadeWira/POA/releases/latest) carries
the `poa` command for six platforms, each built and tested by CI on that
platform:

| platform | archive | notes |
|---|---|---|
| Linux x86-64 | `poa-VERSION-linux-x86_64.tar.gz` | glibc 2.34 or later (Debian 12, Ubuntu 22.04, RHEL 9 and newer) |
| Linux x86 (32-bit) | `poa-VERSION-linux-x86.tar.gz` | glibc 2.34 or later; a processor with SSE2 |
| Linux arm64 | `poa-VERSION-linux-arm64.tar.gz` | glibc 2.34 or later |
| macOS arm64 (Apple silicon) | `poa-VERSION-macos-arm64.tar.gz` | tested in CI only, not on a real Mac; not signed, see below |
| Windows x64 | `poa-VERSION-windows-x64.zip` | checked on Windows 7 SP1 and Windows 10 |
| Windows x86 (32-bit) | `poa-VERSION-windows-x86.zip` | checked on Windows XP SP3, 7 SP1 and 10; a processor with SSE2 |

Each archive holds `poa` (`poa.exe` on Windows), the README, the license,
the command's manual (`CLI.md`), and the licenses and notices of the code
inside it: libopus's (`LICENSE-libopus`: the Opus range coder and CELT
tables), PJA's and PPA's (JPEG and PNG cover art), and the libdeflate and
zopfli that PPA carries. Unpack it and put `poa` somewhere on your `PATH`;
there is nothing else to install. `poa selftest` then checks the binary on
this processor: three samples inside it (Vorbis and Opus), compressed to
the expected bytes and extracted.

The same release has, for each platform, libpoa with the 7-Zip codec
(`poa-VERSION-lib-*`: `poa.dll`, `poa.so` or `poa.dylib`, `poa.h`,
`LIBRARY.md`), see [[Library and 7-Zip|Library-and-7-Zip]]. The
zpaq-std codec is in `poa-VERSION-zpaqstd-*`
([[The zpaq-std plugin|The-zpaq-std-plugin]]).

## Checking the download

`SHA256SUMS`, in the same release, has the checksum of every file:

```sh
sha256sum -c --ignore-missing SHA256SUMS      # Linux
shasum -a 256 -c --ignore-missing SHA256SUMS  # macOS
```

On Windows, `Get-FileHash poa-VERSION-windows-x64.zip` in PowerShell (or
`certutil -hashfile FILE SHA256` in `cmd`) and compare by eye.

## macOS

The binaries are not signed, so Gatekeeper stops the first run. After
unpacking:

```sh
xattr -d com.apple.quarantine poa
```

(the same for `poa.dylib` from the library archive).

## Other platforms

To build from source, see [[Building]]. The streams are the same bytes on
every platform: a `.poa` made on one opens on any other.
