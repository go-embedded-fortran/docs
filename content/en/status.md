---
title: "Status"
weight: 10
description: "The milestones M0 to M6 as the fortran README states them, what the evaluator runs, and what it still refuses."
---

<!-- From the README of go-embedded-fortran/fortran at v0.17.0, sections "Status" and "Not yet". Change the README first, then here. -->

## Milestones

| milestone | contents | state |
|---|---|---|
| M0 oracle harness | `internal/oracle`, `cmd/foracle`, pinned gfortran 15.2.0, golden file, corpus runner, reference column of the gate | **done** |
| M1 front end, part 1 | lexer (free and fixed form, continuation, `include`), parser for the gate's kernels; **the §4.2 gate**, report published | in progress (syntax done) |
| M2 front end, part 2 | semantics to a typed tree, the v1 subset, cell splitter and session module | in progress: package `sema` (scopes, symbols, implicit typing, kinds, constants, expression typing, `use`, derived types), the cell splitter, session module and go-notebook-facing analysis, generic resolution, argument association, explicit-interface requirements and `intent` at calls, shape conformance, and `eval` consumes the typed tree; the playground side of the gate and the remaining semantics are open |
| M3 back end | as the gate decides: A = closure compiler over the typed tree, B = lowering to go-embedded-c's IR | planned |
| M4 runtime | I/O (ported from flang-rt), intrinsics on go-ndarray and go-fft | in progress: package `rt` (formatted and list-directed input and output, units, internal files), and `eval`'s print and write run on it; the elemental intrinsics and the rest of the runtime are open |
| M5 notebook bridge | values table, `file:line` errors, cells on desktop and playground | in progress: `eval.Session` runs cells one after the other (v0.17.0); go-notebook's `fcells` package links it; variables do not cross to other languages yet |
| M6 conformance | FCVS, gfortran.dg run tests, reference LAPACK built by our front end; performance table | planned |

## The evaluator, part by part

There is no complete evaluator yet: package `eval` grows from the gate's
prototype into the v1 language in parts (M3-A, bib section 10 row M3).

| part | release | adds |
|---|---|---|
| 1 | v0.11.0 | the kinds (integer(1\|2\|4\|8), logical, real(4), real(8)), relational and logical operators, `if` constructs, `do while`, `exit` and `cycle`, `select case` on integers and logicals, `stop` and `error stop`, output of constants of every intrinsic type, implied-do output lists, `write` to `error_unit` |
| 2 | v0.12.0 | internal subroutines and functions, external ones of the same file, scalar dummy arguments, `result(r)`, `recursive` (bounded by `MaxCallDepth`, 2^15), `return`, the bit functions |
| 3 | v0.13.0 | modules of the file (variables, named constants, module procedures, `use`, `only`, renames, `private`/`public`, generic interfaces) and character scalars |
| 4 | v0.14.0 | arrays of the general kind (integer, logical, real(4\|8), rank 1 to 7, any lower bounds, column-major, bounds-checked), allocatable arrays, sections with strides, array constructors, whole-array and elemental expressions, `where` (no `elsewhere`), assumed-shape dummies, and the intrinsics size, shape, lbound, ubound, sum, product, maxval, minval, maxloc, minloc, any, all, count, reshape, transpose, matmul, dot_product, pack, spread, cshift and eoshift |
| 5 | v0.15.0 | substrings, character variables whose length is an expression of the dummy arguments, `character(len=:), allocatable`, merge, scan, verify, and internal files (WRITE to and READ from a character variable, with `iostat=`) |
| 6 | v0.16.0 | derived types: scalar objects and rank-1 fixed-size arrays of them, scalar integer, real, logical and character components, array components (fixed shape or allocatable), components of derived type, default initialisation, structure constructors, component references, deep-copy intrinsic assignment, type-bound procedures, `move_alloc`; with it `eval` runs all 14 golden programs |

## Running cells (M5, v0.17.0)

`eval.Session` is `sema.Session` plus the evaluator: `Run(ctx, src, out,
stderr)` analyses, compiles and runs one cell. What a cell defines stays for
the cells after it: its variables keep their values (they are variables of the
session module `__cell<N>`, whose frame lives as long as the session), its
modules, types, subroutines and functions are in scope, and a redefinition
shadows. A `program` unit in a cell runs after the cell's loose statements.

- Output is per cell: standard output to `out`, standard error and the text of
  `STOP` to `stderr`; `STOP` and `ERROR STOP` end the cell, not the session.
- A cell the analyser or the compiler refuses is an `*Error` with a
  `cellN.f90:line:col` position and leaves the session as it was. A cell that
  fails while it runs keeps what it had done.
