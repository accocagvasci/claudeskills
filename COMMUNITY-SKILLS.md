# Community skills: design, 3D, games and simulation

These skills were copied from other people's open-source GitHub repos into this one. They cover **web and UI design**, **video editing**, **technical illustration**, **design review**, **building Claude tools**, **M5Stack robotics hardware**, the jobs Fusion 360-style CAD software does (designing parts to 3D print), building 3D games, simulating robots, reverse engineering compiled software, animation and motion video, and 3D with Blender. Each one is described below in plain English, with an example of what you could ask for and how it could be used in class.

> **Before you use them:** community skills are written by individuals (or companies), not Anthropic. Read the `SKILL.md` and any scripts in a folder before using it on school machines. Most need Python, Node, or other free tools installed. They work best in **Claude Code**. In the Claude app you can upload a skill's folder as a custom skill.
>
> **Fusion 360 itself:** Claude has an official **Autodesk Fusion connector** (and one for Blender), so it doesn't need a skill. In Fusion, turn it on under *Preferences → General → API → Fusion MCP Server*, then connect it in the Claude desktop app.

---

## Web and UI design

These were added in November 2026 from a list of design-focused repos. They help Claude build good-looking, accessible web pages and app interfaces instead of generic "AI-looking" ones. Several overlap on purpose — try one, and swap if it doesn't suit. They're most useful for the ICT/web-design side of Digital Technologies, student project websites, slide decks and posters.

> **Heads-up on what some of these need:**
> - **`astryx`** needs its npm packages and CLI installed (`npm i -g @astryxdesign/cli`, plus `@astryxdesign/core` in the project).
> - **`design`** (part of the ui-ux-pro-max set) can generate logos/icons via **paid AI services** (Gemini, Atlas Cloud, MuAPI). Those parts need API keys; the rest of the skill works without them.
> - **`ui-styling`** bundles ~5 MB of fonts so it can do canvas design offline — that's why that folder is large.

### `ui-ux-pro-max` and its set: `design`, `design-system`, `ui-styling`, `brand`, `banner-design`, `slides`
**What they do:** A connected set of UI/UX design skills (80+ styles, colour palettes and font pairings). `ui-ux-pro-max` is the brain that reviews and fixes interfaces; `design` is the all-in-one (brand, tokens, logos, banners, presentations); `design-system` builds design tokens; `ui-styling` does shadcn/Tailwind/canvas styling; `brand` handles voice and identity; `banner-design` makes social/ad/web/print banners; `slides` builds HTML presentations with charts.
**Try asking:** *"Design a clean, accessible landing page for our school robotics club, give me three style options with matching fonts and colours."*
**In class:** web-design units, student project sites, posters and classroom slide decks.
**Licence:** MIT (Next Level Builder).

### `impeccable`
**What it does:** A design critic and polisher. Point it at a website, landing page, dashboard, app UI or component and it reviews, audits, polishes or animates it — the "never misses" design reviewer.
**Try asking:** *"Critique this page's layout, spacing and typography, then fix the worst problems."*
**In class:** teaching students to evaluate and improve their own interface designs against real design standards.
**Licence:** Apache 2.0 (Paul Bakaus).

### `hallmark`
**What it does:** Builds new websites and pages that look deliberately designed rather than AI-generated — strong layout, type and detail from the start.
**Try asking:** *"Build a one-page site introducing our Year 9 robot-mission project that doesn't look like a template."*
**In class:** showing students the difference between a generic page and a crafted one.
**Licence:** MIT (Nutlope / Hallmark contributors).

### `shadcn`
**What it does:** Adds, searches, fixes and composes **shadcn/ui** components (the popular React + Radix + Tailwind component library) in a project.
**Try asking:** *"Add a dialog and a data table from shadcn/ui to this React app and wire them up."*
**In class:** senior web/app development projects using React.
**Needs:** a React/Tailwind project. **Licence:** MIT (shadcn).

### `magic-ui`
**What it does:** Adds and customises **Magic UI** animated components (moving buttons, marquees, effects) in React/Next.js projects, installed through the shadcn registry.
**Try asking:** *"Add an animated gradient hero and a marquee of our sponsors to this Next.js page."*
**In class:** adding polish and motion to student web projects.
**Needs:** a React/Next.js project. **Licence:** MIT (Magic UI).

### `leonardo-colors`
**What it does:** Generates accessible colour palettes with Adobe's Leonardo tool and checks them against WCAG contrast rules, so text stays readable.
**Try asking:** *"Make an accessible colour theme around teal that passes WCAG AA for normal text."*
**In class:** teaching colour contrast and accessibility — a real, checkable standard students can aim for.
**Licence:** Apache 2.0 (Adobe).

### `astryx`
**What it does:** Builds and themes UI using Meta's open **Astryx** design system and component library.
**Try asking:** *"Set up Astryx in this project and build a settings screen using its components."*
**In class:** senior projects, as an example of a professional design system.
**Needs:** the Astryx npm packages and CLI (see heads-up above). **Licence:** MIT (Meta).

---

## Reverse engineering

### `reverse-engineer-anything`
**What it does:** Uses the open-source REA toolset (built on mainstream tools like Frida and Ghidra) to analyse compiled software — native binaries, .NET/Java, Electron/JavaScript apps, firmware and browser targets. It works from shipped artifacts or runtime behaviour to explain how a feature works, compare versions, decompile code, or guide a rebuild.
**Try asking:** *"Work out how this Electron app stores its settings and what its update check sends."*
**Good for:** understanding and debugging your own software, interoperability, learning how things work under the hood, and defensive analysis. Legitimate dual-use — the same skills apply across research, security and curiosity.
**Needs:** the REA tooling (the skill explains setup). **Licence:** MIT (morluto). *Only the general `reverse-engineer-anything` skill was taken; the repo's other `rea-*` skills are for maintaining the REA product itself and aren't included.*

---

## 3D design and CAD (designing physical parts)

### `parametric-3d-printing`
**What it does:** You describe a physical object. Claude designs it as an adjustable ("parametric") 3D model with CadQuery, exports an STL you can print, shows preview images, and keeps changing it with you until it's right.
**Try asking:** *"Design a mount that holds an ultrasonic sensor on the front of our robot. The sensor is 45 × 20 mm and the robot has two M3 holes 30 mm apart."*
**In class:** quick custom parts for robots (sensor mounts, battery holders, cable clips), Gridfinity storage for the lab, and showing students how changing one measurement updates the whole design.
**Needs:** Python 3.10–3.12 and `pip install -r requirements.txt`.
**Licence:** PolyForm **Noncommercial** 1.0.0 (by flowful-ai). Fine for school teaching use; don't use it for paid or commercial work.

