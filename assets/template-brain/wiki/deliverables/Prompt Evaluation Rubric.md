---
type: "deliverable"
title: "Prompt Evaluation Rubric"
domain: "Cross-model prompt engineering, system instructions, structured outputs, tool use, and evaluation workflows for Anthropic Claude, Google Gemini, and OpenAI Codex"
status: "active"
created: "2026-12-10"
updated: "2026-12-10"
tags:
  - "domain/cross-model-prompt-engineering-system-instructions-structured-ou"
  - "type/deliverable"
  - "confidence/practitioner"
confidence: "practitioner"
related:
  - "[[wiki/deliverables/_index|Deliverables Hub]]"
  - "[[Claude Evaluation and Testing Guide]]"
  - "[[OpenAI and Codex Prompt Engineering]]"
  - "[[Prompt Migration Checklists]]"
  - "[[Prompt Debugging and Anti-Patterns]]"
  - "[[Health Scorecard]]"
source_urls:
  - "https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview.md"
  - "https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices.md"
  - "https://platform.claude.com/docs/en/test-and-evaluate/develop-tests.md"
  - "https://developers.openai.com/api/docs/guides/prompt-engineering.md"
  - "https://developers.openai.com/api/docs/guides/structured-outputs.md"
  - "https://developers.openai.com/api/docs/guides/evaluation-best-practices.md"
---

# Prompt Evaluation Rubric

Confidence tag: practitioner. The scoring scheme is original; each criterion cites the official guidance it enforces.

**Answer first:** score any prompt or prompt change on ten criteria, 0 to 2 each. Below 14 of 20, do not ship. Below 2 on criterion 1 or 6, do not ship regardless of total. Then run the regression checklist on every change and every model upgrade.

## Scoring

0 = missing, 1 = partial, 2 = in place and evidenced.

| # | Criterion | 2 means | Source |
|---:|---|---|---|
| 1 | Success criteria | Written, measurable, and realistic for current frontier models | src-01, src-03 |
| 2 | Multiple dimensions | Accuracy plus at least one of tone, format, safety, latency, or cost | src-03 |
| 3 | Automated grading | Each case is graded by multiple choice, string match, code, or an LLM grader | src-03 |
| 4 | Volume over polish | Many automatically graded cases rather than a few hand-graded ones | src-03 |
| 5 | Independent grader | The grading model differs from the generating model | src-03 |
| 6 | Baseline exists | Scores saved for the current prompt and pinned model snapshot | src-08 |
| 7 | Discriminative tasks | Grader compares pairs, classifies, or scores against criteria, not open-ended judging | src-11 |
| 8 | Agent and tool coverage | Tool selection cases exist for every agent step that chooses a tool | src-11 |
| 9 | Failure handling | Refusals, incomplete outputs, and business-rule violations are tested | src-10 |
| 10 | Continuous evaluation | Evals run on every change and the set grows with new failures | src-11 |

Grading the grader: combine automated scores with periodic human review to confirm the eval measures the right thing (src-11).

## Regression Checklist (every prompt change)

- [ ] The change is explained in one sentence and linked to a failing case.
- [ ] A new regression case reproduces the failure before the fix.
- [ ] The full suite runs; no criterion drops below its baseline.
- [ ] Model-specific techniques were re-tested on the model they target (src-02).
- [ ] Structured output cases still pass schema and business-rule validation (src-10).
- [ ] Tool selection cases still pick the correct tool (src-11).

## Model Upgrade Checklist

- [ ] Pin the new snapshot explicitly (src-08).
- [ ] Run the suite on old and new snapshots side by side (src-08).
- [ ] Re-check whether a different model would meet latency or cost goals faster than prompt edits (src-01).
- [ ] Review emphatic instructions; newer models may follow them too closely (src-02).
- [ ] Update [[Cross-Model Prompting Matrix]] cells whose source changed.

## Scorecard Template

| Prompt | Model snapshot | Score (of 20) | Lowest criterion | Ship? | Date |
|---|---|---:|---|---|---|
| <prompt name> | <snapshot> | <score> | <criterion> | <yes or no> | <date> |

## Related

- [[wiki/deliverables/_index|Deliverables Hub]]
- [[Claude Evaluation and Testing Guide]]
- [[Prompt Migration Checklists]]
- [[Prompt Debugging and Anti-Patterns]]
- [[Health Scorecard]]
