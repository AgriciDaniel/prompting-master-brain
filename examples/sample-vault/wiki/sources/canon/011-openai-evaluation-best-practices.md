---
generated_by: "brainstein"
type: "canon"
title: "011. OpenAI Evaluation Best Practices"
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
  - "https://developers.openai.com/api/docs/guides/evaluation-best-practices.md"
---

# 011. OpenAI Evaluation Best Practices

Ledger: 011 | source: OpenAI Evaluation Best Practices | confidence: evidence-based | fold: [[OpenAI and Codex Prompt Engineering]] | status: captured.

## What It Says

- Evals are structured tests for measuring a model's performance that help ensure accuracy, performance, and reliability despite the nondeterministic nature of AI systems.
- Numerical eval scores are often between 0 and 1, and automated metrics should be combined with human judgment to ensure the right questions are answered.
- Using "it seems like it's working" as an evaluation strategy or waiting until shipping before implementing evals is an anti-pattern called vibe-based evals.
- Continuous evaluation (CE) runs evals on every change, monitors an application to identify new cases of nondeterminism, and grows the eval set over time.
- Because LLMs are better at discriminating between options, evaluations should focus on pairwise comparisons, classification, or scoring against specific criteria instead of open-ended generation.
- Workflows do not introduce new elements of nondeterminism, but they involve multiple underlying model interactions that can be evaluated in isolation.
- An agent combines instructions and a set of tools to dynamically select which tool to use, introducing a new opportunity for nondeterminism.
- Tool selection evaluations test whether an agent can select the correct tool to use.

## Source

Source: [OpenAI Evaluation Best Practices](https://developers.openai.com/api/docs/guides/evaluation-best-practices.md); type official; retrieved 2026-12-10; refresh_due 2027-01-09.

## Brain Hooks

- Folded concept: [[OpenAI and Codex Prompt Engineering]]
- Source ledger: `references/source-ledger.json`
- Verification path: [[Claim Verification Flow]]
