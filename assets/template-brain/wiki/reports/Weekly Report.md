---
type: "report"
title: "Weekly Report"
domain: "Cross-model prompt engineering, system instructions, structured outputs, tool use, and evaluation workflows for Anthropic Claude, Google Gemini, and OpenAI Codex"
status: "active"
created: "2026-12-10"
updated: "2026-12-10"
tags:
  - "domain/prompt-engineering"
  - "type/report"
  - "confidence/evidence-based"
confidence: "evidence-based"
related:
  - "[[Index]]"
  - "[[Dashboard]]"
  - "[[Tag Taxonomy]]"
  - "[[Reporting Workflow]]"
  - "[[Approval Queue]]"
  - "[[Health Scorecard]]"
  - "[[Action Roadmap]]"
  - "[[Source Manifest Guide]]"
source_urls:
  - "https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview.md"
  - "https://aistudio.google.com/docs/prompting-strategies.md"
  - "https://developers.openai.com/api/docs/guides/prompt-engineering.md"
---

# Weekly Report (2026-12-10)

Confidence tag: evidence-based.

## Summary

Prompting Master Brain v0.2.0 holds 19 unique captured vendor and specification sources (12 official docs, 5 vendor practitioner guides, 2 supporting specs) with 119 claim-ledger rows, 3 named vendor canons, 5 deliverables, 12/12 passing declarative domain evals (automated), and a read-only dual-stack MCP 2.0 server (`scripts/brain_mcp_server.py`). All sources are fresh until 2027-01-09.

## Open Risks and Unknowns

- [[Cross-Vendor Reasoning Effort Parity Gap]] (contested: no vendor-defined equivalence between Claude thinking budgets, Gemini thinking controls, and OpenAI reasoning effort).
- [[Prompt Caching Cross-Provider Portability Gap]] (open: OpenAI caching thresholds/TTLs and cross-vendor explicit cache TTLs not yet captured).
- Domain eval suite (`tests/eval_suite.json`) passes 12/12 automated cases; human-authored review cases are queued in [[Approval Queue]].

## Evidence

- [[research-pack-2026-12-10]]
- [[Health Scorecard]]
- [[Action Roadmap]]
- `references/source-ledger.json` and `references/claim-ledger.md`
