---
generated_by: "brainstein"
type: "canon"
title: "017. Best Practices for Claude Code - Claude Code Docs"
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
  - "[[Best Practices for Claude Code - Claude Code Docs]]"
source_urls:
  - "https://code.claude.com/docs/en/best-practices.md"
---

# 017. Best Practices for Claude Code - Claude Code Docs

Ledger: 017 | source: Best Practices for Claude Code - Claude Code Docs | confidence: evidence-based | fold: [[Best Practices for Claude Code - Claude Code Docs]] | status: captured.

## What It Says

- Non-deterministic instructions such as prompts, CLAUDE.md, or skills are read by the Claude model, which decides how to act on them with no guarantee that it will follow the instructions.
- If Claude still misses a CLAUDE.md instruction despite added emphasis, that instruction belongs in a hook, whereas hooks for mere preferences should be deleted so Claude can decide.

## Source

Source: [Best Practices for Claude Code - Claude Code Docs](https://code.claude.com/docs/en/best-practices.md); type official; retrieved 2026-12-10; refresh_due 2027-01-09.

## Brain Hooks

- Folded concept: [[Best Practices for Claude Code - Claude Code Docs]]
- Source ledger: `references/source-ledger.json`
- Verification path: [[Claim Verification Flow]]
