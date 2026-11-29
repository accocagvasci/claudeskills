---
name: pick-my-skills
description: Shortlist the best skills from the user's claudeskills collection for a project before any work starts. Use when the user types /pick-my-skills, asks "which skills should I use for this", "find the right skills for my project", or starts a new project and wants Claude to check their skills collection first.
---

# Pick my skills

The user keeps a large collection of skills (130+) in their `claudeskills` repo. This skill finds the few that fit the current project, checks what they need, and waits for approval before building anything.

## 1. Get the project brief

If the user gave a one-line description with the command, use it. If not, ask one question: *"What are you making, who is it for, and what's the end result (a file, video, site, game, lesson…)?"* Also note whether it's for **school** or for a **business**, because a few skills are non-commercial only.

## 2. Find the collection

Look for a local copy first, in this order:

1. The folder the user named.
2. `%USERPROFILE%\Downloads\claudeskills` (the user's main clone on their Windows PC), then `%USERPROFILE%\claudeskills` (`~/claudeskills` on macOS/Linux).
3. `~/Documents/claudeskills`, `~/Desktop/claudeskills`, `~/OneDrive/Documents/claudeskills`.
4. Skills already installed in this session (this folder's sibling skills, `~/.claude/skills/`, or a plugin marketplace).

If you find a local clone, suggest `git pull` in it so it's up to date. Do this only if the user agrees and you can run commands.

If there's no local copy, read it from GitHub: `https://github.com/accocagvasci/claudeskills`. Use the `COMMUNITY-SKILLS.md` and `README.md` files and the `skills/` folder listing (raw files are at `https://raw.githubusercontent.com/accocagvasci/claudeskills/main/<path>`).

## 3. Shortlist efficiently

1. Read **`COMMUNITY-SKILLS.md`** first. It describes every community skill in plain English, with what it needs and its licence. Then scan the folder names in `skills/` for the Anthropic built-ins (docx, pdf, pptx, xlsx, frontend-design, mcp-builder, skill-creator and others).
2. Pick roughly 8 candidates from the descriptions alone.
3. Open the `SKILL.md` of each candidate (just the frontmatter and first screen) to confirm it really fits. Don't open all 130.

## 4. Report back (then stop)

Give the user:

- **Top picks (3–6 skills):** for each, a one-line reason it fits this project, plus what it needs installed (Node, Python, FFmpeg, Blender, a GPU, an account or API key).
- **Overlaps:** where several skills do the same job (for example cinetic, motionmaxxing, HyperFrames and anidoodle for motion films; the Blender family; the Three.js family), say which one you'd use and why.
- **Licence flags:** if any pick is non-commercial (lemo-opuscar docs, parametric-3d-printing) or has unusual terms and the project is commercial, say so.
- **Gaps:** if nothing fits part of the project, say so and suggest the `find-skills` skill (searches the public skills.sh registry) or a related tool listed under "not added" in `COMMUNITY-SKILLS.md`.
- **How to load them:** in Claude Code, the skills are used from the local clone or the installed marketplace. In the Claude app, upload the skill folders as custom skills.

Then **wait for the user's OK** (or their swaps) before loading the skills and starting the build.

## Rules

- Prefer fewer, better-fitting skills over many. Two skills that do the same job is a cost, not a bonus.
- Don't install software or run setup scripts during the shortlist. Just list what's needed.
- Skills written by others can contain scripts. Mention it if a pick runs scripts, so the user can review them first (especially on school machines).
