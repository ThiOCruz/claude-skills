# claude-skills

Agent-portable skills in the [skills.sh](https://skills.sh) / [vercel-labs/skills](https://github.com/vercel-labs/skills) format.

## Skills

### `humanize`

Rewrites LLM-generated text to strip the classic AI-writing tells (em-dashes, bold lead-ins, aphoristic closers, three-part rules, meta signposting) while preserving factual content and protected regions (frontmatter, code blocks, wikilinks, URLs). Works in EN, PT-BR, and ES, matching the source language.

Details in [`skills/humanize/SKILL.md`](skills/humanize/SKILL.md).

## Install

```bash
# everything, into every agent
npx skills add ThiOCruz/claude-skills --all

# one skill, globally, into Claude Code
npx skills add ThiOCruz/claude-skills --skill humanize -g -a claude-code
```

## Compatibility

`SKILL.md` follows the ecosystem's standard format, so it runs in Claude Code, Codex, Cursor, OpenCode, and the other agents supported by the `skills` CLI.
