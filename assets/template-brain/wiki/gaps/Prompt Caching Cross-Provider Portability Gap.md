---
type: "gap"
title: "Prompt Caching Cross-Provider Portability Gap"
domain: "Cross-model prompt engineering, system instructions, structured outputs, tool use, and evaluation workflows for Anthropic Claude, Google Gemini, and OpenAI Codex"
status: "open"
created: "2026-12-10"
updated: "2026-12-10"
tags:
  - "domain/prompt-engineering"
  - "type/gap"
  - "confidence/evidence-based"
confidence: "evidence-based"
related:
  - "[[wiki/gaps/_index|Gaps Hub]]"
  - "[[Index]]"
  - "[[Dashboard]]"
  - "[[Anthropic Claude Prompting Canon]]"
  - "[[Google Gemini Prompting Canon]]"
  - "[[OpenAI and Codex Prompting Canon]]"
  - "[[Prompt Migration Checklists]]"
source_urls:
  - "https://platform.claude.com/docs/en/build-with-claude/prompt-caching"
  - "https://aistudio.google.com/docs/long-context.md"
  - "https://developers.openai.com/api/docs/guides/prompt-engineering.md"
---

# Prompt Caching Cross-Provider Portability Gap

Confidence tag: evidence-based.

## What Is Already Verified in This Vault

- **Anthropic Claude** (C119, `src-23`): prompt caching covers the full prefix in strict order (`tools`, `system`, `messages`) up to and including the block marked with `cache_control`.
- **Google Gemini** (C052, C054, `src-07`): Gemini 4 enables implicit caching automatically at a `4,096`-token shared prefix with a `95%` input discount and zero storage fees, while Gemini 3 and 2.5 also support explicit caching on `generateContent`.

## What Is Truly Still Unknown

- **OpenAI / Codex caching parameters**: our captured OpenAI guide (`src-08`) does not capture OpenAI's dedicated Prompt Caching reference page, so OpenAI's minimum cached prefix length, eviction TTL, and discount rate are not yet verified here.
- **Explicit cache TTLs and invalidation parity**: neither Anthropic's exact cache TTL tiers nor Gemini explicit cache storage TTL/pricing are captured side by side for cross-vendor cost modeling.

## How to Close This Gap

- Capture OpenAI's dedicated Prompt Caching API guide and Anthropic/Gemini cache TTL tables in the next [[Research Refresh Workflow]] cycle (due 2027-01-09).
- Fold verified TTLs and minimum prefix sizes into [[Cross-Model Prompting Matrix]] and [[Prompt Migration Checklists]].

## Related

- [[wiki/gaps/_index|Gaps Hub]]
- [[Anthropic Claude Prompting Canon]]
- [[Google Gemini Prompting Canon]]
- [[Prompt Migration Checklists]]
