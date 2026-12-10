---
type: "question"
title: "How Do Structured Output Schemas Differ Across Vendors"
domain: "Cross-model prompt engineering, system instructions, structured outputs, tool use, and evaluation workflows for Anthropic Claude, Google Gemini, and OpenAI Codex"
status: "open"
created: "2026-12-10"
updated: "2026-12-10"
tags:
  - "domain/prompt-engineering"
  - "type/question"
  - "confidence/evidence-based"
confidence: "evidence-based"
related:
  - "[[wiki/questions/_index|Questions Hub]]"
  - "[[Index]]"
  - "[[Dashboard]]"
  - "[[Gemini Structured Output]]"
  - "[[OpenAI and Codex Prompt Engineering]]"
  - "[[Claude Prompting Best Practices]]"
  - "[[Cross-Model Prompting Matrix]]"
source_urls:
  - "https://aistudio.google.com/docs/structured-output.md"
  - "https://developers.openai.com/api/docs/guides/structured-outputs.md"
  - "https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview"
---

# How Do Structured Output Schemas Differ Across Vendors

Confidence tag: evidence-based.

## Question

Which JSON Schema subset features (`additionalProperties`, recursive definitions, optional vs nullable fields, enums, and union types) are portable across OpenAI Structured Outputs (`src-10`), Gemini Structured Output (`src-05`), and Claude tool schemas (`src-14`) without silent rejection or schema rewrites?

## Current Grounded Signals

- OpenAI strict structured outputs require explicit `additionalProperties: false` and all properties listed in `required` (using nullable types for optional values).
- Gemini structured outputs and Claude tool definitions enforce their own schema validation subsets documented in `src-05` and `src-14`.

## Verification Criteria

- Maintain a minimal portable JSON Schema subset in [[Prompt Migration Checklists]] tested against all three vendor APIs.

## Related

- [[wiki/questions/_index|Questions Hub]]
- [[Cross-Model Prompting Matrix]]
- [[Prompt Migration Checklists]]
- [[Gemini Structured Output]]
