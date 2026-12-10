---
type: "concept"
title: "Gemini Thinking and Reasoning"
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
  - "https://aistudio.google.com/docs/thinking.md"
---

# Gemini Thinking and Reasoning

Verified claims extracted from https://aistudio.google.com/docs/thinking.md (src-06).

## Verified Claims

- In the Interactions API, a thought step's required signature field is an encrypted representation of the model's internal reasoning state and is always present, even when the model performs minimal reasoning. (src-06, https://aistudio.google.com/docs/thinking.md)
- In the generateContent API, there are no dedicated thought blocks. (src-06, https://aistudio.google.com/docs/thinking.md)
- In the Interactions API, signatures are limited exclusively to thought steps or built-in tool steps like google_search_call and google_search_result, and they never appear on user inputs, model outputs, or standard function calls. (src-06, https://aistudio.google.com/docs/thinking.md)
- By default in the Interactions API, only the final output is returned, and thought summaries can be enabled with thinking_summaries. (src-06, https://aistudio.google.com/docs/thinking.md)
- When background=False, the default max_output_tokens cap is 65,536 tokens, with a single foreground hop generating up to 65,536 tokens for streaming calls and non-streaming calls on gemini-4-neon and gemini-4-hydrogen, or up to 32,768 tokens for non-streaming calls on gemini-4-carbon and gemini-4-argon. (src-06, https://aistudio.google.com/docs/thinking.md)
- To allow Gemini 4 to reason and generate beyond 65,536 tokens up to 1,048,576 tokens, configure max_output_tokens greater than 65,536 with background=True or client-side continuation. (src-06, https://aistudio.google.com/docs/thinking.md)
- In stateless mode, you should not remove or modify thought blocks from the conversation history because they contain the signatures required for the model to continue its reasoning. (src-06, https://aistudio.google.com/docs/thinking.md)
- When thinking is turned on, response pricing is the sum of output tokens and thinking tokens, and the total generated thinking tokens are reported in the total_thought_tokens field. (src-06, https://aistudio.google.com/docs/thinking.md)

## Sources

- `src-06` (practitioner): https://aistudio.google.com/docs/thinking.md (https://aistudio.google.com/docs/thinking.md, retrieved 2026-12-10, sha256 `7d4faa82a894`)

## Related

- [[wiki/concepts/_index|Concepts Hub]]
- [[Index]]
- [[Claim Verification Flow]]
- [[CONVENTIONS]]
