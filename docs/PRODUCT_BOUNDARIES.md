# Product Boundaries

Prompting Master Brain is an advisory, read-only Obsidian brain for Cross-model prompt engineering, system instructions, structured outputs, tool use, and evaluation workflows for Anthropic Claude, Google Gemini, and OpenAI Codex.

## It Does

- Preserve raw sources under `.raw/`.
- Synthesize source-cited notes and deliverables.
- Maintain action queues, reports, and next actions.
- Keep decisions auditable through source links and rollback notes.
- Gate maturity through `references/source-ledger.json`,
  `references/adapter-manifest.json`, and `scripts/audit_brain.py`.

## It Does Not

- Never store API keys, tokens, or credentials in repository files, prompt templates, or transcripts
- Operate in read-only advisory scope in V1 without directly editing production prompts or agent configs
- Require an explicit rollback note before any future mutation to prompt libraries or repository instruction files
- Do not make unsourced claims about model capabilities, undocumented parameters, or provider prompting behavior

## Safety Risks

- Prompt injection and untrusted data overriding system instructions in tool-using agent workflows
- Silent behavioral regressions when porting prompts across Claude, Gemini, and Codex without evaluation coverage
- Sensitive data or API credential leakage through prompt logs, few-shot examples, or shared prompt templates
- Over-permissive coding agent instructions causing unintended file modifications or destructive shell execution

## Maturity Boundary

This repo starts as `scaffolded`. Market-ready quality requires current
research, domain adapters, deterministic demo verification, source citations,
Obsidian graph hygiene, and release scans. The audit score is capped below 90
until those stages are complete.
