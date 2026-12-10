---
type: "decision"
title: "Approval Queue"
domain: "Cross-model prompt engineering, system instructions, structured outputs, tool use, and evaluation workflows for Anthropic Claude, Google Gemini, and OpenAI Codex"
status: "active"
created: "2026-12-10"
updated: "2026-12-10"
tags:
  - "domain/prompt-engineering"
  - "type/decision"
  - "confidence/practitioner"
confidence: "practitioner"
related:
  - "[[Index]]"
  - "[[Dashboard]]"
  - "[[Tag Taxonomy]]"
  - "[[Action Roadmap]]"
  - "[[Health Scorecard]]"
  - "[[Best Practices Kernel]]"
  - "[[Reporting Workflow]]"
source_urls: []
---

# Approval Queue

No public release or vault policy change is approved until it records source, confidence, owner, status, and rollback.

## Queue

| Action | Source | Confidence | Owner | Status | Rollback |
|---|---|---:|---|---|---|
| Review and publish Prompting Master Brain v0.2.0 | [[Weekly Report]], `PUBLISHING_NOTICE.md` | evidence-based | Vault Maintainer | pending-review | Keep v0.1.0 tag on `main` |
| Add human-authored cross-model evals to `tests/eval_suite.json` | [[Prompt Evaluation Rubric]], `src-03`, `src-11` | practitioner | Vault Maintainer | proposed | Revert `tests/eval_suite.json` |
| Capture OpenAI Prompt Caching reference to close caching gap | [[Prompt Caching Cross-Provider Portability Gap]] | evidence-based | Vault Maintainer | proposed | Revert `references/source-ledger.json` |

Related: [[Action Roadmap]] | [[Health Scorecard]] | [[Best Practices Kernel]]
