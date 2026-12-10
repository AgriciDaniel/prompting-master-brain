---
generated_by: "brainstein"
type: "canon"
title: "004. Gemini Prompt Design Strategies"
domain: "Cross-model prompt engineering, system instructions, structured outputs, tool use, and evaluation workflows for Anthropic Claude, Google Gemini, and OpenAI Codex"
status: "active"
created: "2026-05-16"
updated: "2026-05-16"
tags:
  - "domain/cross-model-prompt-engineering-system-instructions-structured-ou"
  - "type/canon"
  - "confidence/practitioner"
confidence: "practitioner"
related:
  - "[[Gemini Prompt Design Strategies]]"
source_urls:
  - "https://aistudio.google.com/docs/prompting-strategies.md"
---

# 004. Gemini Prompt Design Strategies

Ledger: 004 | source: Gemini Prompt Design Strategies | confidence: practitioner | fold: [[Gemini Prompt Design Strategies]] | status: captured.

## What It Says

- Providing clear and specific instructions is an effective and efficient way to customize model behavior.
- Prompt inputs can be a question input, a task input, an entity input, or a partial completion input.
- While simple JSON response objects can be formatted using prompts, Gemini API's structured output feature is recommended when specifying a more complex JSON Schema.
- Prompts can specify constraints on reading the prompt or generating a response by telling the model what to do and not to do.
- Instructions can specify the response format, such as a table, bulleted list, elevator pitch, keywords, sentence, or paragraph.
- By default, Gemini 3 models provide direct and efficient answers, so a more conversational or detailed response must be explicitly requested in the instructions.
- When supplying large amounts of context such as documents or code, supply all the context first and place specific instructions or questions at the very end of the prompt.
- Gemini 3 and 4 series models automatically generate internal thinking text to improve reasoning performance, so it is generally not necessary to have the model outline, plan, or detail reasoning steps in the returned response itself.

## Source

Source: [Gemini Prompt Design Strategies](https://aistudio.google.com/docs/prompting-strategies.md); type practitioner; retrieved 2026-12-10; refresh_due 2027-01-09.

## Brain Hooks

- Folded concept: [[Gemini Prompt Design Strategies]]
- Source ledger: `references/source-ledger.json`
- Verification path: [[Claim Verification Flow]]
