---
generated_by: "brainstein"
type: "canon"
title: "006. Gemini Thinking and Reasoning"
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
  - "[[Gemini Thinking and Reasoning]]"
source_urls:
  - "https://aistudio.google.com/docs/thinking.md"
---

# 006. Gemini Thinking and Reasoning

Ledger: 006 | source: Gemini Thinking and Reasoning | confidence: practitioner | fold: [[Gemini Thinking and Reasoning]] | status: captured.

## What It Says

- In the Interactions API, a thought step's required signature field is an encrypted representation of the model's internal reasoning state and is always present, even when the model performs minimal reasoning.
- In the generateContent API, there are no dedicated thought blocks.
- In the Interactions API, signatures are limited exclusively to thought steps or built-in tool steps like google_search_call and google_search_result, and they never appear on user inputs, model outputs, or standard function calls.
- By default in the Interactions API, only the final output is returned, and thought summaries can be enabled with thinking_summaries.
- When background=False, the default max_output_tokens cap is 65,536 tokens, with a single foreground hop generating up to 65,536 tokens for streaming calls and non-streaming calls on gemini-4-neon and gemini-4-hydrogen, or up to 32,768 tokens for non-streaming calls on gemini-4-carbon and gemini-4-argon.
- To allow Gemini 4 to reason and generate beyond 65,536 tokens up to 1,048,576 tokens, configure max_output_tokens greater than 65,536 with background=True or client-side continuation.
- In stateless mode, you should not remove or modify thought blocks from the conversation history because they contain the signatures required for the model to continue its reasoning.
- When thinking is turned on, response pricing is the sum of output tokens and thinking tokens, and the total generated thinking tokens are reported in the total_thought_tokens field.

## Source

Source: [Gemini Thinking and Reasoning](https://aistudio.google.com/docs/thinking.md); type practitioner; retrieved 2026-12-10; refresh_due 2027-01-09.

## Brain Hooks

- Folded concept: [[Gemini Thinking and Reasoning]]
- Source ledger: `references/source-ledger.json`
- Verification path: [[Claim Verification Flow]]
