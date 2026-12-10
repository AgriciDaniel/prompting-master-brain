---
type: "concept"
title: "OpenAI and Codex Prompting Canon"
domain: "Cross-model prompt engineering, system instructions, structured outputs, tool use, and evaluation workflows for Anthropic Claude, Google Gemini, and OpenAI Codex"
status: "active"
created: "2026-12-10"
updated: "2026-12-10"
tags:
  - "domain/prompt-engineering"
  - "type/concept"
  - "confidence/evidence-based"
confidence: "evidence-based"
related:
  - "[[wiki/concepts/_index|Concepts Hub]]"
  - "[[Index]]"
  - "[[Cross-Model Prompting Matrix]]"
  - "[[Prompt Pattern Playbooks]]"
  - "[[Prompt Migration Checklists]]"
  - "[[Claim Verification Flow]]"
  - "[[CONVENTIONS]]"
  - "[[OpenAI and Codex Prompt Engineering]]"
source_urls:
  - "https://developers.openai.com/api/docs/guides/prompt-engineering.md"
  - "https://developers.openai.com/api/docs/guides/reasoning.md"
  - "https://developers.openai.com/api/docs/guides/structured-outputs.md"
  - "https://developers.openai.com/api/docs/guides/evaluation-best-practices.md"
  - "https://learn.chatgpt.com/docs/prompting.md"
  - "https://learn.chatgpt.com/docs/agent-configuration/agents-md"
  - "https://agents.md/"
---

# OpenAI and Codex Prompting Canon

Confidence tag: evidence-based.

Distills OpenAI's official prompt engineering, reasoning models, structured outputs, evaluation best practices, Codex prompting, and AGENTS.md instruction guidance.

## How to Apply

- **Match reasoning effort settings to model constraints** (C064, C065): Check model-specific effort floors before porting: GPT-6.2 Astra and GPT-6.2 Sol reject requests with reasoning.effort set to none.
- **Use structured outputs and clear instruction placement for reliable parsing** (C071, C059, C060): Constrain API outputs with Structured Outputs schemas instead of regex-parsing prose, and place high-level or reusable prompt instructions in the instructions parameter or first developer message.
- **Verify every prompt change with automated evaluations** (C058, C079): Gate prompt and model migrations behind repeatable evaluation suites rather than manual spot-checks.
- **Organize Codex and agent instructions with AGENTS.md precedence** (C115, C116, C117): Place global defaults in ~/.codex/AGENTS.md (or AGENTS.override.md), layer directory-scoped AGENTS.md files closer to edited code, and remember explicit user prompts always override.

## Verified Claims

