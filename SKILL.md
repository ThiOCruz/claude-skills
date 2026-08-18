---
name: make-my-text-human
description: >-
  Use when the user asks to "humanize" text, "remove AI tells",
  "make this not sound like AI", "de-robotize", or runs
  `/make-my-text-human`. Detects LLM-writing patterns (em-dashes,
  bold lead-ins, three-part rules, aphoristic closers, inflated
  importance, sales language, vague sources, chatbot residue) and
  rewrites to remove them, without inventing facts. Works in EN,
  PT-BR, and ES, preserving the source language. Accepts a file
  path, pasted text, or (with no argument) the agent's last output.
---

# Make my text human

Takes LLM-generated text and rewrites it to remove AI-writing tells, while preserving factual content and technical structure.

Two failure modes matter equally. Leaving the tells in is the obvious one. The other is over-correcting: stripping a writer's real quirks, flattening long sentences, or replacing a flagged phrase with an invented fact. The false-positive section below exists to hold that line.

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

If another skill or task calls this one as a step (for a commit message, a PR body, a document), return only the final text. No tell list, no commentary.

## Match the writer's voice

If the user supplies a writing sample of their own, read it before rewriting:

1. Note sentence length, word choice, paragraph openings, punctuation habits, recurring phrases, and how they handle transitions.
2. Match those habits. Don't upgrade casual words to formal ones, and don't sand off deliberate quirks.
3. A sample beats every style rule below, including the em-dash rule. If the sample uses em-dashes, keep them at roughly the sample's rate.

With no sample, use the default voice profile near the end of this file.

## Content to NEVER modify

