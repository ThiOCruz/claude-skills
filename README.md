# make-my-text-human

A portable agent skill that rewrites LLM-generated text to strip AI-writing tells while preserving factual content and protected regions (frontmatter, code blocks, wikilinks, URLs). Works in EN, PT-BR, and ES, matching the source language.

It catalogs 39 tells across five groups: content (inflated importance, name-dropping, sales language, vague sources), language (overused words, forced triples, false ranges), format (em-dashes, emoji headers, bold lead-ins, decorative rules), chatbot residue (leftover pleasantries, cutoff disclaimers, sycophancy), and rhetoric (aphoristic closers, staged candor, objections nobody raised).

Two guardrails keep the rewrite honest:

- **False-positive checks.** A list of what *not* to flag, because clean grammar, one em-dash, or curly quotes prove nothing on their own, plus the human details worth keeping (odd specifics, mixed feelings, self-corrections, uneven sentence length).
- **Fact audit.** The rewrite may restructure freely but may not add or drop a fact, name, number, date, quote, or citation. A writing sample from the user, when provided, overrides the style rules including the zero-em-dash default.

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

## Credits

The pattern catalog draws on [Wikipedia: Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) (WikiProject AI Cleanup) and on [blader/humanizer](https://github.com/blader/humanizer) (MIT), which first organized those patterns into skill form. The multilingual word lists, protected-region rules, and input modes are this skill's own.