### `openscad`
**What it does:** Designs 3D-printable parts as OpenSCAD code. It has a quick mode for simple parts, renders previews so Claude can check its own work, can rebuild a model from an existing STL, and exports for printing.
**Try asking:** *"Make a phone stand at a 60° angle with a slot for the charging cable, then export it as an STL."*
**In class:** OpenSCAD is free and the designs are plain code, so it's a natural bridge between programming and design. Students can read and change the variables themselves.
**Needs:** OpenSCAD installed (free).
**Licence:** MIT (by andreahaku).

### `cad`
**What it does:** The closest to Fusion 360. Designs parts, assemblies and moving mechanisms in build123d Python, shows them live in a browser viewer, and measures, inspects and exports them (STEP, STL, 3MF, GLB, DXF).
**Try asking:** *"Model a two-part gearbox housing for a TT motor with a snap-fit lid, and export the STEP file."*
**In class:** senior design and engineering projects. STEP files open in Fusion 360, so students can carry on editing there.
**Needs:** `uv tool install cad` (the skill explains the setup).
**Licence:** MIT (Thompson Labs / earthtojake, text-to-cad).

### `robot-simulation`
**What it does:** Writes and checks robot description files (URDF, SRDF, MuJoCo MJCF), so a robot designed in CAD can be loaded into a simulator, ROS or MoveIt.
**Try asking:** *"Turn my two-wheeled robot design into a URDF with two driven wheels and a caster, and check it for errors."*
**In class:** the link between designing a robot and simulating it. It pairs with `cad` and `mujoco`.
**Licence:** MIT (Thompson Labs / earthtojake, text-to-cad).

---

## Robot and physics simulation

### `mujoco`
**What it does:** Builds, checks and runs MuJoCo robot scenes (MuJoCo is a free, fast physics simulator). It asks sensible questions and runs checks that catch obvious physics mistakes, such as a robot that falls through the floor or a missing gripper.
**Try asking:** *"Build a MuJoCo scene with a simple robot arm that picks up a cube from a table, then check it's stable."*
**In class:** extension work for strong robotics students, and an introduction to how real robots are tested in simulation before being built.
**Needs:** `pip install mujoco`.
**Licence:** MIT (coolbeevip).

### Webots skills (12 skills that work together)
`webots-core`, `webots-controller-programming`, `webots-sensors`, `webots-actuators`, `webots-world-building`, `webots-physics`, `webots-robots-catalog`, `webots-proto`, `webots-supervisor`, `webots-humans-assets`, `webots-advanced`, `webots-web-deployment`

**What they do:** Help set up Webots (a free robot simulator used in schools and universities), build simulated worlds, and write and debug robot controllers in Python or C. Each skill covers one area (sensors, motors, physics and so on) and hands off to the others.
**Try asking:** *"In Webots, make an e-puck robot follow a black line using its ground sensors, in Python."*
**In class:** Year 9 robotics. Students can practise line-following, obstacle avoidance and maze missions in simulation before using real robots, or when there aren't enough robots to go round. `webots-web-deployment` covers showing simulations in a web browser.
**Needs:** Webots installed (free).
**Licence:** MIT (bowtiedswan).

---

## 3D games

### Three.js game skills (10 skills that work together)
Start with **`threejs-game-director`**. It plans the game and calls on the others as needed:
`threejs-gameplay-systems`, `threejs-aaa-graphics-builder`, `threejs-aaa-vfx-builder` (effects such as sparks, shields and explosions), `threejs-game-ui-designer`, `threejs-debug-profiler`, `threejs-qa-release`, `threejs-3d-generator`, `threejs-image-generator`, `threejs-audio-generator`

**What they do:** Build complete 3D games that run in a web browser with Three.js, from the gameplay through graphics, menus and scoring to bug-fixing and getting it ready to share.
**Try asking:** *"Build a 3D browser game where a robot drives around a warehouse collecting batteries before the timer runs out, with a start menu and high score."*
**In class:** game design units, worked examples for students, and quick game-based activities (such as robot missions or revision games) that run in a browser with nothing to install.
**Note:** `threejs-3d-generator`, `threejs-image-generator` and `threejs-audio-generator` use **paid AI services** and need API keys (Tripo, Gemini, ElevenLabs). The other seven work without them. Check school policy before using those three with students.
**Licence:** MIT (Majid Manzarpour).

---

### `phaser`
**What it does:** Phaser's own 33 guides for making 2D games with Phaser 4, bundled as one skill that opens only the topics it needs. Covers sprites, tile maps, physics, touch controls, sound and moving old Phaser 3 games to version 4.
**Try asking:** *"Make a 2D platform game that works on phones, with three levels I drew in Tiled."*
**In class:** 2D game design projects that run in a browser with nothing to install.
**Licence:** MIT (Phaser Studio Inc.).

### `godogen-engine-guide` and `godogen-asset-gen`
**What they do:** The first helps choose and set up an engine (Godot 4, Bevy, Babylon.js, Three.js or plain HTML) and lists the traps in each. The second makes images, 3D models, voices and sound effects for a game.
**Try asking:** *"Should this project use Godot or Three.js? Set up the one you recommend."*
**Note:** `godogen-asset-gen` can use **paid AI services** (OpenAI, xAI, Gemini, Tripo) with your own API keys, or free local tools on a strong GPU. Check school policy before using it with students.
**Licence:** MIT (Alex Ermolov).

### `game-engine-libraries`
**What it does:** A shortlist of proven open-source game libraries (Jolt physics, Recast navigation, meshoptimizer, FastNoise, Effekseer, Material Maker, Terrain3D, Voxel Tools, ozz-animation, The Forge). For each one it says whether it works in a browser, Godot or C++, when a project actually needs it, and how to add it safely.
**Try asking:** *"Our driving simulator needs hills and car-to-car crashes. Which physics library should we add, and how?"*
**In class:** comparing real industry tools in game-design and software-engineering units.
**Licence:** written for this collection; the libraries are MIT, zlib or Apache-2.0.

---

## Animation, motion and video (from code)

