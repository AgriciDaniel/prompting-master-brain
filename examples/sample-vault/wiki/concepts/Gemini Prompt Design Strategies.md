---
type: "concept"
title: "Gemini Prompt Design Strategies"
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
  - "https://aistudio.google.com/docs/prompting-strategies.md"
---

# Gemini Prompt Design Strategies

Verified claims extracted from https://aistudio.google.com/docs/prompting-strategies.md (src-04).

## Verified Claims

- Providing clear and specific instructions is an effective and efficient way to customize model behavior. (src-04, https://aistudio.google.com/docs/prompting-strategies.md)
- Prompt inputs can be a question input, a task input, an entity input, or a partial completion input. (src-04, https://aistudio.google.com/docs/prompting-strategies.md)
- While simple JSON response objects can be formatted using prompts, Gemini API's structured output feature is recommended when specifying a more complex JSON Schema. (src-04, https://aistudio.google.com/docs/prompting-strategies.md)
- Prompts can specify constraints on reading the prompt or generating a response by telling the model what to do and not to do. (src-04, https://aistudio.google.com/docs/prompting-strategies.md)
- Instructions can specify the response format, such as a table, bulleted list, elevator pitch, keywords, sentence, or paragraph. (src-04, https://aistudio.google.com/docs/prompting-strategies.md)
- By default, Gemini 3 models provide direct and efficient answers, so a more conversational or detailed response must be explicitly requested in the instructions. (src-04, https://aistudio.google.com/docs/prompting-strategies.md)
- When supplying large amounts of context such as documents or code, supply all the context first and place specific instructions or questions at the very end of the prompt. (src-04, https://aistudio.google.com/docs/prompting-strategies.md)
- Gemini 3 and 4 series models automatically generate internal thinking text to improve reasoning performance, so it is generally not necessary to have the model outline, plan, or detail reasoning steps in the returned response itself. (src-04, https://aistudio.google.com/docs/prompting-strategies.md)

## Sources

- `src-04` (practitioner): https://aistudio.google.com/docs/prompting-strategies.md (https://aistudio.google.com/docs/prompting-strategies.md, retrieved 2026-12-10, sha256 `c954cedb1648`)

## Related

- [[wiki/concepts/_index|Concepts Hub]]
- [[Index]]
- [[Claim Verification Flow]]
- [[CONVENTIONS]]
