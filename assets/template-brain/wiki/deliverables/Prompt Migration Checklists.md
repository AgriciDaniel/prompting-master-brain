---
type: "deliverable"
title: "Prompt Migration Checklists"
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
  - "[[Prompt Evaluation Rubric]]"
  - "[[Claude Prompting Best Practices]]"
  - "[[Gemini Thinking and Reasoning]]"
  - "[[OpenAI and Codex Prompt Engineering]]"
source_urls:
  - "https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview.md"
  - "https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices.md"
  - "https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview"
  - "https://platform.claude.com/docs/en/build-with-claude/extended-thinking"
  - "https://aistudio.google.com/docs/prompting-strategies.md"
  - "https://aistudio.google.com/docs/structured-output.md"
  - "https://aistudio.google.com/docs/thinking.md"
  - "https://developers.openai.com/api/docs/guides/prompt-engineering.md"
  - "https://developers.openai.com/api/docs/guides/reasoning.md"
  - "https://developers.openai.com/api/docs/guides/structured-outputs.md"
  - "https://code.claude.com/docs/en/memory.md"
  - "https://learn.chatgpt.com/docs/agent-configuration/agents-md"
  - "https://agents.md/"
---

# Prompt Migration Checklists

Confidence tag: practitioner. Checklists are synthesis; each item cites its official claim.

**Answer first:** never migrate a prompt by copy and paste. Freeze an eval baseline on the old model, port the intent, then re-derive the mechanics (instruction placement, reasoning control, structured output, tools, history) for the new model, and only ship when the new model matches or beats the baseline.

## Before Any Migration

- [ ] Write down success criteria and have a way to test them empirically (src-01, [[Claude Prompt Engineering Overview]]).
- [ ] Run the current eval suite on the old model and save scores as the baseline (src-08).
- [ ] Ask whether the goal is really a prompt problem; latency and cost often improve more by changing model (src-01).
- [ ] List every model-specific technique in the prompt; each must be re-tested on the target (src-02).
- [ ] Pin the target model snapshot before measuring (src-08).

## Claude to Gemini

- [ ] Move all long documents ahead of the instruction; put the question last (src-04).
- [ ] Delete "think step by step and show your reasoning" lines; Gemini 3 and 4 reason internally (src-04).
- [ ] If you need a detailed or conversational answer, ask for it; Gemini 3 defaults to direct, short replies (src-04).
- [ ] Replace prompt-described JSON with native structured output and validate unenforced keywords in code (src-04, src-05).
- [ ] In stateless multi-turn calls, keep thought blocks unmodified in history (src-06, [[Gemini Thinking and Reasoning]]).
- [ ] Recheck token budgets: Gemini 4 shares one 1M window across input, thinking, and output (src-07).

## Gemini to Claude

- [ ] Move reusable instructions into the system prompt and explain the reasons behind key rules (src-02).
- [ ] Ask explicitly for any above-minimum effort the Gemini prompt relied on implicitly (src-02).
- [ ] Map tool calls to `input_schema` tools and handle `tool_use` and `tool_result` blocks; use `tool_choice` to force a call (src-14).
- [ ] Replace Gemini thinking settings with Claude thinking: set `budget_tokens` and leave room in `max_tokens` for the answer (src-15).
- [ ] Tone down emphatic tool instructions written for older models; recent Opus models can overtrigger (src-02).

## Claude or Gemini to OpenAI and Codex

- [ ] Put reusable instructions in `instructions` or the first developer message (src-08).
- [ ] Make implicit steps explicit; GPT models benefit from more explicit how-to guidance (src-08).
- [ ] Use the Responses API for function calling (src-09).
- [ ] Use Structured Outputs, not JSON mode, when schema adherence matters; handle refusals in code (src-10).
- [ ] Set `reasoning.effort` deliberately; defaults and allowed values vary by model (src-09).
- [ ] Do not read text from `output[0].content[0].text` blindly (src-08).

## OpenAI and Codex to Claude

- [ ] Translate developer-message instructions into the Claude system prompt, adding the motivation for each hard rule (src-02).
- [ ] Translate `reasoning.effort` into a thinking budget; use batch processing above 32k thinking tokens (src-15).
- [ ] Re-test every technique documented for a specific GPT model (src-02).

## Agent Instruction Files (CLAUDE.md and AGENTS.md)

- [ ] Codex reads `AGENTS.override.md`, then `AGENTS.md`, one file per directory from root to working directory (src-20).
- [ ] Gemini CLI reads `AGENTS.md` only after setting `context.fileName` in `.gemini/settings.json` (src-21).
- [ ] Claude Code loads `CLAUDE.md` files up the tree at launch and subdirectory files on demand; keep each under 200 lines (src-18).
- [ ] For a rule that must never be skipped in Claude Code, use a hook instead of more emphasis (src-19).
- [ ] Check precedence after the move: the nearest `AGENTS.md` wins and the user's chat prompt overrides all (src-21).

## After Migration

- [ ] Run the same eval suite on the target and compare with the baseline (src-08).
- [ ] Grade with a different model than the one that produced the output (src-03).
- [ ] Record the new technique register in [[Prompt Pattern Playbooks]].

## Related

- [[wiki/deliverables/_index|Deliverables Hub]]
- [[Cross-Model Prompting Matrix]]
- [[Prompt Debugging and Anti-Patterns]]
- [[Prompt Evaluation Rubric]]