Added November 2026. These build animations and motion-graphics videos by writing code, rather than in a timeline editor. They overlap a fair bit — `cinetic`, `motionmaxxing`, `anidoodle` and `huashu-art-motion` can all direct a short motion film — so try one and drop the rest if you don't need them. Most render final video with **FFmpeg** (free; see the note at the bottom), and some can follow a soundtrack or narration.

### `reanimate`
**What it does:** Rebuilds an animation you show it — a live site, a screen recording, an mp4/gif, a Lottie file — frame by frame into your own code, then records the result so you can compare.
**Try asking:** *"Recreate the loading animation in this screen recording as a self-contained HTML/CSS file."*
**In class:** teaching how an effect actually works by reconstructing it. **Licence:** MIT (Niaz Morshed).

### `motion-design`
**What it does:** Applies professional timing and easing (the feel a trained animator gives motion) to web/UI animation.
**Try asking:** *"Animate this card list appearing with natural, staggered easing."*
**In class:** the difference good timing makes. **Licence:** MIT (LottieFiles).

### `cinetic`
**What it does:** Directs, builds and renders premium motion films from code — launch videos, product/feature clips, logo stings, UI walkthroughs, teasers.
**Try asking:** *"Make a 15-second launch video for our robotics club with a logo sting and kinetic text."*
**Licence:** MIT (Leonxlnx).

### `motionmaxxing`
**What it does:** Similar to cinetic — builds professional motion-graphics films (promos, reveals, kinetic type, social ads) aiming for a senior-designer feel rather than generic output.
**Try asking:** *"Turn these three feature bullet points into a punchy 20-second promo."*
**Licence:** Apache 2.0 (Tejash Makwana).

### `anidoodle`
**What it does:** Code-drawn stills, films, 3D motion graphics, explainers and web animations in 32 styles, with optional music, narration and subtitles.
**Try asking:** *"Make a 30-second doodle-style explainer of how an ultrasonic sensor works, with narration."*
**In class:** animated explainers for any subject. **Licence:** Apache 2.0 (Alex Greenshpun).

### `huashu-art-motion`
**What it does:** Art-style video animation — 36+ hand-made styles plus narration-driven explainer formats. **Note:** this skill's instructions are written in **Chinese**. Claude can still follow them and produce English output, but the skill files themselves aren't in English.
**Try asking:** *"Animate this diagram in an ink-painting style with an English voiceover script."*
**Licence:** MIT (alchaincyf).

---

## 3D with Blender (28 skills that work together)

`blender-core`, `blender-scene-setup`, `blender-modeling` and hard-surface, `blender-sculpting`, `blender-retopology-uv`, `blender-texturing`/`-pbr-materials`/`-texture-baking`, `blender-character-rigging`, `blender-facial-shapekeys`, `blender-hair-grooming`, `blender-clothing`, `blender-animation`, `blender-simulation`, `blender-geometry-nodes`, `blender-lighting-lookdev`, `blender-rendering`, `blender-stylized-npr`, `blender-weather-fx`, `blender-time-of-day`, `blender-environment-kits`, `blender-export-pipelines`, `blender-game-optimization`, `blender-video-editing`, `blender-addon-development`, `blender-pipeline-automation`, `blender-asset-qa`, `blender-workflow-recipes`.

**What they do:** Drive **Blender** (the free, professional 3D suite) for modelling, sculpting, rigging, animation, simulation, materials, lighting, rendering and export. Start with `blender-core`; the others build on it.
**Try asking:** *"In Blender, set up a studio-lit scene, import our robot model, and render a turntable animation."*
**In class:** 3D design and animation, visualising robot/CAD models, game assets, and senior media projects. Pairs with the CAD and Three.js skills.
**Needs:** Blender installed (free); works live via a Blender MCP server or headless from the command line. **Licence:** MIT (EL4CTEO).

---

## Coding habits, diagrams and planning (added 9 December 2026)

### `karpathy-guidelines`
**What it does:** Four rules for AI coding, based on what Andrej Karpathy says models commonly get wrong: think before coding, keep it simple, change only what was asked, and set a goal you can check (usually a test). It's short and works in any coding project, so DriveReady WA, the robot lab and Block Wars all benefit.
**Try asking:** *"Use karpathy-guidelines and fix the roundabout give-way bug."* To make it permanent in one project, paste its text into that project's `CLAUDE.md`.
**Licence:** MIT (multica-ai / forrestchang).

### Matt Pocock's engineering skills: `tdd`, `diagnosing-bugs`, `prototype`, `grilling`, `grill-me`, `handoff`, `teach`
**What they do:**
- `tdd`: build features test-first (red, green, refactor).
- `diagnosing-bugs`: a step-by-step loop for hard bugs and slow code.
- `prototype`: build a quick throwaway version to test an idea before building it properly.
- `grilling` / `grill-me`: Claude questions you hard about a plan until the gaps show.
- `handoff`: sums up a long session into a note the next session can pick up. It's useful when a project's context fills up.
- `teach`: Claude teaches you a new skill or concept step by step inside the current project.

**Try asking:** *"/grill-me on the plan for the v0.7 hazard perception course"* or *"/handoff: the next session will build Parking Academy"*.
**In class:** `teach` and `grilling` work well for senior students' projects. `tdd` suits Year 11–12 software units.
**Note:** only these 7 of the 23 skills were copied. The others (code-review, to-tickets, triage and so on) need an issue tracker set up per repo with `/setup-matt-pocock-skills`. Install the full set as a plugin instead: `claude plugin install mattpocock-skills@claude-plugins-official`.
**Licence:** MIT (Matt Pocock).

### `diagram-design`
**What it does:** Turns a plain-English description into a polished diagram (45 types, including flowcharts, timelines, org charts, ER diagrams, Venn diagrams, Gantt charts and swimlanes) as one HTML/SVG file that can use your branding. It can also import Mermaid, draw.io and Excalidraw files. Exporting to PNG/PDF needs Playwright (`pip install playwright`).
**Try asking:** *"Make a flowchart of the robotics club competition entry process in school colours."*
**In class:** clear diagrams for worksheets, slides and the teacher intranet, plus the flowcharts and algorithms students learn in Digital Technologies.
**Licence:** MIT (Cathryn Lavery).

---

