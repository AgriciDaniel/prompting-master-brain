---
type: "source"
title: "Prompting Master Brain Research Pack 2026-12-10"
domain: "Cross-model prompt engineering, system instructions, structured outputs, tool use, and evaluation workflows for Anthropic Claude, Google Gemini, and OpenAI Codex"
status: "active"
created: "2026-12-10"
updated: "2026-12-10"
tags:
  - "domain/prompt-engineering"
  - "type/source"
  - "research-pack"
  - "confidence/evidence-based"
confidence: "evidence-based"
related:
  - "[[wiki/sources/_index|Sources Hub]]"
  - "[[Index]]"
  - "[[Hot]]"
  - "[[Overview]]"
  - "[[Anthropic Claude Prompting Canon]]"
  - "[[Google Gemini Prompting Canon]]"
  - "[[OpenAI and Codex Prompting Canon]]"
source_urls:
  - "https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview.md"
  - "https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices.md"
  - "https://platform.claude.com/docs/en/test-and-evaluate/develop-tests.md"
  - "https://aistudio.google.com/docs/prompting-strategies.md"
  - "https://aistudio.google.com/docs/structured-output.md"
  - "https://aistudio.google.com/docs/thinking.md"
  - "https://aistudio.google.com/docs/long-context.md"
  - "https://developers.openai.com/api/docs/guides/prompt-engineering.md"
  - "https://developers.openai.com/api/docs/guides/reasoning.md"
  - "https://developers.openai.com/api/docs/guides/structured-outputs.md"
  - "https://developers.openai.com/api/docs/guides/evaluation-best-practices.md"
  - "https://learn.chatgpt.com/docs/prompting.md"
  - "https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview"
  - "https://platform.claude.com/docs/en/build-with-claude/extended-thinking"
  - "https://code.claude.com/docs/en/memory.md"
  - "https://code.claude.com/docs/en/best-practices.md"
  - "https://learn.chatgpt.com/docs/agent-configuration/agents-md"
  - "https://agents.md/"
  - "https://platform.claude.com/docs/en/build-with-claude/prompt-caching"
---

# Prompting Master Brain Research Pack (2026-12-10)

Confidence tag: evidence-based.

- Retrieved: 2026-12-10
- Refresh due: 2027-01-09
- Captured sources: 19 unique vendor and specification pages (12 official docs, 5 vendor practitioner guides, 2 supporting specs)
- Verified claims: 119 rows in `references/claim-ledger.md`
- Rights note: Full third-party captures stay private outside this public repository per `PUBLISHING_NOTICE.md`; every source records its dated URL and SHA-256 in `references/source-ledger.json` for independent verification.

## 1. Captured Primary Sources

### src-01: Claude Prompt Engineering Overview (official)

- URL: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview.md | Retrieved: 2026-12-10 | Refresh due: 2027-01-09 | Raw SHA-256: `0dcdf2155778c9ac`
- C001 (2026-12-10): Before starting prompt engineering, Anthropic's guide assumes you have a clear definition of success criteria for your use case, ways to empirically test against those criteria, and a first draft prompt to improve.
  - Quote: "This guide assumes that you have: 1. A clear definition of the success criteria for your use case 2. Some ways to empirically test against those criteria 3. A first draft prompt you want to improve" (Claude Prompt Engineering Overview, https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview.md, 2026-12-10)
- C002 (2026-12-10): Not every success criterion or failing evaluation is best solved by prompt engineering; for example, latency and cost can sometimes be improved more easily by choosing a different model.
  - Quote: "Not every success criterion or failing eval is best solved by prompt engineering. For example, you can sometimes improve latency and cost more easily by choosing a different model." (Claude Prompt Engineering Overview, https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview.md, 2026-12-10)
- C003 (2026-12-10): Anthropic's Prompting best practices documentation covers prompting techniques including clarity, examples, XML structuring, role prompting, thinking, and prompt chaining.
  - Quote: "All prompting techniques (from clarity and examples to XML structuring, role prompting, thinking, and prompt chaining) are covered in Prompting best practices." (Claude Prompt Engineering Overview, https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview.md, 2026-12-10)
- C004 (2026-12-10): The GitHub interactive prompting tutorial was written for Claude 3 models, so users should follow Prompting best practices where the two differ.
  - Quote: "It was written for Claude 3 models, so follow Prompting best practices where the two differ." (Claude Prompt Engineering Overview, https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview.md, 2026-12-10)
- C005 (2026-12-10): Users who do not have a first draft prompt can generate one using the metaprompt recipe from the Claude Cookbook.
  - Quote: "Don't have a first draft prompt? Generate one with the metaprompt recipe from the Claude Cookbook." (Claude Prompt Engineering Overview, https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview.md, 2026-12-10)
- C006 (2026-12-10): The prompt engineering guide focuses on success criteria that are controllable through prompt engineering.
  - Quote: "This guide focuses on success criteria that are controllable through prompt engineering." (Claude Prompt Engineering Overview, https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview.md, 2026-12-10)

### src-02: Claude Prompting Best Practices (official)

- URL: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices.md | Retrieved: 2026-12-10 | Refresh due: 2027-01-09 | Raw SHA-256: `ac9ff0ed1a3c35ce`
- C007 (2026-12-10): General prompting techniques apply to current Claude models unless a technique explicitly names a specific model.
  - Quote: "The techniques in this section and the sections that follow apply to current Claude models, except where a technique names a model." (Claude Prompting Best Practices, https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices.md, 2026-12-10)
- C008 (2026-12-10): Techniques that name a specific model should be treated as measured on that model and tested against your own evaluations before applying them to another model.
  - Quote: "Treat a technique that names a model as measured on that model. Before you apply it to another model, test it against your own evaluations." (Claude Prompting Best Practices, https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices.md, 2026-12-10)
- C009 (2026-12-10): When you want Claude to do more than a task strictly requires, you should explicitly request it instead of relying on the model to infer it from vague prompts.
  - Quote: "If you want Claude to do more than the task strictly requires, explicitly request it rather than relying on the model to infer this from vague prompts." (Claude Prompting Best Practices, https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices.md, 2026-12-10)
- C010 (2026-12-10): When the order or completeness of steps matters, provide instructions as sequential steps using numbered lists or bullet points.
  - Quote: "Provide instructions as sequential steps using numbered lists or bullet points when the order or completeness of steps matters." (Claude Prompting Best Practices, https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices.md, 2026-12-10)
- C011 (2026-12-10): Explaining the context or motivation behind instructions gives Claude more information about your goals and helps it deliver more targeted responses.
  - Quote: "Providing context or motivation behind your instructions, such as explaining to Claude why such behavior is important, can give Claude more information about your goals and help it deliver more targeted..." (Claude Prompting Best Practices, https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices.md, 2026-12-10)
- C012 (2026-12-10): For very long conversations, reminders that were previously placed in prefilled assistant messages should be injected into the user turn.
  - Quote: "For very long conversations, inject what were previously prefilled-assistant reminders into the user turn." (Claude Prompting Best Practices, https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices.md, 2026-12-10)
- C013 (2026-12-10): Claude Opus 4.5 and Claude Opus 4.6 are more responsive to the system prompt than previous models, so prompts designed to reduce undertriggering on tools or skills may now cause overtriggering.
  - Quote: "Claude Opus 4.5 and Claude Opus 4.6 are also more responsive to the system prompt than previous models. If your prompts were designed to reduce undertriggering on tools or skills, these models might now..." (Claude Prompting Best Practices, https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices.md, 2026-12-10)
- C014 (2026-12-10): On Claude Fable 5.1 in long agent loops, you should send the parallel-calls instruction as a turn-scoped system message after each round of tool results.
  - Quote: "On Claude Fable 5.1 in long agent loops, send the parallel-calls instruction as a turn-scoped system message after each round of tool results." (Claude Prompting Best Practices, https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices.md, 2026-12-10)

