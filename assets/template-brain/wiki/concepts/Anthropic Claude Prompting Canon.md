---
type: "concept"
title: "Anthropic Claude Prompting Canon"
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
  - "[[Claude Prompt Engineering Overview]]"
  - "[[Claude Prompting Best Practices]]"
  - "[[Claude Evaluation and Testing Guide]]"
source_urls:
  - "https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview.md"
  - "https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices.md"
  - "https://platform.claude.com/docs/en/test-and-evaluate/develop-tests.md"
  - "https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview"
  - "https://platform.claude.com/docs/en/build-with-claude/extended-thinking"
  - "https://code.claude.com/docs/en/memory.md"
  - "https://code.claude.com/docs/en/best-practices.md"
  - "https://platform.claude.com/docs/en/build-with-claude/prompt-caching"
---

# Anthropic Claude Prompting Canon

Confidence tag: evidence-based.

Distills Anthropic's official Claude prompting, tool use, extended thinking, prompt caching, Claude Code memory, and evaluation guidance into verifiable operating rules.

## How to Apply

- **Start with criteria and evals before rewriting prompts** (C001, C002): Define success criteria and empirical tests first, and check whether model selection solves latency or cost faster than prompt edits.
- **Make extra scope and step order explicit** (C009, C010): Ask explicitly when you want thoroughness beyond minimum scope, and write ordered procedures as numbered lists or bullets.
- **Explain motivation and place long-turn reminders in user turns** (C011, C012): Give the reason behind constraints so Claude generalizes accurately, and place long-conversation reminders in user turns instead of prefilled assistant turns.
- **Structure tool schemas and cache prefixes cleanly** (C095, C119): Keep tool definitions sharp and order prompt prefixes as tools, system, then messages up to the cache_control breakpoint.
- **Treat model-named tips as model-specific until re-evaluated** (C008, C018): Re-run automated evals before transferring any model-named prompting tactic across Claude model generations.

## Verified Claims

