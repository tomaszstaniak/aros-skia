# GCC 13.4.0 against the ABIv11 GCC 10.5.0: ABI audit

The AROS diff for GCC 13.4.0 in deadwood2/AROS (`e33ca77d`) carries the
target configuration of mainline AROS. Built as is, the compiler does not
match ABIv11. This file lists every difference found between the two
compilers, where it comes from, what it affects, what was done, and how it
was tested.

Method: the patched GCC 10.5.0 and 13.4.0 source trees were compared file by
file for every AROS-owned file and every AROS hunk in upstream files; then
both installed compilers were compared empirically (all predefined macros,
all target option defaults, all driver specs, generated code for a
register-pressure function and a leaf function).

## Differences

| # | difference | origin | ABI impact | action | test |
|---|---|---|---|---|---|
| 1 | `wchar_t` is `char`, 8 bits (10.5: `int`, 32 bits) | AROS diff, `gcc/config/aros.h` | **breaks ABI**: every `wchar_t` buffer, string literal `L"..."` and struct containing `wchar_t` differs from the system and from 10.5 code | set `WCHAR_TYPE "int"`, `WCHAR_TYPE_SIZE 32` (patch 0003) | C matrix: sizes, struct layout, guarded `wchar_t` buffer across compilers |
| 2 | red zone used (10.5: `-mno-red-zone` default) | AROS diff, `gcc/config/i386/aros.h`, `aros64.h` | **breaks runtime assumptions**: AROS needs the stack pointer valid at all times; data below `rsp` can be overwritten | `TARGET_SUBTARGET_DEFAULT` with `MASK_NO_RED_ZONE` (patch 0003) | `-Q --help=target`; generated code of a leaf function now reserves stack like 10.5 |
| 3 | `r12` allocatable (10.5: fixed, library base register) | AROS diff, `gcc/config/i386/aros64.h` | **breaks ABI** for code that must keep `r12` intact for AROS library calls | `FIXED_REGISTERS` with `r12` fixed, as in 10.5 (patch 0003) | generated code: `r12` unused under register pressure (was used 6 times); library call from a hook called by utility.library on AROS |
| 4 | link specs name mainline libraries (`-lposixc -lstdcio -lstdc -loop`) | AROS diff, `aros.h` `LIB_SPEC` | link failure against the ABIv11 SDK | ABIv11 library list of 10.5, `-lpthread` inside the link group (patch 0003) | every link in the test suite and the Skia build |
| 5 | `STARTFILE_SPEC` without the `static-cxx-*` objects | AROS diff, `aros.h` | `-static-libstdc++` behaves differently from 10.5 | 10.5 value (patch 0003) | spec comparison |
| 6 | `CPP_SPEC` with mainline options (`noposixc`, `nostdc`) | AROS diff, `aros.h`, `aros.opt` | none for default builds (same include directories) | 10.5 value; 13.4 options kept in `aros.opt` so both spellings are accepted | spec comparison |
| 7 | libgcc unwinder register table empty on x86_64 | AROS diff, `libgcc/unwind-dw2.c` | every C++ `throw` aborts | drop the hunk (patch 0001) | `throw`/`catch` on AROS; exceptions across translation units |
| 8 | link group placed by `LINK_GCC_C_SEQUENCE_SPEC`, libstdc++ inside a circular group | AROS diff, `aros.h`, `g++spec.cc` | none (link order only) | kept | C++ links in the test suite |
| 9 | `__GCC_CONSTRUCTIVE_SIZE`, `__GCC_DESTRUCTIVE_SIZE` predefined | upstream GCC 12 | none (C++ `hardware_interference_size`) | none | macro comparison |
| 10 | `-mavx256-split-unaligned-load/store` default off | upstream tuning | none (code generation only) | none | option comparison |
| 11 | libstdc++ provides `std::wstring`; 10.5 does not. Neither exports `wcs*` into `std::` | upstream libstdc++ + AROS configuration (`_GLIBCXX_USE_WCHAR_T` unset in both) | none across the C boundary; C++ `wstring` has no 10.5 counterpart | none; noted | compile check with both compilers |

No difference was found in: sizes and alignment of `long`, pointers,
`long double` (16), `wint_t` (4), enums (4), `_Bool`, `max_align_t`;
`size_t`/`ptrdiff_t`/`intmax_t` types; IEEE behaviour flags; struct and
bit-field layout; argument passing and struct return (SysV x86-64, upstream
unchanged between 10 and 13 for these cases).

## Test results on AROS One (x86_64 ABIv11)

C interface, caller and callee in separate translation units, no LTO; 12
checks each (integer and floating-point arguments including stack-passed
ones, structs of 8, 16 and 24 bytes and four floats by value and returned,
callbacks both ways, variadic int/double/long/struct, guarded `wchar_t`
buffer, sizes and struct layout seen from both sides):

| caller | callee | result |
|---|---|---|
| GCC 10.5 | GCC 10.5 | 12/12 |
| GCC 10.5 | GCC 13.4 corrected | 12/12 |
| GCC 13.4 corrected | GCC 10.5 | 12/12 |
| GCC 13.4 corrected | GCC 13.4 corrected | 12/12 |
| GCC 10.5 | GCC 13.4 uncorrected | 3 failures (`wchar_t` count, values, layout) |
| GCC 13.4 uncorrected | GCC 10.5 | 4 failures, including the guard word after the caller's buffer overwritten |

System interplay, built with the corrected GCC 13.4 only (its own libstdc++
and libgcc, the SDK's unchanged C and AROS libraries), 17 checks: global and
cross-TU static constructors, destructor at exit, `wcscpy`/`wcslen`/
`wcsncpy`/`wcscat`/`wcscmp` with values above 8 bits and guard words,
`wcstombs`/`mbstowcs`, `CallHookPkt` calling a hook compiled by GCC 13.4 that
calls `AllocVec`/`FreeVec`, `AllocVec`, dos `Open`/`Write`/`Close`, `qsort`
calling back into GCC 13.4 code, an exception thrown in another translation
unit, `dynamic_cast`/`typeid` across translation units, large allocations,
`fstream`, four threads with a mutex, `thread_local`. Result: 17/17. The
same program built with GCC 10.5 (and its own runtime): 17/17.

Skia SDK rebuilt from scratch with the corrected compiler (dependencies
included): all six packages pass their host checks, and the eight examples
plus a `throw` test pass on AROS One from the unpacked packages. A linker
trace of an example shows only the corrected compiler's libgcc and
libstdc++.

Note on `wcstombs`/`mbstowcs`: the ABIv11 C library returns the right count
and characters but writes no terminating zero, with either compiler
(checked with the same program built by GCC 10.5 and by GCC 13.4).

## What is supported

- Compiler: x86_64-aros GCC 13.4.0 built by `build-gcc13.sh` with patches
  0001 and 0003 (0002 on macOS hosts).
- Runtime: that compiler's own libgcc and libstdc++, statically linked.
- SDK: the ABIv11 SDK (AROS One), unchanged.
- C code built with it and C code built with GCC 10.5 can be linked
  together (tested above).
- C++ libraries built with GCC 10.5 must not be linked into GCC 13.4
  programs, and vice versa: two libstdc++ versions are not supported.
- Exceptions across AROS shared libraries are not supported by AROS itself.

Passing these tests is evidence of compatibility for what they exercise; it
does not make this an official AROS toolchain.
