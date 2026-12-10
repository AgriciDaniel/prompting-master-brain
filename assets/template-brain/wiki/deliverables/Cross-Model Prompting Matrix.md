---
type: "deliverable"
title: "Cross-Model Prompting Matrix"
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
  - "[[Prompt Pattern Playbooks]]"
  - "[[Prompt Migration Checklists]]"
  - "[[Prompt Debugging and Anti-Patterns]]"
  - "[[Prompt Evaluation Rubric]]"
  - "[[Claim Verification Flow]]"
source_urls:
  - "https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices.md"
  - "https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview"
  - "https://platform.claude.com/docs/en/build-with-claude/extended-thinking"
  - "https://platform.claude.com/docs/en/build-with-claude/prompt-caching"
  - "https://aistudio.google.com/docs/prompting-strategies.md"
  - "https://aistudio.google.com/docs/structured-output.md"
  - "https://aistudio.google.com/docs/thinking.md"
  - "https://aistudio.google.com/docs/long-context.md"
  - "https://developers.openai.com/api/docs/guides/prompt-engineering.md"
  - "https://developers.openai.com/api/docs/guides/reasoning.md"
  - "https://developers.openai.com/api/docs/guides/structured-outputs.md"
  - "https://learn.chatgpt.com/docs/prompting.md"
---

# Cross-Model Prompting Matrix

Confidence tag: practitioner. Each cell paraphrases an official claim already verified in this vault; the matrix itself is a synthesis.

**Answer first:** the three vendors agree on the fundamentals (be explicit, test against evals, use native structured output instead of prompt-only JSON) but differ sharply in *where* instructions live, *how* reasoning is controlled, and *what* must be preserved in conversation history. Port the fundamentals as is; re-derive the mechanics per model.

Source ids (`src-NN`) resolve in `references/source-ledger.json`. "Gap" means the vault has no verified claim yet; see the research queue at the end.

## Instructions and Style

| Dimension | Anthropic Claude | Google Gemini | OpenAI GPT and Codex |
|---|---|---|---|
| Where reusable instructions live | System prompt. Recent Opus models follow it more closely than earlier ones, so old "MUST use the tool" emphasis can now overtrigger (src-02) | Gap | `instructions` parameter or the first developer message; these outrank user messages (src-08) |
| Explicitness | Ask for extra effort explicitly instead of hoping it is inferred; explain the reason behind rules (src-02) | Clear, specific instructions are the most efficient lever; Gemini 3 answers tersely unless you ask for detail (src-04) | GPT models benefit from more explicit instructions on how to do a task (src-08) |
| Ordered work | Use numbered steps when order or completeness matters (src-02) | State constraints as what to do and not do, and name the output format (src-04) | Codex: state the behavior, point to code or repro steps, keep constraints, say how to verify (src-12) |
| Model-specific tricks | Treat any technique that names a model as measured on that model only; re-test before reuse (src-02) | Gap | Pin production apps to a model snapshot for consistent behavior (src-08) |

## Context, Output, and Tools

| Dimension | Anthropic Claude | Google Gemini | OpenAI GPT and Codex |
|---|---|---|---|
| Long context placement | Gap | Put all documents or code first and the question at the very end (src-04) | Context windows range from the low 100k range to 1M tokens on newer GPT-4.1 models (src-08) |
| Context budget | Thinking tokens count toward `max_tokens` (src-15) | Gemini 4: one 1M window shared by input, thinking, and output; earlier models use 1M in and 64K out (src-07) | Gap |
| Structured output | Gap | Native JSON Schema, Pydantic, or Zod; `minLength`, `maxLength`, `uniqueItems` and similar keywords are silently stripped, not enforced (src-05) | Structured Outputs guarantee schema adherence, JSON mode only valid JSON; still handle refusals and incomplete responses (src-10) |
| Tool calling | Define tools with `input_schema`; run the call on `tool_use`, return `tool_result`; set `tool_choice` to force a call instead of prompting for it (src-14) | Structured outputs suit agentic flows that build inputs for tools or APIs (src-05) | Use the Responses API for function calling; `response_format` is for the user-facing answer, not tool calls (src-09, src-10) |

## Reasoning, Caching, and History

| Dimension | Anthropic Claude | Google Gemini | OpenAI GPT and Codex |
|---|---|---|---|
| Reasoning control | Manual mode: `thinking: {type: "enabled", budget_tokens: N}`; above 32k, use batch processing to avoid timeouts (src-15) | Thinks internally by default, so do not ask for a step-by-step outline in the answer (src-04) | `reasoning.effort` values and defaults are model-dependent (src-09) |
| Reasoning in history | Gap | Stateless mode: never edit or drop thought blocks; they carry required signatures (src-06) | GPT-5.6 renders earlier reasoning by default, older models do not; `reasoning.context` switches it (src-09) |
| Thinking cost | `thinking_tokens` in usage reports billed reasoning (src-15) | Thinking tokens are billed with output and reported in `total_thought_tokens` (src-06) | Gap |
| Prompt caching | Cache covers the prefix in the order tools, system, messages, up to the `cache_control` block (src-23) | Gemini 4 implicit cache from a 4,096 token shared prefix at a 95% input discount; keep files first and in a fixed order (src-07) | Gap |

## Agent Instruction Files

| Dimension | Claude Code | Gemini CLI | Codex CLI |
|---|---|---|---|
| File | `CLAUDE.md` up the tree loads at launch, subdirectory files on demand; keep each under 200 lines (src-18) | Can read `AGENTS.md` by setting `context.fileName` in `.gemini/settings.json` (src-21) | `AGENTS.override.md`, then `AGENTS.md`, one file per directory from root to working directory (src-20) |
| When a rule is ignored | Instructions are advisory; a must-follow rule belongs in a hook (src-19) | Gap | Closest `AGENTS.md` to the edited file wins; the user's chat prompt overrides all (src-21) |

## How To Use This Matrix

1. Pick the row that matches your failure or migration question.
2. Open the cited concept note: [[Claude Prompting Best Practices]], [[Gemini Prompt Design Strategies]], [[Gemini Structured Output]], [[Gemini Thinking and Reasoning]], [[Gemini Long Context Prompting]], or [[OpenAI and Codex Prompt Engineering]].
3. Confirm the claim against the official URL before shipping; vendor docs change with each model release.
4. Turn the decision into a check in [[Prompt Evaluation Rubric]].

## Research Queue (Gaps)

- Claude: long context placement, structured output, reasoning in history.
- Gemini: system instruction placement, model pinning, rule-ignored behavior in Gemini CLI.
- OpenAI: context budget mechanics, thinking cost reporting, prompt caching.

Route each gap through [[Source Intake Workflow]] and [[Claim Verification Flow]] before filling the cell.

## Caveats

- Evidence retrieved 2026-12-10; refresh monthly and on every major model release.
- Sources src-18 to src-23 were captured automatically and are not yet human reviewed.

## Related

- [[wiki/deliverables/_index|Deliverables Hub]]
- [[Prompt Pattern Playbooks]]
- [[Prompt Migration Checklists]]
- [[Prompt Debugging and Anti-Patterns]]
- [[Prompt Evaluation Rubric]]
- [[Health Scorecard]]