### src-03: Claude Evaluation and Testing Guide (official)

- URL: https://platform.claude.com/docs/en/test-and-evaluate/develop-tests.md | Retrieved: 2026-12-10 | Refresh due: 2027-01-09 | Raw SHA-256: `2d12346e7cdccb04`
- C015 (2026-12-10): Building a successful LLM-based application starts with clearly defining success criteria and designing evaluations to measure performance against them.
  - Quote: "Building a successful LLM-based application starts with clearly defining your success criteria and then designing evaluations to measure performance against them." (Claude Evaluation and Testing Guide, https://platform.claude.com/docs/en/test-and-evaluate/develop-tests.md, 2026-12-10)
- C016 (2026-12-10): Success metrics should not be unrealistic for current frontier model capabilities.
  - Quote: "Your success metrics should not be unrealistic to current frontier model capabilities." (Claude Evaluation and Testing Guide, https://platform.claude.com/docs/en/test-and-evaluate/develop-tests.md, 2026-12-10)
- C017 (2026-12-10): Most use cases need multidimensional evaluation along several success criteria.
  - Quote: "Most use cases need multidimensional evaluation along several success criteria." (Claude Evaluation and Testing Guide, https://platform.claude.com/docs/en/test-and-evaluate/develop-tests.md, 2026-12-10)
- C018 (2026-12-10): Evaluation questions should be structured to allow automated grading such as multiple-choice, string match, code-graded, or LLM-graded methods.
  - Quote: "Structure questions to allow for automated grading (for example, multiple-choice, string match, code-graded, LLM-graded)." (Claude Evaluation and Testing Guide, https://platform.claude.com/docs/en/test-and-evaluate/develop-tests.md, 2026-12-10)
- C019 (2026-12-10): More evaluation questions with slightly lower signal automated grading are better than fewer questions with high-quality human hand-graded evals.
  - Quote: "More questions with slightly lower signal automated grading is better than fewer questions with high-quality human hand-graded evals." (Claude Evaluation and Testing Guide, https://platform.claude.com/docs/en/test-and-evaluate/develop-tests.md, 2026-12-10)
- C020 (2026-12-10): It is generally best practice to evaluate outputs with a different model from the one used to generate the evaluated output.
  - Quote: "Generally best practice to evaluate with a different model from the one used to generate the evaluated output" (Claude Evaluation and Testing Guide, https://platform.claude.com/docs/en/test-and-evaluate/develop-tests.md, 2026-12-10)
- C021 (2026-12-10): Binary classification determines whether an input belongs to one of two classes.
  - Quote: "Binary classification determines if an input belongs to one of two classes." (Claude Evaluation and Testing Guide, https://platform.claude.com/docs/en/test-and-evaluate/develop-tests.md, 2026-12-10)
- C022 (2026-12-10): LLM-based binary classification can account for context and identify subtle or implicit forms of PHI that rule-based systems might miss.
  - Quote: "This method can account for context and identify subtle or implicit forms of PHI that rule-based systems might miss." (Claude Evaluation and Testing Guide, https://platform.claude.com/docs/en/test-and-evaluate/develop-tests.md, 2026-12-10)

### src-04: Gemini Prompt Design Strategies (practitioner)

- URL: https://aistudio.google.com/docs/prompting-strategies.md | Retrieved: 2026-12-10 | Refresh due: 2027-01-09 | Raw SHA-256: `c954cedb1648f9a5`
- C023 (2026-12-10): Providing clear and specific instructions is an effective and efficient way to customize model behavior.
  - Quote: "An effective and efficient way to customize model behavior is to provide it with clear and specific instructions." (Gemini Prompt Design Strategies, https://aistudio.google.com/docs/prompting-strategies.md, 2026-12-10)
- C024 (2026-12-10): Prompt inputs can be a question input, a task input, an entity input, or a partial completion input.
  - Quote: "Inputs can be a question that the model answers (question input), a task the model performs (task input), an entity the model operates on (entity input), or partial input that the model completes or continues..." (Gemini Prompt Design Strategies, https://aistudio.google.com/docs/prompting-strategies.md, 2026-12-10)
- C025 (2026-12-10): While simple JSON response objects can be formatted using prompts, Gemini API's structured output feature is recommended when specifying a more complex JSON Schema.
  - Quote: "While you can specify the format of simple JSON response objects using prompts, we recommend using Gemini API's structured output feature when specifying a more complex JSON Schema for the response." (Gemini Prompt Design Strategies, https://aistudio.google.com/docs/prompting-strategies.md, 2026-12-10)
- C026 (2026-12-10): Prompts can specify constraints on reading the prompt or generating a response by telling the model what to do and not to do.
  - Quote: "Specify any constraints on reading the prompt or generating a response. You can tell the model what to do and not to do." (Gemini Prompt Design Strategies, https://aistudio.google.com/docs/prompting-strategies.md, 2026-12-10)
- C027 (2026-12-10): Instructions can specify the response format, such as a table, bulleted list, elevator pitch, keywords, sentence, or paragraph.
  - Quote: "You can give instructions that specify the format of the response. For example, you can ask for the response to be formatted as a table, bulleted list, elevator pitch, keywords, sentence, or paragraph." (Gemini Prompt Design Strategies, https://aistudio.google.com/docs/prompting-strategies.md, 2026-12-10)
- C028 (2026-12-10): By default, Gemini 3 models provide direct and efficient answers, so a more conversational or detailed response must be explicitly requested in the instructions.
  - Quote: "By default, Gemini 3 models provide direct and efficient answers. If you need a more conversational or detailed response, you must explicitly request it in your instructions." (Gemini Prompt Design Strategies, https://aistudio.google.com/docs/prompting-strategies.md, 2026-12-10)
- C029 (2026-12-10): When supplying large amounts of context such as documents or code, supply all the context first and place specific instructions or questions at the very end of the prompt.
  - Quote: "When providing large amounts of context (e.g., documents, code), supply all the context first. Place your specific instructions or questions at the very *end* of the prompt." (Gemini Prompt Design Strategies, https://aistudio.google.com/docs/prompting-strategies.md, 2026-12-10)
- C030 (2026-12-10): Gemini 3 and 4 series models automatically generate internal thinking text to improve reasoning performance, so it is generally not necessary to have the model outline, plan, or detail reasoning steps in the returned response itself.
  - Quote: "Gemini 3 and 4 series models automatically generate internal "thinking" text to improve reasoning performance." (Gemini Prompt Design Strategies, https://aistudio.google.com/docs/prompting-strategies.md, 2026-12-10)

### src-05: Gemini Structured Output (practitioner)

- URL: https://aistudio.google.com/docs/structured-output.md | Retrieved: 2026-12-10 | Refresh due: 2027-01-09 | Raw SHA-256: `bd61e54eb7000fa3`
- C031 (2026-12-10): Gemini models can be configured to generate responses that adhere to a provided JSON Schema.
  - Quote: "You can configure Gemini models to generate responses that adhere to a provided JSON Schema." (Gemini Structured Output, https://aistudio.google.com/docs/structured-output.md, 2026-12-10)
- C032 (2026-12-10): Structured outputs are ideal for agentic workflows that generate structured inputs for tools or APIs.
  - Quote: "Agentic workflows: Generate structured inputs for tools or APIs." (Gemini Structured Output, https://aistudio.google.com/docs/structured-output.md, 2026-12-10)
- C033 (2026-12-10): In addition to JSON Schema in the REST API, the Google GenAI SDKs support defining schemas with Pydantic in Python and Zod in JavaScript.
  - Quote: "In addition to supporting JSON Schema in the REST API, the Google GenAI SDKs allow defining schemas using Pydantic (Python) and Zod (JavaScript)." (Gemini Structured Output, https://aistudio.google.com/docs/structured-output.md, 2026-12-10)
- C034 (2026-12-10): For yes/no probabilities, single-select choices, or rubric scores with calibrated confidence and zero output tokens, use the Gemini Decision 1 model with the Decisions API.
  - Quote: "If you need yes/no probabilities, single-select choices, or rubric scores with calibrated confidence and zero output tokens, use the Gemini Decision 1 model with the Decisions API." (Gemini Structured Output, https://aistudio.google.com/docs/structured-output.md, 2026-12-10)
- C035 (2026-12-10): In the Python GenAI SDK, structured output is configured with response_format specifying type as text, mime_type as application/json, and schema from Recipe.model_json_schema().
  - Quote: "response_format={ "type": "text", "mime_type": "application/json", "schema": Recipe.model_json_schema() }" (Gemini Structured Output, https://aistudio.google.com/docs/structured-output.md, 2026-12-10)
- C036 (2026-12-10): To generate a JSON object, configure response_format with an object (or an array containing an object) of type text, set its mime_type to application/json, and provide the schema in the schema field.
  - Quote: "To generate a JSON object, configure response_format with an object (or an array containing an object) of type text and set its mime_type to application/json. The schema should be provided in the schema field." (Gemini Structured Output, https://aistudio.google.com/docs/structured-output.md, 2026-12-10)
- C037 (2026-12-10): To allow a property to be null in Gemini structured output schemas, include "null" in the type array.
  - Quote: "To allow a property to be null, include "null" in the type array" (Gemini Structured Output, https://aistudio.google.com/docs/structured-output.md, 2026-12-10)
- C038 (2026-12-10): The keywords minLength, maxLength, minProperties, maxProperties, uniqueItems, contains, minContains, and maxContains (and their snake_case variants) are not enforced by the constrained decoding grammar engine, and the API automatically strips and ignores them during request normalization rather than returning an error.
  - Quote: "minLength, maxLength, minProperties, maxProperties, uniqueItems, contains, minContains, and maxContains (and their snake_case variants) are not enforced by the constrained decoding grammar engine." (Gemini Structured Output, https://aistudio.google.com/docs/structured-output.md, 2026-12-10)

### src-06: Gemini Thinking and Reasoning (practitioner)

- URL: https://aistudio.google.com/docs/thinking.md | Retrieved: 2026-12-10 | Refresh due: 2027-01-09 | Raw SHA-256: `7d4faa82a89444dd`
- C039 (2026-12-10): In the Interactions API, a thought step's required signature field is an encrypted representation of the model's internal reasoning state and is always present, even when the model performs minimal reasoning.
  - Quote: "An encrypted representation of the model's internal reasoning state. Always present, even when the model performs minimal reasoning." (Gemini Thinking and Reasoning, https://aistudio.google.com/docs/thinking.md, 2026-12-10)
- C040 (2026-12-10): In the generateContent API, there are no dedicated thought blocks.
  - Quote: "In the generateContent API, there are no dedicated thought blocks." (Gemini Thinking and Reasoning, https://aistudio.google.com/docs/thinking.md, 2026-12-10)
- C041 (2026-12-10): In the Interactions API, signatures are limited exclusively to thought steps or built-in tool steps like google_search_call and google_search_result, and they never appear on user inputs, model outputs, or standard function calls.
  - Quote: "Because of this signatures are limited exclusively to two known locations, thought steps, or built-in tool steps (like google_search_call/ google_search_result)." (Gemini Thinking and Reasoning, https://aistudio.google.com/docs/thinking.md, 2026-12-10)
- C042 (2026-12-10): By default in the Interactions API, only the final output is returned, and thought summaries can be enabled with thinking_summaries.
  - Quote: "By default, only the final output is returned. You can enable thought summaries with thinking_summaries:" (Gemini Thinking and Reasoning, https://aistudio.google.com/docs/thinking.md, 2026-12-10)
- C043 (2026-12-10): When background=False, the default max_output_tokens cap is 65,536 tokens, with a single foreground hop generating up to 65,536 tokens for streaming calls and non-streaming calls on gemini-4-neon and gemini-4-hydrogen, or up to 32,768 tokens for non-streaming calls on gemini-4-carbon and gemini-4-argon.
  - Quote: "When background=False, the default max_output_tokens cap is 65,536 tokens. A single foreground hop generates up to 65,536 tokens for streaming calls and non-streaming calls on gemini-4-neon and..." (Gemini Thinking and Reasoning, https://aistudio.google.com/docs/thinking.md, 2026-12-10)
- C044 (2026-12-10): To allow Gemini 4 to reason and generate beyond 65,536 tokens up to 1,048,576 tokens, configure max_output_tokens greater than 65,536 with background=True or client-side continuation.
  - Quote: "To allow Gemini 4 to reason and generate beyond 65,536 tokens (up to 1,048,576 tokens), configure max_output_tokens greater than 65,536 with background=True or client-side continuation." (Gemini Thinking and Reasoning, https://aistudio.google.com/docs/thinking.md, 2026-12-10)
- C045 (2026-12-10): In stateless mode, you should not remove or modify thought blocks from the conversation history because they contain the signatures required for the model to continue its reasoning.
  - Quote: "You should NOT remove or modify thought blocks from the history, as they contain the signatures required for the model to continue its reasoning." (Gemini Thinking and Reasoning, https://aistudio.google.com/docs/thinking.md, 2026-12-10)
- C046 (2026-12-10): When thinking is turned on, response pricing is the sum of output tokens and thinking tokens, and the total generated thinking tokens are reported in the total_thought_tokens field.
  - Quote: "When thinking is turned on, response pricing is the sum of output tokens and thinking tokens. You can get the total number of generated thinking tokens from the total_thought_tokens field." (Gemini Thinking and Reasoning, https://aistudio.google.com/docs/thinking.md, 2026-12-10)

### src-07: Gemini Long Context Prompting (practitioner)

- URL: https://aistudio.google.com/docs/long-context.md | Retrieved: 2026-12-10 | Refresh due: 2027-01-09 | Raw SHA-256: `1ce558f4952ab696`
- C047 (2026-12-10): In Gemini 4 models (gemini-4-carbon, gemini-4-argon, gemini-4-neon, and gemini-4-hydrogen), the 1M-token context window is shared across input, thinking, and output tokens, and the model can generate up to 1M output tokens using long decode.
  - Quote: "In Gemini 4 (gemini-4-carbon, gemini-4-argon, gemini-4-neon, and gemini-4-hydrogen), the 1M-token context window is shared across input, thinking, and output tokens, and the model can generate up to 1M output..." (Gemini Long Context Prompting, https://aistudio.google.com/docs/long-context.md, 2026-12-10)
- C048 (2026-12-10): If input tokens plus max_output_tokens exceed 1,048,576 tokens, the API automatically caps the output limit to the remaining space in the context window (1,048,576 minus input tokens).
  - Quote: "If your input tokens plus max_output_tokens exceed 1,048,576 tokens, the API automatically caps the output limit to the remaining space in the context window (1,048,576 minus your input tokens)." (Gemini Long Context Prompting, https://aistudio.google.com/docs/long-context.md, 2026-12-10)
- C049 (2026-12-10): Earlier Gemini 3 and 2.5 models use separate 1M input and 64K output budgets.
  - Quote: "Earlier Gemini 3 and 2.5 models use separate 1M input and 64K output budgets." (Gemini Long Context Prompting, https://aistudio.google.com/docs/long-context.md, 2026-12-10)
- C050 (2026-12-10): The many-shot in-context learning approach has been shown to perform similarly to models fine-tuned for a specific task.
  - Quote: "This many-shot approach has also been shown to perform similarly to models which were fine-tuned for a specific task." (Gemini Long Context Prompting, https://aistudio.google.com/docs/long-context.md, 2026-12-10)
- C051 (2026-12-10): Context caching makes high input token many-shot workloads more economically feasible and can provide lower latency in some cases.
  - Quote: "As you might explore later in the long context optimization section, context caching makes this type of high input token workload much more economically feasible and even lower latency in some cases." (Gemini Long Context Prompting, https://aistudio.google.com/docs/long-context.md, 2026-12-10)
- C052 (2026-12-10): On Gemini 4 models, implicit caching activates once a shared prompt prefix reaches 4,096 tokens, giving matching prefixes a 95% input token discount with no storage fees and no cache lifecycle code.
  - Quote: "On Gemini 4 models, implicit caching activates once a shared prompt prefix reaches 4,096 tokens. Matching prefixes receive a 95% input token discount with no storage fees and no cache lifecycle code." (Gemini Long Context Prompting, https://aistudio.google.com/docs/long-context.md, 2026-12-10)
- C053 (2026-12-10): To optimize context caching with reusable files, upload them once with the Files API, place them before the variable query text, and keep their order fixed across turns.
  - Quote: "Upload reusable files once with the Files API, place them before your variable query text, and keep their order fixed across turns." (Gemini Long Context Prompting, https://aistudio.google.com/docs/long-context.md, 2026-12-10)
- C054 (2026-12-10): Gemini 3 and Gemini 2.5 models also support explicit caching on generateContent when a custom TTL with prorated storage billing is needed.
  - Quote: "Gemini 3 and Gemini 2.5 models also support explicit caching on generateContent if you need a custom TTL with prorated storage billing." (Gemini Long Context Prompting, https://aistudio.google.com/docs/long-context.md, 2026-12-10)

### src-08: OpenAI Prompt Engineering Guide (official)

- URL: https://developers.openai.com/api/docs/guides/prompt-engineering.md | Retrieved: 2026-12-10 | Refresh due: 2027-01-09 | Raw SHA-256: `47208a1a8a02afe5`
- C055 (2026-12-10): It is not safe to assume that the model's text output is present at output[0].content[0].text.
  - Quote: "It is not safe to assume that the model's text output is present at output[0].content[0].text." (OpenAI Prompt Engineering Guide, https://developers.openai.com/api/docs/guides/prompt-engineering.md, 2026-12-10)
- C056 (2026-12-10): GPT models are fast, cost-efficient, and highly intelligent, but they benefit from more explicit instructions on how to accomplish tasks.
  - Quote: "GPT models are fast, cost-efficient, and highly intelligent, but benefit from more explicit instructions around how to accomplish tasks." (OpenAI Prompt Engineering Guide, https://developers.openai.com/api/docs/guides/prompt-engineering.md, 2026-12-10)
- C057 (2026-12-10): OpenAI recommends pinning production applications to specific model snapshots, such as gpt-4.1-2025-04-14, to ensure consistent behavior.
  - Quote: "Pinning your production applications to specific model snapshots (like gpt-4.1-2025-04-14 for example) to ensure consistent behavior" (OpenAI Prompt Engineering Guide, https://developers.openai.com/api/docs/guides/prompt-engineering.md, 2026-12-10)
- C058 (2026-12-10): OpenAI recommends building tests and evaluation suites that measure prompt behavior to monitor performance while iterating or when changing and upgrading model versions.
  - Quote: "Building tests and evaluation suites that measure prompt behavior so you can monitor performance as you iterate, or when you change and upgrade model versions" (OpenAI Prompt Engineering Guide, https://developers.openai.com/api/docs/guides/prompt-engineering.md, 2026-12-10)
- C059 (2026-12-10): The instructions parameter gives the model high-level behavioral guidance including tone, goals, and examples of correct responses, and these instructions take priority over user messages in input.
  - Quote: "The instructions parameter gives the model high-level instructions on how it should behave while generating a response, including tone, goals, and examples of correct responses." (OpenAI Prompt Engineering Guide, https://developers.openai.com/api/docs/guides/prompt-engineering.md, 2026-12-10)
- C060 (2026-12-10): Put reusable instructions in the first developer message in the Responses input array or the Chat Completions messages array.
  - Quote: "Put reusable instructions in the first developer message in the Responses input array or the Chat Completions messages array." (OpenAI Prompt Engineering Guide, https://developers.openai.com/api/docs/guides/prompt-engineering.md, 2026-12-10)
- C061 (2026-12-10): Few-shot learning lets you steer a large language model toward a new task by including a handful of input/output examples in the prompt rather than fine-tuning the model.
  - Quote: "Few-shot learning lets you steer a large language model toward a new task by including a handful of input/output examples in the prompt, rather than fine-tuning the model." (OpenAI Prompt Engineering Guide, https://developers.openai.com/api/docs/guides/prompt-engineering.md, 2026-12-10)
- C062 (2026-12-10): Models have different context window sizes from the low 100k range up to one million tokens for newer GPT-4.1 models.
  - Quote: "Models have different context window sizes from the low 100k range up to one million tokens for newer GPT-4.1 models." (OpenAI Prompt Engineering Guide, https://developers.openai.com/api/docs/guides/prompt-engineering.md, 2026-12-10)

### src-09: OpenAI Reasoning Models Guide (official)

- URL: https://developers.openai.com/api/docs/guides/reasoning.md | Retrieved: 2026-12-10 | Refresh due: 2027-01-09 | Raw SHA-256: `2b8039fe4e89b51f`
- C063 (2026-12-10): Reasoning models work well for complex problem solving, coding, scientific reasoning, and multi-step agentic workflows, and they are the best models for Codex CLI.
  - Quote: "Reasoning models work especially well for complex problem solving, coding, scientific reasoning, and multi-step agentic workflows. They're also the best models for Codex CLI, our lightweight coding agent." (OpenAI Reasoning Models Guide, https://developers.openai.com/api/docs/guides/reasoning.md, 2026-12-10)
- C064 (2026-12-10): Supported reasoning.effort values are model-dependent and can include none, minimal, low, medium, high, xhigh, and max, with lower effort favoring speed and lower token usage and higher effort providing higher quality responses.
  - Quote: "Supported values are model-dependent and can include none, minimal, low, medium, high, xhigh, and max. Lower effort favors speed and lower token usage, while at higher effort the model thinks more completely..." (OpenAI Reasoning Models Guide, https://developers.openai.com/api/docs/guides/reasoning.md, 2026-12-10)
- C065 (2026-12-10): GPT-6.2 Astra and GPT-6.2 Sol reject requests that set reasoning.effort in Responses or reasoning_effort in Chat Completions to none.
  - Quote: "GPT-6.2 Astra and GPT-6.2 Sol reject requests that set reasoning.effort (Responses) or reasoning_effort (Chat Completions) to none." (OpenAI Reasoning Models Guide, https://developers.openai.com/api/docs/guides/reasoning.md, 2026-12-10)
- C066 (2026-12-10): Function calling should use the Responses API because Chat Completions does not support function calling with GPT-6 Astra or GPT-6.1 Sol.
  - Quote: "Use the Responses API for function calling. Chat Completions does not support function calling with GPT-6 Astra or GPT-6.1 Sol." (OpenAI Reasoning Models Guide, https://developers.openai.com/api/docs/guides/reasoning.md, 2026-12-10)
- C067 (2026-12-10): Reasoning effort defaults are model-dependent rather than universal, and gpt-5.5 defaults to medium reasoning effort.
  - Quote: "Defaults are also model-dependent rather than universal. gpt-5.5 defaults to medium reasoning effort." (OpenAI Reasoning Models Guide, https://developers.openai.com/api/docs/guides/reasoning.md, 2026-12-10)
- C068 (2026-12-10): To get faster time to first visible token in latency-sensitive applications, ask the model to generate a short preamble before continuing with deeper reasoning.
  - Quote: "For faster time to first visible token in latency-sensitive applications, ask the model to generate a short preamble before continuing with deeper reasoning." (OpenAI Reasoning Models Guide, https://developers.openai.com/api/docs/guides/reasoning.md, 2026-12-10)
- C069 (2026-12-10): Reasoning mode and reasoning effort are independent, with mode selecting standard or pro execution and reasoning.effort controlling how much reasoning the model applies within that mode.
  - Quote: "Reasoning mode and reasoning effort are independent. Mode selects standard or pro execution, while reasoning.effort controls how much reasoning the model applies within that mode." (OpenAI Reasoning Models Guide, https://developers.openai.com/api/docs/guides/reasoning.md, 2026-12-10)
- C070 (2026-12-10): Models released before GPT-5.6 default to carrying over input and output tokens without rendering earlier reasoning in multi-step conversations, whereas GPT-5.6 models default to rendering available earlier reasoning, and reasoning.context selects either behavior on supported models.
  - Quote: "For models released before GPT-5.6, the default behavior in a multi-step conversation is to carry over input and output tokens from each step without rendering reasoning from earlier turns into the next..." (OpenAI Reasoning Models Guide, https://developers.openai.com/api/docs/guides/reasoning.md, 2026-12-10)

### src-10: OpenAI Structured Outputs Guide (official)

- URL: https://developers.openai.com/api/docs/guides/structured-outputs.md | Retrieved: 2026-12-10 | Refresh due: 2027-01-09 | Raw SHA-256: `c602eab36b0bb5aa`
- C071 (2026-12-10): Structured Outputs constrains completed, non-refusal model output to a supplied JSON Schema.
  - Quote: "Structured Outputs constrains completed, non-refusal model output to your supplied JSON Schema." (OpenAI Structured Outputs Guide, https://developers.openai.com/api/docs/guides/structured-outputs.md, 2026-12-10)
- C072 (2026-12-10): Applications using Structured Outputs must still handle refusals, incomplete responses, and API errors, and validate business rules that the schema does not express.
  - Quote: "Your application still needs to handle refusals, incomplete responses, and API errors, and validate any business rules that the schema does not express." (OpenAI Structured Outputs Guide, https://developers.openai.com/api/docs/guides/structured-outputs.md, 2026-12-10)
- C073 (2026-12-10): With Structured Outputs, safety-based model refusals are programmatically detectable.
  - Quote: "Safety-based model refusals are now programmatically detectable" (OpenAI Structured Outputs Guide, https://developers.openai.com/api/docs/guides/structured-outputs.md, 2026-12-10)
- C074 (2026-12-10): Alongside JSON Schema in the REST API, the OpenAI Python and JavaScript libraries let developers define object schemas with pydantic.BaseModel and z.object respectively.
  - Quote: "In addition to supporting JSON Schema in the REST API, the OpenAI libraries for Python and JavaScript also let you define object schemas using pydantic.BaseModel and z.object respectively." (OpenAI Structured Outputs Guide, https://developers.openai.com/api/docs/guides/structured-outputs.md, 2026-12-10)
- C075 (2026-12-10): While both Structured Outputs and JSON mode ensure valid JSON is produced, only Structured Outputs ensure schema adherence.
  - Quote: "While both ensure valid JSON is produced, only Structured Outputs ensure schema adherence." (OpenAI Structured Outputs Guide, https://developers.openai.com/api/docs/guides/structured-outputs.md, 2026-12-10)
- C076 (2026-12-10): Both Structured Outputs and JSON mode are supported in the Responses API, Chat Completions API, Assistants API, Fine-tuning API, and Batch API.
  - Quote: "Both Structured Outputs and JSON mode are supported in the Responses API, Chat Completions API, Assistants API, Fine-tuning API and Batch API." (OpenAI Structured Outputs Guide, https://developers.openai.com/api/docs/guides/structured-outputs.md, 2026-12-10)
- C077 (2026-12-10): Structured Outputs with response_format using type json_schema is only supported with the gpt-4o-mini, gpt-4o-mini-2024-07-18, and gpt-4o-2024-08-06 model snapshots and later.
  - Quote: "However, Structured Outputs with response_format: {type: "json_schema", ...} is only supported with the gpt-4o-mini, gpt-4o-mini-2024-07-18, and gpt-4o-2024-08-06 model snapshots and later." (OpenAI Structured Outputs Guide, https://developers.openai.com/api/docs/guides/structured-outputs.md, 2026-12-10)
- C078 (2026-12-10): Structured Outputs via response_format are more suitable when indicating a structured schema for when the model responds to the user, rather than when the model calls a tool.
  - Quote: "Conversely, Structured Outputs via response_format are more suitable when you want to indicate a structured schema for use when the model responds to the user, rather than when the model calls a tool." (OpenAI Structured Outputs Guide, https://developers.openai.com/api/docs/guides/structured-outputs.md, 2026-12-10)

### src-11: OpenAI Evaluation Best Practices (official)

- URL: https://developers.openai.com/api/docs/guides/evaluation-best-practices.md | Retrieved: 2026-12-10 | Refresh due: 2027-01-09 | Raw SHA-256: `443b889340266111`
- C079 (2026-12-10): Evals are structured tests for measuring a model's performance that help ensure accuracy, performance, and reliability despite the nondeterministic nature of AI systems.
  - Quote: "Evals are structured tests for measuring a model's performance. They help ensure accuracy, performance, and reliability, despite the nondeterministic nature of AI systems." (OpenAI Evaluation Best Practices, https://developers.openai.com/api/docs/guides/evaluation-best-practices.md, 2026-12-10)
- C080 (2026-12-10): Numerical eval scores are often between 0 and 1, and automated metrics should be combined with human judgment to ensure the right questions are answered.
  - Quote: "You'll often see numerical eval scores between 0 and 1. There's more to evals than just scores. Combine metrics with human judgment to ensure you're answering the right questions." (OpenAI Evaluation Best Practices, https://developers.openai.com/api/docs/guides/evaluation-best-practices.md, 2026-12-10)
- C081 (2026-12-10): Using "it seems like it's working" as an evaluation strategy or waiting until shipping before implementing evals is an anti-pattern called vibe-based evals.
  - Quote: "Vibe-based evals: Using "it seems like it's working" as an evaluation strategy, or waiting until you ship before implementing any evals." (OpenAI Evaluation Best Practices, https://developers.openai.com/api/docs/guides/evaluation-best-practices.md, 2026-12-10)
- C082 (2026-12-10): Continuous evaluation (CE) runs evals on every change, monitors an application to identify new cases of nondeterminism, and grows the eval set over time.
  - Quote: "Set up continuous evaluation (CE) to run evals on every change, monitor your app to identify new cases of nondeterminism, and grow the eval set over time." (OpenAI Evaluation Best Practices, https://developers.openai.com/api/docs/guides/evaluation-best-practices.md, 2026-12-10)
- C083 (2026-12-10): Because LLMs are better at discriminating between options, evaluations should focus on pairwise comparisons, classification, or scoring against specific criteria instead of open-ended generation.
  - Quote: "LLMs are better at discriminating between options. Therefore, evaluations should focus on tasks like pairwise comparisons, classification, or scoring against specific criteria instead of open-ended generation." (OpenAI Evaluation Best Practices, https://developers.openai.com/api/docs/guides/evaluation-best-practices.md, 2026-12-10)
- C084 (2026-12-10): Workflows do not introduce new elements of nondeterminism, but they involve multiple underlying model interactions that can be evaluated in isolation.
  - Quote: "Workflows don't introduce any new elements of nondeterminism, but they involve multiple underlying model interactions, which you can evaluate in isolation." (OpenAI Evaluation Best Practices, https://developers.openai.com/api/docs/guides/evaluation-best-practices.md, 2026-12-10)
- C085 (2026-12-10): An agent combines instructions and a set of tools to dynamically select which tool to use, introducing a new opportunity for nondeterminism.
  - Quote: "An agent has instructions and a set of tools and dynamically selects which tool to use. This introduces a new opportunity for nondeterminism." (OpenAI Evaluation Best Practices, https://developers.openai.com/api/docs/guides/evaluation-best-practices.md, 2026-12-10)
- C086 (2026-12-10): Tool selection evaluations test whether an agent can select the correct tool to use.
  - Quote: "Evaluations that test whether the agent is able to select the correct tool to use." (OpenAI Evaluation Best Practices, https://developers.openai.com/api/docs/guides/evaluation-best-practices.md, 2026-12-10)

### src-12: ChatGPT and Codex Prompting Guide (practitioner)

- URL: https://learn.chatgpt.com/docs/prompting.md | Retrieved: 2026-12-10 | Refresh due: 2027-01-09 | Raw SHA-256: `aa8ad7c7b3c5ca9f`
- C087 (2026-12-10): Plugins provide ChatGPT and Codex with reusable instructions and connections to tools including Google Drive, Gmail, Slack, and GitHub.
  - Quote: "Plugins give ChatGPT and Codex reusable instructions and connections to tools such as Google Drive, Gmail, Slack, and GitHub." (ChatGPT and Codex Prompting Guide, https://learn.chatgpt.com/docs/prompting.md, 2026-12-10)
- C088 (2026-12-10): Preferences that apply across chats should be placed in Settings > Personalization as custom instructions, while details relevant only to the current chat should stay in the prompt.
  - Quote: "Put preferences that should apply across chats in Settings > Personalization as custom instructions. Keep details that matter only to the current chat in the prompt." (ChatGPT and Codex Prompting Guide, https://learn.chatgpt.com/docs/prompting.md, 2026-12-10)
- C089 (2026-12-10): In Codex CLI, pressing Enter while Codex is working steers the current turn, whereas pressing Tab queues the message for the next turn.
  - Quote: "In Codex CLI, press Enter while Codex is working to steer the current turn, or press Tab to queue the message for the next turn." (ChatGPT and Codex Prompting Guide, https://learn.chatgpt.com/docs/prompting.md, 2026-12-10)
- C090 (2026-12-10): A useful Codex prompt specifies the desired behavior, points to the relevant code or reproduction steps, preserves important constraints, and states how to verify the change.
  - Quote: "A useful Codex prompt names the behavior you want, points to the relevant code or reproduction steps, preserves important constraints, and says how to verify the change." (ChatGPT and Codex Prompting Guide, https://learn.chatgpt.com/docs/prompting.md, 2026-12-10)
- C091 (2026-12-10): For a multi-step task, entering /plan in the app composer instructs Codex to investigate and propose an approach before making edits.
  - Quote: "For a multi-step task, enter /plan in the app composer when you want Codex to investigate and propose an approach before editing." (ChatGPT and Codex Prompting Guide, https://learn.chatgpt.com/docs/prompting.md, 2026-12-10)
- C092 (2026-12-10): The Codex IDE extension automatically includes open files as context, whereas in the CLI users should mention paths explicitly or attach files using /mention and @ path autocomplete.
  - Quote: "The IDE extension automatically includes your open files as context. In the CLI, mention paths explicitly, or attach files with /mention and @ path autocomplete." (ChatGPT and Codex Prompting Guide, https://learn.chatgpt.com/docs/prompting.md, 2026-12-10)
- C093 (2026-12-10): Codex executes local commands inside a sandbox that restricts file and network access, and follows the user's approval policy before crossing that boundary.
  - Quote: "Codex runs local commands inside a sandbox that limits file and network access. If a task needs to cross that boundary, Codex follows your approval policy before continuing." (ChatGPT and Codex Prompting Guide, https://learn.chatgpt.com/docs/prompting.md, 2026-12-10)
- C094 (2026-12-10): When prompting Codex to fix a bug, providing reproduction steps and constraints matters more than giving a high-level description.
  - Quote: "Supplied by you: the repro steps and constraints (these matter more than a high-level description)." (ChatGPT and Codex Prompting Guide, https://learn.chatgpt.com/docs/prompting.md, 2026-12-10)

### src-14: Tool use with Claude - Claude Platform Docs (official)

- URL: https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview | Retrieved: 2026-12-10 | Refresh due: 2027-01-09 | Raw SHA-256: `635cdf44fe419499`
- C095 (2026-12-10): Tool use, also called function calling, allows Claude to call functions defined by the developer or provided by Anthropic.
  - Quote: "Tool use (also called function calling) lets Claude call functions that you define or that Anthropic provides." (Tool use with Claude - Claude Platform Docs, https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview, 2026-12-10)
- C096 (2026-12-10): To have Claude call a user-defined function, pass a tool with an input_schema and execute the call when Claude returns a tool_use block.
  - Quote: "To have Claude call a function that you define, pass a tool with an input_schema, then run the call when Claude returns a tool_use block." (Tool use with Claude - Claude Platform Docs, https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview, 2026-12-10)
- C097 (2026-12-10): Client tools, which include user-defined tools and tools with Anthropic-defined schemas such as bash and text_editor, run in the user's application.
  - Quote: "Client tools (including user-defined tools and tools with Anthropic-defined schemas, such as bash and text_editor) run in your application." (Tool use with Claude - Claude Platform Docs, https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview, 2026-12-10)
- C098 (2026-12-10): When invoking client tools, Claude responds with stop_reason "tool_use" and one or more tool_use blocks, after which the application runs the operation and sends back a tool_result.
  - Quote: "Claude responds with stop_reason: "tool_use" and one or more tool_use blocks. Your code runs the operation and sends back a tool_result." (Tool use with Claude - Claude Platform Docs, https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview, 2026-12-10)
- C099 (2026-12-10): Server tools such as web_search, web_fetch, code_execution, and tool_search run on Anthropic's infrastructure and return results directly without client-side execution handling, unless Claude calls the tool in the same group of parallel tool calls as a client tool.
  - Quote: "Server tools (such as web_search, web_fetch, code_execution, and tool_search) run on Anthropic's infrastructure: you see the results directly without handling execution, unless Claude calls the tool in the..." (Tool use with Claude - Claude Platform Docs, https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview, 2026-12-10)
- C100 (2026-12-10): With the default tool_choice of {"type": "auto"}, Claude decides on each turn whether to call a tool or respond directly.
  - Quote: "With the default tool_choice of {"type": "auto"}, Claude determines on each turn whether to call a tool or respond directly." (Tool use with Claude - Claude Platform Docs, https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview, 2026-12-10)
- C101 (2026-12-10): To require a tool call rather than rely on prompting, set tool_choice.
  - Quote: "To require a tool call rather than rely on prompting, set tool_choice." (Tool use with Claude - Claude Platform Docs, https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview, 2026-12-10)
- C102 (2026-12-10): For Anthropic-schema client tools, Anthropic publishes the schema and trains Claude on it, while the application still runs each call and returns the tool_result.
  - Quote: "Anthropic publishes the schema and trains Claude on it. Your application still runs each call and returns the tool_result." (Tool use with Claude - Claude Platform Docs, https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview, 2026-12-10)

### src-15: Extended thinking - Claude Platform Docs (official)

- URL: https://platform.claude.com/docs/en/build-with-claude/extended-thinking | Retrieved: 2026-12-10 | Refresh due: 2027-01-09 | Raw SHA-256: `5c627282e3b7557b`
- C103 (2026-12-10): Extended thinking in manual mode gives direct control over how much Claude thinks.
  - Quote: "Extended thinking in manual mode gives you direct control over how much Claude thinks." (Extended thinking - Claude Platform Docs, https://platform.claude.com/docs/en/build-with-claude/extended-thinking, 2026-12-10)
- C104 (2026-12-10): In manual mode, you set a thinking token budget on each request with thinking: {type: "enabled", budget_tokens: N}, and Claude thinks against that budget before starting its final answer.
  - Quote: "You set a thinking token budget on each request with thinking: {type: "enabled", budget_tokens: N}, and Claude thinks against that budget before it starts its final answer." (Extended thinking - Claude Platform Docs, https://platform.claude.com/docs/en/build-with-claude/extended-thinking, 2026-12-10)
- C105 (2026-12-10): Manual mode is useful when a workload requires predictable latency or precise control over thinking costs.
  - Quote: "Manual mode remains useful when your workload requires predictable latency or precise control over thinking costs." (Extended thinking - Claude Platform Docs, https://platform.claude.com/docs/en/build-with-claude/extended-thinking, 2026-12-10)
- C106 (2026-12-10): Extended thinking availability for each model, including models where extended thinking is the only mode, is listed in the per-model configuration table.
  - Quote: "Extended thinking availability for each model, including the models where extended thinking is the only mode, is listed in the per-model configuration table." (Extended thinking - Claude Platform Docs, https://platform.claude.com/docs/en/build-with-claude/extended-thinking, 2026-12-10)
- C107 (2026-12-10): In the Python Messages API, extended thinking can be configured with thinking={"type": "enabled", "budget_tokens": 10000}.
  - Quote: "thinking={"type": "enabled", "budget_tokens": 10000}" (Extended thinking - Claude Platform Docs, https://platform.claude.com/docs/en/build-with-claude/extended-thinking, 2026-12-10)
- C108 (2026-12-10): Thinking tokens count toward the max_tokens limit for the turn and must leave room for the final response, except in manual-mode interleaved thinking where budget_tokens can exceed max_tokens because the budget spans all thinking blocks within one assistant turn.
  - Quote: "Thinking tokens count toward the max_tokens limit for the turn, so the budget must leave room for the final response." (Extended thinking - Claude Platform Docs, https://platform.claude.com/docs/en/build-with-claude/extended-thinking, 2026-12-10)
- C109 (2026-12-10): For thinking budgets above 32k tokens, use batch processing to avoid networking issues because thinking beyond 32k tokens produces long-running requests that can hit system timeouts and open-connection limits.
  - Quote: "For thinking budgets above 32k, use batch processing to avoid networking issues. Pushing the model to think beyond 32k tokens produces long-running requests that can hit system timeouts and open-connection..." (Extended thinking - Claude Platform Docs, https://platform.claude.com/docs/en/build-with-claude/extended-thinking, 2026-12-10)
- C110 (2026-12-10): The usage.output_tokens_details.thinking_tokens field in the response reports how many billed output tokens were internal reasoning, and when streaming this breakdown appears only on the final message_delta event.
  - Quote: "To track what a budget actually costs you, monitor the usage.output_tokens_details.thinking_tokens field in the response, which reports how many of the billed output tokens were internal reasoning." (Extended thinking - Claude Platform Docs, https://platform.claude.com/docs/en/build-with-claude/extended-thinking, 2026-12-10)

### src-18: Manage Claude's memory - Claude Code Docs (official)

- URL: https://code.claude.com/docs/en/memory.md | Retrieved: 2026-12-10 | Refresh due: 2027-01-09 | Raw SHA-256: `1904f68379976bca`
- C111 (2026-12-10): CLAUDE.md and CLAUDE.local.md files in the directory hierarchy above the working directory load at launch, while files in subdirectories load on demand.
  - Quote: "CLAUDE.md and CLAUDE.local.md files in the directory hierarchy above the working directory are loaded at launch. Files in subdirectories load on demand." (Manage Claude's memory - Claude Code Docs, https://code.claude.com/docs/en/memory.md, 2026-12-10)
- C112 (2026-12-10): Each CLAUDE.md file should stay under 200 lines because longer files consume more context and reduce adherence.
  - Quote: "target under 200 lines per CLAUDE.md file. Longer files consume more context and reduce adherence." (Manage Claude's memory - Claude Code Docs, https://code.claude.com/docs/en/memory.md, 2026-12-10)

### src-19: Best Practices for Claude Code - Claude Code Docs (official)

- URL: https://code.claude.com/docs/en/best-practices.md | Retrieved: 2026-12-10 | Refresh due: 2027-01-09 | Raw SHA-256: `8ca43e1afe7fed3b`
- C113 (2026-12-10): Non-deterministic instructions such as prompts, CLAUDE.md, or skills are read by the Claude model, which decides how to act on them with no guarantee that it will follow the instructions.
  - Quote: "Non-deterministic: you write the instruction, and Claude (the model) reads it. This can be your prompt, CLAUDE.md, or a skill. The model then decides what to do with this information." (Best Practices for Claude Code - Claude Code Docs, https://code.claude.com/docs/en/best-practices.md, 2026-12-10)
- C114 (2026-12-10): If Claude still misses a CLAUDE.md instruction despite added emphasis, that instruction belongs in a hook, whereas hooks for mere preferences should be deleted so Claude can decide.
  - Quote: "If you keep adding emphasis to a CLAUDE.md line and Claude still misses it, that's a sign the line belongs in a hook." (Best Practices for Claude Code - Claude Code Docs, https://code.claude.com/docs/en/best-practices.md, 2026-12-10)

### src-20: Codex Custom Instructions with AGENTS Files (supporting)

- URL: https://learn.chatgpt.com/docs/agent-configuration/agents-md | Retrieved: 2026-12-10 | Refresh due: 2027-01-09 | Raw SHA-256: `2aa19e3364262c13`
- C115 (2026-12-10): In the Codex home directory (which defaults to ~/.codex unless CODEX_HOME is set), Codex reads AGENTS.override.md if it exists and otherwise reads AGENTS.md, using only the first non-empty file at the global level.
  - Quote: "Global scope: In your Codex home directory (defaults to ~/.codex, unless you set CODEX_HOME), Codex reads AGENTS.override.md if it exists. Otherwise, Codex reads AGENTS.md." (Codex Custom Instructions with AGENTS Files, https://learn.chatgpt.com/docs/agent-configuration/agents-md, 2026-12-10)
- C116 (2026-12-10): In each directory along the path from the project root to the current working directory, Codex checks for AGENTS.override.md, then AGENTS.md, then fallback names in project_doc_fallback_filenames, including at most one file per directory.
  - Quote: "In each directory along the path, it checks for AGENTS.override.md, then AGENTS.md, then any fallback names in project_doc_fallback_filenames. Codex includes at most one file per directory." (Codex Custom Instructions with AGENTS Files, https://learn.chatgpt.com/docs/agent-configuration/agents-md, 2026-12-10)

### src-21: AGENTS Open Instruction Format (supporting)

- URL: https://agents.md/ | Retrieved: 2026-12-10 | Refresh due: 2027-01-09 | Raw SHA-256: `eac385f2125aece0`
- C117 (2026-12-10): When instructions conflict, the AGENTS.md file closest to the edited file wins, and explicit user chat prompts override everything.
  - Quote: "The closest AGENTS.md to the edited file wins; explicit user chat prompts override everything." (AGENTS Open Instruction Format, https://agents.md/, 2026-12-10)
- C118 (2026-12-10): Gemini CLI can be configured to use AGENTS.md in .gemini/settings.json by setting context.fileName to "AGENTS.md".
  - Quote: "Configure Gemini CLI to use AGENTS.md in .gemini/settings.json: { "context": { "fileName": "AGENTS.md" }, }" (AGENTS Open Instruction Format, https://agents.md/, 2026-12-10)

### src-23: Prompt caching - Claude Platform Docs (official)

- URL: https://platform.claude.com/docs/en/build-with-claude/prompt-caching | Retrieved: 2026-12-10 | Refresh due: 2027-01-09 | Raw SHA-256: `5550db94dca30cfc`
- C119 (2026-12-10): Prompt caching covers the full prefix in the order of tools, system, and messages, up to and including the block designated with cache_control.
  - Quote: "Prompt caching covers the full prefix: tools, system, and messages (in that order), up to and including the block designated with cache_control." (Prompt caching - Claude Platform Docs, https://platform.claude.com/docs/en/build-with-claude/prompt-caching, 2026-12-10)

## 2. Curated Primary Reference Links

Primary official documentation pages referenced directly from the captured vendor guides above (kept to official vendor and spec hosts, recorded 2026-12-10):

- Define success criteria and build evaluations: https://platform.claude.com/docs/en/test-and-evaluate/develop-tests (referenced by `src-01`, verified 2026-12-10)
- Prompting best practices: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices (referenced by `src-01`, verified 2026-12-10)
- Models overview: https://platform.claude.com/docs/en/models/overview (referenced by `src-02`, verified 2026-12-10)
- What's new in Claude Fable 5.2: https://platform.claude.com/docs/en/models/fable-5-2/whats-new-fable-5-2 (referenced by `src-02`, verified 2026-12-10)
- Migration guides: https://platform.claude.com/docs/en/about-claude/models/migration-guide (referenced by `src-02`, verified 2026-12-10)
- What's new in Claude Opus 5.5: https://platform.claude.com/docs/en/models/opus-5-5/whats-new-opus-5-5 (referenced by `src-02`, verified 2026-12-10)
- What's new in Claude Sonnet 5.5: https://platform.claude.com/docs/en/models/sonnet-5-5/whats-new-sonnet-5-5 (referenced by `src-02`, verified 2026-12-10)
- What's new in Claude Haiku 5.5: https://platform.claude.com/docs/en/models/haiku-5-5/whats-new-haiku-5-5 (referenced by `src-02`, verified 2026-12-10)
- Prompting Claude Fable 5.2: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-2 (referenced by `src-02`, verified 2026-12-10)
- Prompting Claude Fable 5.1: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-1 (referenced by `src-02`, verified 2026-12-10)
- Prompting Claude Fable 5: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5 (referenced by `src-02`, verified 2026-12-10)
- Prompting Claude Sonnet 5.5: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-5 (referenced by `src-02`, verified 2026-12-10)
- Prompting Claude Sonnet 5: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-sonnet-5 (referenced by `src-02`, verified 2026-12-10)
- Prompting Claude Opus 5.5: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-5 (referenced by `src-02`, verified 2026-12-10)
- Prompting Claude Opus 5: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5 (referenced by `src-02`, verified 2026-12-10)
- Prompting Claude Opus 4.8: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-4-8 (referenced by `src-02`, verified 2026-12-10)
- Prompting Claude Haiku 5.5: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-haiku-5-5 (referenced by `src-02`, verified 2026-12-10)
- effort setting: https://platform.claude.com/docs/en/build-with-claude/effort (referenced by `src-02`, verified 2026-12-10)
- structured outputs: https://platform.claude.com/docs/en/build-with-claude/structured-outputs (referenced by `src-02`, verified 2026-12-10)
- context compaction: https://platform.claude.com/docs/en/build-with-claude/compaction (referenced by `src-02`, verified 2026-12-10)
- adaptive thinking: https://platform.claude.com/docs/en/build-with-claude/thinking (referenced by `src-02`, verified 2026-12-10)
- Steering thinking: https://platform.claude.com/docs/en/build-with-claude/thinking-steering-and-cost (referenced by `src-02`, verified 2026-12-10)
- memory tool: https://platform.claude.com/docs/en/agents-and-tools/tool-use/memory-tool (referenced by `src-02`, verified 2026-12-10)
- computer use tool: https://platform.claude.com/docs/en/agents-and-tools/tool-use/computer-use-tool (referenced by `src-02`, verified 2026-12-10)
- browser use tool: https://platform.claude.com/docs/en/agents-and-tools/tool-use/browser-use-tool (referenced by `src-02`, verified 2026-12-10)
- agent skill: https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview (referenced by `src-02`, verified 2026-12-10)
- recipe for the crop tool: https://platform.claude.com/cookbook/multimodal-crop-tool (referenced by `src-02`, verified 2026-12-10)
- web search tool: https://platform.claude.com/docs/en/agents-and-tools/tool-use/web-search-tool (referenced by `src-02`, verified 2026-12-10)
- Claude Sonnet 5.5 migration guide: https://platform.claude.com/docs/en/models/sonnet-5-5/migration-guide (referenced by `src-02`, verified 2026-12-10)
- large language model: https://developers.openai.com/api/docs/models (referenced by `src-08`, verified 2026-12-10)
- Responses API: https://developers.openai.com/api/reference/resources/responses (referenced by `src-08`, verified 2026-12-10)
- reasoning models: https://developers.openai.com/api/docs/guides/reasoning (referenced by `src-08`, verified 2026-12-10)
- official SDKs: https://developers.openai.com/api/docs/libraries (referenced by `src-08`, verified 2026-12-10)
- **Structured Outputs**: https://developers.openai.com/api/docs/guides/structured-outputs (referenced by `src-08`, verified 2026-12-10)
- `gpt-6.2-astra`: https://developers.openai.com/api/docs/models/gpt-6.2-astra (referenced by `src-08`, verified 2026-12-10)
- managing conversation state here: https://developers.openai.com/api/docs/guides/conversation-state (referenced by `src-08`, verified 2026-12-10)
- Responses API: https://developers.openai.com/api/reference/resources/responses/methods/create (referenced by `src-08`, verified 2026-12-10)
- prompt object migration guide: https://developers.openai.com/api/docs/guides/prompting/migrate-from-prompt-object (referenced by `src-08`, verified 2026-12-10)
- call custom functions: https://developers.openai.com/api/docs/guides/function-calling (referenced by `src-08`, verified 2026-12-10)
- prompt caching: https://developers.openai.com/api/docs/guides/prompt-caching (referenced by `src-08`, verified 2026-12-10)
- fine-tuning: https://developers.openai.com/api/docs/guides/model-optimization (referenced by `src-08`, verified 2026-12-10)
- file search tool: https://developers.openai.com/api/docs/guides/tools-file-search (referenced by `src-08`, verified 2026-12-10)
- latest model prompting best practices: https://developers.openai.com/api/docs/guides/latest-model (referenced by `src-08`, verified 2026-12-10)
- refer to this guide: https://developers.openai.com/api/docs/guides/reasoning-best-practices (referenced by `src-08`, verified 2026-12-10)
- OpenAI Cookbook: https://developers.openai.com/cookbook (referenced by `src-08`, verified 2026-12-10)

## 3. Vault Notes Grounded in This Pack

- [[Anthropic Claude Prompting Canon]]
- [[Best Practices Kernel]]
- [[Claude Evaluation and Testing Guide]]
- [[Claude Prompt Engineering Overview]]
- [[Claude Prompting Best Practices]]
- [[Gemini Long Context Prompting]]
- [[Gemini Prompt Design Strategies]]
- [[Gemini Structured Output]]
- [[Gemini Thinking and Reasoning]]
- [[Google Gemini Prompting Canon]]
- [[OpenAI and Codex Prompt Engineering]]
- [[OpenAI and Codex Prompting Canon]]

## Related

- [[wiki/sources/_index|Sources Hub]]
- [[Index]]
- [[Hot]]
- [[Overview]]
- [[Cross-Model Prompting Matrix]]
