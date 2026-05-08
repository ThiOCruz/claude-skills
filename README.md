# make-my-text-human

A portable agent skill that rewrites LLM-generated text to strip the classic AI-writing tells (em-dashes, bold lead-ins, three-part rules, aphoristic closers, meta signposting) while preserving factual content and protected regions (frontmatter, code blocks, wikilinks, URLs). Detects 16 canonical AI tells. Works in EN, PT-BR, and ES, matching the source language.

Full skill instructions in [`SKILL.md`](./SKILL.md).

## Install

```bash
# globally, into Claude Code
npx skills add ThiOCruz/make-my-text-human -g -a claude-code

# into the current project, all supported agents
npx skills add ThiOCruz/make-my-text-human
```

## Compatibility

`SKILL.md` follows the standard agent-skill format ([skills.sh](https://skills.sh) / [vercel-labs/skills](https://github.com/vercel-labs/skills)), so it runs in Claude Code, Codex, Cursor, OpenCode, and the other agents supported by the `skills` CLI.
