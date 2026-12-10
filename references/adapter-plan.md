# Prompting Master Brain Adapter Plan

Status: required before domain-adapted maturity.

## Raw Input Types

- Existing system prompts, prompt templates, and CLAUDE.md or AGENTS.md instruction files
- Failed model transcripts, tool-call traces, and structured output validation errors
- Evaluation datasets, golden test cases, and cross-model comparison scorecards

## Required Implementation

- Define one schema per raw input type.
- Build at least one real domain importer or ingestion path.
- Build one domain-specific synthesis module.
- Build one report renderer with source citations.
- Add sanitized fixtures and tests for every supported input type.

## Safety Refusals

- Never store API keys, tokens, or credentials in repository files, prompt templates, or transcripts
- Operate in read-only advisory scope in V1 without directly editing production prompts or agent configs
- Require an explicit rollback note before any future mutation to prompt libraries or repository instruction files
- Do not make unsourced claims about model capabilities, undocumented parameters, or provider prompting behavior

## Completion Gate

This plan is complete only when domain-specific importer, synthesis, report,
fixtures, and tests replace the generic scaffold.
