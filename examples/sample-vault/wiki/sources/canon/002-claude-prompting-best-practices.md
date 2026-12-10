---
generated_by: "brainstein"
type: "canon"
title: "002. Claude Prompting Best Practices"
domain: "Cross-model prompt engineering, system instructions, structured outputs, tool use, and evaluation workflows for Anthropic Claude, Google Gemini, and OpenAI Codex"
status: "active"
created: "2026-05-16"
updated: "2026-05-16"
tags:
  - "domain/cross-model-prompt-engineering-system-instructions-structured-ou"
  - "type/canon"
  - "confidence/evidence-based"
confidence: "evidence-based"
related:
  - "[[Claude Prompting Best Practices]]"
source_urls:
  - "https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices.md"
---

# 002. Claude Prompting Best Practices

Ledger: 002 | source: Claude Prompting Best Practices | confidence: evidence-based | fold: [[Claude Prompting Best Practices]] | status: captured.

## What It Says

- General prompting techniques apply to current Claude models unless a technique explicitly names a specific model.
- Techniques that name a specific model should be treated as measured on that model and tested against your own evaluations before applying them to another model.
- When you want Claude to do more than a task strictly requires, you should explicitly request it instead of relying on the model to infer it from vague prompts.
- When the order or completeness of steps matters, provide instructions as sequential steps using numbered lists or bullet points.
- Explaining the context or motivation behind instructions gives Claude more information about your goals and helps it deliver more targeted responses.
- For very long conversations, reminders that were previously placed in prefilled assistant messages should be injected into the user turn.
- Claude Opus 4.5 and Claude Opus 4.6 are more responsive to the system prompt than previous models, so prompts designed to reduce undertriggering on tools or skills may now cause overtriggering.
- On Claude Fable 5.1 in long agent loops, you should send the parallel-calls instruction as a turn-scoped system message after each round of tool results.

## Source

Source: [Claude Prompting Best Practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices.md); type official; retrieved 2026-12-10; refresh_due 2027-01-09.

## Brain Hooks

- Folded concept: [[Claude Prompting Best Practices]]
- Source ledger: `references/source-ledger.json`
- Verification path: [[Claim Verification Flow]]
