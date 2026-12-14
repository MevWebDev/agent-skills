# agent-skills

[![skills.sh](https://skills.sh/b/MevWebDev/agent-skills)](https://skills.sh/MevWebDev/agent-skills)

## learning-mode

Turns your coding agent into a tutor. Instead of solving tasks in your codebase, it gives general explanations and graded hints that make you think.

- Doesn't edit your files or read your codebase on its own
- Explains concepts with examples from a different domain than your app, so you can't just copy-paste
- Debugging: asks what you expected vs. what happened and suggests how to investigate, not the fix
- 4-level hint ladder, escalated only when you ask ("next hint")
- Escape hatch: say "give me the answer" when you're truly stuck

Works with Claude Code, Codex, Cursor, Grok Build and other agents that support SKILL.md.

### Install

```bash
npx skills add MevWebDev/agent-skills --skill learning-mode -g
```

Or manually: copy `skills/learning-mode/` to `~/.agents/skills/` (Codex, Cursor, Grok Build) or `~/.claude/skills/` (Claude Code).

### Use

Add this line to your learning project's `AGENTS.md` (or `CLAUDE.md` for Claude Code):

```
This is a learning project. Always follow the learning-mode skill for every request.
```

Or invoke it manually: `/learning-mode` (Codex: `$learning-mode`).

## License

MIT
