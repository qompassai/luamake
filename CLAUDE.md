# CLAUDE.md

`AGENTS.md` is the primary instruction file for this repo — read it
first. It carries the project memory protocol; the memory tree it
describes now lives at `.agents/memory/` (INDEX.md and current.md
at session start, per the protocol).

What this repo is: **luamake**, a Lua-based build system that
generates Ninja build files. Build definitions are `make.lua`
scripts (`lm:conf`, target definitions, `deps` / `objdeps`) executed
on the Bee runtime (`bee.lua`); the tree also builds the `luamake`
and `luamake_lua2c` binaries. Clone with submodules; Linux builds
want gcc, g++, and ninja; `flake.nix` provides the pinned devShell.

The repo doubles as its own agent skill: `skills/SKILL.md` is the
luamake skill (make.lua authoring, Ninja-generation workflow,
troubleshooting), with `skills/references/` and a skill-local
`skills/AGENTS.md`. The `.agents/skills/` and `.claude/skills/`
slots each link `luamake` to that directory — edit the skill in
`skills/`, never through a slot.
