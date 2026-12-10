---
type: "deliverable"
title: "Prompt Debugging and Anti-Patterns"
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
  - "[[Cross-Model Prompting Matrix]]"
  - "[[Prompt Pattern Playbooks]]"
  - "[[Prompt Evaluation Rubric]]"
  - "[[Gemini Structured Output]]"
  - "[[OpenAI and Codex Prompt Engineering]]"
source_urls:
  - "https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices.md"
  - "https://platform.claude.com/docs/en/test-and-evaluate/develop-tests.md"
  - "https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview"
  - "https://platform.claude.com/docs/en/build-with-claude/extended-thinking"
  - "https://aistudio.google.com/docs/prompting-strategies.md"
  - "https://aistudio.google.com/docs/structured-output.md"
  - "https://aistudio.google.com/docs/thinking.md"
  - "https://developers.openai.com/api/docs/guides/prompt-engineering.md"
  - "https://developers.openai.com/api/docs/guides/structured-outputs.md"
  - "https://developers.openai.com/api/docs/guides/evaluation-best-practices.md"
  - "https://learn.chatgpt.com/docs/prompting.md"
  - "https://code.claude.com/docs/en/memory.md"
  - "https://code.claude.com/docs/en/best-practices.md"
---

# Prompt Debugging and Anti-Patterns

Confidence tag: practitioner. The before and after examples are original illustrations; the rule each one fixes is cited.

**Answer first:** most prompt failures come from twelve repeatable mistakes. Find the symptom below, apply the rewrite, then prove the fix with a regression case from [[Prompt Evaluation Rubric]].

## Symptom Finder

| Symptom | Likely anti-pattern |
|---|---|
| Output is correct but minimal | 1. Hoping for extra effort |
| Model obeys a rule in the wrong situations | 2. Rules with no reason |
| Agent calls tools when it should not | 3. Legacy tool emphasis |
| Gemini answers are slow and padded with reasoning | 4. Asking Gemini to show its steps |
| Gemini misses details in long inputs | 5. Question before context |
| JSON breaks or misses fields | 6 and 7. Prompt-only JSON, trusted constraints |
| Parser crashes on OpenAI responses | 8. Fixed output index |
| Tool is skipped even though prompted | 9. Prompting instead of `tool_choice` |
| Gemini loses its reasoning mid-conversation | 10. Stripped thought blocks |
| Codex fixes the wrong thing | 11. Vague bug brief |
| Claude Code ignores a CLAUDE.md rule | 12. Bloated or advisory-only rules |

## 1. Hoping for Extra Effort (Claude)

- Before: `Build a pricing page.`
- After: `Build a pricing page with three tiers, a monthly and yearly toggle, an FAQ, and hover states. Go beyond a basic layout.`
- Rule: request above-minimum behavior explicitly (src-02).

## 2. Rules With No Reason (Claude)

- Before: `Never use tables.`
- After: `Avoid tables: this text is read aloud by a screen reader, so use short paragraphs instead.`
- Rule: giving the motivation behind an instruction helps the model target its response (src-02).

## 3. Legacy Tool Emphasis (Claude)

- Before: `CRITICAL: You MUST ALWAYS use the search tool.`
- After: `Use the search tool when the answer depends on recent or external information.`
- Rule: recent Opus models follow the system prompt more closely, so prompts written against undertriggering can now overtrigger (src-02).

## 4. Asking Gemini To Show Its Steps

- Before: `Think step by step and write out your full reasoning before answering.`
- After: `Answer in five bullet points.`
- Rule: Gemini 3 and 4 already think internally, so outlining steps in the answer is generally unnecessary (src-04).

## 5. Question Before Context (Gemini)

- Before: `Summarize the risks in the contract below. <80 pages of contract>`
- After: `<80 pages of contract> Summarize the risks in the contract above.`
- Rule: put large context first and the specific instruction at the very end (src-04).

## 6. Prompt-Only JSON for Complex Schemas

- Before: `Reply in JSON with fields name, price, tags.`
- After: define the schema in Pydantic or Zod and pass it through native structured output; on OpenAI use Structured Outputs instead of JSON mode.
- Rule: native structured output is recommended for complex schemas (src-04); only Structured Outputs guarantee schema adherence (src-10).

## 7. Trusting Unenforced Schema Constraints (Gemini)

- Before: relying on `"maxLength": 80` to cap a title.
- After: keep the field in the schema, then check length in code and retry or truncate.
- Rule: Gemini strips `minLength`, `maxLength`, `uniqueItems` and related keywords without an error (src-05, [[Gemini Structured Output]]).

## 8. Fixed Output Index (OpenAI)

- Before: `text = response.output[0].content[0].text`
- After: iterate the output items and select the message content by type.
- Rule: the text output is not guaranteed to sit at that index (src-08).

## 9. Prompting Instead of `tool_choice` (Claude)

- Before: `You must call get_weather first.`
- After: set `tool_choice` to require the tool.
- Rule: with the default `auto`, Claude decides each turn; `tool_choice` forces the call (src-14).

## 10. Stripped Thought Blocks (Gemini)

- Before: deleting thought steps from history to save tokens.
- After: send history back unmodified in stateless mode.
- Rule: thought blocks carry the signatures the model needs to continue reasoning (src-06).

## 11. Vague Bug Brief (Codex)

- Before: `The login is broken, fix it.`
- After: `Login returns 500 after password reset. Repro: run the reset test in tests/auth. Do not change the session schema. Verify by running the auth test suite.`
- Rule: repro steps and constraints matter more than a high-level description (src-12).

## 12. Bloated or Advisory-Only Rules (Claude Code)

- Before: a 600-line `CLAUDE.md` that repeats "IMPORTANT" on the same rule.
- After: trim each `CLAUDE.md` under 200 lines and move the must-never-skip rule into a hook.
- Rule: long files reduce adherence (src-18); instructions are not guaranteed, so a rule still missed belongs in a hook (src-19).

## Evaluation Anti-Patterns

- Vibe-based evals: "it seems to work" or waiting until launch to add evals (src-11).
- Self-grading: grade with a different model from the one that generated the output (src-03).
- Long thinking over a live connection: thinking budgets above 32k belong in batch processing (src-15).

## Related

- [[wiki/deliverables/_index|Deliverables Hub]]
- [[Cross-Model Prompting Matrix]]
- [[Prompt Pattern Playbooks]]
- [[Prompt Migration Checklists]]
- [[Prompt Evaluation Rubric]]
