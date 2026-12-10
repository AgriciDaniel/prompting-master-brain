---
type: "question"
title: "When Should Extended Thinking Replace Prompt Chaining"
domain: "Cross-model prompt engineering, system instructions, structured outputs, tool use, and evaluation workflows for Anthropic Claude, Google Gemini, and OpenAI Codex"
status: "open"
created: "2026-12-10"
updated: "2026-12-10"
tags:
  - "domain/prompt-engineering"
  - "type/question"
  - "confidence/practitioner"
confidence: "practitioner"
related:
  - "[[wiki/questions/_index|Questions Hub]]"
  - "[[Index]]"
  - "[[Dashboard]]"
  - "[[Claude Prompting Best Practices]]"
  - "[[Gemini Thinking and Reasoning]]"
  - "[[OpenAI and Codex Prompt Engineering]]"
  - "[[Prompt Pattern Playbooks]]"
source_urls:
  - "https://platform.claude.com/docs/en/build-with-claude/extended-thinking"
  - "https://aistudio.google.com/docs/thinking.md"
  - "https://developers.openai.com/api/docs/guides/reasoning.md"
---

# When Should Extended Thinking Replace Prompt Chaining

Confidence tag: practitioner.

## Question

For multi-step coding, synthesis, and verification workflows across Claude (`src-15`), Gemini (`src-06`), and OpenAI reasoning models (`src-09`), when does a single extended-thinking call beat an explicit multi-turn prompt chain?

## Current Grounded Signals

- Official docs recommend letting reasoning models handle internal multi-step deduction while keeping prompts clear and goal-focused rather than scripting rigid step-by-step chain-of-thought instructions.
- Explicit prompt chaining remains necessary when intermediate tool verification, deterministic schema checks, or human approval gates sit between steps.

## Verification Criteria

- Compare both patterns against the same test cases in [[Prompt Evaluation Rubric]] measuring pass rate, wall latency, and cost per verified output.

## Related

- [[wiki/questions/_index|Questions Hub]]
- [[Cross-Vendor Reasoning Effort Parity Gap]]
- [[Prompt Pattern Playbooks]]
- [[Prompt Evaluation Rubric]]
