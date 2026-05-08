---
name: humanize
description: Use quando o usuário pedir pra "humanizar" um texto, "remover traços de AI", "tirar cara de IA", "desrobotizar", ou rodar `/humanize`. Detecta padrões clássicos de escrita gerada por LLM (em-dashes, bold lead-ins, três-partes, fechos aforísticos, signposting meta) e reescreve removendo eles. Funciona em PT-BR, EN e ES, com perfil de voz preferido do Thiago como padrão. Aceita: caminho de arquivo, texto colado, ou (sem argumento) o último output do agente.
---

# Humanize

Pega um texto gerado por LLM e reescreve removendo os tells clássicos de escrita-IA, preservando conteúdo factual e estrutura técnica.

## Quando ativar

Dispara quando o usuário:

- Roda `/humanize`.
- Pede "humaniza isso", "remove os traços de AI", "tira cara de IA", "desrobotiza", "passe o /humanize".
- Pede revisão de texto reclamando que parece gerado por IA.

## Como receber input

Tenta nessa ordem:

1. **Argumento é caminho de arquivo válido** → lê o arquivo. Trabalha sobre o conteúdo. Ao final, pergunta:
   ```
   [sobrescrever | salvar como <path>.humanized.md | só mostrar]
   ```
2. **Argumento é texto colado** (não é caminho) → trata como o texto a humanizar. Devolve o resultado em chat.
3. **Sem argumento** → trabalha sobre o último output do próprio agente na conversa atual. Avisa qual output foi escolhido antes de começar.

Se múltiplos arquivos forem passados, processa um por vez.

## Conteúdo que NUNCA modificar