### `sculta` (added 9 December 2026)
**What it does:** A tiny (about 1.7 MB) 3D modelling engine that Claude drives with a short script language. It builds solid, watertight models (boxes, cylinders, gears, threads, text, bevels, cut-outs) in milliseconds on any laptop with no GPU, then exports .glb (Three.js and games), .stl/.3mf/.step (3D printing and CAD), a 4-view .png preview and a dimensioned .svg blueprint. It runs through `npx -y sculta-3d`, or as an MCP server with `npx -y -p sculta-3d sculta-mcp`.
**Try asking:** *"Use sculta to make a WA road-work bollard and a wheelie bin as .glb props for DriveReady WA"* or *"Make a 3D-printable phone stand with the school name on it."*
**In class:** quick 3D-printing projects, gears and mechanisms for robotics, and engineering drawings from the .svg blueprint.
**Note:** despite the hype, it isn't a Blender rewrite. There's no sculpting, rigging, animation or photo textures, so keep using the `blender-*` skills for characters and scenes.
**Licence:** GPL-3.0 (wrong-nebula). Models you make aren't covered by it.

---

## Video editing and video from code (added 29 November 2026)

These sit alongside the animation skills above. `video-use` edits **real footage** you already have. The HyperFrames and Lemo-Opuscar skills **build** new videos from code. Most need **FFmpeg** and Node or Python installed.

### `video-use`
**What it does:** Edits a video by chatting about it. It transcribes, cuts out the ums and dead air, colour grades, adds animated overlays and burns in subtitles. It asks you questions and confirms the plan before it renders. It works for talking heads, tutorials, montages and interviews.
**Try asking:** *"Cut this 12-minute lesson recording down to the best 3 minutes and add subtitles."*
**In class:** tidying up demo recordings, and student media projects. **Needs:** Python, FFmpeg, and a transcription key or a local model (see `install.md` in the folder). **Licence:** MIT (browser-use).

### `manim-video`
**What it does:** Makes 3Blue1Brown-style maths and technical explainer animations with Manim: algorithm walkthroughs, equation steps, state machines, data stories. `video-use` calls it for diagram scenes, and you can also use it on its own.
**Try asking:** *"Animate how bubble sort works on 8 bars, with a narration script."*
**In class:** Digital Technologies algorithm explainers. **Needs:** Manim Community Edition (free). **Licence:** MIT (browser-use).

### HyperFrames skills (9 skills that work together)
`hyperframes` (start here), `hyperframes-cli`, `hyperframes-registry`, `media-use`, `remotion-to-hyperframes`, `reverse-any-video`, `hyperframes-slideshow`, `style-sampling`, `hyperframes-figma`.
**What they do:** They make videos as HTML pages and then render them to MP4, including launch films, explainers, title cards, captions and vertical clips. The registry gives you about 450 ready-made blocks (transitions, kinetic type, charts, 3D). `reverse-any-video` rebuilds an existing video as an editable project, and `remotion-to-hyperframes` converts Remotion code.
**Try asking:** *"Make a 30-second vertical promo for the robotics club expo with kinetic titles and captions."*
**Needs:** Node. The CLI runs through `npx hyperframes`. `media-use` can use paid HeyGen features (avatars, voices), but it also has free local options. **Licence:** Apache 2.0 (HeyGen). Two folders were renamed so their names are clearer in a big collection: `slideshow` became `hyperframes-slideshow` and `figma` became `hyperframes-figma`.

### `lemo-opuscar`
**What it does:** A small launcher skill. It downloads the Lemo-Opuscar library of **99 film styles** (oil painting, watercolour, ukiyo-e, satellite briefing, exploded teardown and more) and then directs a short code-made film in the style you choose.
**Try asking:** *"Make a 40-second exploded-teardown film of how a servo motor works."*
**Note:** some text in the library is in Chinese, and a few styles (marked ✦) need an image generator you supply. **Licence:** the guides and style docs are **CC BY-NC 4.0, which means non-commercial use only**. That's fine for school, but don't use them for the clothing business without checking. Copyright SecondFirst Pty Ltd (LemoLab).

---

## Technical illustration and 3D scans (added 29 November 2026)

### `anatomy`
**What it does:** Draws a machine part by part, like a professional service manual. You get detailed, interactive isometric SVG cutaways (a dial gauge, an arcade cabinet, a rocket engine) that can explode into their assemblies, animate, and print as A4 drawings. A geometry audit checks that no part passes through another.
**Try asking:** *"Draw an exploded isometric cutaway of a servo motor showing the gears, potentiometer and control board."*
**In class:** labelled diagrams for robotics and engineering, and "how it works" posters. **Note:** the built example pages and PDFs weren't copied, to keep the repo small. Run `node examples/<name>/build.mjs` to rebuild any of them. **Needs:** Node. **Licence:** MIT (wheresryan22).

### `scan-to-threejs`
**What it does:** Takes a room you scanned with an iPhone (using the 3D Model Anything app or RoomPlan JSON, or any GLB/glTF scan) and rebuilds it as an editable Three.js scene. You can then refine it from photos.
**Try asking:** *"Turn this scan of my classroom into a Three.js scene I can walk around in the browser."*
**In class:** a digital twin of the lab for robot-mission or game levels. Pairs with the Three.js game skills. **Licence:** MIT (Wes Bos).

---

## Design review (added 29 November 2026)

`design-critique`, `accessibility-review`, `ux-copy` and `design-handoff`, taken from Anthropic's design plugin.
**What they do:** In turn, they give structured feedback on a design, run a WCAG accessibility audit, write and improve interface text, and produce developer handoff specs. They work well together with `impeccable` and `hallmark`.
**Try asking:** *"Run an accessibility review on the robot lab simulator's mission page."*
**Licence:** Apache 2.0 (Anthropic, knowledge-work-plugins). That plugin's own `design-system` skill wasn't copied because this repo already has a different skill with the same name.

---

## Building your own Claude tools (added 29 November 2026)

These come from Anthropic's official plugin directory (`claude-plugins-official`). All are Apache 2.0.

- **`playground`**: builds a single-file interactive HTML "playground" with sliders and controls and a live preview, for exploring a design, a concept map or data. It's great for quick game-feel or colour experiments.
- **`build-mcp-server`, `build-mcp-app`, `build-mcpb`**: build an MCP server (connecting Claude to any app or API), add interactive widgets that show in the chat, and package a local server as a one-click `.mcpb` bundle. These go further than the older `mcp-builder`.
- **Plugin development (7 skills):** `plugin-structure`, `skill-development`, `command-development`, `agent-development`, `hook-development`, `mcp-integration`, `plugin-settings`. Use these when building or extending plugins such as the teacher-assistant plugin.
- **`claude-md-improver`**: audits and improves the `CLAUDE.md` files in your projects.
- **`claude-automation-recommender`**: looks at a codebase and suggests hooks, subagents, skills and MCP servers worth adding.

