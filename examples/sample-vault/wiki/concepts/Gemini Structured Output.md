---
type: "concept"
title: "Gemini Structured Output"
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
  - "https://aistudio.google.com/docs/structured-output.md"
---

# Gemini Structured Output

Verified claims extracted from https://aistudio.google.com/docs/structured-output.md (src-05).

## Verified Claims

- Gemini models can be configured to generate responses that adhere to a provided JSON Schema. (src-05, https://aistudio.google.com/docs/structured-output.md)
- Structured outputs are ideal for agentic workflows that generate structured inputs for tools or APIs. (src-05, https://aistudio.google.com/docs/structured-output.md)
- In addition to JSON Schema in the REST API, the Google GenAI SDKs support defining schemas with Pydantic in Python and Zod in JavaScript. (src-05, https://aistudio.google.com/docs/structured-output.md)
- For yes/no probabilities, single-select choices, or rubric scores with calibrated confidence and zero output tokens, use the Gemini Decision 1 model with the Decisions API. (src-05, https://aistudio.google.com/docs/structured-output.md)
- In the Python GenAI SDK, structured output is configured with response_format specifying type as text, mime_type as application/json, and schema from Recipe.model_json_schema(). (src-05, https://aistudio.google.com/docs/structured-output.md)
- To generate a JSON object, configure response_format with an object (or an array containing an object) of type text, set its mime_type to application/json, and provide the schema in the schema field. (src-05, https://aistudio.google.com/docs/structured-output.md)
- To allow a property to be null in Gemini structured output schemas, include "null" in the type array. (src-05, https://aistudio.google.com/docs/structured-output.md)
- The keywords minLength, maxLength, minProperties, maxProperties, uniqueItems, contains, minContains, and maxContains (and their snake_case variants) are not enforced by the constrained decoding grammar engine, and the API automatically strips and ignores them during request normalization rather than returning an error. (src-05, https://aistudio.google.com/docs/structured-output.md)

## Sources

- `src-05` (practitioner): https://aistudio.google.com/docs/structured-output.md (https://aistudio.google.com/docs/structured-output.md, retrieved 2026-12-10, sha256 `bd61e54eb700`)

## Related

- [[wiki/concepts/_index|Concepts Hub]]
- [[Index]]
- [[Claim Verification Flow]]
- [[CONVENTIONS]]
