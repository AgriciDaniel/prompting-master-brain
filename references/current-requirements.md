<!-- bscook-generated -->
# Current Requirements

Last retrieved: 2026-12-10. Next scheduled refresh: 2027-01-09.

## Refresh Cadence

monthly and on major Claude, Gemini, or OpenAI Codex model releases

## Verified Source Log

| ID | Source | Type | URL | Retrieved | Refresh Due | SHA-256 (prefix) |
|---|---|---|---|---:|---:|---|
| src-01 | https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview.md | official | https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview.md | 2026-12-10 | 2027-01-09 | `0dcdf2155778` |
| src-02 | https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices.md | official | https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices.md | 2026-12-10 | 2027-01-09 | `ac9ff0ed1a3c` |
| src-03 | https://platform.claude.com/docs/en/test-and-evaluate/develop-tests.md | official | https://platform.claude.com/docs/en/test-and-evaluate/develop-tests.md | 2026-12-10 | 2027-01-09 | `2d12346e7cdc` |
| src-04 | https://aistudio.google.com/docs/prompting-strategies.md | practitioner | https://aistudio.google.com/docs/prompting-strategies.md | 2026-12-10 | 2027-01-09 | `c954cedb1648` |
| src-05 | https://aistudio.google.com/docs/structured-output.md | practitioner | https://aistudio.google.com/docs/structured-output.md | 2026-12-10 | 2027-01-09 | `bd61e54eb700` |
| src-06 | https://aistudio.google.com/docs/thinking.md | practitioner | https://aistudio.google.com/docs/thinking.md | 2026-12-10 | 2027-01-09 | `7d4faa82a894` |
| src-07 | https://aistudio.google.com/docs/long-context.md | practitioner | https://aistudio.google.com/docs/long-context.md | 2026-12-10 | 2027-01-09 | `1ce558f4952a` |
| src-08 | https://developers.openai.com/api/docs/guides/prompt-engineering.md | official | https://developers.openai.com/api/docs/guides/prompt-engineering.md | 2026-12-10 | 2027-01-09 | `47208a1a8a02` |
| src-09 | https://developers.openai.com/api/docs/guides/reasoning.md | official | https://developers.openai.com/api/docs/guides/reasoning.md | 2026-12-10 | 2027-01-09 | `2b8039fe4e89` |
| src-10 | https://developers.openai.com/api/docs/guides/structured-outputs.md | official | https://developers.openai.com/api/docs/guides/structured-outputs.md | 2026-12-10 | 2027-01-09 | `c602eab36b0b` |
| src-11 | https://developers.openai.com/api/docs/guides/evaluation-best-practices.md | official | https://developers.openai.com/api/docs/guides/evaluation-best-practices.md | 2026-12-10 | 2027-01-09 | `443b88934026` |
| src-12 | https://learn.chatgpt.com/docs/prompting.md | practitioner | https://learn.chatgpt.com/docs/prompting.md | 2026-12-10 | 2027-01-09 | `aa8ad7c7b3c5` |
| src-13 | Prompt engineering overview - Claude Platform Docs | official | https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview | 2026-12-10 | 2027-01-09 | `1fecafa5c34a` |
| src-14 | Tool use with Claude - Claude Platform Docs | official | https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview | 2026-12-10 | 2027-01-09 | `635cdf44fe41` |
| src-15 | Extended thinking - Claude Platform Docs | official | https://platform.claude.com/docs/en/build-with-claude/extended-thinking | 2026-12-10 | 2027-01-09 | `5c627282e3b7` |
| src-18 | Manage Claude's memory - Claude Code Docs | official | https://code.claude.com/docs/en/memory.md | 2026-12-10 | 2027-01-09 | `1904f6837997` |
| src-19 | Best Practices for Claude Code - Claude Code Docs | official | https://code.claude.com/docs/en/best-practices.md | 2026-12-10 | 2027-01-09 | `8ca43e1afe7f` |
| src-20 | Custom instructions with AGENTS.md \| ChatGPT Learn | supporting | https://learn.chatgpt.com/docs/agent-configuration/agents-md | 2026-12-10 | 2027-01-09 | `2aa19e336426` |
| src-21 | AGENTS.md | supporting | https://agents.md/ | 2026-12-10 | 2027-01-09 | `eac385f2125a` |
| src-23 | Prompt caching - Claude Platform Docs | official | https://platform.claude.com/docs/en/build-with-claude/prompt-caching | 2026-12-10 | 2027-01-09 | `5550db94dca3` |

