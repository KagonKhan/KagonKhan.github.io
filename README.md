# Projects

Mostly C++, mostly graphics and simulation. The two I'm actively working on are at the top.

**Contents**
- [particles](#particles) — GPU particle sandbox, ~1M particles
- [CARL](#carl) — typed YAML configuration for C++
- [Raytracing](#raytracing) — four attempts, one still going
- [SpaceRanger](#spaceranger) — SFML space shooter
- [GameScriptingEngine](#gamescriptingengine) — automation and scripting
- [Collection](#collection) — smaller and unfinished things

---

## particles

A 2D particle sandbox in OpenGL 4.4 and Dear ImGui. Emitters spawn particles, attractors pull
them around, signed-distance bodies bounce them off, and everything is tunable from panels while
it runs. It holds about a million particles at 120 Hz simulation.

The interesting part isn't the particles, it's what happened when I started measuring. Fusing the
per-object loops into one chunked pass over the pool took the simulation step from **2993 µs to
372 µs**, and the measuring turned up two things that had been quietly doing nothing: the parallel
STL was running serially because libstdc++ picks its backend from a header that wasn't there, and
OpenGL had been running on a software rasterizer the whole time.

**[Full writeup →](/particles.html)** · [Repository](https://github.com/KagonKhan/particles) ·
[Performance notes](https://github.com/KagonKhan/particles/blob/master/docs/performance.md)

<!-- SCREENSHOT: hero shot, splat pipeline at ~1M particles. See Images/particles/SHOTLIST.md -->

---

## CARL

**C**onfiguration **A**nd **R**epresentation **L**ibrary — a C++17 library that maps YAML onto a
tree of strongly-typed C++ objects. You declare the shape of your config as members, call
`parse()`, then `validate()`; missing required fields come back as a list of fully-qualified names
rather than as an exception at the first one.

```cpp
struct ServerConfig : CARL::ConfigGroup {
    CARL::ConfigValue<std::string> host    {"host"};
    CARL::ConfigValue<int>         port    {"port"};
    CARL::ConfigValue<int>         timeout {"timeout", CARL::Default<int>{30}};

    ServerConfig() : CARL::ConfigGroup("server") { registerEntries(host, port, timeout); }
};
```

Custom types need exactly two things — a `YAML::convert<T>` specialization and an `operator<<` —
and both are enforced at compile time with `static_assert` rather than discovered at runtime.
174 test cases.

**[Full writeup →](/carl.html)** · [Repository](https://github.com/KagonKhan/CARL)

---

## Raytracing

Four goes at the same problem, in roughly this order. The first three now live together in the
[raytracing](https://github.com/KagonKhan/raytracing) archive.

**RayTracingCS** — the original, C#, following *The Ray Tracer Challenge* by Jamis Buck. Multiple
light sources, transparency, reflectivity, materials, patterns, plus a vector/matrix library
written from scratch.

![Ray-traced scene with reflective spheres](https://raw.githubusercontent.com/KagonKhan/raytracing/main/RayTracingCS/examples/8.png)

**CompileTimeRayTracer** — the same thing in C++, but at compile time. It worked, and it was not
worth it: a lot of fiddling with compiler stack limits and tracing timeouts to render something
small.

**RayTracerV2** — real-time, with [Dear ImGui](https://github.com/ocornut/imgui) driving an object
editor/picker and an interactable camera. Basic, but interactive.

![Real-time raytracer with ImGui object editor](Images/real-time_raytracing.png)

**[TheFinalRaytracer](https://github.com/KagonKhan/TheFinalRaytracer)** (YARR — Yet Another
Realistic Renderer) — the current one, started after going through *Physically Based Rendering*.
Early days: camera and sphere intersection so far. Same Conan/CMake scaffold that `particles`
uses.

---

## SpaceRanger

A 2D space shooter in SFML, styled after Space Invaders. Natural movement, tracking systems and
collision detection, and a fair number of patterns put to actual use — singletons, commands,
inheritance trees, flyweights, states, factories. Has its own GUI system.

[Project page](https://kagonkhan.github.io/SpaceRanger/) ·
[Repository](https://github.com/KagonKhan/SpaceRanger)

![SpaceRanger gameplay](https://raw.githubusercontent.com/KagonKhan/SpaceRanger/master/examples/ex1.png)

---

## GameScriptingEngine

An automation and scripting tool, written to stop repeating the same clicks (goodbye RSI just to
play some games). [Repository](https://github.com/KagonKhan/GameScriptingEngine).

- an autoclicker,
- a scripting engine — click, mouse move, send keys, sleeps, delays, nested loops — that
  round-trips to and from file,
- a monitor pixel reader,
- a template searcher (OpenCV),
- a snipping tool, which auto-updates the image the pixel reader and template searcher work from,
- a console output widget and a hotkey system.

Scripts are built through a builder:

```cpp
SyncScriptBuilder()
    .send(Keyboard::KEY::I)
    .press(position, 50)
    .send(Keyboard::KEY::I)
    .click(nest_pos)
    .click(animal_pos)
    .setStepDelay(0)
    .loop(new Script(SyncScriptBuilder().click(breed_pos).click(scrap).build()), 10)
    .setStepDelay(delay.count())
    .build()
```

![GameScriptingEngine interface](Images/game_scripting_engine.png)

---

## Collection

Smaller, unfinished, or exploratory work, collected in
[RepoLection](https://github.com/KagonKhan/RepoLection).

| Area | What's in it |
|---|---|
| [AutoHotkey](https://github.com/KagonKhan/RepoLection/tree/main/AHK) | `mousePos` and image finders — enough to build an autoclicker that locates things on screen. |
| [Algorithms](https://github.com/KagonKhan/RepoLection/tree/main/Algorithms) | Data structures, graphs, sorting, challenge solutions. |
| [Audio manipulation](https://github.com/KagonKhan/RepoLection/tree/main/AudioManipulationProject/AudioManipulation) | Wave generation (sine, triangle, saw, rectangular), notes, envelopes, echo, filters. |
| [Concurrency](https://github.com/KagonKhan/RepoLection/tree/main/ConcurrencyInAction) | Working through *C++ Concurrency in Action*. |
| [Design patterns](https://github.com/KagonKhan/RepoLection/tree/main/DesignPatterns) | The usual catalogue, written out rather than read about. |
| [OpenGL](https://github.com/KagonKhan/RepoLection/tree/main/OpenGL) | Working through [Learn OpenGL](https://learnopengl.com/), plus an SDL tutorial version. |
| [Qt](https://github.com/KagonKhan/RepoLection/tree/main/QtProjects) | Assorted Qt experiments. |
| [RegEx](https://github.com/KagonKhan/RepoLection/tree/main/RegEx-practice) | Practice. (A good regex library in C++ when?) |
| [Web applications](https://github.com/KagonKhan/RepoLection/tree/main/WebApps) | Django, Django with Bootstrap, and Flask apps. |
| [Mini games](https://github.com/KagonKhan/RepoLection/tree/main/unfinished-games) | Tetris-style dragging puzzle, checkers, Doodle Jump, Flappy Bird and an IdleOn mining minigame (PyGame), an SFML RPG, and an SFML GUI system. |
