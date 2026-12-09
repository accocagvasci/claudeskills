---
name: game-engine-libraries
description: "Pick and integrate proven open-source game libraries (Jolt physics, Recast navigation, meshoptimizer, FastNoise, Effekseer, Material Maker and others) in any game, simulator or 3D project, whether browser/Three.js, Godot or native C++. Use when a project needs rigid-body or vehicle physics, NPC/pedestrian pathfinding or crowds, mesh or GLB optimisation, procedural terrain or noise, particle effects, procedural textures, big terrains, voxel worlds or character animation."
---

# Game engine libraries

A vetted shortlist of open-source libraries from big commercial games. Use it to choose a library when a project
needs one of the systems below. **Add only what the project needs now.** A library with no current job is weight and
risk, not a feature.

## Step 1: match the library to the project's platform

Most of these are C++ or Godot plugins. Browser projects (Three.js, Vite, TypeScript) can only use the ones with a
web build. Check the platform column before you suggest anything.

| Need | Library | Browser / Three.js | Godot 4 | Native C++ | Licence |
|---|---|---|---|---|---|
| Rigid bodies, collisions, **vehicles** (wheels, suspension, gearbox) | [Jolt Physics](https://github.com/jrouwe/JoltPhysics) | **Yes**: npm `jolt-physics` ([JoltPhysics.js](https://github.com/jrouwe/JoltPhysics.js), WASM) | Yes (built into Godot 4.4+ as an option) | Yes | MIT |
| NPC / pedestrian pathfinding, navmesh, **crowds with avoidance** | [Recast Navigation](https://github.com/recastnavigation/recastnavigation) | **Yes**: npm `@recast-navigation/core` + `@recast-navigation/three` ([recast-navigation-js](https://github.com/isaac-mason/recast-navigation-js), WASM) | Godot has its own (built on Recast) | Yes | zlib (JS port MIT) |
| Shrink and speed up meshes / GLB files | [meshoptimizer](https://github.com/zeux/meshoptimizer) | **Yes**: CLI `npx gltfpack`; three.js ships `MeshoptDecoder`; npm `meshoptimizer` | Use gltfpack on assets before import | Yes | MIT |
| Procedural terrain, noise for textures, placement | [FastNoise2](https://github.com/Auburn/FastNoise2) | Use **FastNoise Lite** instead: npm `fastnoise-lite` (FastNoise2 is C++ only) | FastNoiseLite is built into Godot | Yes (SIMD, node editor) | MIT |
| Particles: smoke, sparks, rain, magic, explosions | [Effekseer](https://github.com/effekseer/Effekseer) | Possible: [EffekseerForWebGL](https://github.com/effekseer/EffekseerForWebGL) (not on npm; vendor its build). For simple effects, three.js `Points`/instancing is often enough | Plugin available | Yes | MIT |
| Procedural PBR textures (asphalt, grass, brick) | [Material Maker](https://github.com/RodZill4/material-maker) | **Authoring tool only**: export PNG maps, then load them as normal textures | Same | n/a | MIT |
| Huge sculpted terrain with LOD and foliage | [Terrain3D](https://github.com/TokisanGames/Terrain3D) | **No** (Godot only) | Yes | n/a | MIT |
| Diggable / destructible voxel worlds, caves | [Voxel Tools](https://github.com/Zylann/godot_voxel) | **No** (Godot only, needs a custom Godot build) | Yes | n/a | MIT |
| Skeletal animation playback and blending | [ozz-animation](https://github.com/guillaumeblanc/ozz-animation) | **No**: use three.js `AnimationMixer` | Use Godot `AnimationTree` | Yes | MIT |
| Cross-platform renderer for a custom engine | [The Forge](https://github.com/ConfettiFX/The-Forge) | **No** | No | Yes (large; only for a hand-built engine) | Apache-2.0 |

Browser extras that pair with these: `three-mesh-bvh` (fast raycasts and collision against static meshes),
`@gltf-transform/core` (scripted GLB pipelines), `@dimforge/rapier3d-compat` (simpler physics alternative to Jolt).

## Step 2: decide whether the project needs it now

Ask what the library would *replace or enable*:

- **Physics.** If the project already has tuned, tested custom physics, don't swap it in mid-project. Bring Jolt in
  for a new need the current code can't handle: 3D terrain and hills, car-to-car contacts, stacked or knockable props.
  Put it behind the project's existing physics interface so tests still run. **Jolt vs Rapier:** Jolt has a full
  wheeled-vehicle controller (suspension, differential, gearbox, anti-roll) and is used in AAA games. Rapier's
  TypeScript API is smaller and simpler. Use Jolt for vehicles and simulators, Rapier for simple arcade collisions.
- **Navigation.** Hand-made graphs (road lanes, footpath nodes) are better for agents on fixed routes. Use Recast when
  agents must walk anywhere on open ground (plazas, car parks, campuses, buildings) or need crowd avoidance.
- **meshoptimizer.** Only useful once the project loads GLB/glTF files. Fully procedural geometry doesn't need it.
- **Noise.** Use it for heightmaps, terrain variation, cloud and dirt masks and scattering trees, all seeded so results
  repeat.
- **Godot-only tools** (Terrain3D, Voxel Tools) mean picking Godot as the engine. Never port a Three.js project for one.

## Step 3: integrate safely

1. Install the **npm package** at a pinned version and commit the lockfile. Don't fork or vendor the source unless you
   must change the engine.
2. WASM libraries load asynchronously: `await` the init before the game loop starts, and show a loading state.
3. Keep the library behind a small adapter (`PhysicsWorld`, `NavService`) so game code and unit tests don't depend on
   it directly. Keep a deterministic fixed timestep for physics.
4. Free WASM objects you create (`Jolt.destroy(obj)`, `navMesh.destroy()`) or memory will leak.
5. Check the bundle-size and load-time cost. Offer a fallback or a Low setting for school laptops and integrated
   graphics.
6. Record the library, version, licence and URL in the project's licence or third-party notices file.
7. Test: unit tests for the adapter, then a browser run (Playwright) that checks the page loads with no console errors.

## Project notes

- **Browser simulators (for example a driving simulator):** strongest candidates are Jolt (later vehicle/terrain
  physics), Recast (open-area pedestrians), meshoptimizer (once GLB assets arrive) and FastNoise Lite (hills and
  terrain).
- **Robot and coding labs:** Jolt for pushable objects and realistic bumps. Recast is rarely needed (missions use
  set paths).
- **Minecraft-style or diggable worlds:** Voxel Tools in Godot. In a browser, write your own chunk mesher and use
  FastNoise Lite.
- **Animated characters:** three.js `AnimationMixer` with GLB clips, compressed with gltfpack.
