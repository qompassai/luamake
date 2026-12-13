# Agent configuration for luamake

<!-- Licence: see the repository LICENSE file. -->

Skills live in `.claude/skills/` (Claude Code) and `.agents/skills/`
(cross-tool path read by OpenCode, Codex, Cursor, Copilot, Gemini
CLI). OpenCode also reads `.claude/skills/` directly.

This repo's skill is skill-at-root: the canonical skill lives in
`skills/` with its `SKILL.md` at that directory's root, alongside
`references/` and the skill's own `AGENTS.md`. This slot therefore
carries a single link, `luamake`, pointing at `../../skills` — the
skill's content is edited in `skills/`, never through the slot.

This repo carries no `.claude/settings.json`: repo `.claude/` holds
the README and the skills slot only; machine settings stay in the
operator's home configuration.

This slot is `.claude/skills/`; its sibling slot is `.agents/skills/`.