- **YAML frontmatter** (entre `---` no topo).
- **Code blocks** (entre ``` ou indentados com 4 espaços). Inclui prompts de exemplo, comandos shell, snippets.
- **Inline code** (entre crases): nomes de função, paths, flags.
- **Wikilinks `[[...]]`** e markdown links `[text](url)`.
- **URLs, paths, comandos shell, nomes de variável/função/arquivo**.
- **Conteúdo factual**: números, datas, nomes próprios, citações entre aspas.
- **Headers que sejam paths/nomes técnicos** (ex: `## /init: o atalho que vale conhecer`).

A humanização mexe na prosa entre essas ilhas protegidas.

## Os 15 AI tells canônicos

Detectar e remover/reescrever:

1. **Em-dashes** (`—`). Regra forte: zero em-dashes no output. Substitui por vírgula, ponto, dois pontos, parênteses ou reescreve a frase. Inclui em-dashes "decorativos" em listas tipo `- item — explicação`.
2. **Headers com emoji** (`## 🎯 Objetivo`, `### ⚡ Ação`).
3. **Headers numerados meta** ("Nível 1", "Etapa 3", "Passo 2") quando não fazem parte de um curriculum real.
4. **Bold lead-ins em série**: `**X.** explicação. **Y.** explicação. **Z.** explicação.` Especialmente em bullet lists.
5. **Three-part rule**: triplas paralelas com ritmo idêntico ("rápido, barato, simples"; "Curto. Direto. Claro."). Mantém quando a realidade é três (ex: três modelos da Anthropic). Quebra quando é decorativo.
6. **Fechos aforísticos**: frase curta punchline no fim de seção/artigo. ("Não é só uma feature. É um modo de pensar.")
7. **"Pegadinha"-style section names**: "A pegadinha", "O segredo", "O detalhe que importa", "A virada".
8. **Rhythmic jingle prose**: frases em paralelismo sintático que parecem slogan.
9. **Meta-openings**: "Neste artigo vamos falar sobre...", "Esse texto te leva por...", "Os parágrafos a seguir...".
10. **Tweetable quotables** plantados no meio do texto: frase curta isolada num parágrafo só.
11. **Closing flourish**: parágrafo final com tom inspiracional/sentencioso.
12. **Symmetric tables**: tabelas que existem só pra criar paralelismo visual entre dois conceitos sem informação real.
13. **Explicit signposting**: "Como vimos acima", "no próximo parágrafo", "antes de continuar". Confia no leitor.
14. **Hedging excessivo**: "talvez", "pode ser que", "é possível que" empilhados.
15. **"Não é apenas X mas Y" / "Não é X. É Y."** Construção retórica padrão de blog corporativo.
16. **"X = Y" definitions**: equações textuais decorativas ("Skill = post-it pro agente").

## Perfil de voz padrão (Thiago)

Quando o usuário não especifica voz, use:

- **Idioma**: PT-BR (a menos que o texto fonte seja outro idioma — aí mantém).
- **Registro**: técnico-casual. Não acadêmico, não LinkedIn-influencer.
- **Sentença**: comprimento variado. Mistura frase curta com frase média/longa.
- **Estrutura**: prosa em parágrafo geralmente vence lista. Usa lista quando os itens são realmente paralelos e indexáveis.
- **Headers**: descritivos, sem emoji, sem numeração decorativa. Começam com substantivo ou pergunta direta.
- **Conexões**: "porque", "mas", "ou seja", "se" — evita "no entanto", "ademais", "outrossim".
- **Fechos de seção**: frase factual ou pergunta, não aforismo.
- **Aspas e jargão técnico**: mantém. Acrônimos comuns (API, PR, CLI, SaaS, ARR) ficam intactos.

Outros idiomas: porta o mesmo perfil — sem aforismo, sem corporate-speak, registro técnico-casual.

## Fluxo de execução

1. **Identifica input** (arquivo / texto colado / último output).
2. **Detecta idioma** do texto fonte.
3. **Marca regiões protegidas** (frontmatter, code blocks, inline code, wikilinks, URLs).
4. **Scaneia tells** em ordem de prioridade. Lista os encontrados (até 8 mais relevantes — não sobrecarrega o usuário).
5. **Reescreve** preservando conteúdo factual e regiões protegidas.
6. **Verifica em-dashes**: zero `—` no output. Se sobrou algum, corrige antes de devolver.
7. **Apresenta resultado** no formato:

   ```
   ## AI tells encontrados

   - <tell 1>: <breve descrição de onde apareceu>
   - <tell 2>: ...
   - ...

   ---

   <texto humanizado>
   ```

8. **Se input foi arquivo**, pergunta:
   ```
   [sobrescrever <path> | salvar como <path>.humanized.md | só mostrar]
   ```
   Aguarda resposta. Não sobrescreve sem confirmação.

## Regras duras

- **Zero em-dashes no output.** Verifica antes de devolver. Esse é o único hard requirement.
- **Não inventa fato.** Se a reescrita exigiria mudar número, nome ou afirmação técnica, mantém o original mesmo se a frase ficar menos fluida.
- **Não corta seção inteira.** Reescreve no nível da frase/parágrafo. Se uma seção é AI-tell-puro (ex: tabela simétrica vazia), avisa antes de propor remoção.
- **Não adiciona conteúdo novo.** Não infla, não embeleza, não adiciona "dica extra".

## O que NÃO fazer

- Não converte tudo em frase curta. Frase longa bem construída é sinal de prosa humana, não de IA.
- Não remove emoji se o usuário usa emoji no resto do vault/projeto. Só remove emoji decorativo de header AI-genérico.
- Não muda voz pra "mais formal" ou "mais casual" — mantém o registro do texto fonte (a menos que o usuário peça).
- Não traduz o texto pra outro idioma.
- Não adiciona disclaimer ("Aqui está a versão humanizada:"). Devolve o resultado direto.

## Exemplos rápidos de tradução

**Em-dash → outra pontuação:**
- "Cursor é um editor — fork do VS Code — com agente embutido." → "Cursor é um editor (fork do VS Code) com agente embutido."
- "Funciona bem, mas tem custo — e custo importa." → "Funciona bem, mas tem custo, e custo importa."

**Bold lead-in → prosa:**
- `- **Critério explícito.** Os testes passam.` → `Cada prompt tinha critério explícito (os testes passam).`

**Fecho aforístico → factual:**
- "Skill é prompt. Prompt é token. Token é dinheiro." → "Toda skill ativada vira input do modelo, então conta no custo."

**Meta-opening → começa pelo conteúdo:**
- "Neste artigo vamos explorar como funciona X." → (cortar) → começa direto descrevendo X.
