---
generated_by: "brainstein"
type: "canon"
title: "014. Tool use with Claude - Claude Platform Docs"
domain: "Cross-model prompt engineering, system instructions, structured outputs, tool use, and evaluation workflows for Anthropic Claude, Google Gemini, and OpenAI Codex"
status: "active"
created: "2026-05-16"
updated: "2026-05-16"
tags:
  - "domain/cross-model-prompt-engineering-system-instructions-structured-ou"
  - "type/canon"
  - "confidence/evidence-based"
confidence: "evidence-based"
related:
  - "[[OpenAI and Codex Prompt Engineering]]"
source_urls:
  - "https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview"
---

# 014. Tool use with Claude - Claude Platform Docs

Ledger: 014 | source: Tool use with Claude - Claude Platform Docs | confidence: evidence-based | fold: [[OpenAI and Codex Prompt Engineering]] | status: captured.

## What It Says

- Tool use, also called function calling, allows Claude to call functions defined by the developer or provided by Anthropic.
- To have Claude call a user-defined function, pass a tool with an input_schema and execute the call when Claude returns a tool_use block.
- Client tools, which include user-defined tools and tools with Anthropic-defined schemas such as bash and text_editor, run in the user's application.
- When invoking client tools, Claude responds with stop_reason "tool_use" and one or more tool_use blocks, after which the application runs the operation and sends back a tool_result.
- Server tools such as web_search, web_fetch, code_execution, and tool_search run on Anthropic's infrastructure and return results directly without client-side execution handling, unless Claude calls the tool in the same group of parallel tool calls as a client tool.
- With the default tool_choice of {"type": "auto"}, Claude decides on each turn whether to call a tool or respond directly.
- To require a tool call rather than rely on prompting, set tool_choice.
- For Anthropic-schema client tools, Anthropic publishes the schema and trains Claude on it, while the application still runs each call and returns the tool_result.

## Source

Source: [Tool use with Claude - Claude Platform Docs](https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview); type official; retrieved 2026-12-10; refresh_due 2027-01-09.

## Brain Hooks

- Folded concept: [[OpenAI and Codex Prompt Engineering]]
- Source ledger: `references/source-ledger.json`
- Verification path: [[Claim Verification Flow]]