- **YAML frontmatter** (between `---` at the top).
- **Code blocks** (between ``` or indented with 4 spaces). Includes example prompts, shell commands, snippets.
- **Inline code** (between backticks): function names, paths, flags.
- **Wikilinks `[[...]]`** and markdown links `[text](url)`.
- **URLs, paths, shell commands, variable/function/file names**.
- **Factual content**: numbers, dates, proper nouns, quoted citations.
- **Headers that are paths or technical names** (e.g., `## /init: the shortcut worth knowing`).
- **Secondhand text**: a watched phrase inside a quotation, a title, a proper name, or an example where the phrase is being discussed rather than used. This file is full of them.

Humanization edits the prose between these protected islands.

## Content tells

### 1. Inflated importance and legacy

**Watch for:** serves as, stands as, is a testament to, plays a crucial/pivotal/key role, underscores its importance, reflects a broader, marking a turning point, evolving landscape, leaves an indelible mark, deeply rooted.
**PT-BR:** marca um divisor de águas, é um testemunho de, desempenha um papel fundamental, reflete um movimento mais amplo, consolida sua posição, deixa um legado.
**ES:** marca un hito, es un testimonio de, desempeña un papel crucial, refleja una tendencia más amplia, punto de inflexión.
**Problem:** ordinary facts get dressed up as historic turning points.
**Before:** "The institute was established in 1989, marking a pivotal moment in the evolution of regional statistics and reflecting a broader movement toward decentralization."
**After:** "The institute was established in 1989, part of a wider decentralization of administrative functions."

### 2. Name-dropping to prove importance

**Watch for:** lists of famous outlets, follower counts, "featured in national media", "written by a leading expert".
**Problem:** the list stands in for the actual point. It rarely says what was published or what the person argued.
**Before:** "Her work has been cited in The New York Times, BBC, Financial Times, and O Globo. She has over 500,000 followers."
**After:** "Her work has been cited in The New York Times and the BBC."

Keep a citation that carries real content (what was said, where). Don't invent context to justify shortening.

### 3. Shallow analysis with -ing phrases

**Watch for:** highlighting..., underscoring..., ensuring..., reflecting..., symbolizing..., contributing to..., fostering..., showcasing...
**PT-BR:** the gerund tail. "...destacando a importância", "...refletindo o compromisso", "...garantindo maior eficiência", "...consolidando sua posição".
**Problem:** an -ing clause bolted to a plain fact to make it sound deeper.
**Before:** "The palette uses blue, green, and gold, resonating with the region's natural beauty and reflecting the community's deep connection to the land."
**After:** "The palette uses blue, green, and gold, colors meant to evoke local bluebonnets and the Gulf."

### 4. Sales language

**Watch for:** boasts, vibrant, rich (figurative), nestled, in the heart of, breathtaking, must-visit, stunning, renowned, groundbreaking, commitment to excellence, natural beauty.
**PT-BR:** aninhada no coração de, de tirar o fôlego, vibrante, rica cultura, imperdível, renomado, referência no setor, compromisso com a excelência, robusto.
**ES:** ubicado en el corazón de, impresionante, vibrante, imperdible, renombrado, compromiso con la excelencia.
**Problem:** the text reads like an ad, especially about places, products, and organizations.
**Before:** "Nestled in the breathtaking Serra region, the town stands as a vibrant hub with rich cultural heritage."
**After:** "The town is in the Serra region."

### 5. Vague sources

**Watch for:** experts argue, observers have noted, industry reports show, studies suggest, some critics say, several sources.
**PT-BR:** especialistas afirmam, estudos apontam, relatórios do setor indicam, muitos acreditam, observadores destacam.
**ES:** los expertos afirman, según estudios, informes del sector señalan.
**Problem:** a claim assigned to nobody in particular.
**Fix:** name the source if the text provides one. Otherwise cut the claim. Never invent a source to fill the slot.

### 6. Formulaic "challenges and outlook" sections

**Watch for:** headers named Challenges, Future Outlook, Legacy, Desafios e perspectivas, Considerações finais. Also "Despite these challenges...".
**Problem:** a stock section that repeats vague claims instead of adding facts.
**Before:** "Despite its growth, the city faces challenges typical of urban areas. Despite these challenges, it continues to thrive as an integral part of the region."
**After:** "The city has recurring traffic congestion and water shortages."

## Language tells

### 7. Overused AI words

**EN:** delve, crucial, pivotal, key (adj.), landscape (abstract), tapestry, testament, underscore, highlight (verb), showcase, foster, garner, enhance, align with, interplay, intricate, robust, seamless, leverage, holistic, vibrant, valuable, enduring, quietly, additionally.
**PT-BR:** crucial, fundamental, robusto, mergulhar, aprofundar, panorama, cenário, jornada, ressaltar, destacar, alavancar, otimizar, sinergia, holístico, impactante, transformador, abrangente, vale ressaltar, em suma, no entanto, além disso, dito isso.
**ES:** crucial, fundamental, sumergirse, panorama, ámbito, aprovechar, potenciar, holístico, cabe destacar, en resumen, sin embargo, además.
**Problem:** these words appear far more often in model output than in most people's writing, and they cluster.
**Fix:** replace with the plain word. One "crucial" in a page is fine. Four is the tell.

### 8. Avoiding is, are, and has

**Watch for:** serves as, stands as, represents, constitutes, features, offers, boasts.
**PT-BR:** consiste em, configura-se como, apresenta-se como, conta com, dispõe de.
**Before:** "Gallery 825 serves as the association's exhibition space and boasts over 3,000 square feet."
**After:** "Gallery 825 is the association's exhibition space. It has about 3,000 square feet."

### 9. "Not just X but Y" and clipped negative endings

The standard corporate-blog construction: "It's not just a feature, it's a way of thinking." Also "Not only... but also".
**PT-BR:** "não é apenas X, é Y", "mais do que X, é Y".
It also shows up as a clipped tail instead of a clause: "The options come from the selected item, no guessing." → "The options come from the selected item, so the user doesn't have to guess."

### 10. Forced groups of three

Parallel triplets with identical rhythm: "fast, cheap, simple"; "Short. Direct. Clear."; "inovação, inspiração e insights".
Keep the triple when reality has three items (three models, three environments). Break it when it's decorative.

### 11. Synonym cycling and repeated sentence openings

**Problem:** the model handles repetition by rule rather than by ear. It renames the same subject every sentence, or starts five sentences with the same subject.
**Before:** "The protagonist faces obstacles. The main character must adapt. The central figure eventually wins."
**After:** "The protagonist faces obstacles but eventually wins."

Fix the repeated *pattern*, not the repeated word. The surviving sentence may still open with the same subject.

### 12. False "from X to Y" ranges

"From the Big Bang to the cosmic web, from stellar birth to dark matter." X and Y don't form a range; they're just two items with a preposition between them.
**PT-BR:** "de X a Y" com a mesma função decorativa.
**Fix:** list the items plainly.

### 13. Passive voice and missing subjects

**Before:** "No configuration file needed. Results are preserved automatically."
**After:** "You don't need a config file. The system saves results automatically."
Use active voice when it makes the actor visible. Passive is fine when the actor is genuinely irrelevant.

### 14. Hyphen pileups (mostly EN)

data-driven, cross-functional, client-facing, end-to-end, real-time, long-term, high-quality. Keep the hyphen before a noun ("a high-quality report"), drop it after ("the report is high quality"). Not an issue in PT-BR or ES.

## Format tells

### 15. Em-dashes

**Rule:** zero em-dashes (`—`) or en-dashes (`–`) in the output, unless the writer's sample uses them. Replace with a comma, period, colon, or parentheses, or rewrite the sentence. Also catch spaced dashes (` — `) and double hyphens (` -- `) used as dashes, and decorative ones in lists (`- item — explanation`).
**Before:** "The term is promoted by institutions—not by the people—even in official documents."
**After:** "The term is promoted by institutions, not by the people, even in official documents."

Search the final text for `—` and `–` before returning it.

### 16. Headers with emoji

`## 🎯 Goal`, `### ⚡ Action`. Also emoji as bullet decoration. Cut them unless the user uses emoji throughout the rest of the document or vault.

### 17. Meta-numbered headers

"Level 1", "Step 3", "Stage 2", "Fase 1", when there's no real curriculum or sequence behind the numbering.

### 18. Serial bold lead-ins and bold sprinkling

`**X.** explanation. **Y.** explanation.` in a row, especially as bullets. Also inline bold scattered across a paragraph with no clear reason.
**Before:** "It combines **OKRs**, **KPIs**, and tools like the **Business Model Canvas**."
**After:** "It combines OKRs, KPIs, and tools like the Business Model Canvas."

### 19. Title case in headings

`## Strategic Negotiations And Global Partnerships` → `## Strategic negotiations and global partnerships`. In PT-BR and ES, sentence case is the norm anyway, so title case is a strong tell.

### 20. Curly quotes

Straight quotes when the writer or the target format uses them. Weak signal on its own (macOS, Word, and Google Docs auto-curl), so only act on it alongside other tells or in code-adjacent documents.

### 21. Decorative horizontal rules

`---` between every section, especially right next to a header that already breaks the page. Keep the rule only when the content genuinely shifts (implementation notes to appendix). Cut it when it just decorates a section transition. Loudest in Notion and other apps that already render section breaks.

### 22. Symmetric tables

Tables that exist to create visual parallelism between two concepts without carrying real information. If every cell is a rephrasing of the header, it's decoration.

## Chatbot residue

### 23. Chatbot text left in the answer

"I hope this helps", "Certainly!", "Here's a...", "Would you like me to expand?", "Let me know if...", "Espero que ajude", "Quer que eu detalhe?".

### 24. Knowledge-cutoff disclaimers and speculative gap-fill

**Watch for:** as of my last update, while specific details are limited, based on available information, not publicly available, maintains a low profile, likely began, it is believed that.
**Problem:** the model admits it found nothing, then fills the gap with a plausible guess presented as fact.
**Before:** "Details about the founding are not well documented, but it appears to have been established in the 1990s."
**After:** "The founding date isn't documented in the available sources." Or cut the sentence.

### 25. Sycophancy

"Great question!", "You're absolutely right", "That's an excellent point", "Ótima pergunta!". Cut the praise, keep the answer.

## Rhetoric and filler

### 26. Filler phrases

- "in order to achieve this" → "to achieve this"
- "due to the fact that" → "because"
- "at this point in time" → "now"
- "it is important to note that the data shows" → "the data shows"
- "the system has the ability to process" → "the system can process"
- PT-BR: "no sentido de", "de forma a", "é importante ressaltar que", "no que diz respeito a", "tendo em vista que".

### 27. Stacked hedging

"perhaps", "maybe", "it's possible that", "could potentially", "might arguably", piled until nothing is claimed. Keep a qualifier the source supports. Cut the ones that only patch an earlier overstatement.

### 28. Generic positive endings

"The future looks bright." "Exciting times ahead." "A step in the right direction." "O futuro é promissor." "Veio para ficar."
**Fix:** end on the last concrete fact. If the source states real plans, use those.

### 29. Aphoristic closers and tweetable quotables

A short punchline closing a section ("It's not just a feature. It's a way of thinking."), or a one-line paragraph isolated mid-text to be quotable. Replace with the specific claim it was standing in for.

### 30. Rhythmic jingle prose

Sentences in syntactic parallelism that read like slogans. Break the parallelism, vary the length.

### 31. Announcing instead of stating

**Watch for:** "Let's dive in", "let's break this down", "here's what you need to know", "in this article we'll explore", "as we saw above", "before we continue", "without further ado". Section names like "The catch", "The secret", "The twist", "O detalhe que importa".
**PT-BR:** "vamos mergulhar", "bora lá", "sem mais delongas", "o que você precisa saber", "vamos por partes".
Also the casual register of the same move: "one thing that bit me here, pay attention".
**Fix:** delete the announcement and state the point. Trust the reader.

### 32. A heading repeated in the first sentence

A header followed by a one-line paragraph that only restates it, before the real content starts. Cut the restatement.

### 33. Forced punchlines and dramatic fragments

"Then it arrived. No preference for symmetry. No nostalgia. The old rules were gone." One short sentence adds emphasis. A row of them feels staged.

### 34. Formulaic sayings and decorative equations

"X is the language of Y", "X is the new Y", "X becomes a trap", "the currency of", "the architecture of". Also textual equations ("Skill = post-it for the agent").
**PT-BR:** "X é o novo Y", "X é a linguagem de Y", "no fim das contas, X é sobre Y".
**Fix:** state the specific claim the saying was compressing.

### 35. Pretending to reveal a deeper truth

"The real question is", "at its core", "what really matters", "fundamentally", "the heart of the matter", "no fundo", "o cerne da questão", "a verdadeira questão é".
**Fix:** drop the frame, keep the claim.

### 36. Fake-candid openings

"Honestly?", "Look,", "Here's the thing", "Let's be honest", "Real talk", "Olha,", "Sinceramente?", "A real é que", used as a staged pause before an ordinary point. The tell is the standalone theatrical opener, not the word itself. "Honestly" mid-sentence is normal speech.

### 37. Answering objections nobody raised

**Watch for:** "This isn't really about...", "I'm not saying...", "To be clear,", "Don't get me wrong", "You could frame it differently, but", "Não que isso signifique", "Longe de mim dizer que".
**Problem:** a defense against an objection that appears nowhere in the text, usually a leftover from an earlier draft.
**Fix:** cut the defense. If it contains a real claim, state that claim directly. Keep an objection that names its source or gets a full answer.

### 38. Rejecting fake alternatives

**Watch for:** "A tempting approach would be", "One might be tempted to", "An obvious solution would be", "You might think... but", "Uma opção tentadora seria".
**Problem:** an option no reader would consider, introduced, dismissed in a clause, and never mentioned again.
**Before:** "Tokens rotate every 24 hours. A tempting approach would be to restart the auth service on a cron, but that would drop active sessions. Rotation happens in place."
**After:** "Tokens rotate every 24 hours, in place, and clients refresh transparently."

One rejected option can be legitimate in a design doc. Several short unrelated rejections is the tell.

### 39. Writing about the previous version

Documentation and code comments should describe current behavior. Mention the old version only in changelogs, release notes, and migration guides.
**Before:** "This function was added to replace the previous approach, which caused O(n²) performance."
**After:** "This function uses a hash map for O(1) lookups."

## Check for false positives

### What not to flag

None of these is evidence by itself:

- **Clean grammar and consistent style.** Many people write well or have editors. Polish is not a tell.
- **Mixed casual and formal register.** Often just the writer's field or age.
- **Dry, bland prose.** AI has *specific* tells. Dullness without them is only dullness.
- **Formal vocabulary in general.** Section 7 lists particular overused words. Don't simplify every formal word you see.
- **Isolated connectors.** One "however" or "moreover" is nothing. The tell is the pile.
- **Curly quotes alone.** Most editors auto-curl by default.
- **Em-dashes alone.** Plenty of journalists use them constantly. They count as evidence only next to formulaic rhythm. (The zero-dash output rule is a style choice for the rewrite, not proof the source was AI.)
- **One short sentence for emphasis.** Flag fragments only in runs.
- **Deliberate repeated openings.** "She came. She saw. She conquered." is rhythm, not laziness.
- **Salutations and sign-offs.** They predate chatbots by centuries.
- **Real disclaimers.** Keep scope statements, legal and safety notices, corrections, named objections, and FAQ answers.
- **Real alternatives.** Keep options a reader would actually weigh in a design doc or tutorial.
- **Missing citations.** Most writing is unsourced. That proves nothing.
- **Correct, complex formatting.** Templates and visual editors produce clean output with no model involved.
- **Anything written before November 30, 2022.** ChatGPT's launch date.

### Human details to keep

These usually carry the voice. Keep them unless they break the meaning:

- **Oddly specific details.** A real address, a strange quote, "the lawyer who used to work upstairs from my dentist".
- **Mixed feelings and unresolved tension.** "I think this is mostly good, but it bothers me and I can't say why."
- **Dated references.** Slang, memes, in-jokes tied to a year and a subculture. Models lag by a year or more.
- **Deliberate choices the writer can defend.** A cut, a word, a fragment they meant.
- **Uneven sentence length.** Real writing alternates. Model output drifts toward even mid-length cadence.
- **Asides, parentheticals, and self-corrections.** "(I keep wanting to write 'almost' here, but it really was certain.)"

When unsure, look for several tells together. One em-dash proves nothing. Four stock patterns in one paragraph is a different matter.

## Default voice profile

When the user gives no sample and no instruction:

- **Language**: match the source. Don't translate.
- **Register**: technical-casual. Not academic, not LinkedIn-influencer.
- **Sentence length**: varied. Mix short with medium and long.
- **Structure**: paragraph prose usually beats bullet lists. Use lists when items are genuinely parallel and indexable.
- **Headers**: descriptive, no emoji, no decorative numbering. Start with a noun or a direct question.
- **Connectors**: "because", "but", "so", "if". Avoid "however", "moreover", "furthermore".
- **Section closers**: a factual sentence or a question, not an aphorism.
- **Quotes and jargon**: keep. Common acronyms (API, PR, CLI, SaaS, ARR) stay intact.
- **Personality**: fits blog posts, essays, opinion, personal writing. Keep reference, technical, legal, and factual text neutral. Never invent an opinion to make text feel personal, and never invent a fact to support one.

The same profile applies across languages: no aphorisms, no corporate-speak, technical-casual register.

## Execution flow

1. **Identify input** (file / pasted text / last output).
2. **Detect source language.**
3. **Read the writing sample** if the user provided one. It overrides the style rules.
4. **Mark protected regions** (frontmatter, code blocks, inline code, wikilinks, URLs, quoted text).
5. **Scan tells** in priority order. List the ones found (up to 8 most relevant, don't overwhelm the user). Run each candidate past the false-positive list before counting it.
6. **Rewrite**, preserving factual content and protected regions. Rewrite the paragraph around its point instead of patching one flagged phrase at a time.
7. **Audit the draft** with two questions:
   - What still reads as AI?
   - Did the rewrite add or drop any fact, name, number, date, quote, citation, or ranking? Any addition or loss is a bug, not a style choice.
8. **Verify dashes**: zero `—` and `–` in the output, unless the sample uses them.
9. **Present the result** in this format:

   ```
   ## AI tells found

   - <tell 1>: <where it appeared>
   - <tell 2>: ...

   <humanized text>
   ```

10. **If input was a file**, ask:
   ```
   [overwrite <path> | save as <path>.humanized.md | display only]
   ```
   Wait for the answer. Never overwrite without confirmation.

## Hard rules

- **Zero em-dashes in the output**, unless the writer's sample uses them. Verify before returning.
- **Don't invent facts.** No new name, number, date, quote, or citation unless it comes from the source or the user. If a sentence needs a detail you don't have, ask for it or write a simpler sentence. Fiction is exempt.
- **Don't lose facts either.** You may shorten, expand, merge, or split. The information survives the restructuring.
- **Don't cut whole sections.** Rewrite at sentence or paragraph level. If a section is pure tell (an empty symmetric table, a stock "Future outlook"), say so and propose removal instead of doing it silently.
- **Don't add new content.** No padding, no embellishment, no bonus tip.

## What NOT to do

- Don't convert everything to short sentences. A long, well-built sentence is a sign of human prose, not AI.
- Don't strip emoji if the user uses emoji throughout the rest of their vault or project. Only remove decorative AI-generic header emoji.
- Don't shift the register more formal or more casual. Keep the source voice unless asked.
- Don't translate the text.
- Don't add a preamble ("Here's the humanized version"). Return the result directly.
- Don't rewrite a watched phrase that's being quoted or discussed rather than used.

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

**Vague source → named or cut:**
- "Especialistas afirmam que a adoção cresce." → "A pesquisa X registrou adoção de 12% em 2025." Or cut the sentence.

**Inflated importance → plain fact:**
- "The launch marks a pivotal moment in the company's evolution." → "The company launched the product in March."

**Decorative `---` → cut:** when a horizontal rule sits between a section's last paragraph and the next `##` header, drop the rule. The header already separates the sections.

## Source

The pattern catalog draws on [Wikipedia: Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing), maintained by WikiProject AI Cleanup, and on [blader/humanizer](https://github.com/blader/humanizer) (MIT), which organized those patterns into skill form. The multilingual word lists, the protected-region rules, and the input modes are this skill's own.
