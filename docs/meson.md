# Building MoarVM with Meson

This is an alternative to `Configure.pl` and the Makefile it generates
(see [issue #1795](https://github.com/MoarVM/MoarVM/issues/1795)). The two
live side by side. The Meson build has only been tried on x86-64 Linux, with
GCC and Clang; the branches for other systems are transcribed from
`build/setup.pm` and have never been run.

    meson setup builddir --prefix=/where/to/install
    meson compile -C builddir
    meson install -C builddir

You need Meson 1.3 or later, Ninja, a C compiler, and Perl for as long as
the JIT's table generators are Perl scripts (`-Djit=disabled` avoids that).

A tree that `Configure.pl` has been run in has to be cleaned first, because
the files that build leaves in `src/gen` and `src/jit` would be picked up
instead of the ones Meson generates. `meson setup` says so, and what to
remove.

## Options

`meson configure builddir` lists them all. The ones specific to MoarVM are
in `meson.options`; the rest of what `Configure.pl` took are Meson's own:

| Configure.pl                    | Meson                                        |
|---------------------------------|----------------------------------------------|
| `--prefix`, `--bindir`, ...     | the same, plus `-Dmastdir=`                  |
| `--optimize`, `--debug`         | `-Dbuildtype=`, `-Doptimization=`, `-Ddebug=`|
| `--static`                      | `-Ddefault_library=static`                   |
| `--asan`, `--ubsan`, `--tsan`   | `-Db_sanitize=address` and so on             |
| `--coverage`                    | `-Db_coverage=true`                          |
| `--no-jit`                      | `-Djit=disabled`                             |
| `--has-libffi`                  | `-Dnativecall=libffi`                        |
| `--no-mimalloc`                 | `-Dmimalloc=disabled`                        |
| `--relocatable`                 | `-Drelocatable=true`                         |
| `--has-libuv`, `--has-libtommath`, `--has-mimalloc` | see below                |
| `--cc`, `--ld`, `--ar`          | the `CC` environment variable, or a machine file |
| `--build`, `--host`             | `--cross-file`                               |

Not carried over: `--has-libatomic_ops` and `--no-c11-atomics` (C11 atomics
are required), `--has-sha`, `--has-dyncall`, and `--show-autovect`.

## Dependencies

The libraries that `Configure.pl` builds from the git submodules in
`3rdparty/` are Meson subprojects here. Each has a wrap file in
`subprojects/` that pins the same revision as the submodule, and a
`meson.build` for it in `subprojects/packagefiles/`, since none of them has
one upstream. Meson fetches them on the first `meson setup`.

libuv, libtommath and mimalloc are looked for on the system first, and the
subproject is the fallback. To always use the pinned copies, as
`Configure.pl` does unless told otherwise:

    meson setup builddir --wrap-mode=forcefallback
    meson setup builddir --force-fallback-for=libuv

and `--wrap-mode=nofallback` to never use them. libffi and zstd only ever
come from the system. dyncall, cmp, zmij, ffc.h, rapidhash and DynASM are
always the subprojects.

MoarVM's fork of libuv can start a child process on a pseudo-terminal. With
any other libuv, MoarVM does that itself (`MVM_DO_PTY_OURSELF`), as it does
after `Configure.pl --has-libuv`.

When a submodule in `3rdparty/` is updated, the `revision` in the matching
wrap file has to be updated with it, and the file lists in its
`packagefiles` `meson.build` checked.

## Generated files

| File                                  | From                                | How |
|---------------------------------------|-------------------------------------|-----|
| `src/gen/config.h`                    | `build/config.h.in`                 | `configure_file()`, from what `meson.build` detects |
| `src/gen/config.c`                    | `build/config.c.in`                 | `configure_file()`, see `src/gen/meson.build` |
| `src/jit/core_templates.h`            | `src/jit/core_templates.expr`       | `tools/expr-template-compiler.pl` |
| `src/jit/x64/tile_pattern.h`          | `src/jit/x64/tile_pattern.tile`     | `tools/tiler-table-generator.pl` |
| `src/jit/x64/emit.c`                  | `src/jit/x64/emit.dasc`             | DynASM, run by a minilua built for the build machine |

The op tables (`src/core/ops.h`, `src/core/ops.c`, `src/core/oplabels.h`,
`lib/MAST/Ops.nqp`) are checked in. `meson compile -C builddir update-ops`
regenerates them from `src/core/oplist` with whichever of `raku` or `rakupp`
is on the path; `tools/update_ops.raku` avoids the two constructs that
Raku++ could not run.

## The backend config

NQP and Rakudo ask MoarVM how it was built (`nqp::backendconfig()`) to find its headers and to compile
and link C against it. `Configure.pl` answers with every variable it has,
Makefile fragments included. `src/gen/meson.build` gives the ones that
describe the result: paths, compiler and linker commands and flags, the
naming of objects and libraries, and what was detected. It adds
`buildsystem`, set to `meson`.
