---
generated_by: "brainstein"
type: "canon"
title: "012. ChatGPT and Codex Prompting Guide"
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
  - "[[OpenAI and Codex Prompt Engineering]]"
source_urls:
  - "https://learn.chatgpt.com/docs/prompting.md"
---

# 012. ChatGPT and Codex Prompting Guide

Ledger: 012 | source: ChatGPT and Codex Prompting Guide | confidence: practitioner | fold: [[OpenAI and Codex Prompt Engineering]] | status: captured.

## What It Says

- Plugins provide ChatGPT and Codex with reusable instructions and connections to tools including Google Drive, Gmail, Slack, and GitHub.
- Preferences that apply across chats should be placed in Settings > Personalization as custom instructions, while details relevant only to the current chat should stay in the prompt.
- In Codex CLI, pressing Enter while Codex is working steers the current turn, whereas pressing Tab queues the message for the next turn.
- A useful Codex prompt specifies the desired behavior, points to the relevant code or reproduction steps, preserves important constraints, and states how to verify the change.
- For a multi-step task, entering /plan in the app composer instructs Codex to investigate and propose an approach before making edits.
- The Codex IDE extension automatically includes open files as context, whereas in the CLI users should mention paths explicitly or attach files using /mention and @ path autocomplete.
- Codex executes local commands inside a sandbox that restricts file and network access, and follows the user's approval policy before crossing that boundary.
- When prompting Codex to fix a bug, providing reproduction steps and constraints matters more than giving a high-level description.

## Source

Source: [ChatGPT and Codex Prompting Guide](https://learn.chatgpt.com/docs/prompting.md); type practitioner; retrieved 2026-12-10; refresh_due 2027-01-09.

## Brain Hooks

- Folded concept: [[OpenAI and Codex Prompt Engineering]]
- Source ledger: `references/source-ledger.json`
- Verification path: [[Claim Verification Flow]]