- It is not safe to assume that the model's text output is present at output[0].content[0].text. (C055, `src-08`, https://developers.openai.com/api/docs/guides/prompt-engineering.md)
- GPT models are fast, cost-efficient, and highly intelligent, but they benefit from more explicit instructions on how to accomplish tasks. (C056, `src-08`, https://developers.openai.com/api/docs/guides/prompt-engineering.md)
- OpenAI recommends pinning production applications to specific model snapshots, such as gpt-4.1-2025-04-14, to ensure consistent behavior. (C057, `src-08`, https://developers.openai.com/api/docs/guides/prompt-engineering.md)
- Reasoning models work well for complex problem solving, coding, scientific reasoning, and multi-step agentic workflows, and they are the best models for Codex CLI. (C063, `src-09`, https://developers.openai.com/api/docs/guides/reasoning.md)
- Supported reasoning.effort values are model-dependent and can include none, minimal, low, medium, high, xhigh, and max, with lower effort favoring speed and lower token usage and higher effort providing higher quality responses. (C064, `src-09`, https://developers.openai.com/api/docs/guides/reasoning.md)
- GPT-6.2 Astra and GPT-6.2 Sol reject requests that set reasoning.effort in Responses or reasoning_effort in Chat Completions to none. (C065, `src-09`, https://developers.openai.com/api/docs/guides/reasoning.md)
- Structured Outputs constrains completed, non-refusal model output to a supplied JSON Schema. (C071, `src-10`, https://developers.openai.com/api/docs/guides/structured-outputs.md)
- Applications using Structured Outputs must still handle refusals, incomplete responses, and API errors, and validate business rules that the schema does not express. (C072, `src-10`, https://developers.openai.com/api/docs/guides/structured-outputs.md)
- With Structured Outputs, safety-based model refusals are programmatically detectable. (C073, `src-10`, https://developers.openai.com/api/docs/guides/structured-outputs.md)
- Evals are structured tests for measuring a model's performance that help ensure accuracy, performance, and reliability despite the nondeterministic nature of AI systems. (C079, `src-11`, https://developers.openai.com/api/docs/guides/evaluation-best-practices.md)
- Numerical eval scores are often between 0 and 1, and automated metrics should be combined with human judgment to ensure the right questions are answered. (C080, `src-11`, https://developers.openai.com/api/docs/guides/evaluation-best-practices.md)
- Using "it seems like it's working" as an evaluation strategy or waiting until shipping before implementing evals is an anti-pattern called vibe-based evals. (C081, `src-11`, https://developers.openai.com/api/docs/guides/evaluation-best-practices.md)
- Plugins provide ChatGPT and Codex with reusable instructions and connections to tools including Google Drive, Gmail, Slack, and GitHub. (C087, `src-12`, https://learn.chatgpt.com/docs/prompting.md)
- Preferences that apply across chats should be placed in Settings > Personalization as custom instructions, while details relevant only to the current chat should stay in the prompt. (C088, `src-12`, https://learn.chatgpt.com/docs/prompting.md)
- In Codex CLI, pressing Enter while Codex is working steers the current turn, whereas pressing Tab queues the message for the next turn. (C089, `src-12`, https://learn.chatgpt.com/docs/prompting.md)
- In the Codex home directory (which defaults to ~/.codex unless CODEX_HOME is set), Codex reads AGENTS.override.md if it exists and otherwise reads AGENTS.md, using only the first non-empty file at the global level. (C115, `src-20`, https://learn.chatgpt.com/docs/agent-configuration/agents-md)
- In each directory along the path from the project root to the current working directory, Codex checks for AGENTS.override.md, then AGENTS.md, then fallback names in project_doc_fallback_filenames, including at most one file per directory. (C116, `src-20`, https://learn.chatgpt.com/docs/agent-configuration/agents-md)
- When instructions conflict, the AGENTS.md file closest to the edited file wins, and explicit user chat prompts override everything. (C117, `src-21`, https://agents.md/)
- Gemini CLI can be configured to use AGENTS.md in .gemini/settings.json by setting context.fileName to "AGENTS.md". (C118, `src-21`, https://agents.md/)

## Grounded Excerpts

- "It is not safe to assume that the model's text output is present at output[0].content[0].text." (C055, `src-08`, OpenAI Prompt Engineering Guide)
- "Reasoning models work especially well for complex problem solving, coding, scientific reasoning, and multi-step agentic workflows. They're also the best models for Codex CLI, our lightweight coding agent." (C063, `src-09`, OpenAI Reasoning Models Guide)
- "Structured Outputs constrains completed, non-refusal model output to your supplied JSON Schema." (C071, `src-10`, OpenAI Structured Outputs Guide)
- "Evals are structured tests for measuring a model's performance. They help ensure accuracy, performance, and reliability, despite the nondeterministic nature of AI systems." (C079, `src-11`, OpenAI Evaluation Best Practices)
- "Plugins give ChatGPT and Codex reusable instructions and connections to tools such as Google Drive, Gmail, Slack, and GitHub." (C087, `src-12`, ChatGPT and Codex Prompting Guide)
- "Global scope: In your Codex home directory (defaults to ~/.codex, unless you set CODEX_HOME), Codex reads AGENTS.override.md if it exists. Otherwise, Codex reads AGENTS.md." (C115, `src-20`, Codex Custom Instructions with AGENTS Files)
- "The closest AGENTS.md to the edited file wins; explicit user chat prompts override everything." (C117, `src-21`, AGENTS Open Instruction Format)

## Scope and Caveats

- OpenAI distinguishes developer/system instructions for reasoning models from general GPT chat models, and AGENTS.md precedence rules apply to Codex and compatible agent harnesses.
- Refresh due: 2027-01-09 (tracked in [[Research Refresh Workflow]] and [[Claim Verification Flow]]).

## Sources

- Canon ledger entry: `references/canon/003-openai-and-codex-prompting-canon.md`
- `src-08` (official): OpenAI Prompt Engineering Guide (https://developers.openai.com/api/docs/guides/prompt-engineering.md, retrieved 2026-12-10, sha256 `47208a1a8a02`)
- `src-09` (official): OpenAI Reasoning Models Guide (https://developers.openai.com/api/docs/guides/reasoning.md, retrieved 2026-12-10, sha256 `2b8039fe4e89`)
- `src-10` (official): OpenAI Structured Outputs Guide (https://developers.openai.com/api/docs/guides/structured-outputs.md, retrieved 2026-12-10, sha256 `c602eab36b0b`)
- `src-11` (official): OpenAI Evaluation Best Practices (https://developers.openai.com/api/docs/guides/evaluation-best-practices.md, retrieved 2026-12-10, sha256 `443b88934026`)
- `src-12` (practitioner): ChatGPT and Codex Prompting Guide (https://learn.chatgpt.com/docs/prompting.md, retrieved 2026-12-10, sha256 `aa8ad7c7b3c5`)
- `src-20` (supporting): Codex Custom Instructions with AGENTS Files (https://learn.chatgpt.com/docs/agent-configuration/agents-md, retrieved 2026-12-10, sha256 `2aa19e336426`)
- `src-21` (supporting): AGENTS Open Instruction Format (https://agents.md/, retrieved 2026-12-10, sha256 `eac385f2125a`)

## Related

- [[wiki/concepts/_index|Concepts Hub]]
- [[Index]]
- [[Cross-Model Prompting Matrix]]
- [[Prompt Pattern Playbooks]]
- [[Prompt Migration Checklists]]
- [[Claim Verification Flow]]
- [[CONVENTIONS]]
- [[OpenAI and Codex Prompt Engineering]]
