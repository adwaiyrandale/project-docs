# SIMD Path Tracer in Go — Design

**Status:** In progress. Phase 1 (scalar sphere path tracer) and phase 2
(OBJ loading + scalar BVH + triangle intersection) complete as of
2026-08-12. Code at https://github.com/adwaiyrandale/simd-raytracer.
Phase 3: SIMD sphere and brute-force SIMD triangle intersection are
implemented and wired into the renderer (`-simd` flag,
`cmd/raytracer/simd_render.go`), correctness-tested against the
scalar oracle, and produce visually-verified-identical renders to the
scalar path (`renders/*_simd.png` vs `renders/*_scalar.png`). Not yet
done: SIMD BVH traversal (mesh path is brute-force over all
triangles - fine for a 12-triangle test cube, not a real acceleration
structure) and any real performance benchmarking of the packet
renderer (only raw Vec3 ops were benchmarked so far, in
`internal/simdvec`).

**2026-08-12 second finding, more serious than the first: a real
`Float32s.IfElse` correctness bug**, found while building the actual
SIMD renderer (not just benchmarks). `x.IfElse(mask, y)` evaluates to
"y where mask is true, x where false" on this arm64 backend - the
*exact opposite* of its documented contract. Comparisons
(`GreaterEqual`/`Less`/etc.) and `Mask32s.And`/`Or` were verified
correct in isolation via a minimal reproduction outside this repo;
only `IfElse`'s branch selection is swapped. This produced a fully
color-inverted sphere render (sky-blue sphere on a red background)
before being caught and fixed. Worked around via `ifElseFixed()` in
`cmd/raytracer/simd_render.go`, which swaps the receiver/argument to
compensate - see that file and the README's toolchain section for
full details. `TestSIMDSphereHitMatchesScalar` /
`TestSIMDTriangleHitMatchesScalar` will start failing if a future
toolchain fixes this upstream (the workaround would then
double-invert); that's the intended signal to remove the workaround,
not a regression to chase.

**2026-08-12 phase-3 scaffold findings (important, read before
resuming phase 3):**
- Confirmed two real go1.27rc1 compiler bugs, reproduced in isolation
  outside this repo: (1) a struct with `simd.Float32s` fields fails
  `go build` as a standalone package ("undefined: bridge") though it
  builds fine inside a self-contained `go test` binary - use `go
  test`, not `go build`, against SIMD code for now; (2) every file
  touching such a struct type must itself directly call a `simd.*`
  function inline within a function body (a package-level var
  initializer instead triggers an actual internal compiler error,
  "not shape types"). Both worked around in `internal/simdvec`; see
  its doc comments.
- Real vectorization is confirmed working: `go build -gcflags=-S`
  shows genuine `VFADD`/`VFMUL` NEON instructions for `Vec3s` ops on
  this arm64 (Apple M4) machine, not a software-emulated fallback.
- However, naive per-`Vec3` SIMD ops benchmark ~1.6x SLOWER than
  scalar (measured on Apple M4, NEON width 4). Likely cause: Go's
  SIMD multiversioning compiles 3 variants per function with a
  runtime CPU-feature dispatch check, and that per-call overhead
  dominates when the actual work is 3 elementwise ops. This confirms
  - rather than undermines - the packet-batching architecture below:
  phase 3 must batch whole ray-packet/BVH operations per call, not
  wrap individual Vec3 math in SIMD types.
**Date:** 2026-08-12

## Why

Adwaiy wants a hands-on systems project exercising Go's newly-shipped SIMD
intrinsics on a workload where vectorization has an obvious, measurable
payoff. Ray/path tracing is a classic SIMD showcase (Embree, pbrt-v4) but
there is no existing prior art doing this specifically in Go — research
turned up zero SIMD-accelerated Go ray tracers, only scalar "Ray Tracing in
One Weekend" ports (fogleman/pt, j7b/pt, markphelps/go-trace, and similar)
or projects that offload to C/Embree via cgo rather than using Go SIMD
itself. This project is a first-of-its-kind combination, not a catch-up
exercise.

## Goal

A Monte Carlo path tracer, written in Go, using SIMD ray-packet traversal
against a BVH4 acceleration structure over triangle meshes (OBJ-loaded),
producing a rendered image plus a benchmarked scalar-vs-SIMD speedup number.

