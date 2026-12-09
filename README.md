<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)"  srcset="docs/public/logo-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="docs/public/logo.svg">
  <img src="docs/public/logo.svg" alt="VecFor, a quiver field swirling into a whirlpool and a crimson carp swimming against the turn, on a brushed quadtree mesh" width="320">
</picture>

#### *3-D vectors and the geometry of a mesh*

### **Vec**tor algebra for **For**tran

> One vector type for three-dimensional Cartesian space, in pure Fortran 2008, written as you write the maths:
> `a + b`, `2 * a`, `a .dot. b`, `a .cross. b`. Lengths, angles, face normals, distances, projections, rotations and
> mirrors, in single, double or quadruple precision, on whole arrays at once, and inside an OpenACC kernel.

[![Version](https://img.shields.io/github/v/release/szaghi/VecFor?label=version)](https://github.com/szaghi/VecFor/releases)
[![CI](https://github.com/szaghi/VecFor/actions/workflows/ci.yml/badge.svg)](https://github.com/szaghi/VecFor/actions/workflows/ci.yml)
[![Fortran](https://img.shields.io/badge/Fortran-modern-734f96?logo=fortran&logoColor=white)](https://fortran-lang.org/)
[![License: GPL v3](https://img.shields.io/badge/license-GPL%20v3-blue)](LICENSE.gpl3.md)
[![License: BSD-2](https://img.shields.io/badge/license-BSD--2--Clause-blue)](LICENSE.bsd-2.md)
[![License: BSD-3](https://img.shields.io/badge/license-BSD--3--Clause-blue)](LICENSE.bsd-3.md)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE.mit.md)

<div>
<table>
<tr>
<td><b>➕ The maths, as you write it</b><br><sub><code>a + b</code>, <code>-a</code>, <code>2 * a</code>, <code>a / 4</code>, <code>a .dot. b</code>, <code>a .cross. b</code>, <code>a .paral. n</code>, <code>a .ortho. n</code>, <code>R .matrix. a</code>: numbers of any integer or real kind on either side, converted for you. <a href="https://szaghi.github.io/VecFor/manual/tutorial/02-arithmetic">Arithmetic</a></sub></td>
<td><b>📐 Lengths, angles, directions</b><br><sub><code>normL2</code>, <code>sq_norm</code>, a unit vector in place or as a copy, a unit vector checked for a degenerate length, the angle between two vectors computed with <code>atan2</code>: accurate near 0 and 180 degrees; cross and dot products accurate when their terms cancel. <a href="https://szaghi.github.io/VecFor/manual/tutorial/03-lengths-angles">Lengths and angles</a></sub></td>
</tr>
<tr>
<td><b>🔺 Faces of a mesh</b><br><sub>The normal of a triangle or a quadrilateral, as long as the face is large or of unit length: areas, outward normals, the volume of a body by the divergence theorem; the area of a triangle, the signed volume of a tetrahedron, the vector area of a polygon. <a href="https://szaghi.github.io/VecFor/manual/tutorial/04-faces">Faces, area, volume</a></sub></td>
<td><b>📍 Points, lines, planes</b><br><sub>The distance from a line, the signed distance from a plane, the foot of a point on it, collinear and concyclic points with a tolerance; barycentric coordinates in a triangle or a tetrahedron, the closest point of a triangle. <a href="https://szaghi.github.io/VecFor/manual/tutorial/05-point">A point and the body</a></sub></td>
</tr>
<tr>
<td><b>🔄 Rotations and mirrors</b><br><sub>A rotation about any axis, a reflection across any plane, as a call or as a matrix computed once and applied to many vectors. <a href="https://szaghi.github.io/VecFor/manual/tutorial/07-transforms">Rotations and mirrors</a></sub></td>
<td><b>🧮 Whole arrays at once</b><br><sub>The operators and the functions are elemental: one call computes the normals of every face, or the distances of a million points. <a href="https://szaghi.github.io/VecFor/manual/tutorial/08-arrays">Many vectors at once</a></sub></td>
</tr>
<tr>
<td><b>🎚️ Single, double, quadruple</b><br><sub><code>vector_R4P</code>, <code>vector_R8P</code>, <code>vector_R16P</code>, each with its versors and functions, from one <code>use vecfor</code>; true quadruple precision by default with gfortran and ifx in the FoBiS and make builds (<code>-DPENF_R16P</code>; fpm on request). <a href="https://szaghi.github.io/VecFor/manual/tutorial/09-precision">Precision</a></sub></td>
<td><b>🚀 On the GPU</b><br><sub>A device-callable API for OpenACC kernels, the <code>_dev</code> routines: the vector operators, the rotation and mirror matrices, and the geometry (lengths, distances, face normals, measures, point location). <a href="https://szaghi.github.io/VecFor/manual/tutorial/11-gpu">On the GPU</a></sub></td>
</tr>
</table>
</div>

<table>
<tr>
<td width="33%"><a href="https://szaghi.github.io/VecFor/manual/tutorial/05-point"><img src="docs/public/figures/hero.svg" alt="a tetrahedron with its outward unit normals, a point q outside it and its foot on the slanted face"></a><br><sub><b>A point and the body</b>: outward face normals, a point and its foot on a face</sub></td>
<td width="33%"><a href="https://szaghi.github.io/VecFor/manual/cookbook#a-rotation-about-an-axis"><img src="docs/public/figures/rotation.svg" alt="the unit vector along x rotated about the diagonal in twelve steps, on a cone"></a><br><sub><b>A rotation about an axis</b>: the x versor turned about the diagonal in twelve steps</sub></td>
<td width="33%"><a href="https://szaghi.github.io/VecFor/manual/tutorial/08-arrays"><img src="docs/public/figures/grid.svg" alt="the points of a grid that lie inside a tetrahedron"></a><br><sub><b>A grid at once</b>: the points inside a tetrahedron, one call per face</sub></td>
</tr>
</table>

**[Full documentation](https://szaghi.github.io/VecFor/)**: [start](https://szaghi.github.io/VecFor/guide/) · [tutorial](https://szaghi.github.io/VecFor/manual/) · [cookbook](https://szaghi.github.io/VecFor/manual/cookbook) · [reference](https://szaghi.github.io/VecFor/guide/features) · [gallery](https://szaghi.github.io/VecFor/#gallery) · [API](https://szaghi.github.io/VecFor/api/)

</div>

---

## Quick start

```bash
git clone https://github.com/szaghi/VecFor && cd VecFor
fobis fetch                                                 # PENF into src/third_party
fobis build --mode static-gnu                               # static/libvecfor.a, modules in static/mod
fobis build --mode tests-gnu && bash scripts/run_tests.sh   # the test programs and the doctests of src/tests
```

or install the latest release in one line, into `~/.local`, with the build system and the compiler you choose (the
[installation page](https://szaghi.github.io/VecFor/guide/install) has its options, fpm, make and the compilers):

```bash
curl -fsSL https://github.com/szaghi/VecFor/releases/latest/download/install.sh | bash
```

as a FoBiS dependency, in the `fobos` of your project (then `fobis fetch && fobis build`):

```ini
[dependencies]
deps_dir = src/third_party
PENF     = https://github.com/szaghi/PENF :: branch=master     # VecFor's own dependency: fobis fetch is not transitive
VecFor   = https://github.com/szaghi/VecFor :: branch=master
```

or as an fpm dependency, in your `fpm.toml` (double precision `vector_R16P` unless both VecFor and PENF get
`preprocess.cpp.macros = ["PENF_R16P"]`):

```toml
[dependencies]
VecFor = { git = "https://github.com/szaghi/VecFor", branch = "master" }
```

A triangle in space, its normal and area, an angle, a point above it, its distance and its foot. This is a whole
program:

```fortran
program quickstart
use penf, only : R8P
use vecfor, only : angle, ex, ey, ez, face_normal3, vector
implicit none
type(vector) :: a, b, c ! the corners of a triangle
type(vector) :: n       ! its normal
type(vector) :: q       ! a point
type(vector) :: foot    ! its projection onto the plane of the triangle

a = ex
b = ey
c = ez
n = face_normal3(pt1=a, pt2=b, pt3=c)                 ! as long as the triangle is large
call n%printf(prefix='normal   = ')
print '(A,F7.4)', 'area     = ', n%normL2()
print '(A,F7.4)', 'angle    = ', angle(b - a, c - a) * 180 / acos(-1._R8P)
q = 0.8_R8P * ex + 0.6_R8P * ey + 0.8_R8P * ez
print '(A,F7.4)', 'distance = ', q%distance_to_plane(pt1=a, pt2=b, pt3=c)
foot = q%projection_onto_plane(pt1=a, pt2=b, pt3=c)
print '(A,3F7.4)', 'foot     = ', foot%x, foot%y, foot%z
endprogram quickstart
```

```console
$ quickstart
normal   = +0.5, +0.5, +0.5
area     =  0.8660
angle    = 60.0000
distance =  0.6928
foot     =  0.4000 0.2000 0.4000
```

The [tutorial](https://szaghi.github.io/VecFor/manual/) grows one program around a tetrahedron, chapter by chapter;
the [cookbook](https://szaghi.github.io/VecFor/manual/cookbook) has a short recipe for each task; the
[reference](https://szaghi.github.io/VecFor/guide/features) has every operator, every method and every argument.
Every example is a compiled, runnable program in [`docs/examples/src`](docs/examples/src), shown with its real output.

## Grows with your program

The same calls work on whole arrays. From the [tutorial](https://szaghi.github.io/VecFor/manual/tutorial/08-arrays):
the four unit normals of a tetrahedron in one call, then the volume estimated by testing 64000 grid points against its
faces, one call per face:

```fortran
normal = face_normal3(pt1=p(face(1,:)), pt2=p(face(2,:)), pt3=p(face(3,:)), norm='y')   ! four faces, one call
print '(A,4F8.4)', 'x of the normals ', normal%x
print '(A,4F8.4)', 'their lengths    ', normL2(normal)
allocate(inside(size(g)), source=.true.)
do f = 1, 4
   dist = g%distance_to_plane(pt1=p(face(1,f)), pt2=p(face(2,f)), pt3=p(face(3,f)))   ! every point, one call
   inside = inside .and. dist <= 0._R8P
enddo
print '(A,I0,A,I0)', 'points inside    ', count(inside), ' of ', size(g)
print '(A,F8.4,A,F8.4)', 'volume estimate  ', count(inside) / real(size(g), R8P), ', exact', 1._R8P / 6
```

```console
$ probe
x of the normals   0.0000  0.0000 -1.0000  0.5774
their lengths      1.0000  1.0000  1.0000  1.0000
points inside    10660 of 64000
volume estimate    0.1666, exact  0.1667
```

## Authors

**[Stefano Zaghi](https://github.com/szaghi)**
> *Chief Yak Shaver & Serial Library Resurrector* — overloaded every operator Fortran lets him overload, then invented `.paral.` and `.ortho.` for the rest

Contributions are welcome: see the [contributing page](https://szaghi.github.io/VecFor/guide/contributing).

## License

VecFor is available under your choice of license:

| License | SPDX | File |
|---|---|---|
| GNU General Public License v3 | `GPL-3.0-or-later` | [LICENSE.gpl3.md](LICENSE.gpl3.md) |
| BSD 2-Clause | `BSD-2-Clause` | [LICENSE.bsd-2.md](LICENSE.bsd-2.md) |
| BSD 3-Clause | `BSD-3-Clause` | [LICENSE.bsd-3.md](LICENSE.bsd-3.md) |
| MIT | `MIT` | [LICENSE.mit.md](LICENSE.mit.md) |

© [Stefano Zaghi](https://github.com/szaghi)
