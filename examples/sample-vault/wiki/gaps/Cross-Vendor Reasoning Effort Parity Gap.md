---
type: "gap"
title: "Cross-Vendor Reasoning Effort Parity Gap"
domain: "Cross-model prompt engineering, system instructions, structured outputs, tool use, and evaluation workflows for Anthropic Claude, Google Gemini, and OpenAI Codex"
status: "open"
created: "2026-12-10"
updated: "2026-12-10"
tags:
  - "domain/prompt-engineering"
  - "type/gap"
  - "confidence/contested"
confidence: "contested"
related:
  - "[[wiki/gaps/_index|Gaps Hub]]"
  - "[[Index]]"
  - "[[Dashboard]]"
  - "[[Anthropic Claude Prompting Canon]]"
  - "[[Google Gemini Prompting Canon]]"
  - "[[OpenAI and Codex Prompting Canon]]"
  - "[[Cross-Model Prompting Matrix]]"
source_urls:
  - "https://platform.claude.com/docs/en/build-with-claude/extended-thinking"
  - "https://aistudio.google.com/docs/thinking.md"
  - "https://developers.openai.com/api/docs/guides/reasoning.md"
---

# Cross-Vendor Reasoning Effort Parity Gap

Confidence tag: contested.

## What Is Unknown

Each vendor documents its own reasoning control surface (Claude extended thinking token budgets in `src-15`, Gemini thinking controls in `src-06`, and OpenAI `reasoning.effort` levels in `src-09`), but no official vendor documentation defines an equivalence mapping between token budgets and effort tiers across providers.

## Why It Matters

Teams migrating prompts via [[Prompt Migration Checklists]] cannot assume that a medium reasoning effort setting on OpenAI matches a specific Claude thinking token budget or Gemini thinking configuration for latency, cost, or accuracy.

## How to Close This Gap

- Run [[Cross-Model Prompt Migration Parity Probe]] on a fixed evaluation suite using [[Prompt Evaluation Rubric]].
- Record dated empirical latency, token cost, and pass-rate deltas before promoting any cross-vendor mapping from `contested` to `practitioner`.

## Related

- [[wiki/gaps/_index|Gaps Hub]]
- [[When Should Extended Thinking Replace Prompt Chaining]]
- [[Cross-Model Prompt Migration Parity Probe]]
- [[Cross-Model Prompting Matrix]]