## Research summary (2026-08-12)

**Go SIMD tooling landscape:**
- **`simd`/`archsimd`** (official Go package) — compiler-intrinsic SIMD,
  shipped experimentally in **Go 1.26** behind `GOEXPERIMENT=simd`
  (AMD64-only). **Go 1.27 RC1** adds a portable, width/arch-agnostic `simd`
  layer plus Wasm and ARM64 support, with breaking API changes vs 1.26.
  Typed vectors (`Float32x4`, `Float32x8`, etc.) with methods
  (`Add`, `Load`, `Store`, ...) the compiler inlines directly to native
  instructions — no `.s` files. Cited benchmarks (Callista Engineering blog,
  Oct 2025): ~16x over scalar, ~4x over non-inlinable hand-written asm.
  **This is the primary SIMD strategy for this project.**
- Go's compiler does **not** auto-vectorize scalar loops — explicit
  intrinsics are the chosen strategy, don't design around hoped-for autovec.
- **`avo`** (`mmcloughlin/avo`) — mature x86 asm generator, still the
  standard fallback. Produces non-inlinable `.s` functions (call overhead
  matters on the per-ray/per-packet hot path), so it's a fallback, not
  primary.
- **`c2goasm`** — abandoned (~4 years stale), AVX2 only. **`goat`**
  (Gorse project) is the more current C-intrinsics-to-Go-asm option if
  AVX-512 is ever needed, out of scope for v1.
- cgo + a C SIMD library (or Embree directly) is viable but changes the
  project from "Go SIMD engine" to "Go orchestration over C kernels" —
  explicitly rejected as it defeats the point of the exercise.

**Reference architectures:**
- **Embree**: wide BVH (BVH4/BVH8) matched to SIMD width, ray packets
  traced together; newer versions use ray streams with dynamic reordering.
- **pbrt-v4**: wavefront path tracing — decouples traversal from shading via
  SoA queues, built for GPU scale. More machinery than this project needs.
- **aras-p "ToyPathTracer"**: the most directly portable pattern — SoA
  ray-packets (4/8-wide), not per-ray xyz vectorization (which wastes
  lanes: a `Vec3` only fills 3 of 4/8 SIMD lanes). This project follows
  this pattern.

## Architecture

**Scene layer:** OBJ loader → triangle soup → BVH4 builder (SAH-based,
binned for reasonable build speed). Materials: diffuse (Lambertian),
specular/mirror, dielectric (glass) — enough for a classic scene with real
meshes.

**Ray layer:** Rays generated and processed in packets of 4
(`RayPacket4` — SoA: `OX, OY, OZ, DX, DY, DZ [4]float32` etc., backed by
`simd.Float32x4`). The camera generates packets directly (4 adjacent pixels
or 4 samples of one pixel, tunable).

**Traversal:** SIMD packet-vs-BVH4-node slab test (ray/AABB intersection,
4 rays × 4 child boxes via SIMD compares), packet-vs-triangle
Möller–Trumbore intersection, all 4 lanes at once. Divergent packets (some
rays miss, others hit) still traverse together in v1 — no packet
re-sorting; that's a v2 optimization, not required for correctness.

**Integrator:** Unidirectional Monte Carlo path tracing, Russian roulette
termination, cosine-weighted hemisphere sampling. Next-event
estimation/MIS is v2. Runs packet-parallel: a packet's 4 paths bounce
together until all 4 terminate or hit max depth.

**Output:** PPM/PNG writer, progressive sample accumulation so partial
renders are visible during long runs.

**Scalar fallback path:** A scalar (non-SIMD) version of the same
integrator/BVH is kept alongside the SIMD version. It serves as both the
correctness oracle (pixel-diff against SIMD output) and the baseline for
the benchmarked speedup claim.

## SIMD strategy

**Updated 2026-08-12 after hands-on toolchain verification (see Toolchain
verification below):** the design originally assumed `simd/archsimd`
(Go 1.26). That package is **amd64-only** (types live in `_amd64.go`
files) and does not build on this machine, which is Apple Silicon
(darwin/arm64). The actual primary package is the portable, top-level
`simd` package added in **Go 1.27**, which has real arm64 (NEON) support
via `tofrom_arm64.go`/`midway_arm64.go` in the standard library source.