## Verified Domain Requirements and Facts

### https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview.md (official)

- Before starting prompt engineering, Anthropic's guide assumes you have a clear definition of success criteria for your use case, ways to empirically test against those criteria, and a first draft prompt to improve. ([source](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview.md), retrieved 2026-12-10)
- Not every success criterion or failing evaluation is best solved by prompt engineering; for example, latency and cost can sometimes be improved more easily by choosing a different model. ([source](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview.md), retrieved 2026-12-10)
- Anthropic's Prompting best practices documentation covers prompting techniques including clarity, examples, XML structuring, role prompting, thinking, and prompt chaining. ([source](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview.md), retrieved 2026-12-10)
- The GitHub interactive prompting tutorial was written for Claude 3 models, so users should follow Prompting best practices where the two differ. ([source](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview.md), retrieved 2026-12-10)

### https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices.md (official)

- General prompting techniques apply to current Claude models unless a technique explicitly names a specific model. ([source](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices.md), retrieved 2026-12-10)
- Techniques that name a specific model should be treated as measured on that model and tested against your own evaluations before applying them to another model. ([source](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices.md), retrieved 2026-12-10)
- When you want Claude to do more than a task strictly requires, you should explicitly request it instead of relying on the model to infer it from vague prompts. ([source](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices.md), retrieved 2026-12-10)
- When the order or completeness of steps matters, provide instructions as sequential steps using numbered lists or bullet points. ([source](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices.md), retrieved 2026-12-10)
- Explaining the context or motivation behind instructions gives Claude more information about your goals and helps it deliver more targeted responses. ([source](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices.md), retrieved 2026-12-10)
- For very long conversations, reminders that were previously placed in prefilled assistant messages should be injected into the user turn. ([source](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices.md), retrieved 2026-12-10)
- Claude Opus 4.5 and Claude Opus 4.6 are more responsive to the system prompt than previous models, so prompts designed to reduce undertriggering on tools or skills may now cause overtriggering. ([source](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices.md), retrieved 2026-12-10)
- On Claude Fable 5.1 in long agent loops, you should send the parallel-calls instruction as a turn-scoped system message after each round of tool results. ([source](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices.md), retrieved 2026-12-10)

### https://platform.claude.com/docs/en/test-and-evaluate/develop-tests.md (official)

