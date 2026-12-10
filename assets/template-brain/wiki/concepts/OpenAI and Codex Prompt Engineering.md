---
type: "concept"
title: "OpenAI and Codex Prompt Engineering"
domain: "Prompting Master Brain"
status: "active"
created: "2026-12-10"
updated: "2026-12-10"
tags:
  - "domain/cross-model-prompt-engineering-system-instructions-structured-ou"
  - "type/concept"
  - "confidence/practitioner"
confidence: "practitioner"
related:
  - "[[wiki/concepts/_index|Concepts Hub]]"
  - "[[Index]]"
  - "[[Claim Verification Flow]]"
  - "[[CONVENTIONS]]"
source_urls:
  - "https://developers.openai.com/api/docs/guides/prompt-engineering.md"
  - "https://developers.openai.com/api/docs/guides/reasoning.md"
  - "https://developers.openai.com/api/docs/guides/structured-outputs.md"
  - "https://developers.openai.com/api/docs/guides/evaluation-best-practices.md"
  - "https://learn.chatgpt.com/docs/prompting.md"
  - "https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview"
  - "https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview"
  - "https://platform.claude.com/docs/en/build-with-claude/extended-thinking"
---

# OpenAI and Codex Prompt Engineering

Verified claims extracted from https://developers.openai.com/api/docs/guides/prompt-engineering.md (src-08).

## Verified Claims

