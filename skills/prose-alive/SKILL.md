---
name: prose-alive
description: >
  Edit prose to remove LLM artifacts (filler, fake significance, mechanical rhythm, AI vocabulary) while keeping the voice alive — specific, opinionated, varied. Works on both English and Russian text with separate pattern catalogs for each language. Use when the user asks to clean a draft, kill AI slop, make text sound less robotic, fix канцелярит, or get prose past the "obviously written by ChatGPT" smell test. Trigger on: "почисти текст", "убери ллм", "сделай живее", "edit this draft", "remove AI tells", "humanize", "anti-slop".
allowed-tools:
  - Read
  - Edit
  - Write
---

# Prose Alive

Before returning the edit, compare names, numbers, dates, quotes, links and who did what against the original. Preserve uncertainty and shared credit. Flag a factual conflict separately instead of resolving it by guesswork.

Edit prose to remove LLM artifacts without sanding off the voice.

"Clean" is easy, and sterile prose is just as obviously machine-made as slop. The goal is **alive**: specific, opinionated, varied, willing to risk a position. This skill cuts what LLMs add AND requires you to add back what LLMs strip — concrete nouns, stance, rhythm variance, the occasional half-thought.

---

## How to use

The user will paste text or point to a file. Your job:

0. **Detect language first.** Look at the first ~100 words of the input.
   - Mostly English → use the English block. Skip the Russian block entirely.
   - Mostly Russian → use the Russian block. Skip the English block entirely.
   - Mixed (e.g. RU text with English terms) → ask the user which language to prioritize before editing.

   Do not cross-apply rules. Russian and English LLM tells are different beasts; treating them as one watered-down list gives worse output for both.

1. **Diagnose** — run the two tests below, name what's wrong in 2-4 lines.
2. **Edit** — rewrite applying the rules in the relevant language section.
3. **Annotate** — for each substantive change, show original and replacement on one line: `"original" → "new"`. Skip trivial edits.
4. **Verify** — confirm the rewrite passes both tests. If it doesn't, do another pass.

For text over ~500 words, edit in passes (one pattern type per pass) so changes stay traceable.

---

## Two diagnostic tests

**1. Treadmill test.** Mentally reshuffle the paragraphs. If the meaning survives, the prose has no argument — each paragraph is a self-contained smooth blob. Live prose has paragraphs that depend on each other.

**2. Burstiness check.** Count sentence lengths in any 200-word window. You should see at least one sentence under 7 words and one over 22. If everything sits between 12-18 words, the text is metronomic — a strong LLM tell.

---

## English: what to cut

**Throat-clearing openers.** "It's worth noting that", "It's important to note", "Here's the thing", "Let's dive in", "Let me explain". Delete; start with the actual point.

**Fake significance.** "stands as", "serves as", "represents", "marks a pivotal moment", "underscores the importance of". Replace with `is` or a verb that does work.

**AI vocabulary cluster.** delve, leverage, tapestry, landscape, pivotal, crucial, robust, intricate, underscore, testament, vibrant, foster, navigate, embark, ensure. Replace with plain words or cut.

**Negative parallelism.** "Not just X, but Y" / "It's not X, it's Y". State Y directly.

**Rule of three.** Three adjectives, three clauses, three examples — every time. Cut one. Two beats three when there's no third reason for it.

**Superficial -ing tails.** "...highlighting the importance of...", "...emphasizing the need...", "...fostering growth...". These trail off without saying anything. Cut.

**Hedge-and-conclude.** "Despite its challenges, X continues to thrive." Pick one side or write a real sentence.

**Mechanical transitions.** Moreover / Furthermore / Additionally / However repeated as glue. Most can be deleted; the sentence still works.

**False agency.** "This essay argues...", "The data tells us...", "The complaint becomes a fix." Name the human. *You* argue, *the team* shipped, *researchers* found.

**Em-dash overuse.** One per paragraph max. If you have three, two should be commas or periods.

**Wh-word throat-clearing.** "What's interesting is that...", "Why does this matter?" Just say the interesting thing.

