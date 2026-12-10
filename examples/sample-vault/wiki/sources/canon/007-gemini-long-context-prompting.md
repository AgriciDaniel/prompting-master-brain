---
generated_by: "brainstein"
type: "canon"
title: "007. Gemini Long Context Prompting"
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
  - "[[Gemini Long Context Prompting]]"
source_urls:
  - "https://aistudio.google.com/docs/long-context.md"
---

# 007. Gemini Long Context Prompting

Ledger: 007 | source: Gemini Long Context Prompting | confidence: practitioner | fold: [[Gemini Long Context Prompting]] | status: captured.

## What It Says

- In Gemini 4 models (gemini-4-carbon, gemini-4-argon, gemini-4-neon, and gemini-4-hydrogen), the 1M-token context window is shared across input, thinking, and output tokens, and the model can generate up to 1M output tokens using long decode.
- If input tokens plus max_output_tokens exceed 1,048,576 tokens, the API automatically caps the output limit to the remaining space in the context window (1,048,576 minus input tokens).
- Earlier Gemini 3 and 2.5 models use separate 1M input and 64K output budgets.
- The many-shot in-context learning approach has been shown to perform similarly to models fine-tuned for a specific task.
- Context caching makes high input token many-shot workloads more economically feasible and can provide lower latency in some cases.
- On Gemini 4 models, implicit caching activates once a shared prompt prefix reaches 4,096 tokens, giving matching prefixes a 95% input token discount with no storage fees and no cache lifecycle code.
- To optimize context caching with reusable files, upload them once with the Files API, place them before the variable query text, and keep their order fixed across turns.
- Gemini 3 and Gemini 2.5 models also support explicit caching on generateContent when a custom TTL with prorated storage billing is needed.

## Source

Source: [Gemini Long Context Prompting](https://aistudio.google.com/docs/long-context.md); type practitioner; retrieved 2026-12-10; refresh_due 2027-01-09.

## Brain Hooks

- Folded concept: [[Gemini Long Context Prompting]]
- Source ledger: `references/source-ledger.json`
- Verification path: [[Claim Verification Flow]]
