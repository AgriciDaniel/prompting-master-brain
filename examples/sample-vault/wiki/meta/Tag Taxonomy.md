---
type: "meta"
title: "Tag Taxonomy"
domain: "Cross-model prompt engineering, system instructions, structured outputs, tool use, and evaluation workflows for Anthropic Claude, Google Gemini, and OpenAI Codex"
status: "evergreen"
created: "2026-05-16"
updated: "2026-05-16"
tags:
  - "domain/cross-model-prompt-engineering-system-instructions-structured-ou"
  - "type/meta"
  - "confidence/practitioner"
confidence: "practitioner"
related:
  - "[[CONVENTIONS]]"
  - "[[Start Here]]"
  - "[[Index]]"
  - "[[Overview]]"
  - "[[Hot]]"
  - "[[Log]]"
  - "[[Dashboard]]"
source_urls: []
---

# Tag Taxonomy

Lowercase hierarchical tags govern graph colors, Bases views, and note maintenance. Every wiki note carries one domain tag, one type tag, and one confidence tag in frontmatter.

In frontmatter, list tags without the leading `#` (for example `type/concept`), as Obsidian's properties expect. The `#` form below is how you type tags in a note body and how you search for them.

## Domain tags

- `#domain/cross-model-prompt-engineering-system-instructions-structured-ou` for Cross-model prompt engineering, system instructions, structured outputs, tool use, and evaluation workflows for Anthropic Claude, Google Gemini, and OpenAI Codex notes. This tag drives the primary graph color group in `.obsidian/graph.json`.

If a generated brain later adds a real subdomain, add the new `#domain/<subdomain>` tag here first, then add graph color coverage, then update the affected notes.

## Type tags

`#type/hot`, `#type/index`, `#type/overview`, `#type/log`, `#type/meta`, `#type/hub`, `#type/flow`, `#type/source`, `#type/concept`, `#type/entity`, `#type/account`, `#type/platform`, `#type/decision`, `#type/deliverable`, `#type/report`, `#type/question`, `#type/gap`, `#type/experiment`

The type tag mirrors the `type` frontmatter field and powers dashboard grouping.

## Confidence tags

`#confidence/evidence-based`, `#confidence/practitioner`, `#confidence/contested`, `#confidence/folklore`

Use the same lowercase value in the `confidence` field. Source-ledger confidence maps as follows:

| Ledger value | Note confidence | Tag |
|---|---|---|
| high | evidence-based | `#confidence/evidence-based` |
| med | practitioner | `#confidence/practitioner` |
| low | contested | `#confidence/contested` |

## Graph discipline

Graph color groups in `.obsidian/graph.json` key on `#domain/*` and `#type/*` tags, not folder paths. When notes look miscolored, fix the frontmatter tag before changing graph settings.

## Related

- [[CONVENTIONS]]
- [[Dashboard]]
- [[Index]]
- [[Start Here]]