- Before starting prompt engineering, Anthropic's guide assumes you have a clear definition of success criteria for your use case, ways to empirically test against those criteria, and a first draft prompt to improve. (C001, `src-01`, https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview.md)
- Not every success criterion or failing evaluation is best solved by prompt engineering; for example, latency and cost can sometimes be improved more easily by choosing a different model. (C002, `src-01`, https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview.md)
- Anthropic's Prompting best practices documentation covers prompting techniques including clarity, examples, XML structuring, role prompting, thinking, and prompt chaining. (C003, `src-01`, https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview.md)
- General prompting techniques apply to current Claude models unless a technique explicitly names a specific model. (C007, `src-02`, https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices.md)
- Techniques that name a specific model should be treated as measured on that model and tested against your own evaluations before applying them to another model. (C008, `src-02`, https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices.md)
- When you want Claude to do more than a task strictly requires, you should explicitly request it instead of relying on the model to infer it from vague prompts. (C009, `src-02`, https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices.md)
- Building a successful LLM-based application starts with clearly defining success criteria and designing evaluations to measure performance against them. (C015, `src-03`, https://platform.claude.com/docs/en/test-and-evaluate/develop-tests.md)
- Success metrics should not be unrealistic for current frontier model capabilities. (C016, `src-03`, https://platform.claude.com/docs/en/test-and-evaluate/develop-tests.md)
- Most use cases need multidimensional evaluation along several success criteria. (C017, `src-03`, https://platform.claude.com/docs/en/test-and-evaluate/develop-tests.md)
- Tool use, also called function calling, allows Claude to call functions defined by the developer or provided by Anthropic. (C095, `src-14`, https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview)
- To have Claude call a user-defined function, pass a tool with an input_schema and execute the call when Claude returns a tool_use block. (C096, `src-14`, https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview)
- Client tools, which include user-defined tools and tools with Anthropic-defined schemas such as bash and text_editor, run in the user's application. (C097, `src-14`, https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview)
- Extended thinking in manual mode gives direct control over how much Claude thinks. (C103, `src-15`, https://platform.claude.com/docs/en/build-with-claude/extended-thinking)
- In manual mode, you set a thinking token budget on each request with thinking: {type: "enabled", budget_tokens: N}, and Claude thinks against that budget before starting its final answer. (C104, `src-15`, https://platform.claude.com/docs/en/build-with-claude/extended-thinking)
- Manual mode is useful when a workload requires predictable latency or precise control over thinking costs. (C105, `src-15`, https://platform.claude.com/docs/en/build-with-claude/extended-thinking)
- CLAUDE.md and CLAUDE.local.md files in the directory hierarchy above the working directory load at launch, while files in subdirectories load on demand. (C111, `src-18`, https://code.claude.com/docs/en/memory.md)
- Each CLAUDE.md file should stay under 200 lines because longer files consume more context and reduce adherence. (C112, `src-18`, https://code.claude.com/docs/en/memory.md)
- Non-deterministic instructions such as prompts, CLAUDE.md, or skills are read by the Claude model, which decides how to act on them with no guarantee that it will follow the instructions. (C113, `src-19`, https://code.claude.com/docs/en/best-practices.md)
- If Claude still misses a CLAUDE.md instruction despite added emphasis, that instruction belongs in a hook, whereas hooks for mere preferences should be deleted so Claude can decide. (C114, `src-19`, https://code.claude.com/docs/en/best-practices.md)
- Prompt caching covers the full prefix in the order of tools, system, and messages, up to and including the block designated with cache_control. (C119, `src-23`, https://platform.claude.com/docs/en/build-with-claude/prompt-caching)

## Grounded Excerpts

- "This guide assumes that you have: 1. A clear definition of the success criteria for your use case 2. Some ways to empirically test against those criteria 3. A first draft prompt you want to improve" (C001, `src-01`, Claude Prompt Engineering Overview)
- "The techniques in this section and the sections that follow apply to current Claude models, except where a technique names a model." (C007, `src-02`, Claude Prompting Best Practices)
- "Building a successful LLM-based application starts with clearly defining your success criteria and then designing evaluations to measure performance against them." (C015, `src-03`, Claude Evaluation and Testing Guide)
- "Tool use (also called function calling) lets Claude call functions that you define or that Anthropic provides." (C095, `src-14`, Tool use with Claude - Claude Platform Docs)
- "Extended thinking in manual mode gives you direct control over how much Claude thinks." (C103, `src-15`, Extended thinking - Claude Platform Docs)
- "CLAUDE.md and CLAUDE.local.md files in the directory hierarchy above the working directory are loaded at launch. Files in subdirectories load on demand." (C111, `src-18`, Manage Claude's memory - Claude Code Docs)
- "Non-deterministic: you write the instruction, and Claude (the model) reads it. This can be your prompt, CLAUDE.md, or a skill. The model then decides what to do with this information." (C113, `src-19`, Best Practices for Claude Code - Claude Code Docs)
- "Prompt caching covers the full prefix: tools, system, and messages (in that order), up to and including the block designated with cache_control." (C119, `src-23`, Prompt caching - Claude Platform Docs)

## Scope and Caveats

- Anthropic guidance is specific to Claude models and APIs (such as XML tag delimiters, cache_control prefix order, and extended thinking budgets); verify vendor equivalents before porting.
- Refresh due: 2027-01-09 (tracked in [[Research Refresh Workflow]] and [[Claim Verification Flow]]).

## Sources

- Canon ledger entry: `references/canon/001-anthropic-claude-prompting-canon.md`
- `src-01` (official): Claude Prompt Engineering Overview (https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview.md, retrieved 2026-12-10, sha256 `0dcdf2155778`)
- `src-02` (official): Claude Prompting Best Practices (https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices.md, retrieved 2026-12-10, sha256 `ac9ff0ed1a3c`)
- `src-03` (official): Claude Evaluation and Testing Guide (https://platform.claude.com/docs/en/test-and-evaluate/develop-tests.md, retrieved 2026-12-10, sha256 `2d12346e7cdc`)
- `src-14` (official): Tool use with Claude - Claude Platform Docs (https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview, retrieved 2026-12-10, sha256 `635cdf44fe41`)
- `src-15` (official): Extended thinking - Claude Platform Docs (https://platform.claude.com/docs/en/build-with-claude/extended-thinking, retrieved 2026-12-10, sha256 `5c627282e3b7`)
- `src-18` (official): Manage Claude's memory - Claude Code Docs (https://code.claude.com/docs/en/memory.md, retrieved 2026-12-10, sha256 `1904f6837997`)
- `src-19` (official): Best Practices for Claude Code - Claude Code Docs (https://code.claude.com/docs/en/best-practices.md, retrieved 2026-12-10, sha256 `8ca43e1afe7f`)
- `src-23` (official): Prompt caching - Claude Platform Docs (https://platform.claude.com/docs/en/build-with-claude/prompt-caching, retrieved 2026-12-10, sha256 `5550db94dca3`)

## Related

- [[wiki/concepts/_index|Concepts Hub]]
- [[Index]]
- [[Cross-Model Prompting Matrix]]
- [[Prompt Pattern Playbooks]]
- [[Prompt Migration Checklists]]
- [[Claim Verification Flow]]
- [[CONVENTIONS]]
- [[Claude Prompt Engineering Overview]]
- [[Claude Prompting Best Practices]]
- [[Claude Evaluation and Testing Guide]]
