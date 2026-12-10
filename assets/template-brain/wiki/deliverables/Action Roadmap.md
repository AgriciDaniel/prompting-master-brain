---
type: "deliverable"
title: "Action Roadmap"
domain: "Cross-model prompt engineering, system instructions, structured outputs, tool use, and evaluation workflows for Anthropic Claude, Google Gemini, and OpenAI Codex"
status: "active"
created: "2026-12-10"
updated: "2026-12-10"
tags:
  - "domain/prompt-engineering"
  - "type/deliverable"
  - "confidence/practitioner"
confidence: "practitioner"
related:
  - "[[Index]]"
  - "[[Dashboard]]"
  - "[[Tag Taxonomy]]"
  - "[[Health Scorecard]]"
  - "[[Approval Queue]]"
  - "[[Synthesis Workflow]]"
  - "[[Claim Verification Flow]]"
source_urls:
  - "https://platform.claude.com/docs/en/test-and-evaluate/develop-tests.md"
  - "https://developers.openai.com/api/docs/guides/evaluation-best-practices.md"
---

# Action Roadmap

Confidence tag: practitioner.

## Next 30 Days (Before 2027-01-09)

1. **Human review of automated evals**: Review the 12 automated cases in `tests/eval_suite.json` and add human-authored regression cases for cross-model migrations (tracked in [[Approval Queue]]).
2. **Close caching portability gap**: Capture OpenAI's dedicated Prompt Caching API docs and Anthropic/Gemini explicit cache TTL tables to resolve [[Prompt Caching Cross-Provider Portability Gap]].
3. **Run empirical migration probes**: Execute [[Cross-Model Prompt Migration Parity Probe]] and [[XML Tags vs Markdown Delimiters Compliance Probe]] against live Claude, Gemini, and OpenAI models to ground [[Cross-Vendor Reasoning Effort Parity Gap]].
4. **Scheduled source refresh**: Re-verify all 19 official URLs in `references/source-ledger.json` on or before 2027-01-09 via [[Research Refresh Flow]].

Related: [[Health Scorecard]] | [[Approval Queue]] | [[Weekly Report]]
