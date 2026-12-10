---
generated_by: "brainstein"
type: "canon"
title: "003. Claude Evaluation and Testing Guide"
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
  - "[[Claude Evaluation and Testing Guide]]"
source_urls:
  - "https://platform.claude.com/docs/en/test-and-evaluate/develop-tests.md"
---

# 003. Claude Evaluation and Testing Guide

Ledger: 003 | source: Claude Evaluation and Testing Guide | confidence: evidence-based | fold: [[Claude Evaluation and Testing Guide]] | status: captured.

## What It Says

- Building a successful LLM-based application starts with clearly defining success criteria and designing evaluations to measure performance against them.
- Success metrics should not be unrealistic for current frontier model capabilities.
- Most use cases need multidimensional evaluation along several success criteria.
- Evaluation questions should be structured to allow automated grading such as multiple-choice, string match, code-graded, or LLM-graded methods.
- More evaluation questions with slightly lower signal automated grading are better than fewer questions with high-quality human hand-graded evals.
- It is generally best practice to evaluate outputs with a different model from the one used to generate the evaluated output.
- Binary classification determines whether an input belongs to one of two classes.
- LLM-based binary classification can account for context and identify subtle or implicit forms of PHI that rule-based systems might miss.

## Source

Source: [Claude Evaluation and Testing Guide](https://platform.claude.com/docs/en/test-and-evaluate/develop-tests.md); type official; retrieved 2026-12-10; refresh_due 2027-01-09.

## Brain Hooks

- Folded concept: [[Claude Evaluation and Testing Guide]]
- Source ledger: `references/source-ledger.json`
- Verification path: [[Claim Verification Flow]]
