---
type: "experiment"
title: "Cross-Model Prompt Migration Parity Probe"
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
  - "[[Prompt Migration Checklists]]"
  - "[[Prompt Evaluation Rubric]]"
  - "[[Cross-Vendor Reasoning Effort Parity Gap]]"
source_urls:
  - "https://platform.claude.com/docs/en/test-and-evaluate/develop-tests.md"
  - "https://developers.openai.com/api/docs/guides/evaluation-best-practices.md"
---

# Cross-Model Prompt Migration Parity Probe

Confidence tag: practitioner.

## Hypothesis

Applying [[Prompt Migration Checklists]] when porting a production prompt between Claude (`src-02`), Gemini (`src-04`), and OpenAI / Codex (`src-08`) yields higher eval pass rates than verbatim copy-paste of vendor-specific delimiters and reasoning hints.

## Method

1. Select 10 representative tasks with deterministic grading criteria following Anthropic (`src-03`) and OpenAI (`src-11`) evaluation guides.
2. Run each task verbatim across all three providers as baseline, then run the checklist-adapted prompt per vendor.
3. Score outputs with [[Prompt Evaluation Rubric]] and log regressions in [[Prompt Debugging and Anti-Patterns]].

## Stop Rule

- Record exact model snapshots, prompt hashes, and dates; never extrapolate results across unmeasured model generations.

## Related

- [[wiki/experiments/_index|Experiments Hub]]
- [[Cross-Vendor Reasoning Effort Parity Gap]]
- [[Prompt Migration Checklists]]
- [[Prompt Evaluation Rubric]]
