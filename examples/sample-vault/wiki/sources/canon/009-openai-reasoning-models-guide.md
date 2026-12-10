---
generated_by: "brainstein"
type: "canon"
title: "009. OpenAI Reasoning Models Guide"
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
  - "https://developers.openai.com/api/docs/guides/reasoning.md"
---

# 009. OpenAI Reasoning Models Guide

Ledger: 009 | source: OpenAI Reasoning Models Guide | confidence: evidence-based | fold: [[OpenAI and Codex Prompt Engineering]] | status: captured.

## What It Says

- Reasoning models work well for complex problem solving, coding, scientific reasoning, and multi-step agentic workflows, and they are the best models for Codex CLI.
- Supported reasoning.effort values are model-dependent and can include none, minimal, low, medium, high, xhigh, and max, with lower effort favoring speed and lower token usage and higher effort providing higher quality responses.
- GPT-6.2 Astra and GPT-6.2 Sol reject requests that set reasoning.effort in Responses or reasoning_effort in Chat Completions to none.
- Function calling should use the Responses API because Chat Completions does not support function calling with GPT-6 Astra or GPT-6.1 Sol.
- Reasoning effort defaults are model-dependent rather than universal, and gpt-5.5 defaults to medium reasoning effort.
- To get faster time to first visible token in latency-sensitive applications, ask the model to generate a short preamble before continuing with deeper reasoning.
- Reasoning mode and reasoning effort are independent, with mode selecting standard or pro execution and reasoning.effort controlling how much reasoning the model applies within that mode.
- Models released before GPT-5.6 default to carrying over input and output tokens without rendering earlier reasoning in multi-step conversations, whereas GPT-5.6 models default to rendering available earlier reasoning, and reasoning.context selects either behavior on supported models.

## Source

Source: [OpenAI Reasoning Models Guide](https://developers.openai.com/api/docs/guides/reasoning.md); type official; retrieved 2026-12-10; refresh_due 2027-01-09.

## Brain Hooks

- Folded concept: [[OpenAI and Codex Prompt Engineering]]
- Source ledger: `references/source-ledger.json`
- Verification path: [[Claim Verification Flow]]
