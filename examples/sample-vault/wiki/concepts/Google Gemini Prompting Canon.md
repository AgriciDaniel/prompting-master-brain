---
type: "concept"
title: "Google Gemini Prompting Canon"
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
  - "[[Gemini Prompt Design Strategies]]"
  - "[[Gemini Structured Output]]"
  - "[[Gemini Thinking and Reasoning]]"
  - "[[Gemini Long Context Prompting]]"
source_urls:
  - "https://aistudio.google.com/docs/prompting-strategies.md"
  - "https://aistudio.google.com/docs/structured-output.md"
  - "https://aistudio.google.com/docs/thinking.md"
  - "https://aistudio.google.com/docs/long-context.md"
---

# Google Gemini Prompting Canon

Confidence tag: evidence-based.

Distills Google's Gemini prompt design strategies, structured output schemas, thinking and reasoning controls, and long-context placement guidance into verifiable rules.

## How to Apply

- **Keep instructions concise and explicitly request verbosity when needed** (C028, C030): Gemini 3 and 4 default to direct answers and generate internal thinking automatically, so omit scripted step-by-step chain-of-thought boilerplate and specify tone only when you want longer prose.
- **Enforce JSON Schema or use Decisions API for calibrated labels** (C031, C033, C034): Pass JSON Schema (or Pydantic/Zod models) via response_format for structured objects, and use Gemini Decision 1 for zero-output-token calibrated rubric choices.
- **Account for unforced JSON Schema keywords and nullable fields** (C037, C038): Use type arrays containing null for optional properties, and validate length or property constraints in application code since constrained decoding strips unsupported keywords such as minLength, maxLength, minProperties, maxProperties, and uniqueItems.
- **Budget shared context windows and implicit caching on Gemini 4** (C047, C049, C052): Remember Gemini 4 shares its 1M window across input, thinking, and output tokens (unlike separate 1M/64K budgets on 3/2.5), and keep static prefixes >= 4,096 tokens to trigger automatic 95% implicit caching.
- **Configure long decode explicitly beyond 65,536 tokens** (C043, C044): Set max_output_tokens > 65,536 with background=True or client-side continuation whenever reasoning plus output must exceed the 65,536-token default cap.

## Verified Claims

- Providing clear and specific instructions is an effective and efficient way to customize model behavior. (C023, `src-04`, https://aistudio.google.com/docs/prompting-strategies.md)
- Prompt inputs can be a question input, a task input, an entity input, or a partial completion input. (C024, `src-04`, https://aistudio.google.com/docs/prompting-strategies.md)
- While simple JSON response objects can be formatted using prompts, Gemini API's structured output feature is recommended when specifying a more complex JSON Schema. (C025, `src-04`, https://aistudio.google.com/docs/prompting-strategies.md)
- Gemini models can be configured to generate responses that adhere to a provided JSON Schema. (C031, `src-05`, https://aistudio.google.com/docs/structured-output.md)
- Structured outputs are ideal for agentic workflows that generate structured inputs for tools or APIs. (C032, `src-05`, https://aistudio.google.com/docs/structured-output.md)
- In addition to JSON Schema in the REST API, the Google GenAI SDKs support defining schemas with Pydantic in Python and Zod in JavaScript. (C033, `src-05`, https://aistudio.google.com/docs/structured-output.md)
- In the Interactions API, a thought step's required signature field is an encrypted representation of the model's internal reasoning state and is always present, even when the model performs minimal reasoning. (C039, `src-06`, https://aistudio.google.com/docs/thinking.md)
- In the generateContent API, there are no dedicated thought blocks. (C040, `src-06`, https://aistudio.google.com/docs/thinking.md)
- In the Interactions API, signatures are limited exclusively to thought steps or built-in tool steps like google_search_call and google_search_result, and they never appear on user inputs, model outputs, or standard function calls. (C041, `src-06`, https://aistudio.google.com/docs/thinking.md)
- In Gemini 4 models (gemini-4-carbon, gemini-4-argon, gemini-4-neon, and gemini-4-hydrogen), the 1M-token context window is shared across input, thinking, and output tokens, and the model can generate up to 1M output tokens using long decode. (C047, `src-07`, https://aistudio.google.com/docs/long-context.md)
- If input tokens plus max_output_tokens exceed 1,048,576 tokens, the API automatically caps the output limit to the remaining space in the context window (1,048,576 minus input tokens). (C048, `src-07`, https://aistudio.google.com/docs/long-context.md)
- Earlier Gemini 3 and 2.5 models use separate 1M input and 64K output budgets. (C049, `src-07`, https://aistudio.google.com/docs/long-context.md)

## Grounded Excerpts

- "An effective and efficient way to customize model behavior is to provide it with clear and specific instructions." (C023, `src-04`, Gemini Prompt Design Strategies)
- "You can configure Gemini models to generate responses that adhere to a provided JSON Schema." (C031, `src-05`, Gemini Structured Output)
- "An encrypted representation of the model's internal reasoning state. Always present, even when the model performs minimal reasoning." (C039, `src-06`, Gemini Thinking and Reasoning)
- "In Gemini 4 (gemini-4-carbon, gemini-4-argon, gemini-4-neon, and gemini-4-hydrogen), the 1M-token context window is shared across input, thinking, and output tokens, and the model can generate up to 1M output..." (C047, `src-07`, Gemini Long Context Prompting)

## Scope and Caveats

- Gemini structured-output parameters, thinking budgets, and long-context behaviors vary across Gemini API releases; check the retrieval date before relying on model-specific limits.
- Refresh due: 2027-01-09 (tracked in [[Research Refresh Workflow]] and [[Claim Verification Flow]]).

## Sources

- Canon ledger entry: `references/canon/002-google-gemini-prompting-canon.md`
- `src-04` (practitioner): Gemini Prompt Design Strategies (https://aistudio.google.com/docs/prompting-strategies.md, retrieved 2026-12-10, sha256 `c954cedb1648`)
- `src-05` (practitioner): Gemini Structured Output (https://aistudio.google.com/docs/structured-output.md, retrieved 2026-12-10, sha256 `bd61e54eb700`)
- `src-06` (practitioner): Gemini Thinking and Reasoning (https://aistudio.google.com/docs/thinking.md, retrieved 2026-12-10, sha256 `7d4faa82a894`)
- `src-07` (practitioner): Gemini Long Context Prompting (https://aistudio.google.com/docs/long-context.md, retrieved 2026-12-10, sha256 `1ce558f4952a`)

## Related

- [[wiki/concepts/_index|Concepts Hub]]
- [[Index]]
- [[Cross-Model Prompting Matrix]]
- [[Prompt Pattern Playbooks]]
- [[Prompt Migration Checklists]]
- [[Claim Verification Flow]]
- [[CONVENTIONS]]
- [[Gemini Prompt Design Strategies]]
- [[Gemini Structured Output]]
- [[Gemini Thinking and Reasoning]]
- [[Gemini Long Context Prompting]]