- It is not safe to assume that the model's text output is present at output[0].content[0].text. (src-08, https://developers.openai.com/api/docs/guides/prompt-engineering.md)
- GPT models are fast, cost-efficient, and highly intelligent, but they benefit from more explicit instructions on how to accomplish tasks. (src-08, https://developers.openai.com/api/docs/guides/prompt-engineering.md)
- OpenAI recommends pinning production applications to specific model snapshots, such as gpt-4.1-2025-04-14, to ensure consistent behavior. (src-08, https://developers.openai.com/api/docs/guides/prompt-engineering.md)
- OpenAI recommends building tests and evaluation suites that measure prompt behavior to monitor performance while iterating or when changing and upgrading model versions. (src-08, https://developers.openai.com/api/docs/guides/prompt-engineering.md)
- The instructions parameter gives the model high-level behavioral guidance including tone, goals, and examples of correct responses, and these instructions take priority over user messages in input. (src-08, https://developers.openai.com/api/docs/guides/prompt-engineering.md)
- Put reusable instructions in the first developer message in the Responses input array or the Chat Completions messages array. (src-08, https://developers.openai.com/api/docs/guides/prompt-engineering.md)
- Few-shot learning lets you steer a large language model toward a new task by including a handful of input/output examples in the prompt rather than fine-tuning the model. (src-08, https://developers.openai.com/api/docs/guides/prompt-engineering.md)
- Models have different context window sizes from the low 100k range up to one million tokens for newer GPT-4.1 models. (src-08, https://developers.openai.com/api/docs/guides/prompt-engineering.md)
- Reasoning models work well for complex problem solving, coding, scientific reasoning, and multi-step agentic workflows, and they are the best models for Codex CLI. (src-09, https://developers.openai.com/api/docs/guides/reasoning.md)
- Supported reasoning.effort values are model-dependent and can include none, minimal, low, medium, high, xhigh, and max, with lower effort favoring speed and lower token usage and higher effort providing higher quality responses. (src-09, https://developers.openai.com/api/docs/guides/reasoning.md)
- GPT-6.2 Astra and GPT-6.2 Sol reject requests that set reasoning.effort in Responses or reasoning_effort in Chat Completions to none. (src-09, https://developers.openai.com/api/docs/guides/reasoning.md)
- Function calling should use the Responses API because Chat Completions does not support function calling with GPT-6 Astra or GPT-6.1 Sol. (src-09, https://developers.openai.com/api/docs/guides/reasoning.md)
- Reasoning effort defaults are model-dependent rather than universal, and gpt-5.5 defaults to medium reasoning effort. (src-09, https://developers.openai.com/api/docs/guides/reasoning.md)
- To get faster time to first visible token in latency-sensitive applications, ask the model to generate a short preamble before continuing with deeper reasoning. (src-09, https://developers.openai.com/api/docs/guides/reasoning.md)
- Reasoning mode and reasoning effort are independent, with mode selecting standard or pro execution and reasoning.effort controlling how much reasoning the model applies within that mode. (src-09, https://developers.openai.com/api/docs/guides/reasoning.md)
- Models released before GPT-5.6 default to carrying over input and output tokens without rendering earlier reasoning in multi-step conversations, whereas GPT-5.6 models default to rendering available earlier reasoning, and reasoning.context selects either behavior on supported models. (src-09, https://developers.openai.com/api/docs/guides/reasoning.md)
- Structured Outputs constrains completed, non-refusal model output to a supplied JSON Schema. (src-10, https://developers.openai.com/api/docs/guides/structured-outputs.md)
- Applications using Structured Outputs must still handle refusals, incomplete responses, and API errors, and validate business rules that the schema does not express. (src-10, https://developers.openai.com/api/docs/guides/structured-outputs.md)
- With Structured Outputs, safety-based model refusals are programmatically detectable. (src-10, https://developers.openai.com/api/docs/guides/structured-outputs.md)
- Alongside JSON Schema in the REST API, the OpenAI Python and JavaScript libraries let developers define object schemas with pydantic.BaseModel and z.object respectively. (src-10, https://developers.openai.com/api/docs/guides/structured-outputs.md)
- While both Structured Outputs and JSON mode ensure valid JSON is produced, only Structured Outputs ensure schema adherence. (src-10, https://developers.openai.com/api/docs/guides/structured-outputs.md)
- Both Structured Outputs and JSON mode are supported in the Responses API, Chat Completions API, Assistants API, Fine-tuning API, and Batch API. (src-10, https://developers.openai.com/api/docs/guides/structured-outputs.md)
- Structured Outputs with response_format using type json_schema is only supported with the gpt-4o-mini, gpt-4o-mini-2024-07-18, and gpt-4o-2024-08-06 model snapshots and later. (src-10, https://developers.openai.com/api/docs/guides/structured-outputs.md)
- Structured Outputs via response_format are more suitable when indicating a structured schema for when the model responds to the user, rather than when the model calls a tool. (src-10, https://developers.openai.com/api/docs/guides/structured-outputs.md)
- Evals are structured tests for measuring a model's performance that help ensure accuracy, performance, and reliability despite the nondeterministic nature of AI systems. (src-11, https://developers.openai.com/api/docs/guides/evaluation-best-practices.md)
- Numerical eval scores are often between 0 and 1, and automated metrics should be combined with human judgment to ensure the right questions are answered. (src-11, https://developers.openai.com/api/docs/guides/evaluation-best-practices.md)
- Using "it seems like it's working" as an evaluation strategy or waiting until shipping before implementing evals is an anti-pattern called vibe-based evals. (src-11, https://developers.openai.com/api/docs/guides/evaluation-best-practices.md)
- Continuous evaluation (CE) runs evals on every change, monitors an application to identify new cases of nondeterminism, and grows the eval set over time. (src-11, https://developers.openai.com/api/docs/guides/evaluation-best-practices.md)
- Because LLMs are better at discriminating between options, evaluations should focus on pairwise comparisons, classification, or scoring against specific criteria instead of open-ended generation. (src-11, https://developers.openai.com/api/docs/guides/evaluation-best-practices.md)
- Workflows do not introduce new elements of nondeterminism, but they involve multiple underlying model interactions that can be evaluated in isolation. (src-11, https://developers.openai.com/api/docs/guides/evaluation-best-practices.md)
- An agent combines instructions and a set of tools to dynamically select which tool to use, introducing a new opportunity for nondeterminism. (src-11, https://developers.openai.com/api/docs/guides/evaluation-best-practices.md)
- Tool selection evaluations test whether an agent can select the correct tool to use. (src-11, https://developers.openai.com/api/docs/guides/evaluation-best-practices.md)
- Plugins provide ChatGPT and Codex with reusable instructions and connections to tools including Google Drive, Gmail, Slack, and GitHub. (src-12, https://learn.chatgpt.com/docs/prompting.md)
- Preferences that apply across chats should be placed in Settings > Personalization as custom instructions, while details relevant only to the current chat should stay in the prompt. (src-12, https://learn.chatgpt.com/docs/prompting.md)
- In Codex CLI, pressing Enter while Codex is working steers the current turn, whereas pressing Tab queues the message for the next turn. (src-12, https://learn.chatgpt.com/docs/prompting.md)
- A useful Codex prompt specifies the desired behavior, points to the relevant code or reproduction steps, preserves important constraints, and states how to verify the change. (src-12, https://learn.chatgpt.com/docs/prompting.md)
- For a multi-step task, entering /plan in the app composer instructs Codex to investigate and propose an approach before making edits. (src-12, https://learn.chatgpt.com/docs/prompting.md)
- The Codex IDE extension automatically includes open files as context, whereas in the CLI users should mention paths explicitly or attach files using /mention and @ path autocomplete. (src-12, https://learn.chatgpt.com/docs/prompting.md)
- Codex executes local commands inside a sandbox that restricts file and network access, and follows the user's approval policy before crossing that boundary. (src-12, https://learn.chatgpt.com/docs/prompting.md)
- When prompting Codex to fix a bug, providing reproduction steps and constraints matters more than giving a high-level description. (src-12, https://learn.chatgpt.com/docs/prompting.md)
- Not every success criterion or failing evaluation is best solved by prompt engineering, as latency and cost can sometimes be improved more easily by choosing a different model. (src-13, https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview)
- The Prompting best practices reference covers all prompting techniques, including clarity, examples, XML structuring, role prompting, thinking, and prompt chaining. (src-13, https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview)
- Users who do not have a first draft prompt can generate one using the metaprompt recipe from the Claude Cookbook. (src-13, https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview)
- The prompt engineering guide focuses on success criteria that are controllable through prompt engineering. (src-13, https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview)
- The GitHub prompting tutorial was written for Claude 3 models, so users should follow Prompting best practices where the two differ. (src-13, https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview)
- Tool use, also called function calling, allows Claude to call functions defined by the developer or provided by Anthropic. (src-14, https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview)
- To have Claude call a user-defined function, pass a tool with an input_schema and execute the call when Claude returns a tool_use block. (src-14, https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview)
- Client tools, which include user-defined tools and tools with Anthropic-defined schemas such as bash and text_editor, run in the user's application. (src-14, https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview)
- When invoking client tools, Claude responds with stop_reason "tool_use" and one or more tool_use blocks, after which the application runs the operation and sends back a tool_result. (src-14, https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview)
- Server tools such as web_search, web_fetch, code_execution, and tool_search run on Anthropic's infrastructure and return results directly without client-side execution handling, unless Claude calls the tool in the same group of parallel tool calls as a client tool. (src-14, https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview)
- With the default tool_choice of {"type": "auto"}, Claude decides on each turn whether to call a tool or respond directly. (src-14, https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview)
- To require a tool call rather than rely on prompting, set tool_choice. (src-14, https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview)
- For Anthropic-schema client tools, Anthropic publishes the schema and trains Claude on it, while the application still runs each call and returns the tool_result. (src-14, https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview)
- Extended thinking in manual mode gives direct control over how much Claude thinks. (src-15, https://platform.claude.com/docs/en/build-with-claude/extended-thinking)
- In manual mode, you set a thinking token budget on each request with thinking: {type: "enabled", budget_tokens: N}, and Claude thinks against that budget before starting its final answer. (src-15, https://platform.claude.com/docs/en/build-with-claude/extended-thinking)
- Manual mode is useful when a workload requires predictable latency or precise control over thinking costs. (src-15, https://platform.claude.com/docs/en/build-with-claude/extended-thinking)
- Extended thinking availability for each model, including models where extended thinking is the only mode, is listed in the per-model configuration table. (src-15, https://platform.claude.com/docs/en/build-with-claude/extended-thinking)
- In the Python Messages API, extended thinking can be configured with thinking={"type": "enabled", "budget_tokens": 10000}. (src-15, https://platform.claude.com/docs/en/build-with-claude/extended-thinking)
- Thinking tokens count toward the max_tokens limit for the turn and must leave room for the final response, except in manual-mode interleaved thinking where budget_tokens can exceed max_tokens because the budget spans all thinking blocks within one assistant turn. (src-15, https://platform.claude.com/docs/en/build-with-claude/extended-thinking)
- For thinking budgets above 32k tokens, use batch processing to avoid networking issues because thinking beyond 32k tokens produces long-running requests that can hit system timeouts and open-connection limits. (src-15, https://platform.claude.com/docs/en/build-with-claude/extended-thinking)
- The usage.output_tokens_details.thinking_tokens field in the response reports how many billed output tokens were internal reasoning, and when streaming this breakdown appears only on the final message_delta event. (src-15, https://platform.claude.com/docs/en/build-with-claude/extended-thinking)

## Sources

- `src-08` (official): https://developers.openai.com/api/docs/guides/prompt-engineering.md (https://developers.openai.com/api/docs/guides/prompt-engineering.md, retrieved 2026-12-10, sha256 `47208a1a8a02`)
- `src-09` (official): https://developers.openai.com/api/docs/guides/reasoning.md (https://developers.openai.com/api/docs/guides/reasoning.md, retrieved 2026-12-10, sha256 `2b8039fe4e89`)
- `src-10` (official): https://developers.openai.com/api/docs/guides/structured-outputs.md (https://developers.openai.com/api/docs/guides/structured-outputs.md, retrieved 2026-12-10, sha256 `c602eab36b0b`)
- `src-11` (official): https://developers.openai.com/api/docs/guides/evaluation-best-practices.md (https://developers.openai.com/api/docs/guides/evaluation-best-practices.md, retrieved 2026-12-10, sha256 `443b88934026`)
- `src-12` (practitioner): https://learn.chatgpt.com/docs/prompting.md (https://learn.chatgpt.com/docs/prompting.md, retrieved 2026-12-10, sha256 `aa8ad7c7b3c5`)
- `src-13` (official): Prompt engineering overview - Claude Platform Docs (https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview, retrieved 2026-12-10, sha256 `1fecafa5c34a`)
- `src-14` (official): Tool use with Claude - Claude Platform Docs (https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview, retrieved 2026-12-10, sha256 `635cdf44fe41`)
- `src-15` (official): Extended thinking - Claude Platform Docs (https://platform.claude.com/docs/en/build-with-claude/extended-thinking, retrieved 2026-12-10, sha256 `5c627282e3b7`)

## Related

- [[wiki/concepts/_index|Concepts Hub]]
- [[Index]]
- [[Claim Verification Flow]]
- [[CONVENTIONS]]

## Verified Research Addition (2026-12-10)

Automated, not human reviewed.

- CLAUDE.md and CLAUDE.local.md files in the directory hierarchy above the working directory load at launch, while files in subdirectories load on demand. (src-18, https://code.claude.com/docs/en/memory.md)
- Each CLAUDE.md file should stay under 200 lines because longer files consume more context and reduce adherence. (src-18, https://code.claude.com/docs/en/memory.md)
- Non-deterministic instructions such as prompts, CLAUDE.md, or skills are read by the Claude model, which decides how to act on them with no guarantee that it will follow the instructions. (src-19, https://code.claude.com/docs/en/best-practices.md)
- If Claude still misses a CLAUDE.md instruction despite added emphasis, that instruction belongs in a hook, whereas hooks for mere preferences should be deleted so Claude can decide. (src-19, https://code.claude.com/docs/en/best-practices.md)
- In the Codex home directory (which defaults to ~/.codex unless CODEX_HOME is set), Codex reads AGENTS.override.md if it exists and otherwise reads AGENTS.md, using only the first non-empty file at the global level. (src-20, https://learn.chatgpt.com/docs/agent-configuration/agents-md)
- In each directory along the path from the project root to the current working directory, Codex checks for AGENTS.override.md, then AGENTS.md, then fallback names in project_doc_fallback_filenames, including at most one file per directory. (src-20, https://learn.chatgpt.com/docs/agent-configuration/agents-md)
- When instructions conflict, the AGENTS.md file closest to the edited file wins, and explicit user chat prompts override everything. (src-21, https://agents.md/)
- Gemini CLI can be configured to use AGENTS.md in .gemini/settings.json by setting context.fileName to "AGENTS.md". (src-21, https://agents.md/)
- Prompt caching covers the full prefix in the order of tools, system, and messages, up to and including the block designated with cache_control. (src-23, https://platform.claude.com/docs/en/build-with-claude/prompt-caching)

### Added Sources

- `src-18` (official): Manage Claude's memory - Claude Code Docs (https://code.claude.com/docs/en/memory.md, retrieved 2026-12-10, sha256 `1904f6837997`)
- `src-19` (official): Best Practices for Claude Code - Claude Code Docs (https://code.claude.com/docs/en/best-practices.md, retrieved 2026-12-10, sha256 `8ca43e1afe7f`)
- `src-20` (supporting): Custom instructions with AGENTS.md | ChatGPT Learn (https://learn.chatgpt.com/docs/agent-configuration/agents-md, retrieved 2026-12-10, sha256 `2aa19e336426`)
- `src-21` (supporting): AGENTS.md (https://agents.md/, retrieved 2026-12-10, sha256 `eac385f2125a`)
- `src-23` (official): Prompt caching - Claude Platform Docs (https://platform.claude.com/docs/en/build-with-claude/prompt-caching, retrieved 2026-12-10, sha256 `5550db94dca3`)
