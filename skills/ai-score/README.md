# ai-score

A Claude skill that gives you your personal AI Score — a scorecard of your prompting habits across the 11 behavioral indicators from Anthropic's AI Fluency Index research. Know how good you actually are at working with Claude.

## Why this exists

In February 2026 Anthropic published the AI Fluency Index — a study of 9,830 Claude.ai conversations that surfaced 11 observable habits separating effective AI users from the rest. In May 2026, a setting leaked from Claude showing Anthropic is testing a built-in scorecard that runs a user's own history through those 11 indicators and returns a result like 7.5/11, with quotes pulled from their real conversations. The feature has not shipped publicly and may never ship to everyone. The system prompt behind it is public, so this skill rebuilds the same evaluation as something you can run on yourself today.

## How to use

1. Open a new Claude chat and load this skill (or paste the contents of SKILL.md as your message).
2. Paste 20-30 of your most recent messages from real Claude conversations. Your prompts only — do not paste Claude's replies.
3. Read the report.

## What the report shows

- **Summary** — a tight 80-110 word read on how you collaborate with the model, addressed to you, with one verbatim quote from your messages and one concrete thing to try next.
- **Scorecard** — all 11 indicators in order, each marked [+] demonstrated, [~] partial, or [-] not observed. Every [+] and [~] is backed by 1-2 verbatim quotes from what you pasted.
- **Insights** — one strength worth keeping and one skill worth building next, each with a one-line headline and a concrete action.

The 11 indicators are grouped into three categories: Delegation (clarifies goals, consults on approach), Description (defines audience, specifies format, communicates tone, builds iteratively, provides examples, sets interaction), and Discernment (checks facts, notices reasoning, recognizes context).

## Disclaimer

This is not an official Anthropic product. It is a reconstruction of an internal evaluation, built from the publicly leaked system prompt linked below. The skill does not send, log, or collect anything — all processing happens locally in your Claude chat, on the messages you choose to paste.

## Sources

Anthropic AI Fluency Index research: https://www.anthropic.com/research/AI-fluency-index

4D AI Fluency Framework (Dakan & Feller): https://anthropic.skilljar.com/ai-fluency-framework-foundations

Leaked scorecard system prompt (TestingCatalog): https://www.testingcatalog.com/anthropic-to-introduce-personal-ai-fluency-scorecard-in-claude/

## Author

Mikhail Kokin — Telegram @aigencyworks — aigency.michaelkokin.com
