# Prompting Master Brain Product Spec

## Buyer

AI engineers, prompt designers, and developers building agentic workflows who need reliable, model-specific prompting patterns, migration guides, and evaluation rubrics across Claude, Gemini, and Codex

## Domain

Cross-model prompt engineering, system instructions, structured outputs, tool use, and evaluation workflows for Anthropic Claude, Google Gemini, and OpenAI Codex

## Core Workflows

- Author model-specific system prompts, XML or Markdown delimiters, and few-shot examples for Claude, Gemini, and Codex
- Translate and adapt existing prompts across Claude, Gemini, and Codex while preserving output contracts and tool-calling behavior
- Configure structured JSON outputs, function calling schemas, and reasoning or thinking effort parameters per provider
- Diagnose prompt failure modes such as instruction drift, over-verbosity, tool misuse, and refusal sensitivity using side-by-side evals
- Optimize token efficiency, prompt caching placement, and coding agent instruction files such as CLAUDE.md and AGENTS.md

## Deliverables

- Cross-model prompting comparison matrix covering Claude, Gemini, and Codex
- Model-specific prompt pattern playbooks for system instructions, tool use, and structured outputs
- Prompt migration checklists for porting workflows between Claude, Gemini, and Codex
- Prompt debugging and anti-pattern reference with concrete before-and-after rewrites
- Reusable prompt evaluation rubric and regression test checklist

## Promise

Turn raw sources and recurring decisions into a persistent, source-cited
operating brain.

## Non-Promises

- Never store API keys, tokens, or credentials in repository files, prompt templates, or transcripts
- Operate in read-only advisory scope in V1 without directly editing production prompts or agent configs
- Require an explicit rollback note before any future mutation to prompt libraries or repository instruction files
- Do not make unsourced claims about model capabilities, undocumented parameters, or provider prompting behavior
