# Prompting Master Brain Research Plan

Status: required before researched or market-ready maturity.

## Source Targets

- Official product, platform, API, vendor, regulator, or standards-body docs for Cross-model prompt engineering, system instructions, structured outputs, tool use, and evaluation workflows for Anthropic Claude, Google Gemini, and OpenAI Codex.
- Primary datasets or exports the buyer already controls.
- Dated practitioner sources only as supporting evidence.
- Market evidence for buyer pain, recurring workflows, and paid demand.

## Buyer Questions

- Who pays for this brain?
- What raw materials do they already have?
- What output saves time or reduces risk?
- What weekly or monthly workflow brings them back?
- What should the brain refuse to do?

## Official-Source Checklist

- [ ] Source URL recorded.
- [ ] Retrieval date recorded.
- [ ] Version, API version, or policy date recorded when available.
- [ ] Sunset/deprecation notes recorded when available.
- [ ] Confidence level assigned.
- [ ] Contradictions or gaps recorded.

## Safety Questions

- Prompt injection and untrusted data overriding system instructions in tool-using agent workflows
- Silent behavioral regressions when porting prompts across Claude, Gemini, and Codex without evaluation coverage
- Sensitive data or API credential leakage through prompt logs, few-shot examples, or shared prompt templates
- Over-permissive coding agent instructions causing unintended file modifications or destructive shell execution

## Completion Gate

Completed initial source capture on 2026-12-10 (19 unique vendor and spec sources verified with SHA-256 digests in `references/source-ledger.json`, 119 rows in `references/claim-ledger.md`, and `assets/template-brain/wiki/sources/research-pack-2026-12-10.md`; full captures stored privately outside this public repo per `PUBLISHING_NOTICE.md`; next refresh due 2027-01-09).
