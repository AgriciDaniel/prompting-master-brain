---
type: "concept"
title: "Gemini Long Context Prompting"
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
  - "https://aistudio.google.com/docs/long-context.md"
---

# Gemini Long Context Prompting

Verified claims extracted from https://aistudio.google.com/docs/long-context.md (src-07).

## Verified Claims

- In Gemini 4 models (gemini-4-carbon, gemini-4-argon, gemini-4-neon, and gemini-4-hydrogen), the 1M-token context window is shared across input, thinking, and output tokens, and the model can generate up to 1M output tokens using long decode. (src-07, https://aistudio.google.com/docs/long-context.md)
- If input tokens plus max_output_tokens exceed 1,048,576 tokens, the API automatically caps the output limit to the remaining space in the context window (1,048,576 minus input tokens). (src-07, https://aistudio.google.com/docs/long-context.md)
- Earlier Gemini 3 and 2.5 models use separate 1M input and 64K output budgets. (src-07, https://aistudio.google.com/docs/long-context.md)
- The many-shot in-context learning approach has been shown to perform similarly to models fine-tuned for a specific task. (src-07, https://aistudio.google.com/docs/long-context.md)
- Context caching makes high input token many-shot workloads more economically feasible and can provide lower latency in some cases. (src-07, https://aistudio.google.com/docs/long-context.md)
- On Gemini 4 models, implicit caching activates once a shared prompt prefix reaches 4,096 tokens, giving matching prefixes a 95% input token discount with no storage fees and no cache lifecycle code. (src-07, https://aistudio.google.com/docs/long-context.md)
- To optimize context caching with reusable files, upload them once with the Files API, place them before the variable query text, and keep their order fixed across turns. (src-07, https://aistudio.google.com/docs/long-context.md)
- Gemini 3 and Gemini 2.5 models also support explicit caching on generateContent when a custom TTL with prorated storage billing is needed. (src-07, https://aistudio.google.com/docs/long-context.md)

## Sources

- `src-07` (practitioner): https://aistudio.google.com/docs/long-context.md (https://aistudio.google.com/docs/long-context.md, retrieved 2026-12-10, sha256 `1ce558f4952a`)

## Related

- [[wiki/concepts/_index|Concepts Hub]]
- [[Index]]
- [[Claim Verification Flow]]
- [[CONVENTIONS]]
