# Agent configuration for luamake

<!-- Licence: see the repository LICENSE file. -->

Skills live in `.agents/skills/` (cross-tool path read by OpenCode,
Codex, Cursor, Copilot, Gemini CLI) and `.claude/skills/` (Claude
Code). OpenCode also reads `.claude/skills/` directly.

This repo's skill is skill-at-root: the canonical skill lives in
`skills/` with its `SKILL.md` at that directory's root, alongside
`references/` and the skill's own `AGENTS.md`. This slot therefore
carries a single link, `luamake`, pointing at `../../skills` — the
skill's content is edited in `skills/`, never through the slot.

This slot is `.agents/skills/`; its sibling slot is `.claude/skills/`.
