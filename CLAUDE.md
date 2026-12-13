# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Project Is

VecFor is a pure Fortran library for 3D vector algebra using OOP. It provides a `vector` derived type (with `x`, `y`, `z` real components) and comprehensive operator overloading for Cartesian geometry.

## Build Commands

### Dependencies
```bash
fobis fetch                              # fetch PENF into src/third_party/ (pinned by src/third_party/fobos.lock)
```

### FoBiS Build (primary; multiple compilers/modes)
```bash
fobis build --mode static-gnu            # GNU static library -> static/libvecfor.a
fobis build --mode shared-gnu            # GNU shared library -> shared/libvecfor.so
fobis build --mode static-intel          # Intel static library
fobis build --lmodes                     # list all modes (gnu/intel/nvf, debug, tests-*)
fobis rule --ex clean                    # delete docs build, exe/, *.gcov
```

### fpm Build
```bash
fpm build --profile release              # library from src/lib only; PENF cloned by fpm into build/dependencies
fpm test                                 # quad_precision, device_loop, device_geometry, accurate_products
fpm install --prefix <dir>               # libVecFor.a + VecFor and PENF .mod files
```

`fpm.toml` is project-owned (scaffold category `init-only`); `scripts/release.sh` keeps its `version` aligned with
`VERSION`. Since issue #23 it does **not** define `PENF_R16P` (neither for VecFor nor for its PENF): fpm builds a shared
dependency once, from the root's declaration, so a macro VecFor gave PENF was dropped whenever VecFor was a dependency
of a root declaring PENF, while VecFor still compiled its R16P overloads (ambiguous R16P/R8P generics). Under fpm
`vector_R16P` is therefore R8P unless the root gives the macro to both PENF and VecFor (dependency-level
`preprocess.cpp.macros`; `fpm test --flag -DPENF_R16P` locally). On one only it breaks: VecFor alone → ambiguous
generics; PENF alone (FOSSIL's old workaround) → `vecfor_R16P` lacks the `real(R16P)` scalar overloads it uses
internally. `fpm.toml` defines `VECFOR_NO_QUAD` instead, read only by `vecfor_test_quad_precision.F90` to accept the R8P
fallback; without it (fobis) the test expects quad whenever the compiler has it. fpm path is tested with gfortran only
(nvfortran: use fobis). Validated
with fpm 0.12.0 and 0.13.0 (the version pinned by the scaffold's `install.yml`, which runs `fpm build --profile release`
on release whenever `fpm.toml` exists).

### Simple Make Build (produces `static/libvecfor.a`)
```bash
make          # Build static library with gfortran (compiles PENF sources from src/third_party/ too)
make clean    # Remove object files
make cleanall # Full clean
```

### Running Tests
```bash
fobis doctests --mode tests-gnu-debug    # Build and generate test executables in exe/
./scripts/run_tests.sh                   # Run all exe/* and compare against <name>.result
fobis build --mode tests-nvf-acc --varset local_nvf   # OpenACC device test (local only, not in CI)
```

Tests are mostly doctest-driven: they are extracted from source documentation comments and auto-generated into `src/tests/vecfor_R*/` (the generated snapshots are tracked in git). Hand-written tests sit directly in `src/tests/`: `vecfor_test_device_loop.F90` and `vecfor_test_device_geometry.F90` (`_dev` API; under `_OPENACC` they also fail if any iteration ran on the host), `vecfor_test_accurate_products.f90` (accurate cross/dot: exact crafted cases on every compiler, quad references where available), `vecfor_test_quad_precision.F90` (R16P must be real quad whenever the compiler has a 128-bit kind, else the R8P fallback; the expectation comes from `selected_real_kind`, not from the macro, so a dead macro fails it; `VECFOR_NO_QUAD` without `PENF_R16P`, set by `fpm.toml`, declares the R8P fallback intended) and `vecfor_test_front_module.f90` (compile-only). `run_tests.sh` is FoBiS scaffold boilerplate: a test passes on exit 0 and, if a `.result` file exists, on matching it.

### CI and the FoBiS scaffold
`fobis scaffold status` must report every managed file `OK`. Scaffold-managed (`verbatim`) files such as `.github/workflows/ci.yml`, `docs.yml`, `install.yml` and the scripts in `scripts/` must stay byte-identical to the FoBiS templates: never add project jobs to them, `fobis scaffold sync` would drop them. Every workflow is a thin caller of a reusable workflow of `szaghi/fortran-toolchains` pinned at `@v1` (repo `~/fortran/fortran-toolchains`), rendered from the `fobos` `[scaffold]` section; `toolchain = linux-gnu` is the `gnu-16.2` image (gfortran 16.2, FoBiS, formal), where `ci.yml` (coverage, `fobis doctests` only), `docs.yml`, `fpm.yml` (`fpm = true`: `fpm test`, the only CI job that runs the hand-written tests of `src/tests`, and the release build) and `docs-examples.yml` (`docs_examples = docs/examples docs/public/figures`: `scripts/docs_examples.sh` must leave both unchanged) run. `release.yml` publishes a tag's release, then `install.yml` installs it on a fresh runner. `matrix.yml` (`matrix = linux-lfortran`) runs `scripts/ci/matrix.sh` with LFortran (mode `tests-lfortran`, `--cpp
--realloc-lhs-arrays`), non-blocking (`NONBLOCKING_FAMILIES`) until `scripts/ci/lfortran-known-failures.txt` is empty:
LFortran lacks `ieee_fma` (lfortran/lfortran#15739), so the library does not compile there yet. Unlike `ci.yml`, this
job compiles the doctest snapshots of `src/tests` as they are, so a stale `.result` fails it.

### Documentation
```bash
fobis rule --ex makedoc          # API docs via `formal` into docs/api/, then VitePress build (docs/)
fobis rule --ex makecoverage     # gcov coverage analysis
bash scripts/docs_examples.sh    # rebuild docs/examples programs, snippets, outputs and figures
```

Regenerate the figures with the CI toolchain (gfortran 16.2; foresight v0.4.0 via `FORESIGHT=`, else the script builds
it into `build/`): CI's `docs-examples.yml` diffs them byte for byte. The identity is Naruto in Beni (`docs/brand/naruto.py` generates the
logo, favicons and home icons; never hand-edit them). The figures use its palette, one colour per role, on washi
`#f3ede1`: ink `#1f1a1a` for the body under study, mesh `#716868` for axes, planes and construction lines, carp
`#c92a2a` for what VecFor computes, ai `#1f4f8a` for the input or probe. A new figure's `.gp` uses only these four.
`docs_examples.sh` rewrites foresight's fixed white page, black text and Arial font after drawing.

## Architecture

### Precision Variants via Preprocessor
The library provides the same `vector` type at multiple precisions using C preprocessor (`#include`). The implementation lives in a single template file:

- `src/lib/vecfor_RPP.INC` — the actual implementation (~3000 lines), included by each precision-specific module
- `src/lib/vecfor_R4P.F90` — single precision (`real(R4P)` components)
- `src/lib/vecfor_R8P.F90` — double precision (`real(R8P)` components)
- `src/lib/vecfor_R16P.F90` — quad precision, guarded by `#ifdef PENF_R16P` in `vecfor_RPP.INC` (the same macro PENF uses). GNU/Intel `fobos` templates and `makefile` pass `-DPENF_R16P`. Without the macro PENF silently aliases `R16P` to double precision, so `vector_R16P` becomes a duplicate R8P type. nvfortran has no real(16) on x86-64 (`real_kinds = [4, 8]`), so the nvf templates must NOT define it
- `src/lib/vecfor_RPP.F90` — default precision (uses R8P by default)
- `src/lib/vecfor.F90` — master aggregator module that re-exports all precisions

User code only needs `use vecfor`.

### Key Public Interface
- **Types**: `vector`, `vector_R4P`, `vector_R8P`, `vector_R16P`
- **Versors**: `ex`, `ey`, `ez` (unit vectors along Cartesian axes, available for each precision)
- **Arithmetic operators**: `+`, `-`, `*`, `/` (support mixed vector/real/integer operands)
- **Custom operators**: `.cross.` (cross product), `.dot.` (dot product), `.matrix.` (matrix product), `.paral.` (parallel component), `.ortho.` (orthogonal component)
- **Methods**: `normL2()`, `normalized()`, `normalize()`, `sq_norm()`, `angle()`, `rotate()`, `mirror()`, `distance_to_line()`, `distance_to_plane()`, `projection_onto_plane()`, `is_collinear()`, `is_concyclic()`

### PENF Dependency
Kind parameters (R4P, R8P, R16P) come from PENF, fetched into `src/third_party/PENF/` by `fobis fetch` (declared in the `[dependencies]` section of `fobos`, pinned by `src/third_party/fobos.lock`). It is not a git submodule. Both `fobos` and `makefile` compile the PENF sources directly; `fobos` excludes PENF's tests/docs/scripts via `$EXDIRS`.

### All procedures are `pure` or `elemental`
This is a design invariant — all vector operations are side-effect-free and thread-safe.

### Device-callable `_dev` API (OpenACC, OpenMP offload planned)

The suffix was `_oac` until v1.8.0; renamed to `_dev` (2026-11-03) because the same
procedures are meant to get `!$omp declare target` too, and `_oac` would misname them.
The suffix names the purpose (device-callable), not the directive set. FOSSIL still
calls five of them by the old `_oac` names (assign_vector, dotproduct,
R8P_mul_vector, vector_sub_vector, vector_sum_vector, `_R8P_oac`) and names its own
device routines `_oac`; migrating it is a separate job.

VecFor exposes a parallel set of `_dev`-suffixed free procedures that mirror a
narrow slice of the TBP-bound operator surface, designed to be reachable from
inside an `!$acc routine seq` device kernel. The host-side TBP-generic operator
forms (`a .dot. b`, `a + b`, etc.) are **not** device-callable on the currently
validated compilers (`nvfortran 26.1` and `26.9`). Each restriction below was re-probed on
2026-11-03 on an RTX 4070 (cc89), with 26.1 as the control: one isolated program per restriction mirroring
VecFor's shapes, every procedure `!$acc routine seq`, kernel launches counted with `NV_ACC_NOTIFY=1`, results
compared bit-exact against the host over 4096 elements.

| # | Pattern | nvfortran 26.1 | nvfortran 26.9 |
|---|---------|----------------|----------------|
| 1 | TBP-generic operator (`a .dot. b`) in a compute region | W-0155 *indirect call*, then the loop **silently runs on the host** (0 kernel launches; results "correct") | same |
| 2 | `class(...)` dummy, procedure called by its specific name | works on device, bit-exact | same |
| 2b | TBP called *through* a `class` dummy inside a `routine seq` procedure (`self%dotproduct(o)`) | W-0155, no device version generated, `nvlink: Undefined reference` | same |
| 3 | `type(vector) = type(vector)` (defined assignment `assign_vector` TBP) | F-1252, build fails | same |
| 4 | free function returning a derived type, in a parallel loop | **constant garbage** (shared device temporary) | **fixed**: bit-exact |

Consequences:

1. Pattern 1 is the dangerous one: it compiles, runs and passes a results-only test without touching the GPU.
   A device test must also prove the kernel launched (`NV_ACC_NOTIFY=1`, or `acc_on_device` inside the loop).
2. `class` dummies are not the problem in themselves (old claim corrected); dynamic dispatch is. Device entry
   points take `type(...)` because any TBP call through `class` inside them breaks the device build.
3. Pattern 3 still forbids `c = f(...)` / `c = a` on `type(vector_RPP)` in device code, so on 26.9 a function
   returning `type(vector_RPP)` is usable only as an actual argument. The vector-producing `_dev` entry points
   stay subroutines, which also keeps 26.1 working.
4. Pattern 4 is fixed on 26.9 only: keep the subroutine convention while 26.1 is supported.

The current `_dev` API covers the 7 operators FOSSIL's distance kernel needs,
the rotation and mirror matrices and the matrix product, and the geometric
methods (added 2026-11-03 on request). Vector and matrix results are `intent(out)`
subroutine arguments (in-place methods take the vector `intent(inout)`); only
scalar results (`real`, `logical`) are function results:

| Math op            | Host TBP/operator         | Device `_dev` entry                                       |
|--------------------|---------------------------|-----------------------------------------------------------|
| `a .dot. b`        | `dotproduct`              | `d = dotproduct_<KIND>_dev(a, b)`                         |
| `a .cross. b`      | `crossproduct`            | `call crossproduct_<KIND>_dev(a, b, c)`                   |
| `a + b` (vector)   | `vector_sum_vector`       | `call vector_sum_vector_<KIND>_dev(a, b, c)`              |
| `a - b` (vector)   | `vector_sub_vector`       | `call vector_sub_vector_<KIND>_dev(a, b, c)`              |
| `s * a` (R8P · v)  | `R8P_mul_vector`          | `call R8P_mul_vector_<KIND>_dev(s, a, c)`                 |
| `a * s` (v · R8P)  | `vector_mul_R8P`          | `call vector_mul_R8P_<KIND>_dev(a, s, c)`                 |
| `a = b` (vector)   | `assign_vector`           | `call assign_vector_<KIND>_dev(lhs, rhs)`                 |
| rotation matrix    | `rotation_matrix_<KIND>`  | `call rotation_matrix_<KIND>_dev(axis, angle, matrix)`    |
| mirror matrix      | `mirror_matrix_<KIND>`    | `call mirror_matrix_<KIND>_dev(normal, matrix)`           |
| `m .matrix. a`     | `matrixproduct`           | `call matrixproduct_<KIND>_dev(matrix, a, c)`             |
| `a%normL2()`       | `normL2_<KIND>`           | `d = normL2_<KIND>_dev(a)`                                |
| `a%sq_norm()`      | `sq_norm_<KIND>`          | `d = sq_norm_<KIND>_dev(a)`                               |
| `a%normalized()`   | `normalized_<KIND>`       | `call normalized_<KIND>_dev(a, c)`                        |
| `a%normalize()`    | `normalize`               | `call normalize_<KIND>_dev(a)` (inout)                    |
| `a .paral. b`      | `parallel`                | `call parallel_<KIND>_dev(a, b, c)`                       |
| `a .ortho. b`      | `orthogonal`              | `call orthogonal_<KIND>_dev(a, b, c)`                     |
| distance to line   | `distance_to_line_<KIND>` | `d = distance_to_line_<KIND>_dev(a, pt1, pt2)`            |
| distance to plane  | `distance_to_plane_<KIND>`| `d = distance_to_plane_<KIND>_dev(a, pt1, pt2, pt3)`      |
| vectorial distance | `distance_vectorial_to_plane_<KIND>` | `call distance_vectorial_to_plane_<KIND>_dev(a, pt1, pt2, pt3, c)` |
| projection         | `projection_onto_plane_<KIND>` | `call projection_onto_plane_<KIND>_dev(a, pt1, pt2, pt3, c)` |
| face normals       | `face_normal3/4_<KIND>`   | `call face_normal3_<KIND>_dev(pt1, pt2, pt3, c[, norm])`, `face_normal4_..._dev(pt1, pt2, pt3, pt4, c[, norm])` |
| predicates         | `is_collinear/is_concyclic_<KIND>` | `l = is_collinear_<KIND>_dev(a, pt1, pt2[, tolerance])`, `l = is_concyclic_<KIND>_dev(a, pt1, pt2, pt3[, tolerance])` |
| `a%rotate(...)`    | `rotate_by_axis_angle`, `rotate_by_matrix` | `call rotate_by_axis_angle_<KIND>_dev(a, axis, angle)`, `call rotate_by_matrix_<KIND>_dev(a, matrix)` (inout) |
| `a%mirror(...)`    | `mirror_by_normal`, `mirror_by_matrix` | `call mirror_by_normal_<KIND>_dev(a, normal)`, `call mirror_by_matrix_<KIND>_dev(a, matrix)` (inout) |
| `a%angle(b)`       | `angle_<KIND>`            | `d = angle_<KIND>_dev(a, b)`                              |
| checked normalize  | `normalized_checked_<KIND>` | `call normalized_checked_<KIND>_dev(a, c, ok[, min_norm])` |
| accurate products  | `crossproduct_accurate_<KIND>`, `dotproduct_accurate_<KIND>` | `call crossproduct_accurate_<KIND>_dev(a, b, c)`, `d = dotproduct_accurate_<KIND>_dev(a, b)` |
| measures           | `triangle_area`, `tetrahedron_volume`, `polygon_vector_area` (`_<KIND>`) | `d = triangle_area_<KIND>_dev(p1, p2, p3)`, `d = tetrahedron_volume_<KIND>_dev(p1, p2, p3, p4)`, `call polygon_vector_area_<KIND>_dev(n, pts, c)` |
| point location     | `barycentric_triangle/tetrahedron`, `closest_point_triangle` (`_<KIND>`) | `call barycentric_triangle_<KIND>_dev(p, p1, p2, p3, l)`, `call barycentric_tetrahedron_<KIND>_dev(p, p1, p2, p3, p4, l)`, `call closest_point_triangle_<KIND>_dev(p, a, b, c, q, feature)` |

The last four rows (2026-11-03) are new free procedures, not TBPs: host `<name>_RPP` (elemental where possible) and
device `<name>_RPP_dev`, both built from the `_dev` building blocks. The accurate products use the private
`fma_RPP` (nvfortran: `bind(c)` to C `fma`/`fmaf` with `!$acc routine seq`, because its `ieee_fma` is not
device-callable; other compilers: `ieee_fma`) and `dop_RPP` (Kahan's `a*b - c*d`, also used by the barycentric
determinants and the closest-point region tests). Their tests check correctness against independent references
(exact crafted cases, quad references, existing procedures, reconstruction identities, a brute-force closest point),
because host and `_dev` forms share code: device == host proves portability, not correctness. nvfortran 26.9 crashes
on an array constructor of `vector` passed as an actual argument (`polygon_vector_area([p1, p2, p3])`): pass a named
array.

Optional dummies (`norm`, `tolerance`) keep the host signatures: optional `real`,
`character(*)`, `character(1)` and `logical` dummies with `present()` were probed in
`!$acc routine seq` on nvfortran 26.1 and 26.9 (2026-11-03) and work. `_dev`
routines may call each other by specific name (no dispatch): the geometric ones are
built from the operator ones.

`<KIND>` is one of `R4P`, `R8P`, `R16P` (the per-precision template expansion
of `vecfor_RPP.INC`). The default-kind `vecfor_RPP` module exports the same
procedures with no kind suffix (e.g. `crossproduct_dev`).

#### Convention for extending the `_dev` API

Every new entry point must follow the same shape:

1. Implementation lives in `src/lib/vecfor_RPP.INC` as `pure subroutine
   <name>_RPP_dev(...)` (or `pure function` if and only if the result is a
   scalar `real` / `integer` / `logical` — no derived-type returns).
2. Arguments are `type(vector_RPP)`, not `class(vector_RPP)`.
3. Body is open-coded arithmetic — no `.dot.` / `+` / `=` calls into other
   TBP-bound operators (those would re-introduce the vtable dispatch).
4. The first line of the body is `!$acc routine seq`.
5. Per-precision `#define <name>_RPP_dev <name>_<KIND>_dev` mappings go in
   each of `vecfor_R4P.F90`, `vecfor_R8P.F90`, `vecfor_R16P.F90`,
   `vecfor_RPP.F90`. Add a `public :: <name>_RPP_dev` line at the top of
   `vecfor_RPP.INC`, and re-export each per-precision name from `vecfor.F90`.
6. Extend `src/tests/vecfor_test_device_loop.F90` (operators, matrices) or
   `src/tests/vecfor_test_device_geometry.F90` (geometric methods) to exercise the
   new entry point inside its `!$acc parallel loop` and compare against the host
   TBP form, the `_dev` form run on the host too. The test must run under both `tests-gnu` (serial, !$acc
   inert) and `tests-nvf-acc --varset local_nvf` (real device).
   Exception: an entry point calling transcendental intrinsics (`sin`, `cos`,
   `sqrt` is exact) cannot be bit-exact device vs host: the device math library
   differs from the host one in the last bit, and the device contracts FMAs.
   Then compare the `_dev` form run *on the host* bit-exact against the host
   form (this catches transcription errors in the open-coded body), and device
   vs host within a tolerance derived from measurement (rotation matrix: at
   most 1 ulp of 1.0 measured, tested at `4*epsilon`). Without transcendentals
   keep bit-exact and measure before assuming FMA breaks it: the mirror matrix
   (`1 - 2*n*n`) is bit-exact device vs host on 26.1 and 26.9. When the host
   form calls an intrinsic whose order of operations is the compiler's
   (`matmul`, `sum`, `dot_product`), compare against the rounding bound of the
   two orders instead: `matrixproduct` vs its open-coded `_dev` form differs on
   gfortran 16.2 (below 1 ulp), is bit-exact on nvfortran; the test bounds it by
   `6*epsilon*sum(|m_ij*a_j|)`.
   Composites of sums of products (the geometric entries) are NOT reproducibly
   bit-exact under nvfortran, on the host or on the device: FMA contraction
   depends on the compilation context (parallel_dev passed bit-exact in one build
   and failed in the next after an unrelated test edit); gfortran is bit-exact.
   vecfor_test_device_geometry therefore compares every entry, host `_dev` and
   device, against a per-component rounding bound `c*eps*S` derived next to the
   check (S dominates the computation; for unit normals it includes the cross
   product condition `|s12||s13|/|s12 x s13|`), and predicates without tolerance
   only on data clearly off the threshold. Mutations (2026-11-03 night) confirm the
   bounds still catch transcription errors.

#### Scope statement

Today the `_dev` API covers the FOSSIL distance-kernel needs (the 7 operators
above), the rotation and mirror matrices, the matrix product and every geometric
method. The other operators (`*` and `/` between vectors, `/`, the unary `+`/`-`,
the scalars of other kinds than R8P), the comparisons and the scalar assignments are
**not** in the `_dev` surface (I/O never can be). Add them
on request from a real device consumer, one operator at a time, following the
convention above. Speculative annotation is what produced commits 7e76258 (177
broken procedures) and 4229257 (narrowed back to 7). The minimum-set scope
exists because every entry point must be runtime-validated against at least
one concrete consumer's needs under nvfortran.

#### Device hazards, resolved 2026-11-03 (kept for the record)

- `angle_RPP` builds `versor = [self%normalized(), other%normalized()]` which
  lowers to `pgf90_poly_asn_i8`, a host-only runtime (NVFORTRAN-S-1058 on 26.1 and
  26.9), and calls TBPs through `class` (pattern 2b). `angle_RPP_dev` builds both
  versors with `normalized_RPP_dev` and keeps the host `atan2(|v1 x v2|, v1.v2)`.

- `rotation_matrix_RPP` and `mirror_matrix_RPP` return their matrix by value.
  Re-probed 2026-11-03: such a function **compiles without diagnostics on 26.1 and
  26.9 but returns garbage** in device code (relative errors ~1e3, 4096/4096 wrong),
  worse than the W-0155 *"No device symbol"* recorded earlier; the same body with the
  matrix as an `intent(out)` argument is bit-exact on both. Hence their device forms
  `rotation_matrix_RPP_dev` and `mirror_matrix_RPP_dev`, the matrix `intent(out)`.
- `matrixproduct` was once listed with them by mistake: its matrix is an `intent(in)`
  argument, never returned. Its device obstacles were the `class` dispatch of
  `.matrix.`, the `type(vector)` result and `matmul`; hence `matrixproduct_RPP_dev`.

## Coding Conventions

- `implicit none` everywhere
- 2-space indentation, no tabs, no trailing whitespace
- Modern Fortran relational operators (`>`, `<`, `==`, not `.gt.`, `.lt.`, `.eq.`)
- Explicit `intent` on all dummy arguments
- Documentation comments use FORD docmark syntax (`!<` for trailing comments)
- Quadruple precision code must be guarded with `#ifdef PENF_R16P` preprocessor blocks

## Build Outputs

| Path | Contents |
|------|----------|
| `static/libvecfor.a`, `shared/libvecfor.so` | Libraries (the make build, FoBiS `static-*` / `shared-*` modes) |
| `static/mod/` | Module files (.mod) |
| `exe/` | Test executables (FoBiS doctests) |
| `src/tests/` | Auto-generated doctest sources (tracked in git) |
| `docs/api/` | API reference generated by `formal` (committed) |
| `docs/.vitepress/dist/` | Built VitePress site |
