# hello-shared: runtime library lookup

## Build time vs. runtime
Linking and loading are separate steps:
- Build time: `-L. -lmessage` lets the linker find libmessage.so in the
  current directory and record `NEEDED libmessage.so` in hello.
  `-L` stores no path in the binary.
- Runtime: the dynamic loader looks for each NEEDED library in
  RPATH/RUNPATH, LD_LIBRARY_PATH, the ldconfig cache, and /lib and
  /usr/lib. The directory of hello is not searched by default.

## Choice: $ORIGIN runtime search path
hello is linked with:

    -Wl,-rpath,'$$ORIGIN'

(`$$` in the Makefile produces a literal `$`; the single quotes stop the
shell from expanding it.) At runtime the loader replaces $ORIGIN with the
directory that contains hello, so hello finds libmessage.so whenever
both files are in the same directory, wherever that directory is.

Why: the binary is self-contained. It needs no LD_LIBRARY_PATH from
the user, and no absolute host path is embedded.

## Verification
    $ aarch64-linux-gnu-readelf -d hello | grep -E 'NEEDED|RUNPATH'
     (NEEDED)   Shared library: [libmessage.so]
     (NEEDED)   Shared library: [libc.so.6]
     (RUNPATH)  Library runpath: [$ORIGIN]

## Alternative considered
`LD_LIBRARY_PATH=. ./hello` also works, but it depends on the
environment of whoever runs it. In a Yocto image neither is needed:
the library is installed to ${libdir}.