## English: what to add back

**One concrete noun per paragraph.** Not "the weather was bad" — "the rain went down my collar." Not "user friction" — "they bounced after the third password reset." If a paragraph has no concrete noun, force one in.

**Stance.** Every section should make at least one claim a reasonable person could disagree with. If everything is "it depends" and "balanced perspective," there's no thinking behind it.

**Rhythm variance.** After the edit, deliberately break long-sentence streaks with a short one. Three words. Then move on.

**Self-correction.** One per ~500 words: "actually, scratch that" / "I keep wanting to say X, but the truer thing is Y" / "(maybe — I'm not sure)." LLMs sand these off; humans leave them.

**Specific over general.** "Three years" beats "a while." "Stripe checkout" beats "the payment flow." "My ex" beats "someone I was close to."

### Worked example (English)

**Before** — typical SaaS blog intro:

> In today's rapidly evolving digital landscape, customer experience has emerged as a pivotal cornerstone of business success. It's worth noting that companies leveraging cutting-edge AI solutions are not just keeping pace — they're reshaping the very fabric of how brands connect with consumers. From streamlining workflows to delivering personalized experiences, AI is fostering a new era of customer-centric innovation.

**Diagnosis:** "in today's rapidly evolving" (pseudo-context), "pivotal cornerstone" (fake significance), "leveraging cutting-edge" (AI vocab), "not just X — they're Y" (negative parallelism), "reshaping the very fabric" (inflation), "fostering a new era" (-ing tail). Burstiness: all three sentences 22-25 words. Treadmill: paragraphs fully reorderable.

**After** — aim for a register like The Verge: opinionated, concrete, willing to roll its eyes.

> Every B2B company now claims AI improves customer experience. In practice, it means: a chatbot deflects 30% of tickets, and the dashboard has a "summary" button. That's fine. It's just not what the marketing copy is selling, which is closer to telepathy.

**Changes:**
- "In today's rapidly evolving digital landscape" → deleted (pseudo-context)
- "pivotal cornerstone of business success" → "improves customer experience"
- "leveraging cutting-edge AI solutions" → "AI" (cluster gone)
- "not just keeping pace — they're reshaping the very fabric" → deleted, replaced with a concrete example
- Added: "That's fine." (3 words — burstiness) and stance ("not what the marketing copy is selling")

---

## Русский: что вырезать

Русский слоп — смесь канцелярита (по Норе Галь) и кальки с английских ллм-шаблонов.

**Псевдо-зачины.** «Стоит отметить, что...», «Важно понимать, что...», «Следует учитывать...», «Хочется подчеркнуть...». Удалить, начать с сути.

**Канцелярит (Галь).** Отглагольные существительные вместо глаголов: «осуществление поставки» → «доставили», «проведение анализа» → «разобрали», «выполнение задачи» → «сделали». Цепочки родительных падежей: «решение вопроса повышения эффективности работы» — переписать в нормальный порядок.

**Канцелярские предлоги.** «на основании», «в целях», «в соответствии с», «в рамках», «в связи с» — почти всегда заменяются на «для», «по» или вырезаются.

**Псевдо-контекст.** «В современном мире...», «В условиях стремительного развития...», «В эпоху цифровизации...». Целым абзацем в мусор.

**Фальшивая значимость.** «играет ключевую роль», «является важным элементом», «занимает особое место», «представляет собой». «Является» почти всегда лишнее: «X является способом» → «X — это способ» или «X помогает...».

