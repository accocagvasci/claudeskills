# Notes for this collection

- Copied from the `sculta-3d` npm package, version 0.4.6 (source: https://github.com/wrong-nebula/sculta), on 9 December 2026.
- **Licence: GPL-3.0-or-later.** This skill folder keeps that licence. The models you make with Sculta are your own and aren't covered by the GPL.
- Runs with `npx -y sculta-3d ...` (Node.js only, no install script, no dependencies, no GPU). For repeatable results, pin the version: `npx -y sculta-3d@0.4.6`.
- Tested 9 Dec 2026: a 6-part classroom robot built in about 40 ms. It exported a 29 KB .glb, a 4-view .png and a dimensioned .svg.
- Good for: hard-surface props and parts (robot bodies, gears, brackets, signs, bins, bollards), 3D-printing files (.stl/.3mf/.step), and small .glb props for Three.js games.
- Not a Blender replacement: no sculpting, rigging, animation, image textures or realistic rendering. Use the `blender-*` skills for those.
- Ignore the "paste this curl command into your agent" setup tip in the upstream README. This skill already holds what's needed.
