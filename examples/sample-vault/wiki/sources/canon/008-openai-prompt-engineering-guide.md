---
generated_by: "brainstein"
type: "canon"
title: "008. OpenAI Prompt Engineering Guide"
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
  - "[[OpenAI and Codex Prompt Engineering]]"
source_urls:
  - "https://developers.openai.com/api/docs/guides/prompt-engineering.md"
---

# 008. OpenAI Prompt Engineering Guide

Ledger: 008 | source: OpenAI Prompt Engineering Guide | confidence: evidence-based | fold: [[OpenAI and Codex Prompt Engineering]] | status: captured.

## What It Says

- It is not safe to assume that the model's text output is present at output[0].content[0].text.
- GPT models are fast, cost-efficient, and highly intelligent, but they benefit from more explicit instructions on how to accomplish tasks.
- OpenAI recommends pinning production applications to specific model snapshots, such as gpt-4.1-2025-04-14, to ensure consistent behavior.
- OpenAI recommends building tests and evaluation suites that measure prompt behavior to monitor performance while iterating or when changing and upgrading model versions.
- The instructions parameter gives the model high-level behavioral guidance including tone, goals, and examples of correct responses, and these instructions take priority over user messages in input.
- Put reusable instructions in the first developer message in the Responses input array or the Chat Completions messages array.
- Few-shot learning lets you steer a large language model toward a new task by including a handful of input/output examples in the prompt rather than fine-tuning the model.
- Models have different context window sizes from the low 100k range up to one million tokens for newer GPT-4.1 models.

## Source

Source: [OpenAI Prompt Engineering Guide](https://developers.openai.com/api/docs/guides/prompt-engineering.md); type official; retrieved 2026-12-10; refresh_due 2027-01-09.

## Brain Hooks

- Folded concept: [[OpenAI and Codex Prompt Engineering]]
- Source ledger: `references/source-ledger.json`
- Verification path: [[Claim Verification Flow]]