- Primary: the `simd` package (not `simd/archsimd` directly), built with
  `GOEXPERIMENT=simd` on Go 1.27rc1. API is **width-agnostic**, not fixed
  4/8-wide: types are named `Float32s` (no `x4`/`x8` suffix), constructed
  with `simd.LoadFloat32s([]float32)`, combined with methods like `.Add`,
  `.MulAdd`, queried with `.Len()` for the actual hardware vector width
  (verified as 4 on this machine's NEON, i.e. 128-bit — will be wider on
  AVX2/AVX512 amd64 hardware). This means "4-wide vs 8-wide" is not a
  build-time code choice the way it would be with `archsimd`'s
  `Float32x4`/`Float32x8` types — the code is written once against
  `Float32s` and the runtime vector width follows the hardware. The
  "start 4-wide, design for 8-wide later" decision still applies in
  spirit: validate correctness assuming a 4-wide vector (matches this
  dev machine), but the abstraction naturally scales to wider hardware
  without a rewrite.
- Fallback for any op the `simd` package doesn't yet cover:
  `avo`-generated AVX2 assembly (amd64 build only — this project's dev
  machine is arm64, so `avo` fallback code paths cannot be tested locally
  and are lower priority than originally planned).
- All SIMD calls are isolated behind a small internal interface
  (`simdops` package or similar) specifically so that API churn in the
  still-RC `simd` package (1.27 is not yet a stable release as of
  2026-08-12) is contained to one place.
- 8-wide widening as a "stretch goal" is superseded by the above — since
  `Float32s` already tracks hardware width, there's no separate widening
  step to do. The stretch goal becomes: verify the code also runs
  correctly (not just compiles) on amd64/AVX-width hardware, which this
  arm64 dev machine cannot do directly (CI or a borrowed x86 box needed).

## Toolchain verification (2026-08-12)

Performed before scaffolding, results:
- System default `go` (`/usr/local/go`, on PATH) is **1.24.4** — too old,
  do not use for this project.
- Homebrew has `go@1.26.1` installed (`/opt/homebrew/opt/go@1.26/bin/go`)
  but its `simd/archsimd` package is amd64-only and unusable on this
  arm64 machine (confirmed: package imports but exposes no
  usable float vector types/methods on arm64 build).
- **Go 1.27rc1** obtained via the official `golang.org/dl` mechanism:
  `go install golang.org/dl/go1.27rc1@latest && go1.27rc1 download`.
  Installed to `~/sdk/go1.27rc1`. This is the toolchain to use for this
  project.
- Smoke test: `GOEXPERIMENT=simd go1.27rc1 run .` with a program calling
  `simd.LoadFloat32s`/`.Add`/`.Store` compiled and ran correctly on
  darwin/arm64, vector length 4. Confirms the primary SIMD strategy is
  viable on this dev machine today.

## Build phases

1. **Scalar reference path tracer** (spheres only) — correctness baseline,
   no SIMD yet.
2. **OBJ loading + scalar BVH + scalar triangle intersection** — extend
   baseline to real meshes.
3. **SIMD ray-packet infrastructure** (`RayPacket4`, SIMD slab test, SIMD
   Möller–Trumbore) — prove SIMD correctness against the scalar oracle on
   simple scenes.
4. **SIMD-integrated path tracer** (packet-parallel bounces, Russian
   roulette) — full pipeline, benchmark vs scalar.
5. **(Stretch)** 8-wide packets, NEE/MIS for reduced noise, basic
   multithreading across packets (goroutines over independent packets).

## Testing / verification approach

- Pixel-diff scalar output against SIMD output on fixed-seed, low-sample
  renders — should match within float epsilon.
- `go test -bench` microbenchmarks on the slab test and triangle
  intersection specifically, scalar vs SIMD, to produce the headline
  speedup number.
- Full-pipeline render comparison (scalar vs SIMD) on at least one
  sphere-only scene and one mesh scene.

## Risks

- **Go toolchain requirement**: this machine currently has **Go 1.24.4**
  installed — short of the 1.26 needed for `GOEXPERIMENT=simd`. Upgrading
  the Go toolchain is a prerequisite for phase 3 onward; phases 1–2 (scalar
  work) don't need it and can start immediately.
- **Experimental API churn**: `simd`/`archsimd` changed its API between Go
  1.26 and the 1.27 RC and may change again before it stabilizes. Mitigated
  by the `simdops` isolation layer above.
