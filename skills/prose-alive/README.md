# prose-alive

A Claude skill that removes LLM artifacts from prose without sanding off the voice. Works on English and Russian.

## Why this exists

Most anti-slop tools cut what's wrong: filler, fake significance, AI vocabulary, mechanical rhythm. The text comes out clean — and just as obviously machine-made as before, because sterile prose is its own LLM tell. This skill cuts AND requires you to add back what LLMs strip: concrete nouns, stance, rhythm variance, the occasional half-thought. The goal is not "clean prose" but "prose that sounds like a person thought it."

The Russian section is built from scratch — not a translation of the English rules — because Russian LLM artifacts are their own thing: канцелярит (Нора Галь wrote the canonical book on it 50 years before GPT), pseudo-context openers, calques like «давайте разберёмся». A naive "works in any language" tool misses all of it.

## How to use

1. Open a new Claude chat and load this skill (or paste the contents of SKILL.md as your message).
2. Paste your text, or point Claude at a file (the skill has Read/Edit tools).
3. Get back three blocks: Diagnosis (what's wrong), Rewrite (cleaned text), Changes (what was edited).

The skill detects the language of your input and applies the matching ruleset — English and Russian rules don't cross-apply. For long pieces (500+ words), the skill edits in passes so changes stay traceable.

## What it covers

**English** — throat-clearing openers, fake significance, AI vocabulary cluster, negative parallelism, rule of three, superficial -ing tails, hedge-and-conclude, mechanical transitions, false agency, em-dash overuse, Wh-word throat-clearing.

**Russian** — канцелярит and цепочки родительных, псевдо-зачины («стоит отметить»), канцелярские предлоги («на основании», «в целях»), псевдо-контекст («в современном мире»), фальшивая значимость, кальки с английского, механические связки, маркеры ллм-лексики, искусственная безупречность.

**Both languages** — concrete-noun forcing, stance enforcement, rhythm variance, permission for self-correction.

## What makes it different

- **Bilingual** with separate catalogs. Other public skills are English-only.
- **Positive targets, not just deletion.** Most skills tell you what to cut; this one also demands what to add.
- **Worked examples** for both languages — full before/after with diagnosis and per-line changes.
- **Anti-cargo-cult section.** Heuristics, not laws — context overrides any rule.
- **Russian rules anchored in Nora Gal**, not auto-translated from English.

## Inspiration

The patterns here are common-knowledge writing wisdom going back decades. Specific intellectual debts:

Wikipedia "Signs of AI writing" (WikiProject AI Cleanup) — the canonical English catalog: https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing

Нора Галь, «Слово живое и мёртвое» — the canonical Russian book on канцелярит and live prose

George Orwell, "Politics and the English Language" — concrete-over-abstract, kill the dead metaphor

## Disclaimer

The skill does not send, log, or collect anything. All editing happens in your Claude chat on the text you provide.

## Author

Mikhail Kokin — Telegram @aigencyworks — aigency.michaelkokin.com
