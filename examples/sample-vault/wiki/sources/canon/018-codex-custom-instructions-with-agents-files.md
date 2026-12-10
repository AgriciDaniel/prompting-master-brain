---
generated_by: "brainstein"
type: "canon"
title: "018. Codex Custom Instructions with AGENTS Files"
domain: "Cross-model prompt engineering, system instructions, structured outputs, tool use, and evaluation workflows for Anthropic Claude, Google Gemini, and OpenAI Codex"
status: "active"
created: "2026-05-16"
updated: "2026-05-16"
tags:
  - "domain/cross-model-prompt-engineering-system-instructions-structured-ou"
  - "type/canon"
  - "confidence/practitioner"
confidence: "practitioner"
related:
  - "[[Codex Custom Instructions with AGENTS Files]]"
source_urls:
  - "https://learn.chatgpt.com/docs/agent-configuration/agents-md"
---

# 018. Codex Custom Instructions with AGENTS Files

Ledger: 018 | source: Codex Custom Instructions with AGENTS Files | confidence: practitioner | fold: [[Codex Custom Instructions with AGENTS Files]] | status: captured.

## What It Says

- In the Codex home directory (which defaults to ~/.codex unless CODEX_HOME is set), Codex reads AGENTS.override.md if it exists and otherwise reads AGENTS.md, using only the first non-empty file at the global level.
- In each directory along the path from the project root to the current working directory, Codex checks for AGENTS.override.md, then AGENTS.md, then fallback names in project_doc_fallback_filenames, including at most one file per directory.

## Source

Source: [Codex Custom Instructions with AGENTS Files](https://learn.chatgpt.com/docs/agent-configuration/agents-md); type supporting; retrieved 2026-12-10; refresh_due 2027-01-09.

## Brain Hooks

- Folded concept: [[Codex Custom Instructions with AGENTS Files]]
- Source ledger: `references/source-ledger.json`
- Verification path: [[Claim Verification Flow]]
