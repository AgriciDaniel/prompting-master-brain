---
generated_by: "brainstein"
type: "canon"
title: "010. OpenAI Structured Outputs Guide"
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
  - "https://developers.openai.com/api/docs/guides/structured-outputs.md"
---

# 010. OpenAI Structured Outputs Guide

Ledger: 010 | source: OpenAI Structured Outputs Guide | confidence: evidence-based | fold: [[OpenAI and Codex Prompt Engineering]] | status: captured.

## What It Says

- Structured Outputs constrains completed, non-refusal model output to a supplied JSON Schema.
- Applications using Structured Outputs must still handle refusals, incomplete responses, and API errors, and validate business rules that the schema does not express.
- With Structured Outputs, safety-based model refusals are programmatically detectable.
- Alongside JSON Schema in the REST API, the OpenAI Python and JavaScript libraries let developers define object schemas with pydantic.BaseModel and z.object respectively.
- While both Structured Outputs and JSON mode ensure valid JSON is produced, only Structured Outputs ensure schema adherence.
- Both Structured Outputs and JSON mode are supported in the Responses API, Chat Completions API, Assistants API, Fine-tuning API, and Batch API.
- Structured Outputs with response_format using type json_schema is only supported with the gpt-4o-mini, gpt-4o-mini-2024-07-18, and gpt-4o-2024-08-06 model snapshots and later.
- Structured Outputs via response_format are more suitable when indicating a structured schema for when the model responds to the user, rather than when the model calls a tool.

## Source

Source: [OpenAI Structured Outputs Guide](https://developers.openai.com/api/docs/guides/structured-outputs.md); type official; retrieved 2026-12-10; refresh_due 2027-01-09.

## Brain Hooks

- Folded concept: [[OpenAI and Codex Prompt Engineering]]
- Source ledger: `references/source-ledger.json`
- Verification path: [[Claim Verification Flow]]
