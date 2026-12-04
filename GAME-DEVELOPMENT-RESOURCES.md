# Free game development resources

Reusable reference for browser-based 3D games. Links are upstream resources, not vendored code or installed dependencies.

| Resource | Purpose | License / notes |
|---|---|---|
| [Three.js](https://github.com/mrdoob/three.js) | Rendering, cameras, GLTF loading | MIT; npm three |
| [Rapier](https://github.com/dimforge/rapier/tree/master/typescript) | Physics, collision, character controller | Apache-2.0; npm @dimforge/rapier3d-compat; old rapier.js repository archived |
| [Colyseus](https://github.com/colyseus/colyseus) | Authoritative private multiplayer | MIT; hosting may cost money |
| [Blender](https://github.com/blender/blender) | Modeling, animation, GLB export | GPL; use as external authoring tool |
| [Vite](https://github.com/vitejs/vite) | Development and production build | MIT |
| [Vitest](https://github.com/vitest-dev/vitest) | Unit tests | MIT |
| [Playwright](https://github.com/microsoft/playwright) | Browser testing | Apache-2.0 |
| [glTF Transform](https://github.com/donmccurdy/glTF-Transform) | Optimize GLB models | MIT |
| [Howler.js](https://github.com/goldfire/howler.js) | Game audio | MIT |
| [three-mesh-bvh](https://github.com/gkjohnson/three-mesh-bvh) | Accelerated mesh queries | MIT |
| [Kenney](https://kenney.nl/assets) | Town, vehicles, UI, audio | Check pack license; many CC0 |
| [Quaternius](https://quaternius.com/) | Rigged characters, animals, animation | CC0 or QAL by pack; do not redistribute restricted source assets |
| [Poly Haven](https://polyhaven.com/) | HDRIs, textures and models | CC0 assets |
| [ambientCG](https://ambientcg.com/) | Materials and textures | CC0 assets |

## Integration rules

Use package dependencies rather than forks unless engine modifications are needed. Pin tested versions and commit lockfiles in each game project. Verify upstream licenses and retain notices before shipping. Keep an asset manifest with source URL, author, pack license and modifications. Do not commit paid or redistribution-restricted assets to this public repository. Review third-party code before executing it.

## Suggested development sequence

Three.js + Vite first, Rapier for collisions, GLB assets from Blender or licensed packs, Vitest for session rules, Playwright for actual input and browser tests. Add Colyseus only after server-side parental authorization, session expiry, daily quotas and private-room access checks are designed and tested. No public chat, ads, tracking or unrestricted user-generated content in child-facing builds. Local timers are not tamper-proof.

Use the existing threejs-game-director, gameplay, graphics, UI, debug and QA skills in this repository as development guidance. No paid services are required for these core tools; hosting and optional services may incur costs.