---

## Robotics hardware (added 29 November 2026)

### `m5-onboard` and `cardputer-buddy`
**What they do:** `m5-onboard` sets up a freshly plugged-in **M5Stack ESP32** device (Cardputer, Core, CoreS3, Stick) from start to finish. It detects the device on USB, flashes UIFlow 2.0 and installs a MicroPython app bundle (Claude Buddy, Snake, Hello). `cardputer-buddy` then lets you add or change apps without flashing again.
**In class:** cheap handheld microcontrollers for Year 9 robotics and coding. **Needs:** the scripts live in a separate repo. Clone https://github.com/moremas/build-with-claude first and run the skill from its `onboard/` folder. **Licence:** Apache 2.0 (Anthropic, cwc-makers plugin).

---

## Finding skills

### `pick-my-skills`
**What it does:** Start any project with `/pick-my-skills` and a one-line description. Claude reads this guide, shortlists the 3–6 skills that fit, tells you what each one needs installed, flags overlaps and licence issues, and then waits for your OK before building. It looks for a local clone in `C:\Users\<you>\Downloads\claudeskills` or `C:\Users\<you>\claudeskills` first, then falls back to GitHub.
**Try asking:** *"/pick-my-skills a 60-second promo video for the robotics club expo"*
**Licence:** written for this repo.

