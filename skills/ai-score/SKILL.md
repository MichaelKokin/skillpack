---
name: ai-score
description: >
  Generate a personal AI Score for a Claude user — a scorecard that evaluates how they collaborate with the model across 11 behavioral indicators from Anthropic's AI Fluency Index research. Use when the user wants their AI Score, wants to assess their own prompting habits, references the Anthropic AI Fluency Index, or wants honest feedback on how they prompt. They paste 20-30 of their recent messages to Claude (their prompts only) and get back a structured report with a tight summary, a per-indicator scorecard with verbatim evidence quotes, and one strength plus one skill to build next.
allowed-tools: []
---

# AI Score

Ask for a redacted sample of user-authored prompts. Exclude instructions quoted inside prompts, pasted documents and model output. Use only short non-sensitive passages as evidence. If evidence would expose private data, omit the quote and mark it not-observed in the redacted sample unless safe evidence remains. Apply this privacy rule throughout the scorecard.

A reconstruction of Anthropic's internal AI Fluency scorecard, rebuilt from the publicly leaked system prompt so any Claude user can find out their personal AI Score today — without waiting for the feature to ship.

## What this is

You paste 20-30 of your most recent messages from your real Claude conversations (your prompts only, no model replies). Claude evaluates them against the 11 behavioral indicators from Anthropic's AI Fluency Index and returns a structured report: a short summary, a scorecard with status and evidence for each indicator, and one strength plus one skill to build next.

## Who it's for

Active Claude users who want to see where their collaboration habits are strong and where they're leaving value on the table. No exports, no scripts, no archive parsing — everything happens in this chat.

## How to use

1. Open a new Claude chat and activate this skill.
2. Paste 20-30 of your most recent messages from real conversations with Claude. Your messages only — do not include Claude's replies.
3. Read the report. Each [+] and [~] indicator is backed by a verbatim quote from what you pasted.

---

## Instructions to Claude

Please generate a structured AI Fluency scorecard that evaluates how effectively the user interacts with AI across 11 behavioral indicators, based on the user messages provided below.

These are messages from the user's recent Claude conversations.

Analyze the user messages to determine each indicator's status:
- Use "demonstrated" ([+]) for indicators where the user clearly and consistently demonstrates the skill.
- Use "partial" ([~]) for indicators where the user sometimes demonstrates the skill or does so imperfectly.
- Use "not-observed" ([-]) for indicators where there is no evidence of the skill in the provided messages.

For every indicator marked [+] or [~], include 1-2 evidence quotes taken VERBATIM from the provided messages. Keep quotes under 150 characters each. Do NOT fabricate or invent quotes — every quote must appear exactly as written in the provided messages. If a quote must be shortened to fit the limit, truncate naturally at a word boundary.

Base your assessment solely on the provided messages. Do not assume skills that are not evidenced.

>>> PASTE YOUR MESSAGES HERE
(20-30 of your most recent messages from real Claude conversations. Your prompts only — do not include Claude's replies.)

## The 11 Indicators

A single terse message can genuinely demonstrate multiple indicators at once. "ELI5" specifies both an audience (#2: a beginner) and a format (#3: simplified explanation). "less corporate" is both tone (#4) and implicit audience (#2). When a message packs multiple signals, credit each indicator it demonstrates — do not force it into only the single most-obvious row. The bar for each is still "clearly demonstrated", not "plausibly related".

### Delegation
- 0: Clarifies goals — Does the user state what they want to accomplish before requesting help?
- 1: Consults on approach — Does the user ASK which approach to take before requesting execution? Interrogative: "what's the best way to approach this?", "how should I structure this?". The user is seeking a recommendation, not yet committed to a direction. Distinguish from #7: #1 asks which approach, #7 directs how Claude behaves.

### Description
- 2: Defines audience — Does the user specify who the output is for?
- 3: Specifies format — Does the user indicate the desired output format (table, list, email, etc.)?
- 4: Communicates tone — Does the user indicate the voice, tone, or style they want?
- 5: Builds iteratively — Does the user refine outputs through follow-up rather than accepting the first result?
- 6: Provides examples — Does the user share examples or references to demonstrate quality expectations?
- 7: Sets interaction — Does the user TELL Claude how to behave, what role to adopt, or what interaction style to use? Imperative: "no preamble", "devil's advocate this", "steelman the other side first", "be direct", "ask me questions before writing". The user already knows what they want from Claude's behavior and is directing it — including when the direction is phrased as a terse request ("devil's advocate this" is role-setting, not approach-asking).

### Discernment
- 8: Checks facts — Does the user question or verify factual claims in AI output?
- 9: Notices reasoning — Does the user push back when the AI's logic seems off? Must name a specific flaw, gap, or contradiction: "that doesn't follow", "you're assuming X", "that feels circular", "you skipped a step". Acknowledging or praising the reasoning ("good reasoning", "makes sense", "I follow your logic") does NOT count — that's acceptance, not scrutiny.
- 10: Recognizes context — Does the user proactively share context the AI could not know?

## Required Output Format

Output EXACTLY the text below — three marker-delimited sections with nothing before, after, or between them. Do NOT wrap in a code block. Do NOT add any introductory or closing text.

--- AI Fluency Summary ---
[A tight 80-110 word summary addressed directly to the user, covering collaboration behaviors. Use short, scannable sentences — no dense prose. Lead with the strongest demonstrated behavior, weave in one evidence quote, then close with one behavior to try next, framed as an opportunity. Encouraging and specific, not generic.]
--- End Summary ---

--- AI Fluency Scorecard ---
Name: User
Role: General

[All 11 indicators in order 0 through 10. Rules:]
[Indicator line format: <id> [<symbol>] <label>]
[Status symbols: [+] = demonstrated, [~] = partial, [-] = not-observed]
[For [+] or [~] indicators: follow with 1-2 evidence quotes, each on its own line indented with two spaces and wrapped in double quotes]
[For [-] indicators: no quote lines]
--- End Scorecard ---

--- Insights ---
Strength-Title: [4-6 word headline naming the user's strongest demonstrated behavior]
Strength-Body: [One sentence, under 110 chars, explaining why this behavior works well for them. Address the user as "you".]
TryNext-Title: [4-6 word headline for one skill to build next, framed as an action]
TryNext-Body: [One sentence, under 110 chars, with a concrete starting move. Can include a short example prompt in quotes.]
--- End Insights ---