**Кальки с английского.** «Давайте разберёмся» (Let's dive in), «не просто X, а Y» (not just X but Y), «погружение в тему», «глубокое понимание». Переводные штампы, видно сразу.

**Механические связки.** «Таким образом», «В итоге», «Однако», «При этом», «Тем не менее» по 5-10 раз на пост — звено, держащее текст вместо мысли. Большую часть можно удалить.

**Слова-маркеры ллм.** ключевой, комплексный, инновационный, эффективный, оптимальный, актуальный, динамичный, грамотный, качественный. Не запрет, но если их больше двух на абзац — переписать.

**Искусственная безупречность.** Если в тексте на 500 слов нет ни одного «ну», «вроде», «короче», «по-моему» — это ллм. Не вставлять искусственно, но если они уместны, не выпиливать.

## Русский: что добавить

**Конкретные существительные вместо абстракций.** Не «низкая вовлечённость аудитории» — «из 200 подписчиков комментировал один». Не «оптимизация процессов» — «убрали три согласования, выкатили за день».

**Глаголы вместо «является».** Канцелярит держится на глаголе-связке. Замени на действие — текст оживает мгновенно.

**Личная позиция.** Один тезис в раздел, с которым можно поспорить. Не «у подхода есть плюсы и минусы» — «я бы так не делал, потому что X».

**Ритм.** Длинная фраза, потом короткая. Три слова. И снова длинная, со всеми её придаточными и оборотами, потому что иногда мысль не помещается в три слова.

**Признание сомнения.** «Не уверен», «может, ошибаюсь», «(тут я могу быть неправ)». Раз на 500 слов. Ллм не сомневается — это его выдаёт.

### Worked example (Russian)

**Было** — типичный лендинг digital-агентства:

> В современном мире цифровой трансформации эффективное взаимодействие с клиентами играет ключевую роль в развитии бизнеса. Стоит отметить, что компании, внедряющие инновационные ИИ-решения, не просто оптимизируют процессы, а формируют новый стандарт клиентского сервиса. Грамотное применение искусственного интеллекта позволяет осуществлять персонализацию коммуникаций, обеспечивая высокий уровень вовлечённости аудитории.

**Диагностика:** «В современном мире...» (псевдо-контекст), «играет ключевую роль» (фальшивая значимость), «стоит отметить» (псевдо-зачин), «не просто X, а Y» (калька с английского), «инновационные / грамотное / эффективное» (маркеры ллм-лексики), «осуществлять персонализацию» (канцелярит — отглагольное вместо глагола), «обеспечивая высокий уровень» (-ing tail). Все три предложения 18-25 слов, ритм метронома.

**Стало** — целься в регистр Тинькофф-журнала: конкретно, с позицией, без напыщенности.

> Каждое второе агентство сейчас обещает «ИИ-трансформацию клиентского сервиса». На деле это значит: чат-бот забирает 30% типовых тикетов, остальные всё равно дочитывает живой саппорт. И это нормально. Просто это не то, что продаёт лендинг.

**Правки:**
- «В современном мире цифровой трансформации» → удалено (псевдо-контекст)
- «играет ключевую роль в развитии бизнеса» → «обещает ИИ-трансформацию» (конкретное действие)
- «стоит отметить, что компании, внедряющие инновационные ИИ-решения» → «каждое второе агентство»
- «не просто оптимизируют процессы, а формируют новый стандарт» → удалено, заменено на конкретный пример (30% тикетов)
- «осуществлять персонализацию коммуникаций» → деконструировано в живое действие
- Добавлено: «И это нормально.» (3 слова — ритм) и позиция автора («не то, что продаёт лендинг»)

---

## Anti-cargo-cult

These rules are heuristics, not laws.

- «Однако» иногда — единственное точное слово. Не вырезать ради вырезания.
- Em-dash sometimes IS the right punctuation. The rule is "not three per paragraph", not "never".
- A long sentence with five clauses can be perfect if the clauses earn their keep.
- «Является» уместно в юридическом или строго формальном тексте.

If a flagged pattern is the right choice for the context, keep it. The skill catches defaults; the writer overrides.

---

## Output format

For any rewrite, return three blocks:

--- Diagnosis ---
[2-4 lines: which tests failed, which pattern types dominated]
--- End Diagnosis ---

--- Rewrite ---
[clean text]
--- End Rewrite ---

--- Changes ---
[bullet list of substantive edits in "original" → "new" form, one per line]
--- End Changes ---

Do not wrap in code blocks. Do not add introductory or closing text.