- Building a successful LLM-based application starts with clearly defining success criteria and designing evaluations to measure performance against them. ([source](https://platform.claude.com/docs/en/test-and-evaluate/develop-tests.md), retrieved 2026-12-10)
- Success metrics should not be unrealistic for current frontier model capabilities. ([source](https://platform.claude.com/docs/en/test-and-evaluate/develop-tests.md), retrieved 2026-12-10)
- Most use cases need multidimensional evaluation along several success criteria. ([source](https://platform.claude.com/docs/en/test-and-evaluate/develop-tests.md), retrieved 2026-12-10)
- Evaluation questions should be structured to allow automated grading such as multiple-choice, string match, code-graded, or LLM-graded methods. ([source](https://platform.claude.com/docs/en/test-and-evaluate/develop-tests.md), retrieved 2026-12-10)
- More evaluation questions with slightly lower signal automated grading are better than fewer questions with high-quality human hand-graded evals. ([source](https://platform.claude.com/docs/en/test-and-evaluate/develop-tests.md), retrieved 2026-12-10)
- It is generally best practice to evaluate outputs with a different model from the one used to generate the evaluated output. ([source](https://platform.claude.com/docs/en/test-and-evaluate/develop-tests.md), retrieved 2026-12-10)
- Binary classification determines whether an input belongs to one of two classes. ([source](https://platform.claude.com/docs/en/test-and-evaluate/develop-tests.md), retrieved 2026-12-10)
- LLM-based binary classification can account for context and identify subtle or implicit forms of PHI that rule-based systems might miss. ([source](https://platform.claude.com/docs/en/test-and-evaluate/develop-tests.md), retrieved 2026-12-10)

### https://aistudio.google.com/docs/prompting-strategies.md (practitioner)

- Providing clear and specific instructions is an effective and efficient way to customize model behavior. ([source](https://aistudio.google.com/docs/prompting-strategies.md), retrieved 2026-12-10)
- Prompt inputs can be a question input, a task input, an entity input, or a partial completion input. ([source](https://aistudio.google.com/docs/prompting-strategies.md), retrieved 2026-12-10)
- While simple JSON response objects can be formatted using prompts, Gemini API's structured output feature is recommended when specifying a more complex JSON Schema. ([source](https://aistudio.google.com/docs/prompting-strategies.md), retrieved 2026-12-10)
- Prompts can specify constraints on reading the prompt or generating a response by telling the model what to do and not to do. ([source](https://aistudio.google.com/docs/prompting-strategies.md), retrieved 2026-12-10)
- Instructions can specify the response format, such as a table, bulleted list, elevator pitch, keywords, sentence, or paragraph. ([source](https://aistudio.google.com/docs/prompting-strategies.md), retrieved 2026-12-10)
- By default, Gemini 3 models provide direct and efficient answers, so a more conversational or detailed response must be explicitly requested in the instructions. ([source](https://aistudio.google.com/docs/prompting-strategies.md), retrieved 2026-12-10)
- When supplying large amounts of context such as documents or code, supply all the context first and place specific instructions or questions at the very end of the prompt. ([source](https://aistudio.google.com/docs/prompting-strategies.md), retrieved 2026-12-10)
- Gemini 3 and 4 series models automatically generate internal thinking text to improve reasoning performance, so it is generally not necessary to have the model outline, plan, or detail reasoning steps in the returned response itself. ([source](https://aistudio.google.com/docs/prompting-strategies.md), retrieved 2026-12-10)

### https://aistudio.google.com/docs/structured-output.md (practitioner)

- Gemini models can be configured to generate responses that adhere to a provided JSON Schema. ([source](https://aistudio.google.com/docs/structured-output.md), retrieved 2026-12-10)
- Structured outputs are ideal for agentic workflows that generate structured inputs for tools or APIs. ([source](https://aistudio.google.com/docs/structured-output.md), retrieved 2026-12-10)
- In addition to JSON Schema in the REST API, the Google GenAI SDKs support defining schemas with Pydantic in Python and Zod in JavaScript. ([source](https://aistudio.google.com/docs/structured-output.md), retrieved 2026-12-10)
- For yes/no probabilities, single-select choices, or rubric scores with calibrated confidence and zero output tokens, use the Gemini Decision 1 model with the Decisions API. ([source](https://aistudio.google.com/docs/structured-output.md), retrieved 2026-12-10)
- In the Python GenAI SDK, structured output is configured with response_format specifying type as text, mime_type as application/json, and schema from Recipe.model_json_schema(). ([source](https://aistudio.google.com/docs/structured-output.md), retrieved 2026-12-10)
- To generate a JSON object, configure response_format with an object (or an array containing an object) of type text, set its mime_type to application/json, and provide the schema in the schema field. ([source](https://aistudio.google.com/docs/structured-output.md), retrieved 2026-12-10)
- To allow a property to be null in Gemini structured output schemas, include "null" in the type array. ([source](https://aistudio.google.com/docs/structured-output.md), retrieved 2026-12-10)
- The keywords minLength, maxLength, minProperties, maxProperties, uniqueItems, contains, minContains, and maxContains (and their snake_case variants) are not enforced by the constrained decoding grammar engine, and the API automatically strips and ignores them during request normalization rather than returning an error. ([source](https://aistudio.google.com/docs/structured-output.md), retrieved 2026-12-10)

### https://aistudio.google.com/docs/thinking.md (practitioner)

- In the Interactions API, a thought step's required signature field is an encrypted representation of the model's internal reasoning state and is always present, even when the model performs minimal reasoning. ([source](https://aistudio.google.com/docs/thinking.md), retrieved 2026-12-10)
- In the generateContent API, there are no dedicated thought blocks. ([source](https://aistudio.google.com/docs/thinking.md), retrieved 2026-12-10)
- In the Interactions API, signatures are limited exclusively to thought steps or built-in tool steps like google_search_call and google_search_result, and they never appear on user inputs, model outputs, or standard function calls. ([source](https://aistudio.google.com/docs/thinking.md), retrieved 2026-12-10)
- By default in the Interactions API, only the final output is returned, and thought summaries can be enabled with thinking_summaries. ([source](https://aistudio.google.com/docs/thinking.md), retrieved 2026-12-10)
- When background=False, the default max_output_tokens cap is 65,536 tokens, with a single foreground hop generating up to 65,536 tokens for streaming calls and non-streaming calls on gemini-4-neon and gemini-4-hydrogen, or up to 32,768 tokens for non-streaming calls on gemini-4-carbon and gemini-4-argon. ([source](https://aistudio.google.com/docs/thinking.md), retrieved 2026-12-10)
- To allow Gemini 4 to reason and generate beyond 65,536 tokens up to 1,048,576 tokens, configure max_output_tokens greater than 65,536 with background=True or client-side continuation. ([source](https://aistudio.google.com/docs/thinking.md), retrieved 2026-12-10)
- In stateless mode, you should not remove or modify thought blocks from the conversation history because they contain the signatures required for the model to continue its reasoning. ([source](https://aistudio.google.com/docs/thinking.md), retrieved 2026-12-10)
- When thinking is turned on, response pricing is the sum of output tokens and thinking tokens, and the total generated thinking tokens are reported in the total_thought_tokens field. ([source](https://aistudio.google.com/docs/thinking.md), retrieved 2026-12-10)

### https://aistudio.google.com/docs/long-context.md (practitioner)

- In Gemini 4 models (gemini-4-carbon, gemini-4-argon, gemini-4-neon, and gemini-4-hydrogen), the 1M-token context window is shared across input, thinking, and output tokens, and the model can generate up to 1M output tokens using long decode. ([source](https://aistudio.google.com/docs/long-context.md), retrieved 2026-12-10)
- If input tokens plus max_output_tokens exceed 1,048,576 tokens, the API automatically caps the output limit to the remaining space in the context window (1,048,576 minus input tokens). ([source](https://aistudio.google.com/docs/long-context.md), retrieved 2026-12-10)
- Earlier Gemini 3 and 2.5 models use separate 1M input and 64K output budgets. ([source](https://aistudio.google.com/docs/long-context.md), retrieved 2026-12-10)
- The many-shot in-context learning approach has been shown to perform similarly to models fine-tuned for a specific task. ([source](https://aistudio.google.com/docs/long-context.md), retrieved 2026-12-10)
- Context caching makes high input token many-shot workloads more economically feasible and can provide lower latency in some cases. ([source](https://aistudio.google.com/docs/long-context.md), retrieved 2026-12-10)
- On Gemini 4 models, implicit caching activates once a shared prompt prefix reaches 4,096 tokens, giving matching prefixes a 95% input token discount with no storage fees and no cache lifecycle code. ([source](https://aistudio.google.com/docs/long-context.md), retrieved 2026-12-10)
- To optimize context caching with reusable files, upload them once with the Files API, place them before the variable query text, and keep their order fixed across turns. ([source](https://aistudio.google.com/docs/long-context.md), retrieved 2026-12-10)
- Gemini 3 and Gemini 2.5 models also support explicit caching on generateContent when a custom TTL with prorated storage billing is needed. ([source](https://aistudio.google.com/docs/long-context.md), retrieved 2026-12-10)

### https://developers.openai.com/api/docs/guides/prompt-engineering.md (official)

- It is not safe to assume that the model's text output is present at output[0].content[0].text. ([source](https://developers.openai.com/api/docs/guides/prompt-engineering.md), retrieved 2026-12-10)
- GPT models are fast, cost-efficient, and highly intelligent, but they benefit from more explicit instructions on how to accomplish tasks. ([source](https://developers.openai.com/api/docs/guides/prompt-engineering.md), retrieved 2026-12-10)
- OpenAI recommends pinning production applications to specific model snapshots, such as gpt-4.1-2025-04-14, to ensure consistent behavior. ([source](https://developers.openai.com/api/docs/guides/prompt-engineering.md), retrieved 2026-12-10)
- OpenAI recommends building tests and evaluation suites that measure prompt behavior to monitor performance while iterating or when changing and upgrading model versions. ([source](https://developers.openai.com/api/docs/guides/prompt-engineering.md), retrieved 2026-12-10)
- The instructions parameter gives the model high-level behavioral guidance including tone, goals, and examples of correct responses, and these instructions take priority over user messages in input. ([source](https://developers.openai.com/api/docs/guides/prompt-engineering.md), retrieved 2026-12-10)
- Put reusable instructions in the first developer message in the Responses input array or the Chat Completions messages array. ([source](https://developers.openai.com/api/docs/guides/prompt-engineering.md), retrieved 2026-12-10)
- Few-shot learning lets you steer a large language model toward a new task by including a handful of input/output examples in the prompt rather than fine-tuning the model. ([source](https://developers.openai.com/api/docs/guides/prompt-engineering.md), retrieved 2026-12-10)
- Models have different context window sizes from the low 100k range up to one million tokens for newer GPT-4.1 models. ([source](https://developers.openai.com/api/docs/guides/prompt-engineering.md), retrieved 2026-12-10)

### https://developers.openai.com/api/docs/guides/reasoning.md (official)

- Reasoning models work well for complex problem solving, coding, scientific reasoning, and multi-step agentic workflows, and they are the best models for Codex CLI. ([source](https://developers.openai.com/api/docs/guides/reasoning.md), retrieved 2026-12-10)
- Supported reasoning.effort values are model-dependent and can include none, minimal, low, medium, high, xhigh, and max, with lower effort favoring speed and lower token usage and higher effort providing higher quality responses. ([source](https://developers.openai.com/api/docs/guides/reasoning.md), retrieved 2026-12-10)
- GPT-6.2 Astra and GPT-6.2 Sol reject requests that set reasoning.effort in Responses or reasoning_effort in Chat Completions to none. ([source](https://developers.openai.com/api/docs/guides/reasoning.md), retrieved 2026-12-10)
- Function calling should use the Responses API because Chat Completions does not support function calling with GPT-6 Astra or GPT-6.1 Sol. ([source](https://developers.openai.com/api/docs/guides/reasoning.md), retrieved 2026-12-10)
- Reasoning effort defaults are model-dependent rather than universal, and gpt-5.5 defaults to medium reasoning effort. ([source](https://developers.openai.com/api/docs/guides/reasoning.md), retrieved 2026-12-10)
- To get faster time to first visible token in latency-sensitive applications, ask the model to generate a short preamble before continuing with deeper reasoning. ([source](https://developers.openai.com/api/docs/guides/reasoning.md), retrieved 2026-12-10)
- Reasoning mode and reasoning effort are independent, with mode selecting standard or pro execution and reasoning.effort controlling how much reasoning the model applies within that mode. ([source](https://developers.openai.com/api/docs/guides/reasoning.md), retrieved 2026-12-10)
- Models released before GPT-5.6 default to carrying over input and output tokens without rendering earlier reasoning in multi-step conversations, whereas GPT-5.6 models default to rendering available earlier reasoning, and reasoning.context selects either behavior on supported models. ([source](https://developers.openai.com/api/docs/guides/reasoning.md), retrieved 2026-12-10)

### https://developers.openai.com/api/docs/guides/structured-outputs.md (official)

- Structured Outputs constrains completed, non-refusal model output to a supplied JSON Schema. ([source](https://developers.openai.com/api/docs/guides/structured-outputs.md), retrieved 2026-12-10)
- Applications using Structured Outputs must still handle refusals, incomplete responses, and API errors, and validate business rules that the schema does not express. ([source](https://developers.openai.com/api/docs/guides/structured-outputs.md), retrieved 2026-12-10)
- With Structured Outputs, safety-based model refusals are programmatically detectable. ([source](https://developers.openai.com/api/docs/guides/structured-outputs.md), retrieved 2026-12-10)
- Alongside JSON Schema in the REST API, the OpenAI Python and JavaScript libraries let developers define object schemas with pydantic.BaseModel and z.object respectively. ([source](https://developers.openai.com/api/docs/guides/structured-outputs.md), retrieved 2026-12-10)
- While both Structured Outputs and JSON mode ensure valid JSON is produced, only Structured Outputs ensure schema adherence. ([source](https://developers.openai.com/api/docs/guides/structured-outputs.md), retrieved 2026-12-10)
- Both Structured Outputs and JSON mode are supported in the Responses API, Chat Completions API, Assistants API, Fine-tuning API, and Batch API. ([source](https://developers.openai.com/api/docs/guides/structured-outputs.md), retrieved 2026-12-10)
- Structured Outputs with response_format using type json_schema is only supported with the gpt-4o-mini, gpt-4o-mini-2024-07-18, and gpt-4o-2024-08-06 model snapshots and later. ([source](https://developers.openai.com/api/docs/guides/structured-outputs.md), retrieved 2026-12-10)
- Structured Outputs via response_format are more suitable when indicating a structured schema for when the model responds to the user, rather than when the model calls a tool. ([source](https://developers.openai.com/api/docs/guides/structured-outputs.md), retrieved 2026-12-10)

### https://developers.openai.com/api/docs/guides/evaluation-best-practices.md (official)

- Evals are structured tests for measuring a model's performance that help ensure accuracy, performance, and reliability despite the nondeterministic nature of AI systems. ([source](https://developers.openai.com/api/docs/guides/evaluation-best-practices.md), retrieved 2026-12-10)
- Numerical eval scores are often between 0 and 1, and automated metrics should be combined with human judgment to ensure the right questions are answered. ([source](https://developers.openai.com/api/docs/guides/evaluation-best-practices.md), retrieved 2026-12-10)
- Using "it seems like it's working" as an evaluation strategy or waiting until shipping before implementing evals is an anti-pattern called vibe-based evals. ([source](https://developers.openai.com/api/docs/guides/evaluation-best-practices.md), retrieved 2026-12-10)
- Continuous evaluation (CE) runs evals on every change, monitors an application to identify new cases of nondeterminism, and grows the eval set over time. ([source](https://developers.openai.com/api/docs/guides/evaluation-best-practices.md), retrieved 2026-12-10)
- Because LLMs are better at discriminating between options, evaluations should focus on pairwise comparisons, classification, or scoring against specific criteria instead of open-ended generation. ([source](https://developers.openai.com/api/docs/guides/evaluation-best-practices.md), retrieved 2026-12-10)
- Workflows do not introduce new elements of nondeterminism, but they involve multiple underlying model interactions that can be evaluated in isolation. ([source](https://developers.openai.com/api/docs/guides/evaluation-best-practices.md), retrieved 2026-12-10)
- An agent combines instructions and a set of tools to dynamically select which tool to use, introducing a new opportunity for nondeterminism. ([source](https://developers.openai.com/api/docs/guides/evaluation-best-practices.md), retrieved 2026-12-10)
- Tool selection evaluations test whether an agent can select the correct tool to use. ([source](https://developers.openai.com/api/docs/guides/evaluation-best-practices.md), retrieved 2026-12-10)

### https://learn.chatgpt.com/docs/prompting.md (practitioner)

- Plugins provide ChatGPT and Codex with reusable instructions and connections to tools including Google Drive, Gmail, Slack, and GitHub. ([source](https://learn.chatgpt.com/docs/prompting.md), retrieved 2026-12-10)
- Preferences that apply across chats should be placed in Settings > Personalization as custom instructions, while details relevant only to the current chat should stay in the prompt. ([source](https://learn.chatgpt.com/docs/prompting.md), retrieved 2026-12-10)
- In Codex CLI, pressing Enter while Codex is working steers the current turn, whereas pressing Tab queues the message for the next turn. ([source](https://learn.chatgpt.com/docs/prompting.md), retrieved 2026-12-10)
- A useful Codex prompt specifies the desired behavior, points to the relevant code or reproduction steps, preserves important constraints, and states how to verify the change. ([source](https://learn.chatgpt.com/docs/prompting.md), retrieved 2026-12-10)
- For a multi-step task, entering /plan in the app composer instructs Codex to investigate and propose an approach before making edits. ([source](https://learn.chatgpt.com/docs/prompting.md), retrieved 2026-12-10)
- The Codex IDE extension automatically includes open files as context, whereas in the CLI users should mention paths explicitly or attach files using /mention and @ path autocomplete. ([source](https://learn.chatgpt.com/docs/prompting.md), retrieved 2026-12-10)
- Codex executes local commands inside a sandbox that restricts file and network access, and follows the user's approval policy before crossing that boundary. ([source](https://learn.chatgpt.com/docs/prompting.md), retrieved 2026-12-10)
- When prompting Codex to fix a bug, providing reproduction steps and constraints matters more than giving a high-level description. ([source](https://learn.chatgpt.com/docs/prompting.md), retrieved 2026-12-10)

### Prompt engineering overview - Claude Platform Docs (official)

- Not every success criterion or failing evaluation is best solved by prompt engineering, as latency and cost can sometimes be improved more easily by choosing a different model. ([source](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview), retrieved 2026-12-10)
- The Prompting best practices reference covers all prompting techniques, including clarity, examples, XML structuring, role prompting, thinking, and prompt chaining. ([source](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview), retrieved 2026-12-10)
- Users who do not have a first draft prompt can generate one using the metaprompt recipe from the Claude Cookbook. ([source](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview), retrieved 2026-12-10)
- The prompt engineering guide focuses on success criteria that are controllable through prompt engineering. ([source](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview), retrieved 2026-12-10)
- The GitHub prompting tutorial was written for Claude 3 models, so users should follow Prompting best practices where the two differ. ([source](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview), retrieved 2026-12-10)

### Tool use with Claude - Claude Platform Docs (official)

- Tool use, also called function calling, allows Claude to call functions defined by the developer or provided by Anthropic. ([source](https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview), retrieved 2026-12-10)
- To have Claude call a user-defined function, pass a tool with an input_schema and execute the call when Claude returns a tool_use block. ([source](https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview), retrieved 2026-12-10)
- Client tools, which include user-defined tools and tools with Anthropic-defined schemas such as bash and text_editor, run in the user's application. ([source](https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview), retrieved 2026-12-10)
- When invoking client tools, Claude responds with stop_reason "tool_use" and one or more tool_use blocks, after which the application runs the operation and sends back a tool_result. ([source](https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview), retrieved 2026-12-10)
- Server tools such as web_search, web_fetch, code_execution, and tool_search run on Anthropic's infrastructure and return results directly without client-side execution handling, unless Claude calls the tool in the same group of parallel tool calls as a client tool. ([source](https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview), retrieved 2026-12-10)
- With the default tool_choice of {"type": "auto"}, Claude decides on each turn whether to call a tool or respond directly. ([source](https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview), retrieved 2026-12-10)
- To require a tool call rather than rely on prompting, set tool_choice. ([source](https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview), retrieved 2026-12-10)
- For Anthropic-schema client tools, Anthropic publishes the schema and trains Claude on it, while the application still runs each call and returns the tool_result. ([source](https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview), retrieved 2026-12-10)

### Extended thinking - Claude Platform Docs (official)

- Extended thinking in manual mode gives direct control over how much Claude thinks. ([source](https://platform.claude.com/docs/en/build-with-claude/extended-thinking), retrieved 2026-12-10)
- In manual mode, you set a thinking token budget on each request with thinking: {type: "enabled", budget_tokens: N}, and Claude thinks against that budget before starting its final answer. ([source](https://platform.claude.com/docs/en/build-with-claude/extended-thinking), retrieved 2026-12-10)
- Manual mode is useful when a workload requires predictable latency or precise control over thinking costs. ([source](https://platform.claude.com/docs/en/build-with-claude/extended-thinking), retrieved 2026-12-10)
- Extended thinking availability for each model, including models where extended thinking is the only mode, is listed in the per-model configuration table. ([source](https://platform.claude.com/docs/en/build-with-claude/extended-thinking), retrieved 2026-12-10)
- In the Python Messages API, extended thinking can be configured with thinking={"type": "enabled", "budget_tokens": 10000}. ([source](https://platform.claude.com/docs/en/build-with-claude/extended-thinking), retrieved 2026-12-10)
- Thinking tokens count toward the max_tokens limit for the turn and must leave room for the final response, except in manual-mode interleaved thinking where budget_tokens can exceed max_tokens because the budget spans all thinking blocks within one assistant turn. ([source](https://platform.claude.com/docs/en/build-with-claude/extended-thinking), retrieved 2026-12-10)
- For thinking budgets above 32k tokens, use batch processing to avoid networking issues because thinking beyond 32k tokens produces long-running requests that can hit system timeouts and open-connection limits. ([source](https://platform.claude.com/docs/en/build-with-claude/extended-thinking), retrieved 2026-12-10)
- The usage.output_tokens_details.thinking_tokens field in the response reports how many billed output tokens were internal reasoning, and when streaming this breakdown appears only on the final message_delta event. ([source](https://platform.claude.com/docs/en/build-with-claude/extended-thinking), retrieved 2026-12-10)

### Manage Claude's memory - Claude Code Docs (official)

- CLAUDE.md and CLAUDE.local.md files in the directory hierarchy above the working directory load at launch, while files in subdirectories load on demand. ([source](https://code.claude.com/docs/en/memory.md), retrieved 2026-12-10)
- Each CLAUDE.md file should stay under 200 lines because longer files consume more context and reduce adherence. ([source](https://code.claude.com/docs/en/memory.md), retrieved 2026-12-10)

### Best Practices for Claude Code - Claude Code Docs (official)

- Non-deterministic instructions such as prompts, CLAUDE.md, or skills are read by the Claude model, which decides how to act on them with no guarantee that it will follow the instructions. ([source](https://code.claude.com/docs/en/best-practices.md), retrieved 2026-12-10)
- If Claude still misses a CLAUDE.md instruction despite added emphasis, that instruction belongs in a hook, whereas hooks for mere preferences should be deleted so Claude can decide. ([source](https://code.claude.com/docs/en/best-practices.md), retrieved 2026-12-10)

### Custom instructions with AGENTS.md | ChatGPT Learn (supporting)

- In the Codex home directory (which defaults to ~/.codex unless CODEX_HOME is set), Codex reads AGENTS.override.md if it exists and otherwise reads AGENTS.md, using only the first non-empty file at the global level. ([source](https://learn.chatgpt.com/docs/agent-configuration/agents-md), retrieved 2026-12-10)
- In each directory along the path from the project root to the current working directory, Codex checks for AGENTS.override.md, then AGENTS.md, then fallback names in project_doc_fallback_filenames, including at most one file per directory. ([source](https://learn.chatgpt.com/docs/agent-configuration/agents-md), retrieved 2026-12-10)

### AGENTS.md (supporting)

- When instructions conflict, the AGENTS.md file closest to the edited file wins, and explicit user chat prompts override everything. ([source](https://agents.md/), retrieved 2026-12-10)
- Gemini CLI can be configured to use AGENTS.md in .gemini/settings.json by setting context.fileName to "AGENTS.md". ([source](https://agents.md/), retrieved 2026-12-10)

### Prompt caching - Claude Platform Docs (official)

- Prompt caching covers the full prefix in the order of tools, system, and messages, up to and including the block designated with cache_control. ([source](https://platform.claude.com/docs/en/build-with-claude/prompt-caching), retrieved 2026-12-10)
