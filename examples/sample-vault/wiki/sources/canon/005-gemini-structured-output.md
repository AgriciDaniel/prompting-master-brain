---
generated_by: "brainstein"
type: "canon"
title: "005. Gemini Structured Output"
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
  - "[[Gemini Structured Output]]"
source_urls:
  - "https://aistudio.google.com/docs/structured-output.md"
---

# 005. Gemini Structured Output

Ledger: 005 | source: Gemini Structured Output | confidence: practitioner | fold: [[Gemini Structured Output]] | status: captured.

## What It Says

- Gemini models can be configured to generate responses that adhere to a provided JSON Schema.
- Structured outputs are ideal for agentic workflows that generate structured inputs for tools or APIs.
- In addition to JSON Schema in the REST API, the Google GenAI SDKs support defining schemas with Pydantic in Python and Zod in JavaScript.
- For yes/no probabilities, single-select choices, or rubric scores with calibrated confidence and zero output tokens, use the Gemini Decision 1 model with the Decisions API.
- In the Python GenAI SDK, structured output is configured with response_format specifying type as text, mime_type as application/json, and schema from Recipe.model_json_schema().
- To generate a JSON object, configure response_format with an object (or an array containing an object) of type text, set its mime_type to application/json, and provide the schema in the schema field.
- To allow a property to be null in Gemini structured output schemas, include "null" in the type array.
- The keywords minLength, maxLength, minProperties, maxProperties, uniqueItems, contains, minContains, and maxContains (and their snake_case variants) are not enforced by the constrained decoding grammar engine, and the API automatically strips and ignores them during request normalization rather than returning an error.

## Source

Source: [Gemini Structured Output](https://aistudio.google.com/docs/structured-output.md); type practitioner; retrieved 2026-12-10; refresh_due 2027-01-09.

## Brain Hooks

- Folded concept: [[Gemini Structured Output]]
- Source ledger: `references/source-ledger.json`
- Verification path: [[Claim Verification Flow]]