- Untrusted input: every DO iteration and procedure call is one step against
  `SessionOptions.MaxSteps` (default 2^32) and the context is looked at every
  2^16 steps, so an infinite loop or an exponential recursion ends with `step
  limit reached` or the context's error; the count, not a timer, is what holds
  in WebAssembly. `MaxArrayElems`, `MaxStringLen` and `MaxCallDepth` apply per
  run.
- `Session.Get(name)` reads a scalar variable of the session as a Go value.
  Arrays and derived types are not read yet; nothing crosses to other
  languages yet (go-notebook's Fortran cells are `Isolated`, as R's).
- Host and module association of arrays and of the DO variable now works. An
  array declared with an initialisation, which used to be dropped silently, is
  refused until it is implemented.
- `CellInfo.Uses` includes the derived types a cell's declarations name and the
  modules its `use` statements name, not only the names in expressions.

Resource bounds are refusals: an array of more than `MaxArrayElems` (2^28)
elements, a character result of more than `MaxStringLen` (2^26) characters and an
output list of more than `MaxArrayElems` values are refused at run time before
anything is allocated.

## Complex numbers (v0.38.0 and v0.39.0)

<!-- From the README of go-embedded-fortran/fortran at v0.39.0, paragraphs "Complex scalars" (2026-11-22) and "Complex arrays" (2026-11-23). The rest of this page is from the README at v0.17.0. -->

The `foracle` run-rate compares `eval` with gfortran 15.2.0 on the 3151
`dg-do run` files of `gfortran.dg`, and puts each in one class:

| class | v0.38.0 | v0.39.0 |
|---|---|---|
| identical | 271 | 277 |
| both-failed | 23 | 23 |
| differs | 4 | 4 |
| refused-by-us | 2100 | 2094 |
| gfortran-failed | 433 | 433 |
| skipped | 320 | 320 |

**Complex scalars (v0.38.0).** `complex(4)` and `complex(8)` scalars are
variables, dummy arguments, function results, host- and module-associated
variables and named constants. The arithmetic is gfortran's at `-O0`: the
general product and Smith's division, each operation rounded to its kind.
`cmplx`, `dcmplx`, `real`, `dble`, `aimag`, `int`, `conjg`, `==`, `/=`,
list-directed and formatted output, internal `READ` and `Session.Get` are
supported. `abs` is within 1 ulp of the exact value (checked against
`math/big`); `exp` and `log` are held to 2 ulp.

**Complex arrays (v0.39.0).** `complex(4)` and `complex(8)` arrays of rank 1 to
7 are variables of constant bounds, named constants, module and host-associated
variables, dummy arguments (explicit, assumed or assumed-size shape) and
function results. Sections, constructors, every elemental operator, `real`,
`aimag`, `conjg`, `abs`, `cmplx`, `dble`, `size`, `shape`, `lbound`, `ubound`,
`reshape`, `transpose`, `dot_product` and output work. The output of the test
programs matches gfortran 15.2.0 byte for byte, except that a folded
`dot_product` of two zero-sized complex vectors prints a complex zero, as F2018
16.9.71 says, where gfortran prints the integer `0`.

Still refused: `matmul`, `sum` and the other reductions of complex arrays,
allocatable, pointer and optional complex arrays, complex components and
`complex(16)`.

## Array components of derived type (v0.40.0)

<!-- From the README of go-embedded-fortran/fortran at v0.40.0, paragraph "Array components of derived type". -->

On the 3151 `dg-do run` files of `gfortran.dg`, `identical` goes from 277 to 284
and `refused-by-us` from 2094 to 2087: seven files move from refused to
identical, and none that was identical changes class.

Rank-1 array components of derived type, fixed-size or allocatable, run:
elements, whole-array assignment with reallocation, `allocate`, `deallocate`
and `allocated`, `size`, `lbound`, `ubound` and `shape`, deep copy, structure
constructors, `intent(out)` and output. So do array constructors of derived
type.

Still refused: components of rank 2 or more, sections of arrays of derived type
and implied-do constructors of derived type.

## Allocatable variables of derived type (v0.41.0)

<!-- From the body of go-embedded-fortran/fortran PR #63 (v0.41.0). -->

On the 3151 `dg-do run` files of `gfortran.dg` (`--jobs 4 --timeout 60s`),
`identical` goes from 284 to 294 and `refused-by-us` from 2087 to 2076; `differs`
goes from 4 to 5. The other classes do not move: both-failed 23, gfortran-failed
433, skipped 320.

Allocatable variables of derived type, scalar and rank 1, run: `allocate`,
`deallocate` and `allocated`, intrinsic assignment with reallocation,
`move_alloc`, `allocate` with `source=` and `mold=`, and a function with an
allocatable scalar result of derived type. A structure constructor keeps an
unallocated allocatable component unallocated (F2018 7.5.10 paragraph 7).

