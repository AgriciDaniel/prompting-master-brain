---
type: "deliverable"
title: "Prompt Pattern Playbooks"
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
  - "[[Prompt Debugging and Anti-Patterns]]"
  - "[[Claude Prompting Best Practices]]"
  - "[[Gemini Prompt Design Strategies]]"
  - "[[OpenAI and Codex Prompt Engineering]]"
source_urls:
  - "https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices.md"
  - "https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview"
  - "https://aistudio.google.com/docs/prompting-strategies.md"
  - "https://aistudio.google.com/docs/structured-output.md"
  - "https://aistudio.google.com/docs/long-context.md"
  - "https://developers.openai.com/api/docs/guides/prompt-engineering.md"
  - "https://developers.openai.com/api/docs/guides/structured-outputs.md"
  - "https://learn.chatgpt.com/docs/prompting.md"
---

# Prompt Pattern Playbooks

Confidence tag: practitioner. The templates are original syntheses; each rule inside them cites the official claim it rests on.

**Answer first:** six reusable patterns cover most production prompting work across Claude, Gemini, and OpenAI: an explained system prompt, a long-context layout, a Codex task brief, schema-first structured output, forced tool calls, and a model-scoped technique register. Copy the template, keep the cited rule, and verify it with [[Prompt Evaluation Rubric]].

## Pattern 1: The Explained System Prompt (Claude, OpenAI)

**Use when:** writing reusable instructions for an assistant or agent.

```text
# Role and goal
You are <role> helping <user> to <outcome>.

# Why this matters
<one or two sentences of motivation for the key rules>

# Steps
1. <first step>
2. <second step>
3. <how to check the result>

# Go beyond the minimum
<name the extra effort you want; it will not be inferred>
```

Rules behind it:

- Explain the motivation for instructions so the model can target its response (src-02, [[Claude Prompting Best Practices]]).
- Use numbered steps when order or completeness matters (src-02).
- Request above-minimum behavior explicitly (src-02).
- On OpenAI, put this in `instructions` or the first developer message, which outranks user input (src-08, [[OpenAI and Codex Prompt Engineering]]).

## Pattern 2: The Long-Context Layout (Gemini)

**Use when:** sending large documents, codebases, or many-shot examples.

```text
<file or document 1>
<file or document 2>
<many-shot examples, if any>

Task: <the specific instruction or question, last>
Format: <table | bullets | JSON via structured output>
```

Rules behind it:

- Supply all context first and put the instruction at the very end (src-04, [[Gemini Prompt Design Strategies]]).
- Keep reusable files before the variable query and in a fixed order so caching applies (src-07, [[Gemini Long Context Prompting]]).
- Many-shot in-context examples can approach fine-tuned performance; caching makes them cheaper (src-07).

## Pattern 3: The Codex Task Brief (Codex CLI and IDE)

**Use when:** handing a coding task or bug to Codex.

```text
Goal: <the behavior you want>
Where: <paths, functions, or @mentions>
Repro: <exact steps or failing command>
Constraints: <what must not change>
Verify: <command or test that proves it works>
```

Rules behind it:

- A useful Codex prompt names behavior, points at code or repro steps, preserves constraints, and states verification (src-12).
- For bugs, repro steps and constraints matter more than a high-level description (src-12).
- In the CLI, mention paths explicitly; the IDE extension adds open files automatically (src-12).
- Use `/plan` first for multi-step work so Codex proposes before editing (src-12).

## Pattern 4: Schema-First Structured Output (all three)

**Use when:** another program consumes the model's answer.

1. Define the schema in code (Pydantic or Zod on Gemini and OpenAI) (src-05, src-10).
2. Use the native structured output feature, not prompt-only JSON, for any non-trivial schema (src-04).
3. On OpenAI, prefer Structured Outputs over JSON mode: only the former guarantees schema adherence (src-10).
4. Validate constraints the engine does not enforce. Gemini silently strips `minLength`, `maxLength`, `uniqueItems` and similar keywords (src-05, [[Gemini Structured Output]]).
5. Handle refusals, incomplete responses, and business rules the schema cannot express (src-10).

Claude structured output is a vault gap; see [[Cross-Model Prompting Matrix]].

## Pattern 5: Forced Tool Calls (Claude, OpenAI)

**Use when:** a step must call a tool every time.

- Claude: set `tool_choice` instead of relying on prompt wording; the default `auto` lets Claude decide each turn (src-14).
- OpenAI: route function calling through the Responses API (src-09).
- Remove old "CRITICAL: always use the tool" emphasis on recent Claude models; they follow the system prompt closely and can overtrigger (src-02).

## Pattern 6: The Model-Scoped Technique Register

**Use when:** a team shares prompt tricks across models.

| Technique | Model it was measured on | Eval that proved it | Retest date |
|---|---|---|---|
| <technique> | <model and snapshot> | <eval name> | <date> |

Rules behind it:

- A technique that names a model is evidence for that model only; test it against your evals before porting (src-02).
- Pin production apps to a model snapshot so the register stays valid (src-08).

## Caveats

- Templates are practitioner synthesis, not vendor templates.
- Evidence retrieved 2026-12-10; recheck after model releases.

## Related

- [[wiki/deliverables/_index|Deliverables Hub]]
- [[Cross-Model Prompting Matrix]]
- [[Prompt Migration Checklists]]
- [[Prompt Debugging and Anti-Patterns]]
- [[Prompt Evaluation Rubric]]
