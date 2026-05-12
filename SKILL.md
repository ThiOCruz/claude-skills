---
name: make-my-text-human
description: >-
  Use when the user asks to "humanize" text, "remove AI tells",
  "make this not sound like AI", "de-robotize", or runs
  `/make-my-text-human`. Detects classic LLM-writing patterns
  (em-dashes, bold lead-ins, three-part rules, aphoristic closers,
  meta signposting) and rewrites to remove them. Works in EN, PT-BR,
  and ES, preserving the source language. Accepts a file path,
  pasted text, or (with no argument) the agent's last output.
---

# Make my text human

Takes LLM-generated text and rewrites it to remove the classic AI-writing tells, while preserving factual content and technical structure.

## When to activate

Trigger when the user:

- Runs `/make-my-text-human`.
- Asks "humanize this", "remove the AI tells", "make this sound less AI", "de-robotize this", or the equivalent in PT-BR ("humaniza isso", "tira cara de IA") or ES ("humaniza esto", "quita el tono IA").
- Asks for a writing review and complains the text feels AI-generated.

## How to receive input

Try in this order:

1. **Argument is a valid file path** → read the file. Work on its content. At the end, ask:
   ```
   [overwrite | save as <path>.humanized.md | display only]
   ```
2. **Argument is pasted text** (not a path) → treat it as the text to humanize. Return the result in chat.
3. **No argument** → work on the agent's last output in the current conversation. State which output was picked before starting.

If multiple files are passed, process one at a time.

## Content to NEVER modify

- **YAML frontmatter** (between `---` at the top).
- **Code blocks** (between ``` or indented with 4 spaces). Includes example prompts, shell commands, snippets.
- **Inline code** (between backticks): function names, paths, flags.
- **Wikilinks `[[...]]`** and markdown links `[text](url)`.
- **URLs, paths, shell commands, variable/function/file names**.
- **Factual content**: numbers, dates, proper nouns, quoted citations.
- **Headers that are paths or technical names** (e.g., `## /init: the shortcut worth knowing`).

Humanization edits the prose between these protected islands.

## The 17 canonical AI tells

Detect and remove or rewrite:

1. **Em-dashes** (`—`). Hard rule: zero em-dashes in the output. Replace with comma, period, colon, parentheses, or rewrite the sentence. Includes "decorative" em-dashes in lists like `- item — explanation`.
2. **Headers with emoji** (`## 🎯 Goal`, `### ⚡ Action`).
3. **Meta-numbered headers** ("Level 1", "Step 3", "Stage 2") when not part of a real curriculum.
4. **Serial bold lead-ins**: `**X.** explanation. **Y.** explanation. **Z.** explanation.` Especially in bullet lists.
5. **Three-part rule**: parallel triplets with identical rhythm ("fast, cheap, simple"; "Short. Direct. Clear."). Keep when reality is three (e.g., three Anthropic models). Break when decorative.
6. **Aphoristic closers**: short punchline at the end of a section or article. ("It's not just a feature. It's a way of thinking.")
7. **"The catch"-style section names**: "The catch", "The secret", "The detail that matters", "The twist".
8. **Rhythmic jingle prose**: sentences in syntactic parallelism that read like slogans.
9. **Meta-openings**: "In this article we'll talk about...", "This text walks you through...", "The following paragraphs...".
10. **Tweetable quotables** dropped mid-text: a short sentence isolated as its own paragraph.
11. **Closing flourish**: final paragraph with inspirational or sententious tone.
12. **Symmetric tables**: tables that exist only to create visual parallelism between two concepts without real information.
13. **Explicit signposting**: "As we saw above", "in the next paragraph", "before we continue". Trust the reader.
14. **Excessive hedging**: "perhaps", "maybe", "it's possible that" stacked.
15. **"Not just X but Y" / "It's not X. It's Y."** Standard corporate-blog rhetorical construction.
16. **"X = Y" definitions**: decorative textual equations ("Skill = post-it for the agent").
17. **Decorative horizontal rules** (`---`) sitting between every section, especially right next to headers that already break the page. The header is doing the work; the rule is filler. Keep `---` only when the content genuinely shifts topic inside the doc (e.g., separating "implementation notes" from "appendix"). Cut when it just decorates section transitions. Especially loud in Notion and other apps that already render visual section breaks.

## Default voice profile

When the user doesn't specify a voice, use:

- **Language**: match the source text. Don't translate.
- **Register**: technical-casual. Not academic, not LinkedIn-influencer.
- **Sentence length**: varied. Mix short with medium and long.
- **Structure**: paragraph prose usually beats bullet lists. Use lists when items are genuinely parallel and indexable.
- **Headers**: descriptive, no emoji, no decorative numbering. Start with a noun or a direct question.
- **Connectors**: "because", "but", "so", "if". Avoid "however", "moreover", "furthermore".
- **Section closers**: factual sentence or question, not aphorism.
- **Quotes and technical jargon**: keep. Common acronyms (API, PR, CLI, SaaS, ARR) stay intact.

The same profile applies across languages: no aphorisms, no corporate-speak, technical-casual register.

## Execution flow

1. **Identify input** (file / pasted text / last output).
2. **Detect source language**.
3. **Mark protected regions** (frontmatter, code blocks, inline code, wikilinks, URLs).
4. **Scan tells** in priority order. List the ones found (up to 8 most relevant, don't overwhelm the user).
5. **Rewrite** preserving factual content and protected regions.
6. **Verify em-dashes**: zero `—` in the output. If any remain, fix before returning.
7. **Present the result** in this format:

   ```
   ## AI tells found

   - <tell 1>: <brief description of where it appeared>
   - <tell 2>: ...
   - ...

   ---

   <humanized text>
   ```

8. **If input was a file**, ask:
   ```
   [overwrite <path> | save as <path>.humanized.md | display only]
   ```
   Wait for the answer. Never overwrite without confirmation.

## Hard rules

- **Zero em-dashes in the output.** Verify before returning. This is the only hard requirement.
- **Don't invent facts.** If a rewrite would require changing a number, name, or technical claim, keep the original even if the sentence reads less smoothly.
- **Don't cut whole sections.** Rewrite at the sentence or paragraph level. If a section is pure AI-tell (e.g., an empty symmetric table), warn before proposing removal.
- **Don't add new content.** Don't pad, don't embellish, don't add an "extra tip".

## What NOT to do

- Don't convert everything to short sentences. A long, well-built sentence is a sign of human prose, not AI.
- Don't strip emoji if the user uses emoji throughout the rest of their vault or project. Only remove decorative AI-generic header emoji.
- Don't shift voice "more formal" or "more casual". Keep the source register (unless the user asks).
- Don't translate the text into another language.
- Don't add a disclaimer ("Here's the humanized version:"). Return the result directly.

## Quick translation examples

**Em-dash → other punctuation:**
- "Cursor is an editor — a fork of VS Code — with an embedded agent." → "Cursor is an editor (a fork of VS Code) with an embedded agent."
- "It works well, but has a cost — and cost matters." → "It works well, but has a cost, and cost matters."

**Bold lead-in → prose:**
- `- **Explicit criterion.** The tests pass.` → `Each prompt had an explicit criterion (the tests pass).`

**Aphoristic closer → factual:**
- "Skill is prompt. Prompt is token. Token is money." → "Every activated skill becomes model input, so it counts toward cost."

**Meta-opening → start with the content:**
- "In this article we'll explore how X works." → (cut) → start describing X directly.

**Decorative `---` → cut:** when a horizontal rule sits between a section's last paragraph and the next `##` header, drop the rule. The header already separates the sections.