Still refused: rank 2 or more, allocatable array results, allocatable dummy
arguments, dynamic types, and `stat=` and `errmsg=`.

## Dummy arrays of derived type, and declared bounds (v0.42.0)

<!-- From the body of go-embedded-fortran/fortran PR #64 (v0.42.0). -->

On the 3151 `dg-do run` files of `gfortran.dg` (`--jobs 4 --timeout 60s`),
`identical` goes from 294 to 295 and `refused-by-us` from 2076 to 2075. The other
classes do not move: both-failed 23, differs 5, gfortran-failed 433, skipped 320.

Rank-1 dummy arguments of derived type run (`TYPE(t)`, and `CLASS(t)` taken as
its declared type): assumed-shape, explicit-shape (sequence association) and
assumed-size, with declared lower bounds and `intent(out)`. The dummy is
associated with the actual's objects (F2018 15.5.2.4); given `(x)`, it gets
copies.

Two earlier defects gave wrong values without a message, and are fixed:

1. The declared lower bounds of dummy arrays of intrinsic type: a lower bound
   that is not constant, and `(lo:)` or `(lo:*)`, were taken as 1.
2. `LBOUND` and `UBOUND` of a dimension of zero extent returned the declared
   bounds instead of 1 and 0 (F2018 16.9.109 and 16.9.196).

Still refused: arrays of derived type of rank 2 or more (the next part).

## Local arrays of derived type of rank 2 to 7 (v0.43.0)

<!-- From the bodies of go-embedded-fortran/fortran PRs #66 and #67 (v0.43.0). -->

On the 3151 `dg-do run` files of `gfortran.dg` (`--jobs 4 --timeout 60s`),
`identical` goes from 295 to 296 and `refused-by-us` from 2075 to 2074:
`bound_5.f90` moves from refused to identical, and none that was identical
changes class. The other classes do not move: both-failed 23, differs 5,
gfortran-failed 433, skipped 320.

Local, non-allocatable arrays of derived type of rank 2 to 7 with constant
bounds run: element access with a bounds check per dimension, `a(i, j)%c`,
whole-array assignment between arrays of the same type and shape, whole-array
`print`, `size`, `lbound`, `ubound`, `shape`, and `a%c` for a scalar integer,
real or logical component. The element count is checked for overflow when the
array is declared.

Still refused for these arrays: dummy and allocatable arrays, initialisers,
non-constant bounds, sections, derived or array components through `a%c`, the
other array intrinsics, and assignment from a scalar or a value of another type.

`foracle run-rate-diff OLD.tsv NEW.tsv` compares two `run-rate --out` files by
path: one block per class transition, then the files on one side only, then
`left identical: K` or `none left identical`. It exits 0 when no file left
`identical`, 1 when some did (a file absent from the new report included) and 2
on a usage, read or parse error.

Open defect, older than this release: a generic `interface assignment(=)` is
ignored and intrinsic assignment runs instead
([#69](https://github.com/go-embedded-fortran/fortran/issues/69)).

## Still refused by the evaluator

Type extension, `select type` and dynamic dispatch, pointer components,
derived-type named constants, allocatable derived-type variables of rank 2 or more, allocatable
derived-type dummies and results that are arrays (scalars and rank 1 run since v0.41.0), arrays of
derived type of rank above 1 other than local ones of constant bounds (which run since v0.43.0) or
with sections (rank-1 array components and
array constructors of derived type run since v0.40.0), character arrays, `read` from a
unit, complex components (complex scalars and arrays run since v0.38.0 and v0.39.0), vector subscripts, `elsewhere`, a `dim=` or `mask=`
argument of a reduction, optional arguments, an initialised local variable of a
procedure, an array declared with an initialisation, internal files and `read` (the README's
list, as written; part 5 above added internal files, and the README does not
reconcile the two).

## Not yet

- Semantics not done, of bib section 1.1: shapes of pointer assignment, of
  `forall` and of type-bound results, type-bound generics and `pass`,
  the `!GCC$ ATTRIBUTES NO_ARG_CHECK` directive, `select type` dispatch,
  derived-type I/O, submodules, `entry` result typing, `common`/`equivalence`
  storage rules, `data` value conversion, and the "value from Go into a cell"
  direction of bib section 7.
- Not parsed yet: submodule procedure bodies, derived-type parameters (refused
  by design), coarray and team statements, `do concurrent` locality
  specifiers, Hollerith constants outside `FORMAT`, Cray pointers and DEC
  extensions, and `#` preprocessor directives (such lines are skipped, never
  interpreted).
- The flang path of the oracle is not exercised in CI, and the Linux memory
  limit is tested only in CI.
