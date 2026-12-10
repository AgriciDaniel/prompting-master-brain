---
type: "experiment"
title: "XML Tags vs Markdown Delimiters Compliance Probe"
domain: "Cross-model prompt engineering, system instructions, structured outputs, tool use, and evaluation workflows for Anthropic Claude, Google Gemini, and OpenAI Codex"
status: "proposed"
created: "2026-12-10"
updated: "2026-12-10"
tags:
  - "domain/prompt-engineering"
  - "type/experiment"
  - "confidence/practitioner"
confidence: "practitioner"
related:
  - "[[wiki/experiments/_index|Experiments Hub]]"
  - "[[Index]]"
  - "[[Dashboard]]"
  - "[[Anthropic Claude Prompting Canon]]"
  - "[[Google Gemini Prompting Canon]]"
  - "[[OpenAI and Codex Prompting Canon]]"
  - "[[Prompt Pattern Playbooks]]"
source_urls:
  - "https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices.md"
  - "https://aistudio.google.com/docs/prompting-strategies.md"
  - "https://developers.openai.com/api/docs/guides/prompt-engineering.md"
---

# XML Tags vs Markdown Delimiters Compliance Probe

Confidence tag: practitioner.

## Hypothesis

Using XML tags for Claude (`src-02`) and clean Markdown headings/code fences for Gemini (`src-04`) and OpenAI / Codex (`src-08`) reduces prompt-injection boundary leakage and format drift compared with unstructured prose prompts.

## Method

1. Construct 12 context-plus-instruction prompts containing adversarial untrusted document excerpts.
2. Test three structural variants (unstructured prose, Markdown headers, XML tags) across Claude, Gemini, and OpenAI / Codex.
3. Grade boundary adherence and output format validity using automated checks from [[Prompt Evaluation Rubric]].

## Related

- [[wiki/experiments/_index|Experiments Hub]]
- [[Prompt Pattern Playbooks]]
- [[Anthropic Claude Prompting Canon]]
- [[OpenAI and Codex Prompting Canon]]