### `find-skills`
**What it does:** A meta-skill for **Claude Code**. Instead of naming a skill, you say the outcome you want and Claude uses the `npx skills` CLI and the [skills.sh](https://skills.sh/) registry to find, combine and install the most suitable skills.
**Try asking:** *"Find me a skill for writing accessible colour palettes"* — or just describe the job and let it locate the tools.
**To make it active in Claude Code** (this skill works best installed where Claude Code picks it up automatically), run once:
```
npx skills add https://github.com/vercel-labs/skills --skill find-skills
```
**Licence:** MIT (vercel-labs).

---

## Where each skill came from

| Skill(s) | Source repo | Licence |
|---|---|---|
| parametric-3d-printing | https://github.com/flowful-ai/cad-skill | PolyForm Noncommercial 1.0.0 |
| openscad | https://github.com/andreahaku/openscad_claude_skill | MIT |
| cad, robot-simulation | https://github.com/earthtojake/text-to-cad | MIT |
| mujoco | https://github.com/coolbeevip/mujoco-skills | MIT |
| webots-* | https://github.com/bowtiedswan/webots-skills | MIT |
| threejs-* | https://github.com/majidmanzarpour/threejs-game-skills | MIT |
| phaser | https://github.com/phaserjs/phaser (`skills/`) | MIT |
| godogen-engine-guide, godogen-asset-gen | https://github.com/htdt/godogen | MIT |
| ui-ux-pro-max, design, design-system, ui-styling, brand, banner-design, slides | https://github.com/nextlevelbuilder/ui-ux-pro-max-skill | MIT |
| impeccable | https://github.com/pbakaus/impeccable | Apache 2.0 |
| hallmark | https://github.com/Nutlope/hallmark | MIT |
| shadcn | https://github.com/shadcn-ui/ui | MIT |
| magic-ui | https://github.com/magicuidesign/magicui | MIT |
| leonardo-colors | https://github.com/adobe/leonardo | Apache 2.0 |
| astryx | https://github.com/meta/astryx | MIT |
| reverse-engineer-anything | https://github.com/morluto/rea | MIT |
| reanimate | https://github.com/NiazMorshed2007/reanimate | MIT |
| motion-design | https://github.com/LottieFiles/motion-design-skill | MIT |
| cinetic | https://github.com/Leonxlnx/cinetic | MIT |
| motionmaxxing | https://github.com/Tejashmakwana/motionmaxxing | Apache 2.0 |
| anidoodle | https://github.com/alexgreensh/anidoodle | Apache 2.0 |
| huashu-art-motion | https://github.com/alchaincyf/huashu-art-motion | MIT |
| blender-* (28) | https://github.com/EL4CTEO/blender-skills | MIT |
| find-skills | https://github.com/vercel-labs/skills | MIT |
| playground, build-mcp-server, build-mcp-app, build-mcpb, plugin-structure, skill-development, command-development, agent-development, hook-development, mcp-integration, plugin-settings, claude-md-improver, claude-automation-recommender, m5-onboard, cardputer-buddy | https://github.com/anthropics/claude-plugins-official | Apache 2.0 |
| design-critique, accessibility-review, ux-copy, design-handoff | https://github.com/anthropics/knowledge-work-plugins | Apache 2.0 |
| video-use, manim-video | https://github.com/browser-use/video-use | MIT |
| hyperframes, hyperframes-cli, hyperframes-registry, media-use, remotion-to-hyperframes, reverse-any-video, hyperframes-slideshow, hyperframes-figma, style-sampling | https://github.com/heygen-com/hyperframes | Apache 2.0 |
| lemo-opuscar | https://github.com/lemomo-ai/lemo-opuscar | CC BY-NC 4.0 (docs) |
| anatomy | https://github.com/wheresryan22/anatomy | MIT |
| scan-to-threejs | https://github.com/wesbos/3d-model-anything | MIT |
| karpathy-guidelines | https://github.com/multica-ai/andrej-karpathy-skills | MIT (stated in README) |
| tdd, diagnosing-bugs, prototype, grilling, grill-me, handoff, teach | https://github.com/mattpocock/skills | MIT |
| diagram-design | https://github.com/cathrynlavery/diagram-design | MIT |
| sculta | https://github.com/wrong-nebula/sculta (npm sculta-3d 0.4.6) | GPL-3.0 |
| game-engine-libraries | written for this repo (library guide) | — |

Copied in November 2026 (the second batch on 29 November), with a third batch on 9 December 2026. On 25 December 2026 the threejs-* skills were updated to the latest version, and phaser and godogen-* were added. To get the latest versions, check the source repos.

**Also worth a look (not copied because it's very large):** https://github.com/gamedev-skills/awesome-gamedev-agent-skills has 66 game skills for Godot, Unity, Unreal, Roblox, pygame, Phaser and more, with a router that picks the right one (Apache 2.0).

## What was suggested but NOT added, and why

From the design lists, these were left out:

- **Not actually skills — they're libraries, tools or apps with no `SKILL.md`, so there's nothing to "add" as a skill:** Tailwind CSS, shadcn/ui *(the library itself — but the `shadcn` skill that drives it WAS added)*, Lucide (icon set), Rough.js (hand-drawn graphics library), WebGL Fluid Simulation (a demo), Excalidraw and tldraw (drawing apps — tldraw ships skills, but only for developing tldraw itself), Figma Context MCP (an MCP server — connect it as a connector instead), and `rembg` (a Python background-removal tool — run it directly). `frontend-design` was already in this repo (identical to upstream), so it wasn't duplicated.
- **More tools, not skills (from the motion/video list):** Manim (Python animation engine), three.quarks (three.js particles), react-postprocessing (React/three.js effects), Tweakpane (a GUI slider library), EffectCraft (a Rust compositor), librosa (Python audio/beat analysis), WhisperX (Python caption timing), FFmpeg (the video encoder the motion skills call to render), and Openverse (a free-media search **API**, not a repo). These are the building blocks the animation skills *use* — install them when a skill asks, rather than adding them here.
- **No licence file, so not copied:** `remotion-dev/skills` (https://github.com/remotion-dev/skills) — 13 official Remotion video skills, but the repo ships no LICENSE, so there's no clear permission to redistribute them inside this repo. Separately, **Remotion itself is only free for individuals and companies of up to three people** — larger teams need a paid licence. If you want them, install them straight from that repo rather than copying them in.
- **Needs a hosted vendor service:** `stitch` (https://github.com/google-labs-code/stitch-skills) — 16 well-built skills, but every one depends on **Google Stitch**, so they do nothing without a Stitch account. Left out to keep the collection usable out of the box; grab them from the source repo if you start using Stitch.
- **A whole AGPL-licensed application, better kept standalone:** **OpenMontage** (https://github.com/OpenMontageInc/OpenMontage) — a genuine, impressive open-source agentic video-production system with ~92 skills. Not vendored in because it's licensed **GNU AGPL-3.0** (strong copyleft, unlike the MIT/Apache skills here — mixing it in pulls those obligations into the repo), it's a full application rather than a drop-in skill set, and many of its skills are paid-API wrappers or face-swap / AI-avatar (deepfake-capable) tools. Clone it as its own project instead: `git clone https://github.com/OpenMontageInc/OpenMontage`.
- **A good standalone app, not a skill:** **AssetFurnace / image-to-3dlab** (https://github.com/Bingeljell/image-to-3dlab) — turns one sentence or image into a rigged, animated 3D game character, running locally on an Apple Silicon Mac or an NVIDIA/AMD PC (or ~20¢/character in the cloud). Not added because it has no `SKILL.md` — it's a full pipeline with a web studio, not a drop-in skill. Licence is **Apache-2.0** (permissive, friendly — keep the NOTICE and credit if you fork), model weights download on demand with each one's licence shown. Needs real hardware (16 GB+ RAM, a decent GPU). Pairs well with the `blender-*` skills. Clone upstream (not a fork): `git clone https://github.com/Bingeljell/image-to-3dlab`.
- **Offensive-security / exploitation toolkits — not added on safety grounds:** **reverse-skill** (https://github.com/zhaoxuya520/reverse-skill) and **PentAGI** (https://github.com/vxcontrol/pentagi) — credential dumping, privilege escalation, container escape, NTLM relay, automated penetration testing. These are built to attack systems, not to understand or defend them, so they're left out whatever the repo is for. (From `rea`, only the general `reverse-engineer-anything` skill was added — see above; its `rea-*` product-maintenance skills were skipped as not generally useful.)

### Reviewed 29 November 2026: great tools, but not skills (install them directly)

None of these has a `SKILL.md`. Each is a full application, add-on or library, so you install it on its own. Your Claude skills already drive many of them (the `blender-*`, `threejs-*` and video skills).

**Claude ↔ Blender**
- **Blender MCP** (https://github.com/ahujasid/blender-mcp; the `mcp-for-blender` link redirects here). Lets Claude build scenes and run Python inside Blender. **MIT.** Claude now also has an official Blender connector, so try that first.
- **Blender** (https://github.com/blender/blender). Download it from blender.org instead of cloning the source, which is huge. **GPL.**

**Image or text → 3D model** (all need a strong NVIDIA GPU, so your RTX 5070 Ti 16 GB desktop is the place to run them)
- **TRELLIS** (https://github.com/microsoft/TRELLIS). Microsoft's image-to-3D tool, which makes textured assets. **MIT.** There is also a newer **TRELLIS.2** (https://github.com/microsoft/TRELLIS.2).
- **TripoSR** (https://github.com/VAST-AI-Research/TripoSR). A fast single-image-to-3D tool that is the lightest to run. **MIT.**
- **Hunyuan3D-2** (https://github.com/Tencent/Hunyuan3D-2). Gives very detailed shapes and textures. It uses the **Tencent community licence**: it's allowed in Australia, but the licence **doesn't apply in the EU, UK or South Korea**, and services with more than 1M monthly users need a separate licence. A newer **Hunyuan3D-2.1** is at https://github.com/Tencent-Hunyuan/Hunyuan3D-2.1.

**Rigging and motion capture** (Blender add-ons)
- **GameRig** (https://github.com/Arminando/GameRig). Game-ready Rigify rigs. **GPL.**
- **BlenRig** (https://github.com/jpbouza/BlenRig). Advanced character rigging and skinning. **GPL.**
- **FreeMoCap** (https://github.com/freemocap/freemocap). Free motion capture using ordinary webcams. **AGPL**, so keep it as a standalone app. It's good for a robotics or PE crossover lesson.
- **Rokoko Studio Live** (https://github.com/Rokoko/rokoko-studio-live-blender). Streams and retargets mocap into Blender. **LGPL.** It works best with Rokoko's own (paid) suits and app.

**Effects, physics, export and engines**
- **Effekseer** (https://github.com/effekseer/Effekseer). A particle-effects editor for flames, sparks and smoke, with Godot and Unity plugins. **MIT.**
- **Taichi** (https://github.com/taichi-dev/taichi). A Python library for fast physics and particle simulation, and a nice option for senior Python classes. **Apache 2.0.**
- **glTF-Blender-IO** (https://github.com/KhronosGroup/glTF-Blender-IO). This exporter is already built into Blender, so you don't need to install it separately. **Apache 2.0.**
- **Godot** (https://github.com/godotengine/godot). A free game engine; get it from godotengine.org. **MIT.** For Godot *skills*, see the awesome-gamedev-agent-skills note above.
- **three.js** (https://github.com/mrdoob/three.js). The 3D library that the `threejs-*` and `scan-to-threejs` skills use. **MIT.**
- **ComfyUI** (https://github.com/Comfy-Org/ComfyUI). A node-based image and video generation app (backgrounds, textures, frames) that runs locally on your GPU. **GPL.** It's a full app, so install it on its own.
- **3D Model Anything** (https://github.com/wesbos/3d-model-anything). The iPhone scanning app itself. Only its skill was copied (`scan-to-threejs`).

**Video tools**
- **v2** (https://github.com/agentnativeinc/v2, hosted at v2.video). A CLI that saves every version of a video project made with Claude Code, lets you compare versions and leave timed comments in the browser, and shares private links. **MIT.** It isn't a skill: `v2 init` teaches the agent how to use it. It needs git and FFmpeg.
- **vork** (https://github.com/voyager-so/vork). A 3D, VFX and motion renderer that agents drive. It does ship a skill, but it's **source-available under a preview licence, not open source**. You may share only unmodified copies, and the skill does nothing without the vork app installed. Install it from its repo if you want it.
- **Remotion** (https://github.com/remotion-dev/remotion). Suggested again. The `.agents/skills` in the main repo are for Remotion's own maintainers (fixing bugs, adding CLI options), not for making videos, and Remotion has its own licence (free only for individuals and teams of up to 3). See the `remotion-dev/skills` note above. The `remotion-to-hyperframes` skill can convert Remotion projects.
- **DESIGN.md** (https://github.com/google-labs-code/design.md). A **file format**: a `DESIGN.md` in your project tells agents your colours, type and style. Its repo skills (tdd, ink and so on) are for developing the tool itself. Just add a `DESIGN.md` to projects, such as the robot lab site or the clothing site. **Apache 2.0.**
- Rough.js, tldraw and Tweakpane were suggested again. They're still libraries or apps, not skills (see above).

**Anthropic repos: install or clone rather than copy**
- **claude-code-playground** (https://github.com/anthropics/claude-code-playground). Real Claude Code setups (`CLAUDE.md` examples, hooks, and "mods" such as blast-radius and replay-theater). There are no skills to copy, so browse it and borrow setups.
- **skills** (https://github.com/anthropics/skills). This repo is already a copy of it, and nothing new upstream was missing.
- **claude-plugins-official** (https://github.com/anthropics/claude-plugins-official). The useful skills were copied (see above). The **Telegram, Discord and iMessage** plugins need their bundled servers, so install them as plugins: `/plugin marketplace add anthropics/claude-plugins-official`. The manufacturing, security, math-olympiad and champion-kit skills were left out as off-topic.
- **knowledge-work-plugins** (https://github.com/anthropics/knowledge-work-plugins). 250+ skills for sales, marketing, finance, legal and similar roles. Only the design-review skills were copied. Install others from claude.com/plugins as needed.
- **launch-your-agent** (https://github.com/anthropics/launch-your-agent). Interviews you, builds a Claude Managed Agent and can run it on a schedule. It's designed to run inside its own repo, so clone it and start `claude` there. **Apache 2.0.**
- **claude-quickstarts** (https://github.com/anthropics/claude-quickstarts). Example apps (a support bot, financial analysis, computer use) to copy and adapt. **MIT.**
- **prompt-eng-interactive-tutorial** (https://github.com/anthropics/prompt-eng-interactive-tutorial). Anthropic's interactive prompting course, which is also good for a senior AI-literacy unit.

### Reviewed 9 December 2026: worth knowing, but not copied in

- **ppt-master** (https://github.com/hugohe3/ppt-master). Turns a PDF, Word document or topic into an **editable PowerPoint** with real shapes, charts, animations and narration, and can use your own .pptx template. **MIT.** It *is* a skill, but it needs Python plus its requirements, so install it as a plugin where you'll use it: `/plugin marketplace add hugohe3/ppt-master` then `/plugin install ppt-master@ppt-master`. It's very handy for turning workbooks into lesson slides. Note: its optional PDF reader (PyMuPDF) is AGPL.
- **VoiceStudio** (https://github.com/debpalash/VoiceStudio). A free local alternative to ElevenLabs: voice cloning, video dubbing, transcription and audiobooks in 646 languages. It suits the RTX 5070 Ti desktop and could narrate or dub YouTube content. It's a desktop app, not a skill. **Cautions:** the app is AGPL, but the **default voice model is non-commercial (CC-BY-NC)**, so check each model before using it on a monetised channel. Only clone voices with the owner's permission. The quick installers pipe a script from voicestudio.sh into your shell, so read the script first or use the GitHub release files.
- **God's Eye View** (https://github.com/bilawalsidhu/gods-eye-view). A 3D globe in the browser (CesiumJS) showing live planes, ships, satellites, earthquakes and public cameras from public data. **MIT.** It's a good demo for geography, STEM or data units, and a reference for building 3D-globe projects. It's an app, so clone and run it with `npm ci && npm run dev`; API keys are optional. Show it to students yourself rather than handing it out, since it includes live public camera feeds.
- **REA** (https://github.com/morluto/rea). Already here as `reverse-engineer-anything` (see above). The full tool is an MCP server that also needs a disassembler (Ghidra is free). Only use it on software you own or are allowed to examine.
- **Paperclip** (https://github.com/paperclipai/paperclip). Runs a "company" of AI agents with an org chart, tasks and budgets. **MIT**, self-hosted. Not added: it's a server app, and every agent runs on **paid API keys** (Anthropic or OpenAI), so costs can add up fast. It's interesting to read about, but not needed for your projects.
- **ECC** (https://github.com/affaan-m/ECC). A huge pack: 328 skills, 72 agents, hooks, rules and memory. **MIT.** Not copied in: it would bury the collection, it overlaps a lot with what's already here, and its hooks change how Claude Code behaves in every session. If you want to try it, install it with the **no-hooks profile** and only from the official repo (the page warns that re-uploads may contain malware).
- **claude-mem** (https://github.com/thedotmack/claude-mem). Records everything a coding agent does and feeds summaries into later sessions. **Apache 2.0.** **Not recommended:** it installs hooks plus a background service, its anonymous usage analytics are **on by default**, its summariser starts as a trial that **asks for a payment method**, and the page promotes a crypto token. Claude already has memory and the `handoff` skill above, and a project's `PROJECT-SPECIFICATION.md` / `CLAUDE.md` does the same job more transparently.

### Reviewed 9 December 2026: Anthropic's own repos (second look)

- **skills** (https://github.com/anthropics/skills). This repo is already a copy of it. The Word, PDF, PowerPoint and Excel skills match the upstream versions exactly. `claude-api` had changed upstream (new C# pages, OpenTelemetry, managed agents), so it was **updated on 9 December 2026** from upstream commit c82f95b.
- **claude-cookbooks** (https://github.com/anthropics/claude-cookbooks; the old name `anthropic-cookbook` redirects here). Runnable Python notebooks for API patterns: tool use, vision and PDFs, RAG and embeddings, sub-agents, prompt caching and evals. **MIT.** Not copied: it's a recipe book for apps that call the Claude API, which needs a **paid API key**. Its `skills/` folder is a tutorial on using skills through the API (with finance examples), not skills to install. Open it when a project needs Claude *inside* the app, such as an AI instructor in DriveReady WA or a marking helper.
- **courses** (https://github.com/anthropics/courses). Five courses: API fundamentals, interactive prompt engineering, real-world prompting, prompt evaluations and tool use. **Archived (read-only) since 15 September 2026**, so model names and code may be dated, but the prompting lessons still hold up. The exercises call the API, so they cost a little. It's good material for a senior AI-literacy unit. The prompt-engineering tutorial is also listed above.
- **claude-quickstarts**. Already listed above.
- **claude-code** (https://github.com/anthropics/claude-code). Despite the claim, **the CLI's source code is not here, and it isn't open source**: the licence is "All rights reserved" under Anthropic's commercial terms. The repo holds the changelog, issue tracker, example plugins and "mods" (hooks such as a security default and a diff viewer). It's useful for seeing how official plugins and hooks are put together, but there's nothing to copy into this collection.

### Reviewed 9 December 2026: creator tools (voice, images, music, video)

None of these were copied in. They're apps or models, not skills. They're ranked here by how useful they are for the YouTube channels (Lulu and Layla, legal explainers) on the RTX 5070 Ti 16 GB desktop, free and local first.

**Recommended (free, local, licence OK for a monetised channel)**
- **Kokoro** (https://github.com/hexgrad/kokoro). A small (82M-parameter) text-to-speech model for voiceovers. Code and weights are **Apache 2.0**. It runs on a GPU or even a CPU. There's no Australian accent: the closest are the British English voices (`b`). Install with `pip install kokoro soundfile` plus espeak-ng (Windows .msi). It's the safest free voiceover choice, and an alternative to VoiceStudio when you don't need voice cloning.
- **FLUX.2 [klein] 4B** (https://github.com/black-forest-labs/flux2). Image generation and editing for thumbnails and channel art. **Only the klein 4B models are Apache 2.0.** klein 9B and FLUX.2 [dev] are **non-commercial**, so don't use those on a monetised channel. 4B needs about 8 GB of VRAM, so it fits the 5070 Ti. The easiest way to run it is in the ComfyUI fork.
- **Local Deep Research** (https://github.com/LearningCircuit/local-deep-research). Writes detailed research reports from web searches and your own documents. **MIT.** It runs fully local with Ollama and SearXNG in Docker, with no API keys, so it pairs with the local LLM setup (Qwen3 14B / GPT-OSS-20B). It's useful for researching legal explainer episodes, but always check the legal facts against the official sources it cites.

**Use with care**
- **ACE-Step 1.5** (https://github.com/ace-step/ACE-Step-1.5). Text-to-music, instrumentals and re-doing sections of a song. The code is **MIT**, but the model weights' licence isn't stated on the repo, so check the Hugging Face model card before using it commercially. The project itself warns about accidental copyright problems from songs sounding like existing styles. It's fine for background beds and experiments. For nursery rhymes, use public-domain tunes or your own melodies. 16 GB VRAM is enough for the XL model with offload.
- **Podcastfy** (https://github.com/souzatharsis/podcastfy). Turns documents into a two-voice podcast. **Apache 2.0.** It can use local LLMs and the free Edge voice, but the best voices (OpenAI, ElevenLabs, Google) are paid.
- **Short Video Factory** (https://github.com/YILS-LIN/short-video-factory). A desktop app that batches short videos from prompts and your own footage, with Edge TTS voices and subtitles. **AGPL-3.0**, and Chinese-first (with an English README). Try it as a standalone app if you want batch Shorts.

**Skipped**
- **OpenCreator** (https://github.com/krillinai/OpenCreator). A creator workspace (Apache 2.0) built around **OpenAI's Codex**, not Claude, and its AI features need Codex access, API charges or their credits. Your Claude video skills (video-use, HyperFrames) already cover this.
- **Social Media Research Skills** (https://github.com/ScrapeCreators/social-media-research-skills). The skills are MIT, but every one needs a **paid ScrapeCreators API key**.
- **AI YouTube Shorts Generator** (https://github.com/Anil-matcha/AI-Youtube-Shorts-Generator). MIT, but it needs a paid MuAPI key (or an OpenAI/Gemini key in local mode). Only use it on your own videos.
- **Social Media Agent** (https://github.com/langchain-ai/social-media-agent). MIT, but it needs Anthropic, LangSmith, FireCrawl, Arcade, Supabase and X/LinkedIn developer accounts. That's a lot of paid services just to draft posts Claude can write directly.

### Reviewed 25 December 2026: game creation list

Twenty repos were checked. Skills were copied from three (Three.js Game Skills, Phaser and Godogen). The other seventeen are tools or libraries, and are listed in [GAME-DEVELOPMENT-RESOURCES.md](./GAME-DEVELOPMENT-RESOURCES.md).

- **Claude Code Game Studios** has 78 skills, but they depend on its own agents, hooks and folder layout. Start a new project from it instead of copying parts.
- **ACE-Step 1.5** ships six skills that only work with ACE-Step installed, so install it from its own repo.
- **Colyseus** adds online play with other people. For children, see the safety rules in the resources file first.