- **No prior art**: since no existing Go project does this, there's no
  reference implementation to lean on for the SIMD-specific parts — budget
  extra time for phases 3–4 versus a project with existing examples to
  follow.

## Benchmark results (2026-08-12/13, Apple M4, NEON width 4)

Measured after the allocation-optimization pass (see
`cmd/raytracer/bench_test.go` and its commit history for exact
numbers):

| Benchmark | Scalar | SIMD | Result |
|---|---|---|---|
| Sphere intersection (raw) | ~157-203µs | ~133-167µs | SIMD ~1.2x faster |
| Triangle intersection (raw, real 12-tri cube) | ~5.9ms | ~1.6ms | SIMD ~3.6x faster |
| Full render, sphere (1920x1080, spp32, real CLI) | 1.89s | 1.81s | SIMD ~1.05x faster |
| Full render, cube (1920x1080, spp32, real CLI) | 1.58s | 3.19s | **SIMD ~2x SLOWER** |

**Key finding: raw intersection math is a clear, real SIMD win, but
the mesh render doesn't realize it.** Root-caused in two stages:
1. First pass found the SIMD mesh path allocating ~1MB/22k allocations
   per render (vs scalar's ~9KB/6 allocs) - `maskToFlags` and other
   scratch slices were being allocated fresh inside the innermost
   per-triangle, per-packet loop. Fixed by hoisting all scratch
   buffers into a `simdScratch` struct allocated once per render
   (see `cmd/raytracer/simd_render.go`). This closed the gap for the
   sphere scene entirely.
2. The mesh scene gap persisted even after the allocation fix. Cause:
   `simdShadeMesh`'s brute-force per-triangle loop does real
   additional SIMD/scalar bookkeeping per triangle (3 `IfElse` calls
   to track closest barycentric u/v/t, plus a scalar per-lane loop to
   record which triangle currently wins) - for a 12-triangle cube,
   this fixed per-triangle overhead now outweighs the intersection
   math savings, even though the intersection math alone is ~3.6x
   faster in isolation.

**Conclusion: brute-force SIMD triangle intersection is not enough on
its own — a SIMD BVH is necessary, not optional,** to get a net win on
real meshes. This was already the plan (see Architecture above) but
is now empirically confirmed rather than assumed: the fix is pruning
most of the 12 (or more, for a real mesh) triangles per ray via tree
traversal, the same way the scalar BVH already does, instead of
testing all of them on every ray.

**2026-08-15: SIMD BVH implemented, confirming the above.** Added
`simdBoxHit` (packet-vs-AABB slab test) and `simdBVHTraverse`
(recursive SIMD traversal over the *existing* scalar `internal/bvh`
tree - reused as-is, not rebuilt as a wide BVH4; `bvh.Node` has no
`simd.Float32s` fields so it crosses the `cmd/raytracer` package
boundary safely). One SIMD box test per internal node prunes an
entire subtree whenever no ray in the packet can possibly hit it;
leaves fall back to the same per-triangle SIMD intersection as
before, just over far fewer triangles per ray.

Result: full reversal, not just a partial recovery. Cube render
(1920x1080, spp32, real CLI wall-clock) went from **SIMD ~2x SLOWER**
(3.19s vs 1.58s scalar, brute-force) to **SIMD ~1.8x FASTER** (1.19s
vs 2.15s scalar, BVH-pruned). Correctness verified via
`TestSIMDBVHMatchesScalar` (50 iterations of random ray packets
against a 121-triangle grid mesh, oracle-checked against
`bvh.Node.Hit`) and a byte-identical render output vs the pre-BVH
version. Note this is still a **binary** BVH traversed with SIMD ray
packets (SIMD across rays, not across box children) - a true wide
BVH4 node (SIMD across 4 child boxes too) is the natural next
refinement but wasn't necessary to get this result.

## Explicitly out of scope (v1)

- GPU/Vulkan ray tracing (`go-vk` or similar) — noted as a pragmatic
  fallback if `simd`/`archsimd` proves unworkable, not part of the plan.
- cgo/Embree bindings — rejected, defeats the purpose of the exercise.
- Bidirectional path tracing, MIS, spectral rendering, volumetrics.
- Packet re-sorting / stream tracing for divergence handling.
