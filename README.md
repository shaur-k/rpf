# The ShaurkNado

---

## 1. Project Philosophy

Build each game to its original paradigm with a small but noticeable twist. Abstract as we go to make a fully complete fun game engine, learning design and development paradigms along the way!

---

## 2. Repo Structure

The idea is to make a monorepo with engine and game, sharing a root CMake build for easy changes while the engine is in active flux.

```bash
rpf/
├── engine/
│   ├── include/engine/
│   ├── src/                   # Engine internals
│   ├── tests/                 # GTest unit tests per system
│   └── CMakeLists.txt         # Builds as static lib: engine::engine
├── game/
│   ├── src/
│   ├── assets/                # Source assets — Git LFS
│   └── CMakeLists.txt         # target_link_libraries(game PRIVATE engine::engine)
├── docs/
├── CMakeLists.txt             # Root: add_subdirectory(engine) add_subdirectory(game)
├── vcpkg.json                 # Shared dependencies
├── CMakePresets.json          # Debug/Release/Sanitize presets
└── .gitattributes             # Git LFS rules
```

Starting out though, there will just be:

```bash
rpf/
├── game/
│		├── include/               # What will theoretically become engine territory
│   ├── src/
│   ├── assets/                # Source assets — Git LFS
│   └── CMakeLists.txt         # target_link_libraries(game PRIVATE engine::engine)
├── docs/
├── CMakeLists.txt             # Root: add_subdirectory(game)
├── vcpkg.json                 # Dependencies
├── CMakePresets.json          # Debug/Release/Sanitize presets
└── .gitattributes             # Git LFS rules
```

---

## 3. Tooling & Dependencies

### Build & Tooling

| Tool | Purpose |
|------|---------|
| CMake 3.25+ | Build system |
| vcpkg | Dependency management via `vcpkg.json` manifest |
| Ninja | Fast build backend |
| clang-format | Code style |
| clang-tidy | Static analysis |
| GTest | Unit testing |
| Tracy | Frame profiler |
| spdlog | Logging |

### Graphics & Windowing

| Lib | Purpose |
|-----|---------|
| Vulkan SDK | Core graphics API |
| GLFW | Window + Vulkan surface on Linux |

We're trying to build as mcuh as is feasibly possible without having to go into crazy funny territory. The small libraries mentioned so far are okay to make life a bit easier, though we should abstract on top of them so we can swap out components if needed outside of the build, style, and static analysis tooling.

## 4. External Resources

Things that I could find helpful~!

### Books

| Book | Where/Why to Read |
|------|-------------|
| *Game Programming Patterns* — Robert Nystrom | Free at gameprogrammingpatterns.com, everything I need |
| *Game Engine Architecture* — Jason Gregory | The technical bible |
| *The Art of Game Design* — Jesse Schell | Design thinking |
| *Real-Time Rendering* — Akenine-Möller et al. | How to render |
| *Real-Time Collision Detection* — Christer Ericson | How to collision |
| *Artificial Intelligence for Games* — Millington & Funge | How to AI |
| *Game Feel* — Steve Swink | Input Latency thoughts |
| *Racing the Beam* — Montfort & Bogost | Essential for understanding raster hardware |
| *The Ultimate History of Video Games* — Steven Kent | Historical context on some of the games! |
| *Hackers* — Steven Levy | Cultural context for the 1960s–1980s era |
| *Thinking in Systems* — Donella Meadows | Systems design |
| *Procedural Content Generation in Games* | Free online |
| *Nature of Code* — Daniel Shiffman | Physics concepts + free online |
| *Multiplayer Game Programming* — Glazer & Madhav | for... well multiplayer |

### Talks (GDC Vault — free)

| Talk |
|------|
| Naughty Dog: Parallelizing the Naughty Dog Engine (GDC 2015) |
| Frostbite: FrameGraph (GDC 2017) |
| id Software: Doom Eternal Engine (GDC 2020) |

### Websites

| Site | Why to read |
|------|---------|
| gameprogrammingpatterns.com | Free full text of Game Programming Patterns |
| gafferongames.com | Glenn Fiedler writes about game loops, physics, networking |
| redblobgames.com | Amit Patel writes about grids, pathfinding, spatial data |
| vkguide.dev | Vulkan from scratch |
| vulkan-tutorial.com | Complementary Vulkan reference |
| learnopengl.com | Graphics concepts excellent for Vulkan (it's gonna be hard sob) |

### Libraries

| Library | Why to read |
|---------|-------------------|
| EnTT | Sparse-set ECS reference implementation |
| Jolt Physics | Constraint solver and broadphase architecture |
| BGFX | Render abstraction layer for working with Graphics APIs |
