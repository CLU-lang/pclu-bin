# PCLU binaries for Linux

PCLU is the portable CLU compiler from MIT. It translates CLU programs to C,
compiles them with gcc and links them with the CLU runtime library and the
Boehm-Demers-Weiser garbage collector. This repository provides ready-to-use
builds of PCLU 3.7 for Linux; the files are attached to the
[releases](../../releases).

| File | Machine | CLU `int` |
|---|---|---|
| `pclu-3.7-linux-x86_64.tar.gz` | 64-bit x86 | 64 bits |
| `pclu-3.7-linux-i386.tar.gz` | 32-bit x86 (also runs on x86-64) | 32 bits |

The i386 build has the integer range of the original CLU implementations
(-2147483648 to 2147483647). The x86-64 build is otherwise the same
compiler and library, with 64-bit integers. `real` is a 32-bit IEEE
floating-point number (about seven significant digits) in both.

## Requirements

- Linux on x86-64, with glibc 2.42 or later (for example Ubuntu 25.10 or
  later, Fedora 43 or later, or a current Arch Linux).
- gcc, which PCLU calls to compile the generated C code and to link.
- For the i386 build on an x86-64 system, gcc's 32-bit support:

  | Distribution | Packages |
  |---|---|
  | Ubuntu, Debian | `sudo apt install gcc gcc-multilib` |
  | Fedora (untested) | `sudo dnf install gcc glibc-devel.i686 libgcc.i686` |
  | Arch Linux (untested) | `sudo pacman -S gcc lib32-glibc lib32-gcc-libs` |
  | openSUSE (untested) | `sudo zypper install gcc gcc-32bit glibc-devel-32bit` |

No other library is needed: the runtime library and the garbage collector
are part of the package and are linked statically into every program.

## Installation

Download a tarball and `SHA256SUMS` from the release, check them and unpack
the tarball wherever you like:

    sha256sum -c --ignore-missing SHA256SUMS
    tar -xzf pclu-3.7-linux-x86_64.tar.gz -C ~/opt

Then point `CLUHOME` at the directory and put its `exe` directory on the
path, for example in `~/.profile`:

    export CLUHOME=~/opt/pclu-3.7-linux-x86_64
    export PATH=$CLUHOME/exe:$PATH

Without `CLUHOME`, `pclu` stops with "Can't find basic.types". The
directory may be read-only (for example under `/opt`); `pclu` then writes
its log file `clu.junk` into the current directory.

## Usage

A program is a set of modules; execution starts with the procedure
`start_up`. Save this as `hello.clu`:

    start_up = proc ()
        po: stream := stream$primary_output()
        stream$putl(po, "Hello, world!")
    end start_up

Compile it to `hello.o`, link it and run it:

    pclu -opt -compile hello
    plink -opt -o hello hello.o
    ./hello

`pclu` runs one session: its options are commands, executed in order, and
each command takes the file names that follow it. `pclu -help` lists them
all. The most important ones:

| Command | Effect |
|---|---|
| `-spec f ...` | enter the headings of the modules of `f.clu` or `f.spc` into the session; bodies are ignored |
| `-merge f ...` | read the type library `f.lib` |
| `-dump f` | write the type library of the session to `f.lib` |
| `-opt` | optimize the code of the commands that follow |
| `-compile f ...` | check `f.clu` and compile it, through C and gcc, to `f.o` |
| `-check f ...` | check `f.clu` without compiling it |

`pclu` exits with status 255 if a file has errors. `pclu` also writes a
cross-reference file `pclu.xref` into the current directory.

**Modules used before they are defined.** If a module calls a module that
comes later in the same file, enter the headings first:

    pclu -spec prog -opt -compile prog

**Library types.** Some types and procedures are in type libraries that a
program must read with `-merge`. Their code is already in the runtime
library, so linking needs nothing extra.

| Library | Contents (examples) |
|---|---|
| `$CLUHOME/lib/misc` | `bigint` and other types |
| `$CLUHOME/lib/useful` | `get_argv`, bit operations (`i_and`, `i_shift`, ...) |
| `$CLUHOME/lib/lowlev` | low-level routines such as `set_argv` and `_local_time` |

    pclu -merge $CLUHOME/lib/misc -merge $CLUHOME/lib/useful -spec prog -opt -compile prog

`pclu` also replaces `~CLU` in a file name with `$CLUHOME`; quote it
(`'~CLU/lib/misc'`) so that the shell leaves it alone.

**Programs of several files.** Compile all files in one session, with
`-spec` first so that they can use each other in any order, and link the
object files:

    pclu -spec util prog -opt -compile util prog
    plink -opt -o prog util.o prog.o

A unit can also be compiled once and used through its type library:

    pclu -spec util -dump util -opt -compile util
    pclu -merge util -spec prog -opt -compile prog
    plink -opt -o prog util.o prog.o

Nothing checks that an object file was compiled against the headings a
program was compiled against: after a change of a heading, dump the type
library again and compile every unit that uses it.

**Indenting source code.** `cludent prog.clu` re-indents a file in place,
without a backup copy.

## Version

`pclu` started without arguments prints the banner `CLU COMPILER 3.7`,
the historical version of the compiler. The file `VERSION` in each package
gives the build date, the versions of gcc, glibc and the garbage collector
used for the build, and the source commit.

## Licenses

PCLU is distributed under the following notice (file `COPYRIGHT`):

> Copyright 1995 Massachusetts Institute of Technology
>
> Permission to use, copy, modify, and distribute this program for any
> purpose and without fee is hereby granted, provided that this copyright and
> permission notice appear on all copies and supporting documentation, the
> name of M.I.T. not be used in advertising or publicity pertaining to
> distribution of the program without specific prior permission, and notice
> be given in supporting documentation that copying and distribution is by
> permission of M.I.T. M.I.T. makes no representations about the
> suitability of this software for any purpose. It is provided "as is"
> without express or implied warranty.

Copying and distribution of PCLU is by permission of M.I.T.

The packages contain the Boehm-Demers-Weiser garbage collector, version
7.2f (i386) and 8.2.12 (x86-64), under its own permissive license (files
`LICENSE-GC-7.2` and `LICENSE-GC-8.2.12` here, `LICENSE-GC` in each
package). The collector was modified for PCLU; the changes are part of the
PCLU source history.
