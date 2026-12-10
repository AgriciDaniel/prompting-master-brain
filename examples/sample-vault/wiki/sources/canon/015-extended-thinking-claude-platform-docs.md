---
generated_by: "brainstein"
type: "canon"
title: "015. Extended thinking - Claude Platform Docs"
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
  - "https://platform.claude.com/docs/en/build-with-claude/extended-thinking"
---

# 015. Extended thinking - Claude Platform Docs

Ledger: 015 | source: Extended thinking - Claude Platform Docs | confidence: evidence-based | fold: [[OpenAI and Codex Prompt Engineering]] | status: captured.

## What It Says

- Extended thinking in manual mode gives direct control over how much Claude thinks.
- In manual mode, you set a thinking token budget on each request with thinking: {type: "enabled", budget_tokens: N}, and Claude thinks against that budget before starting its final answer.
- Manual mode is useful when a workload requires predictable latency or precise control over thinking costs.
- Extended thinking availability for each model, including models where extended thinking is the only mode, is listed in the per-model configuration table.
- In the Python Messages API, extended thinking can be configured with thinking={"type": "enabled", "budget_tokens": 10000}.
- Thinking tokens count toward the max_tokens limit for the turn and must leave room for the final response, except in manual-mode interleaved thinking where budget_tokens can exceed max_tokens because the budget spans all thinking blocks within one assistant turn.
- For thinking budgets above 32k tokens, use batch processing to avoid networking issues because thinking beyond 32k tokens produces long-running requests that can hit system timeouts and open-connection limits.
- The usage.output_tokens_details.thinking_tokens field in the response reports how many billed output tokens were internal reasoning, and when streaming this breakdown appears only on the final message_delta event.

## Source

Source: [Extended thinking - Claude Platform Docs](https://platform.claude.com/docs/en/build-with-claude/extended-thinking); type official; retrieved 2026-12-10; refresh_due 2027-01-09.

## Brain Hooks

- Folded concept: [[OpenAI and Codex Prompt Engineering]]
- Source ledger: `references/source-ledger.json`
- Verification path: [[Claim Verification Flow]]
