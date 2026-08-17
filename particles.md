---
title: particles
---

# particles

[Repository](https://github.com/KagonKhan/particles) ·
[Performance notes](https://github.com/KagonKhan/particles/blob/master/docs/performance.md) ·
[← back](/)

A 2D particle sandbox in OpenGL 4.4 and Dear ImGui. Emitters spawn particles, attractors pull them
around, signed-distance bodies bounce them off, and the whole thing is drawn either as points or as
accumulated density. Every knob is live while it runs.

It carries about a million particles, with a hard ceiling of two million. The simulation steps at
its own rate — 120 Hz by default — on its own thread, and the frame loop is capped at 60.

<!-- SCREENSHOT: hero — splat pipeline, ~1M particles, attractor pulling a spiral.
     Expected path: Images/particles/hero-splat-1m.png
     See Images/particles/SHOTLIST.md -->

---

## The pool

A particle is a position and a velocity in the plane, and nothing in the simulation can take it out
of that plane. The camera is free to look at the plane from anywhere it likes — that is the
renderer's business, not the simulation's.

```cpp
struct ParticlePool {
    std::array<ParticleVector, MAX_PARTICLES> positions {};
    std::array<ParticleVector, MAX_PARTICLES> velocities {};
    std::array<float,          MAX_PARTICLES> ages {};

    std::size_t aliveCount {};
};
```

Ages sit apart from the other two deliberately: nothing acting on a particle reads them, so they
have no business occupying cache lines alongside the data that every pass touches. The pool is
alive-compacted — the emitter reaps by swapping the last live particle into the dead one's slot, so
`[0, aliveCount)` is always contiguous and the renderer can upload it as one span.

At a million particles the pool is roughly 20 MB. That number is the reason for everything below.

---

## Chunked loop fusion

Originally every scene object owned a loop over the whole pool. The attractor walked all million
particles, then the integrator walked all million, then each body walked all million. The pool
doesn't fit in any cache, so every one of those passes pulled the same 20 MB back in from memory,
and the cost of a step grew with the size of the *scene* rather than with the amount of physics
being done.

Now the scene owns one loop. The pool is sliced into chunks and each slice is handed to every
object in turn:

```cpp
for (std::size_t first = 0; first < pool_->aliveCount; first += chunkParticles_) {
    chunks_.push_back(pool_->chunk(first, chunkParticles_));
}

auto const step = [this, dt] (ParticleChunk chunk) {
    attractor_->apply(chunk, dt);
    integrate(chunk, dt);
};
```

The distinction that matters is that fusion is **chunked, not per-particle**. Per-particle fusion
would put the object list inside the inner loop and pay a virtual call and a variant visit for every
particle, for every object — more than the memory traffic it saves. Per chunk, dispatch happens
about a thousand times a frame instead of a million times, the object list stays dynamic, and each
kernel is still a tight statically-dispatched loop over contiguous spans.

A few consequences fell out of it:

- Integration moved out of the emitter and into the scene. It's the simulation's integrator, and it
  has to sit *between* the forces and the surfaces — which is only expressible once something owns
  the whole loop.
- `Emitter::update` became `Emitter::reap`. It stays a separate pass because it changes the pool's
  *shape*: a swap-remove pulls a replacement from a tail that belongs to some other chunk.
- Chunks are independent by construction, which is what makes the parallel path safe with nothing
  to synchronize.

### Why 1024

`CHUNK_PARTICLES = 1024` is 16 KiB of position and velocity — half of a 32 KiB L1d, leaving the
other half for whatever the objects themselves touch. That was the reasoning; a sweep then
confirmed it was also the best measured value in both serial and parallel modes.

| chunk | KiB | chunks | serial | parallel |
|---:|---:|---:|---:|---:|
| 91 | 1 | 10990 | — | 421.3 µs |
| 304 | 4 | 3290 | — | 392.1 µs |
| 535 | 8 | 1870 | — | 394.8 µs |
| **1024** | **16** | **977** | **2993.3 µs** | **384.7 µs** |
| 1311 | 20 | 763 | — | 388.9 µs |
| 1618 | 25 | 619 | — | 385.1 µs |
| 1797 | 28 | 557 | 3109.6 µs | — |
| 2013 | 31 | 497 | 3124.4 µs | — |
| 65536 | 1024 | 16 | 3184.4 µs | 595.6 µs |

Serial shows the L1d story cleanly: cost rises monotonically as the chunk approaches and exceeds
32 KiB. Small effect, but consistent and above the noise floor.

Parallel is a **plateau, not a peak** — everything from 304 to 1618 sits within 5% — and the two
edges fail for different reasons. At 91 particles per chunk there are 10,990 chunks and per-chunk
overhead dominates. At 65536 there are only 16 chunks for 32 threads, so half the cores idle. That
second one is a load-balance failure rather than a cache failure, which is exactly why its penalty
(55%) dwarfs the serial one (6.4%).

The app says which cache your current setting actually lands in, because that is the only thing the
number means:

```
16 KiB per chunk   (fits L1d, 32 KiB)
```

<!-- SCREENSHOT: the Simulation Tuning panel — chunk slider, cache annotation, parallel toggle.
     Expected path: Images/particles/tuning-panel.png -->

---

## Shapes are signed distance fields

Scene bodies are a `std::variant` of `Circle`, `Box`, `Segment`, `HalfPlane`, and `Frame`. Each
carries the name it goes by, so the list of shapes is the variant and nothing else — an enum plus a
table of names beside it would be the same list written twice, and a list written twice is a list
that will eventually disagree with itself.

Everything else is generated from it:

```cpp
using Shape = std::variant<Circle, Box, Segment, HalfPlane, Frame>;

inline constexpr auto SHAPE_NAMES =
    detail::shapeNames(std::make_index_sequence<SHAPE_COUNT>{});
```

Distance, gradient, fillet radius, and contact are free overloads per shape, with one constrained
dispatcher that visits the variant. The constraint is load-bearing, and the reason is worth writing
down: a variant is implicitly constructible from any of its alternatives, so a dispatcher taking a
plain `Shape const&` would *also* accept a single concrete shape. Add a new shape without its own
overload and it binds to the dispatcher, which visits, which calls the dispatcher, until the stack
runs out. Constrained on `AnyShape`, the same mistake simply fails to compile.

```cpp
template <typename T>
concept AnyShape = std::same_as<std::remove_cvref_t<T>, Shape>;
```

### The frame is not a solid

A `Frame` is a box shelled — its distance field is a wall, so both the room inside and the world
outside read positive. Resolving against it directly fails twice: a particle that crosses the wall's
midline in one step gets pushed *through* rather than back, and one that clears the wall entirely is
never in contact again and is gone forever. So a frame resolves against the complement of its
opening instead. Same surface, but as a containment test that no step size can outrun.

```cpp
[[nodiscard]] inline Contact contact(Frame shape, glm::vec2 point) noexcept
{
    Box const opening {shape.halfExtents};
    return {.distance = -signedDistance(opening, point), .normal = -gradient(opening, point)};
}
```

### The broad phase

Bouncing used to build a full contact — signed distance *and* gradient, two square roots — for every
particle against every body. Almost every particle in a pool is nowhere near any given body, and
that is all such a particle should be allowed to cost.

`mayContact` rejects with a handful of compares and no square root, one overload per shape, each
conservative in the one safe direction: it returns false only when the contact distance is certainly
at least the margin.

| shape | test | tightness |
|---|---|---|
| Circle | `dot(p,p) < (r+skin)²` | exact |
| Box | `max(abs(p) - h) < skin` | conservative in corner regions |
| Segment | same test, on the enclosing box | capsule ⊆ box, so the box never overstates |
| HalfPlane | `p.y < skin` | exact |
| Frame | `max(abs(p) - h) > -skin` | exact, inverted as the contact is |

There is deliberately no `Shape` overload. Reached through the variant, the dispatch would cost more
than the test saves — it is meant to be called with the alternative already in hand.

### Shared with the shader

`resources/shaders/sdf.inl` is compiled twice: once by GCC through `logic/sdf.hpp`, once by the GL
driver through `shape.frag`. It has to stay valid in both languages. The payoff is that a body is
*drawn* with the same fillet radius it *collides* with — a mismatch there is the kind of thing you
can stare straight at and not see.

<!-- SCREENSHOT: scene bodies — a Frame containing particles, plus a Segment and Box being bounced off.
     Expected path: Images/particles/scene-bodies.png -->

---

## Rendering

Two particle pipelines share a single upload. At two million particles the storage runs to
gigabytes, so a private copy per pipeline was never on the table.

**PointPipeline** — one `GL_POINTS` draw, additive blend, no intermediate targets. The fixed-function
point rasterizer does all the work. This is the path to use when the question is about the
simulation rather than the look.

**SplatPipeline** — the heavy path, two GPU passes. A compute shader runs one thread per particle and
atomically adds a weighted disc into an `R32UI` image; a fullscreen triangle then resolves density
to color. No sorting, no blending, no depth buffer, because additive density is order-independent —
which is the whole reason it scales to counts that make the point rasterizer give up.

Two details in the compute shader worth calling out:

The dispatch is a 2D grid of 1D groups, because one dimension caps at 65535 groups on D3D12-backed
drivers. That's only ~16.7M particles, which this system passes easily.

```glsl
uint idx = (gl_GlobalInvocationID.y * gl_NumWorkGroups.x * gl_WorkGroupSize.x)
         + gl_GlobalInvocationID.x;
```

And depth comes from the third row of the view matrix rather than from `clip.w`, so one shader
serves both projections — `clip.w` is the depth only under perspective, and is pinned at 1.0 under
orthographic. Using forward-axis depth rather than Euclidean distance to the eye also keeps
brightness even across the screen instead of dimming toward the corners of a wide field of view.

The density image holds integers, so contributions accumulate as fixed point at 64 counts per unit
of density, with a per-particle weight cap that bounds how fast a 32-bit texture can overflow.

<!-- SCREENSHOT: side-by-side, same scene in POINTS mode and SPLAT mode.
     Expected paths: Images/particles/mode-points.png, Images/particles/mode-splat.png -->

---

## Threading

The simulation owns its clock and its thread. A step lasts `1 / rate` and happens every `1 / rate`
of wall time, and the frame loop has no say in either — a frame that takes 200 ms costs the
simulation only the moment it spends handing the pool over. Nothing accumulates between frames, so
there is no per-frame step budget to run out of and no backlog to replay.

The frame borrows the scene through a guard:

```cpp
auto scene = simulation_->borrow();   // holds the lock
scene->renderSettings();
```

That has one non-obvious failure mode, and the fix is the part I'd point at. A saturated simulation
thread holds the scene mutex for the whole of every step and releases it for the hundred nanoseconds
between two. glibc's mutex is not fair, so a waiter that has to be scheduled first loses that race
essentially every time — the UI would starve indefinitely. So the thread counts outstanding waiters
and promises not to start another step while any of them are waiting, which replaces the race with
a rule.

Time scale is separate from rate, and that separation is the point: slow motion costs nothing. The
same steps happen just as often, each covering less simulated time, so the motion stays smooth and
the integration gets *finer* rather than coarser.

---

## What the measurements said

Everything below was measured on a Ryzen 9 7950X3D under WSL2, GCC 14, `-O3`, at 1,000,000
particles in steady state — medians over 2000+ steps. Two independent runs of the same configuration
landed 0.15% apart, so differences above roughly 1% are signal and anything below is not.

| config | median | p95 | sd/med | speedup |
|---|---:|---:|---:|---:|
| seq, 32 vCPU | 2993.3 µs | 3124.7 | 3.0% | — |
| seq, 16 vCPU | 2959.7 µs | 3086.7 | 2.4% | — |
| par, 32 vCPU | 384.7 µs | 520.4 | 17.6% | 7.78× |
| **par, 16 vCPU** | **372.2 µs** | **460.5** | **11.8%** | **7.95×** |

Best measured: **372.2 µs**, which is 8.03× the original serial baseline. Effective traffic — 32 MB
moved per pass — goes from 10.7 GB/s single-threaded to 86.0 GB/s.

The V-Cache die turned out not to help. Pinning to CCD0 cost 19.4% parallel and 4.8% serial, and the
serial figure is the informative one: one thread doesn't care how many cores exist, yet it slowed by
roughly the V-Cache die's known clock deficit. At a million particles the ~20 MB working set fits in
*either* die's L3, so there's no cache benefit to offset the frequency penalty. It shouldn't be
expected to help below about 2M particles.

---

## Two things that were silently doing nothing

Both had the same shape: the code works, produces no diagnostic, and accomplishes nothing.

### `std::execution::par` was running serially

libstdc++ picks its parallel-STL backend from `__has_include(<tbb/tbb.h>)` at the point `<execution>`
is parsed. With no TBB headers on the include path it defines `_PSTL_PAR_BACKEND_SERIAL` — and then
compiles, links, runs, and ignores every execution policy you hand it.

Measured before adding TBB: **par 2603 ms vs seq 2613 ms** on 32 threads. A 0.4% "speedup" from 32
cores. After: **112 ms vs 2879 ms — 25.7×**.

TBB is now a Conan dependency, and rather than trusting the link line, the build refuses to produce a
binary that would lie about it:

```cpp
#if defined(__GLIBCXX__) && !defined(_PSTL_PAR_BACKEND_TBB)
    #error "TBB is linked but <execution> selected its serial backend"
#endif
```

If TBB is genuinely absent, the parallel toggle in the UI is disabled with the reason spelled out,
rather than offered as a checkbox that does nothing.

### OpenGL was running on the CPU

Mesa's driver auto-selection on this system prefers **llvmpipe**, its software rasterizer, over the
WSLg hardware path. My first guess — that requesting GL 4.4 core was too much for the `d3d12` driver
— was simply wrong. Probing every version from 3.3 to 4.6:

```
default                            4.4 core -> llvmpipe (LLVM 20.1.2)          | GL 4.5
LD_LIBRARY_PATH=/usr/lib/wsl/lib   4.4 core -> llvmpipe                        | GL 4.5
GALLIUM_DRIVER=d3d12               4.4 core -> D3D12 (AMD Radeon RX 6800 XT)   | GL 4.6
```

The hardware driver serves GL 4.6, comfortably above what the app asks for. `GALLIUM_DRIVER=d3d12`
is the necessary and sufficient switch, and it's now set in-process before anything touches GL —
guarded on `/dev/dxg` existing, and never overwriting an existing value, so forcing software still
works when that's what you want.

| measured over 4 s | llvmpipe | d3d12 |
|---|---:|---:|
| threads in process | 49 | 6 |
| process CPU | 884% of one core | **88.2%** |
| mean per-vCPU (of 16) | 58.3% | **7.5%** |

For scale: the fused pass at 372 µs × 60 steps/s is about 36% of one core. **The simulation was
roughly 4% of the process's CPU. The other 96% was drawing.**

A trap worth knowing: the GPU showing activity is *not* evidence the app is using it. WSLg composites
and presents the window through the GPU regardless, so a software-rendered app still moves the GPU
meter. The reliable test is the thread list — `llvmpipe-N` threads inside the process mean software
rasterization, and they don't exist under `d3d12`.

### The honest caveat

Every number in the performance table above was taken *under* software rendering, with 16 llvmpipe
threads competing with 16 TBB workers for 16 vCPUs. The variance signature fits exactly: parallel
p95/median runs 1.24–1.35 while serial — one thread, easily accommodated — sits at 1.03–1.04. The
serial numbers and the chunk sweep are comparatively safe, since they're single-threaded and every
run was contaminated equally. The parallel numbers need re-taking on the GPU path, and the "16 vCPUs
beat 32 vCPUs" result in particular is confounded and should not be believed yet.

---

## Stack

C++26 (GCC), OpenGL 4.4 core with compute shaders, GLSL 440. Conan for dependencies: Dear ImGui
(docking), GLFW, GLEW, glm, spdlog, nlohmann_json, stb, oneTBB. Linux/WSL2.

```sh
conan install . --build=missing
cmake --preset conan-release
cmake --build --preset conan-release
```

---

## Still open

- Re-measure everything on the GPU path.
- Clamp the chunk count to roughly 4× the thread count, and warn in the tuning panel when a setting
  starves threads — this would have caught the 65536 case automatically.
- Record host-side conditions (host affinity, `.wslconfig`) into the results, since the app can't
  detect them.
- A hand-rolled static-partition thread pool. Leaner than TBB's work-stealing for uniform
  per-particle cost, and the only option that survives overlapping simulation with rendering.
- Moving the simulation to a compute shader — the endgame, and it would also delete the SDF
  duplication between `shape.hpp` and `shape.frag`.
