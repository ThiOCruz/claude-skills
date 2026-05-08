# claude-skills

Skills agent-portáveis no formato [skills.sh](https://skills.sh) / [vercel-labs/skills](https://github.com/vercel-labs/skills).

## Skills

### `humanize`

Reescreve texto gerado por LLM removendo os tells clássicos de escrita-IA (em-dashes, bold lead-ins, fechos aforísticos, three-part rules, signposting meta) e preservando conteúdo factual + regiões protegidas (frontmatter, code blocks, wikilinks, URLs). Funciona em PT-BR, EN e ES.

Detalhes em [`skills/humanize/SKILL.md`](skills/humanize/SKILL.md).

## Instalar

```bash
# tudo, em todos os agentes
npx skills add ThiOCruz/claude-skills --all

# uma skill específica, global, no Claude Code
npx skills add ThiOCruz/claude-skills --skill humanize -g -a claude-code
```

## Compatibilidade

`SKILL.md` segue o formato padrão do ecossistema, então roda em Claude Code, Codex, Cursor, OpenCode e nos outros agentes suportados pela CLI `skills`.
