<!-- bscook-generated -->
# Source Map

Verified source inventory updated 2026-12-10.

## Operator Raw Sources

- Existing system prompts, prompt templates, and CLAUDE.md or AGENTS.md instruction files
- Failed model transcripts, tool-call traces, and structured output validation errors
- Evaluation datasets, golden test cases, and cross-model comparison scorecards

## Target Enrichment Sources

- Anthropic Claude official prompting best practices, tool use, and extended thinking documentation
- Google Gemini API official prompt design strategies, structured outputs, and context caching guides
- OpenAI Codex and GPT prompting guides, function calling docs, and agent instruction references
- Vendor release notes, model migration guides, and prompt evaluation cookbooks from Anthropic, Google, and OpenAI

## Verified External Sources

| ID | Title | Type | URL | Retrieved | Verified Claims | SHA-256 |
|---|---|---|---|---:|---:|---|
| src-01 | https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview.md | official | https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview.md | 2026-12-10 | 4 | `0dcdf2155778c9ac` |
| src-02 | https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices.md | official | https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices.md | 2026-12-10 | 8 | `ac9ff0ed1a3c35ce` |
| src-03 | https://platform.claude.com/docs/en/test-and-evaluate/develop-tests.md | official | https://platform.claude.com/docs/en/test-and-evaluate/develop-tests.md | 2026-12-10 | 8 | `2d12346e7cdccb04` |
| src-04 | https://aistudio.google.com/docs/prompting-strategies.md | practitioner | https://aistudio.google.com/docs/prompting-strategies.md | 2026-12-10 | 8 | `c954cedb1648f9a5` |
| src-05 | https://aistudio.google.com/docs/structured-output.md | practitioner | https://aistudio.google.com/docs/structured-output.md | 2026-12-10 | 8 | `bd61e54eb7000fa3` |
| src-06 | https://aistudio.google.com/docs/thinking.md | practitioner | https://aistudio.google.com/docs/thinking.md | 2026-12-10 | 8 | `7d4faa82a89444dd` |
| src-07 | https://aistudio.google.com/docs/long-context.md | practitioner | https://aistudio.google.com/docs/long-context.md | 2026-12-10 | 8 | `1ce558f4952ab696` |
| src-08 | https://developers.openai.com/api/docs/guides/prompt-engineering.md | official | https://developers.openai.com/api/docs/guides/prompt-engineering.md | 2026-12-10 | 8 | `47208a1a8a02afe5` |
| src-09 | https://developers.openai.com/api/docs/guides/reasoning.md | official | https://developers.openai.com/api/docs/guides/reasoning.md | 2026-12-10 | 8 | `2b8039fe4e89b51f` |
| src-10 | https://developers.openai.com/api/docs/guides/structured-outputs.md | official | https://developers.openai.com/api/docs/guides/structured-outputs.md | 2026-12-10 | 8 | `c602eab36b0bb5aa` |
| src-11 | https://developers.openai.com/api/docs/guides/evaluation-best-practices.md | official | https://developers.openai.com/api/docs/guides/evaluation-best-practices.md | 2026-12-10 | 8 | `443b889340266111` |
| src-12 | https://learn.chatgpt.com/docs/prompting.md | practitioner | https://learn.chatgpt.com/docs/prompting.md | 2026-12-10 | 8 | `aa8ad7c7b3c5ca9f` |
| src-13 | Prompt engineering overview - Claude Platform Docs | official | https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview | 2026-12-10 | 5 | `1fecafa5c34a1067` |
| src-14 | Tool use with Claude - Claude Platform Docs | official | https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview | 2026-12-10 | 8 | `635cdf44fe419499` |
| src-15 | Extended thinking - Claude Platform Docs | official | https://platform.claude.com/docs/en/build-with-claude/extended-thinking | 2026-12-10 | 8 | `5c627282e3b7557b` |
| src-18 | Manage Claude's memory - Claude Code Docs | official | https://code.claude.com/docs/en/memory.md | 2026-12-10 | 2 | `1904f68379976bca` |
| src-19 | Best Practices for Claude Code - Claude Code Docs | official | https://code.claude.com/docs/en/best-practices.md | 2026-12-10 | 2 | `8ca43e1afe7fed3b` |
| src-20 | Custom instructions with AGENTS.md \| ChatGPT Learn | supporting | https://learn.chatgpt.com/docs/agent-configuration/agents-md | 2026-12-10 | 2 | `2aa19e3364262c13` |
| src-21 | AGENTS.md | supporting | https://agents.md/ | 2026-12-10 | 2 | `eac385f2125aece0` |
| src-23 | Prompt caching - Claude Platform Docs | official | https://platform.claude.com/docs/en/build-with-claude/prompt-caching | 2026-12-10 | 1 | `5550db94dca30cfc` |

## Source-to-Claim Traceability

- [src-01] Before starting prompt engineering, Anthropic's guide assumes you have a clear definition of success criteria for your use case, ways to empirically test against those criteria, and a first draft prompt to improve. (https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview.md)
- [src-01] Not every success criterion or failing evaluation is best solved by prompt engineering; for example, latency and cost can sometimes be improved more easily by choosing a different model. (https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview.md)
- [src-01] Anthropic's Prompting best practices documentation covers prompting techniques including clarity, examples, XML structuring, role prompting, thinking, and prompt chaining. (https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview.md)
- [src-01] The GitHub interactive prompting tutorial was written for Claude 3 models, so users should follow Prompting best practices where the two differ. (https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview.md)
- [src-02] General prompting techniques apply to current Claude models unless a technique explicitly names a specific model. (https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices.md)
- [src-02] Techniques that name a specific model should be treated as measured on that model and tested against your own evaluations before applying them to another model. (https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices.md)
- [src-02] When you want Claude to do more than a task strictly requires, you should explicitly request it instead of relying on the model to infer it from vague prompts. (https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices.md)
- [src-02] When the order or completeness of steps matters, provide instructions as sequential steps using numbered lists or bullet points. (https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices.md)
- [src-02] Explaining the context or motivation behind instructions gives Claude more information about your goals and helps it deliver more targeted responses. (https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices.md)
- [src-02] For very long conversations, reminders that were previously placed in prefilled assistant messages should be injected into the user turn. (https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices.md)
- [src-02] Claude Opus 4.5 and Claude Opus 4.6 are more responsive to the system prompt than previous models, so prompts designed to reduce undertriggering on tools or skills may now cause overtriggering. (https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices.md)
- [src-02] On Claude Fable 5.1 in long agent loops, you should send the parallel-calls instruction as a turn-scoped system message after each round of tool results. (https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices.md)
- [src-03] Building a successful LLM-based application starts with clearly defining success criteria and designing evaluations to measure performance against them. (https://platform.claude.com/docs/en/test-and-evaluate/develop-tests.md)
- [src-03] Success metrics should not be unrealistic for current frontier model capabilities. (https://platform.claude.com/docs/en/test-and-evaluate/develop-tests.md)
- [src-03] Most use cases need multidimensional evaluation along several success criteria. (https://platform.claude.com/docs/en/test-and-evaluate/develop-tests.md)
- [src-03] Evaluation questions should be structured to allow automated grading such as multiple-choice, string match, code-graded, or LLM-graded methods. (https://platform.claude.com/docs/en/test-and-evaluate/develop-tests.md)
- [src-03] More evaluation questions with slightly lower signal automated grading are better than fewer questions with high-quality human hand-graded evals. (https://platform.claude.com/docs/en/test-and-evaluate/develop-tests.md)
- [src-03] It is generally best practice to evaluate outputs with a different model from the one used to generate the evaluated output. (https://platform.claude.com/docs/en/test-and-evaluate/develop-tests.md)
- [src-03] Binary classification determines whether an input belongs to one of two classes. (https://platform.claude.com/docs/en/test-and-evaluate/develop-tests.md)
- [src-03] LLM-based binary classification can account for context and identify subtle or implicit forms of PHI that rule-based systems might miss. (https://platform.claude.com/docs/en/test-and-evaluate/develop-tests.md)
- [src-04] Providing clear and specific instructions is an effective and efficient way to customize model behavior. (https://aistudio.google.com/docs/prompting-strategies.md)
- [src-04] Prompt inputs can be a question input, a task input, an entity input, or a partial completion input. (https://aistudio.google.com/docs/prompting-strategies.md)
- [src-04] While simple JSON response objects can be formatted using prompts, Gemini API's structured output feature is recommended when specifying a more complex JSON Schema. (https://aistudio.google.com/docs/prompting-strategies.md)
- [src-04] Prompts can specify constraints on reading the prompt or generating a response by telling the model what to do and not to do. (https://aistudio.google.com/docs/prompting-strategies.md)
- [src-04] Instructions can specify the response format, such as a table, bulleted list, elevator pitch, keywords, sentence, or paragraph. (https://aistudio.google.com/docs/prompting-strategies.md)
- [src-04] By default, Gemini 3 models provide direct and efficient answers, so a more conversational or detailed response must be explicitly requested in the instructions. (https://aistudio.google.com/docs/prompting-strategies.md)
- [src-04] When supplying large amounts of context such as documents or code, supply all the context first and place specific instructions or questions at the very end of the prompt. (https://aistudio.google.com/docs/prompting-strategies.md)
- [src-04] Gemini 3 and 4 series models automatically generate internal thinking text to improve reasoning performance, so it is generally not necessary to have the model outline, plan, or detail reasoning steps in the returned response itself. (https://aistudio.google.com/docs/prompting-strategies.md)
- [src-05] Gemini models can be configured to generate responses that adhere to a provided JSON Schema. (https://aistudio.google.com/docs/structured-output.md)
- [src-05] Structured outputs are ideal for agentic workflows that generate structured inputs for tools or APIs. (https://aistudio.google.com/docs/structured-output.md)
- [src-05] In addition to JSON Schema in the REST API, the Google GenAI SDKs support defining schemas with Pydantic in Python and Zod in JavaScript. (https://aistudio.google.com/docs/structured-output.md)
- [src-05] For yes/no probabilities, single-select choices, or rubric scores with calibrated confidence and zero output tokens, use the Gemini Decision 1 model with the Decisions API. (https://aistudio.google.com/docs/structured-output.md)
- [src-05] In the Python GenAI SDK, structured output is configured with response_format specifying type as text, mime_type as application/json, and schema from Recipe.model_json_schema(). (https://aistudio.google.com/docs/structured-output.md)
- [src-05] To generate a JSON object, configure response_format with an object (or an array containing an object) of type text, set its mime_type to application/json, and provide the schema in the schema field. (https://aistudio.google.com/docs/structured-output.md)
- [src-05] To allow a property to be null in Gemini structured output schemas, include "null" in the type array. (https://aistudio.google.com/docs/structured-output.md)
- [src-05] The keywords minLength, maxLength, minProperties, maxProperties, uniqueItems, contains, minContains, and maxContains (and their snake_case variants) are not enforced by the constrained decoding grammar engine, and the API automatically strips and ignores them during request normalization rather than returning an error. (https://aistudio.google.com/docs/structured-output.md)
- [src-06] In the Interactions API, a thought step's required signature field is an encrypted representation of the model's internal reasoning state and is always present, even when the model performs minimal reasoning. (https://aistudio.google.com/docs/thinking.md)
- [src-06] In the generateContent API, there are no dedicated thought blocks. (https://aistudio.google.com/docs/thinking.md)
- [src-06] In the Interactions API, signatures are limited exclusively to thought steps or built-in tool steps like google_search_call and google_search_result, and they never appear on user inputs, model outputs, or standard function calls. (https://aistudio.google.com/docs/thinking.md)
- [src-06] By default in the Interactions API, only the final output is returned, and thought summaries can be enabled with thinking_summaries. (https://aistudio.google.com/docs/thinking.md)
- [src-06] When background=False, the default max_output_tokens cap is 65,536 tokens, with a single foreground hop generating up to 65,536 tokens for streaming calls and non-streaming calls on gemini-4-neon and gemini-4-hydrogen, or up to 32,768 tokens for non-streaming calls on gemini-4-carbon and gemini-4-argon. (https://aistudio.google.com/docs/thinking.md)
- [src-06] To allow Gemini 4 to reason and generate beyond 65,536 tokens up to 1,048,576 tokens, configure max_output_tokens greater than 65,536 with background=True or client-side continuation. (https://aistudio.google.com/docs/thinking.md)
- [src-06] In stateless mode, you should not remove or modify thought blocks from the conversation history because they contain the signatures required for the model to continue its reasoning. (https://aistudio.google.com/docs/thinking.md)
- [src-06] When thinking is turned on, response pricing is the sum of output tokens and thinking tokens, and the total generated thinking tokens are reported in the total_thought_tokens field. (https://aistudio.google.com/docs/thinking.md)
- [src-07] In Gemini 4 models (gemini-4-carbon, gemini-4-argon, gemini-4-neon, and gemini-4-hydrogen), the 1M-token context window is shared across input, thinking, and output tokens, and the model can generate up to 1M output tokens using long decode. (https://aistudio.google.com/docs/long-context.md)
- [src-07] If input tokens plus max_output_tokens exceed 1,048,576 tokens, the API automatically caps the output limit to the remaining space in the context window (1,048,576 minus input tokens). (https://aistudio.google.com/docs/long-context.md)
- [src-07] Earlier Gemini 3 and 2.5 models use separate 1M input and 64K output budgets. (https://aistudio.google.com/docs/long-context.md)
- [src-07] The many-shot in-context learning approach has been shown to perform similarly to models fine-tuned for a specific task. (https://aistudio.google.com/docs/long-context.md)
- [src-07] Context caching makes high input token many-shot workloads more economically feasible and can provide lower latency in some cases. (https://aistudio.google.com/docs/long-context.md)
- [src-07] On Gemini 4 models, implicit caching activates once a shared prompt prefix reaches 4,096 tokens, giving matching prefixes a 95% input token discount with no storage fees and no cache lifecycle code. (https://aistudio.google.com/docs/long-context.md)
- [src-07] To optimize context caching with reusable files, upload them once with the Files API, place them before the variable query text, and keep their order fixed across turns. (https://aistudio.google.com/docs/long-context.md)
- [src-07] Gemini 3 and Gemini 2.5 models also support explicit caching on generateContent when a custom TTL with prorated storage billing is needed. (https://aistudio.google.com/docs/long-context.md)
- [src-08] It is not safe to assume that the model's text output is present at output[0].content[0].text. (https://developers.openai.com/api/docs/guides/prompt-engineering.md)
- [src-08] GPT models are fast, cost-efficient, and highly intelligent, but they benefit from more explicit instructions on how to accomplish tasks. (https://developers.openai.com/api/docs/guides/prompt-engineering.md)
- [src-08] OpenAI recommends pinning production applications to specific model snapshots, such as gpt-4.1-2025-04-14, to ensure consistent behavior. (https://developers.openai.com/api/docs/guides/prompt-engineering.md)
- [src-08] OpenAI recommends building tests and evaluation suites that measure prompt behavior to monitor performance while iterating or when changing and upgrading model versions. (https://developers.openai.com/api/docs/guides/prompt-engineering.md)
- [src-08] The instructions parameter gives the model high-level behavioral guidance including tone, goals, and examples of correct responses, and these instructions take priority over user messages in input. (https://developers.openai.com/api/docs/guides/prompt-engineering.md)
- [src-08] Put reusable instructions in the first developer message in the Responses input array or the Chat Completions messages array. (https://developers.openai.com/api/docs/guides/prompt-engineering.md)
- [src-08] Few-shot learning lets you steer a large language model toward a new task by including a handful of input/output examples in the prompt rather than fine-tuning the model. (https://developers.openai.com/api/docs/guides/prompt-engineering.md)
- [src-08] Models have different context window sizes from the low 100k range up to one million tokens for newer GPT-4.1 models. (https://developers.openai.com/api/docs/guides/prompt-engineering.md)
- [src-09] Reasoning models work well for complex problem solving, coding, scientific reasoning, and multi-step agentic workflows, and they are the best models for Codex CLI. (https://developers.openai.com/api/docs/guides/reasoning.md)
- [src-09] Supported reasoning.effort values are model-dependent and can include none, minimal, low, medium, high, xhigh, and max, with lower effort favoring speed and lower token usage and higher effort providing higher quality responses. (https://developers.openai.com/api/docs/guides/reasoning.md)
- [src-09] GPT-6.2 Astra and GPT-6.2 Sol reject requests that set reasoning.effort in Responses or reasoning_effort in Chat Completions to none. (https://developers.openai.com/api/docs/guides/reasoning.md)
- [src-09] Function calling should use the Responses API because Chat Completions does not support function calling with GPT-6 Astra or GPT-6.1 Sol. (https://developers.openai.com/api/docs/guides/reasoning.md)
- [src-09] Reasoning effort defaults are model-dependent rather than universal, and gpt-5.5 defaults to medium reasoning effort. (https://developers.openai.com/api/docs/guides/reasoning.md)
- [src-09] To get faster time to first visible token in latency-sensitive applications, ask the model to generate a short preamble before continuing with deeper reasoning. (https://developers.openai.com/api/docs/guides/reasoning.md)
- [src-09] Reasoning mode and reasoning effort are independent, with mode selecting standard or pro execution and reasoning.effort controlling how much reasoning the model applies within that mode. (https://developers.openai.com/api/docs/guides/reasoning.md)
- [src-09] Models released before GPT-5.6 default to carrying over input and output tokens without rendering earlier reasoning in multi-step conversations, whereas GPT-5.6 models default to rendering available earlier reasoning, and reasoning.context selects either behavior on supported models. (https://developers.openai.com/api/docs/guides/reasoning.md)
- [src-10] Structured Outputs constrains completed, non-refusal model output to a supplied JSON Schema. (https://developers.openai.com/api/docs/guides/structured-outputs.md)
- [src-10] Applications using Structured Outputs must still handle refusals, incomplete responses, and API errors, and validate business rules that the schema does not express. (https://developers.openai.com/api/docs/guides/structured-outputs.md)
- [src-10] With Structured Outputs, safety-based model refusals are programmatically detectable. (https://developers.openai.com/api/docs/guides/structured-outputs.md)
- [src-10] Alongside JSON Schema in the REST API, the OpenAI Python and JavaScript libraries let developers define object schemas with pydantic.BaseModel and z.object respectively. (https://developers.openai.com/api/docs/guides/structured-outputs.md)
- [src-10] While both Structured Outputs and JSON mode ensure valid JSON is produced, only Structured Outputs ensure schema adherence. (https://developers.openai.com/api/docs/guides/structured-outputs.md)
- [src-10] Both Structured Outputs and JSON mode are supported in the Responses API, Chat Completions API, Assistants API, Fine-tuning API, and Batch API. (https://developers.openai.com/api/docs/guides/structured-outputs.md)
- [src-10] Structured Outputs with response_format using type json_schema is only supported with the gpt-4o-mini, gpt-4o-mini-2024-07-18, and gpt-4o-2024-08-06 model snapshots and later. (https://developers.openai.com/api/docs/guides/structured-outputs.md)
- [src-10] Structured Outputs via response_format are more suitable when indicating a structured schema for when the model responds to the user, rather than when the model calls a tool. (https://developers.openai.com/api/docs/guides/structured-outputs.md)
- [src-11] Evals are structured tests for measuring a model's performance that help ensure accuracy, performance, and reliability despite the nondeterministic nature of AI systems. (https://developers.openai.com/api/docs/guides/evaluation-best-practices.md)
- [src-11] Numerical eval scores are often between 0 and 1, and automated metrics should be combined with human judgment to ensure the right questions are answered. (https://developers.openai.com/api/docs/guides/evaluation-best-practices.md)
- [src-11] Using "it seems like it's working" as an evaluation strategy or waiting until shipping before implementing evals is an anti-pattern called vibe-based evals. (https://developers.openai.com/api/docs/guides/evaluation-best-practices.md)
- [src-11] Continuous evaluation (CE) runs evals on every change, monitors an application to identify new cases of nondeterminism, and grows the eval set over time. (https://developers.openai.com/api/docs/guides/evaluation-best-practices.md)
- [src-11] Because LLMs are better at discriminating between options, evaluations should focus on pairwise comparisons, classification, or scoring against specific criteria instead of open-ended generation. (https://developers.openai.com/api/docs/guides/evaluation-best-practices.md)
- [src-11] Workflows do not introduce new elements of nondeterminism, but they involve multiple underlying model interactions that can be evaluated in isolation. (https://developers.openai.com/api/docs/guides/evaluation-best-practices.md)
- [src-11] An agent combines instructions and a set of tools to dynamically select which tool to use, introducing a new opportunity for nondeterminism. (https://developers.openai.com/api/docs/guides/evaluation-best-practices.md)
- [src-11] Tool selection evaluations test whether an agent can select the correct tool to use. (https://developers.openai.com/api/docs/guides/evaluation-best-practices.md)
- [src-12] Plugins provide ChatGPT and Codex with reusable instructions and connections to tools including Google Drive, Gmail, Slack, and GitHub. (https://learn.chatgpt.com/docs/prompting.md)
- [src-12] Preferences that apply across chats should be placed in Settings > Personalization as custom instructions, while details relevant only to the current chat should stay in the prompt. (https://learn.chatgpt.com/docs/prompting.md)
- [src-12] In Codex CLI, pressing Enter while Codex is working steers the current turn, whereas pressing Tab queues the message for the next turn. (https://learn.chatgpt.com/docs/prompting.md)
- [src-12] A useful Codex prompt specifies the desired behavior, points to the relevant code or reproduction steps, preserves important constraints, and states how to verify the change. (https://learn.chatgpt.com/docs/prompting.md)
- [src-12] For a multi-step task, entering /plan in the app composer instructs Codex to investigate and propose an approach before making edits. (https://learn.chatgpt.com/docs/prompting.md)
- [src-12] The Codex IDE extension automatically includes open files as context, whereas in the CLI users should mention paths explicitly or attach files using /mention and @ path autocomplete. (https://learn.chatgpt.com/docs/prompting.md)
- [src-12] Codex executes local commands inside a sandbox that restricts file and network access, and follows the user's approval policy before crossing that boundary. (https://learn.chatgpt.com/docs/prompting.md)
- [src-12] When prompting Codex to fix a bug, providing reproduction steps and constraints matters more than giving a high-level description. (https://learn.chatgpt.com/docs/prompting.md)
- [src-13] Not every success criterion or failing evaluation is best solved by prompt engineering, as latency and cost can sometimes be improved more easily by choosing a different model. (https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview)
- [src-13] The Prompting best practices reference covers all prompting techniques, including clarity, examples, XML structuring, role prompting, thinking, and prompt chaining. (https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview)
- [src-13] Users who do not have a first draft prompt can generate one using the metaprompt recipe from the Claude Cookbook. (https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview)
- [src-13] The prompt engineering guide focuses on success criteria that are controllable through prompt engineering. (https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview)
- [src-13] The GitHub prompting tutorial was written for Claude 3 models, so users should follow Prompting best practices where the two differ. (https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview)
- [src-14] Tool use, also called function calling, allows Claude to call functions defined by the developer or provided by Anthropic. (https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview)
- [src-14] To have Claude call a user-defined function, pass a tool with an input_schema and execute the call when Claude returns a tool_use block. (https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview)
- [src-14] Client tools, which include user-defined tools and tools with Anthropic-defined schemas such as bash and text_editor, run in the user's application. (https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview)
- [src-14] When invoking client tools, Claude responds with stop_reason "tool_use" and one or more tool_use blocks, after which the application runs the operation and sends back a tool_result. (https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview)
- [src-14] Server tools such as web_search, web_fetch, code_execution, and tool_search run on Anthropic's infrastructure and return results directly without client-side execution handling, unless Claude calls the tool in the same group of parallel tool calls as a client tool. (https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview)
- [src-14] With the default tool_choice of {"type": "auto"}, Claude decides on each turn whether to call a tool or respond directly. (https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview)
- [src-14] To require a tool call rather than rely on prompting, set tool_choice. (https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview)
- [src-14] For Anthropic-schema client tools, Anthropic publishes the schema and trains Claude on it, while the application still runs each call and returns the tool_result. (https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview)
- [src-15] Extended thinking in manual mode gives direct control over how much Claude thinks. (https://platform.claude.com/docs/en/build-with-claude/extended-thinking)
- [src-15] In manual mode, you set a thinking token budget on each request with thinking: {type: "enabled", budget_tokens: N}, and Claude thinks against that budget before starting its final answer. (https://platform.claude.com/docs/en/build-with-claude/extended-thinking)
- [src-15] Manual mode is useful when a workload requires predictable latency or precise control over thinking costs. (https://platform.claude.com/docs/en/build-with-claude/extended-thinking)
- [src-15] Extended thinking availability for each model, including models where extended thinking is the only mode, is listed in the per-model configuration table. (https://platform.claude.com/docs/en/build-with-claude/extended-thinking)
- [src-15] In the Python Messages API, extended thinking can be configured with thinking={"type": "enabled", "budget_tokens": 10000}. (https://platform.claude.com/docs/en/build-with-claude/extended-thinking)
- [src-15] Thinking tokens count toward the max_tokens limit for the turn and must leave room for the final response, except in manual-mode interleaved thinking where budget_tokens can exceed max_tokens because the budget spans all thinking blocks within one assistant turn. (https://platform.claude.com/docs/en/build-with-claude/extended-thinking)
- [src-15] For thinking budgets above 32k tokens, use batch processing to avoid networking issues because thinking beyond 32k tokens produces long-running requests that can hit system timeouts and open-connection limits. (https://platform.claude.com/docs/en/build-with-claude/extended-thinking)
- [src-15] The usage.output_tokens_details.thinking_tokens field in the response reports how many billed output tokens were internal reasoning, and when streaming this breakdown appears only on the final message_delta event. (https://platform.claude.com/docs/en/build-with-claude/extended-thinking)
- [src-18] CLAUDE.md and CLAUDE.local.md files in the directory hierarchy above the working directory load at launch, while files in subdirectories load on demand. (https://code.claude.com/docs/en/memory.md)
- [src-18] Each CLAUDE.md file should stay under 200 lines because longer files consume more context and reduce adherence. (https://code.claude.com/docs/en/memory.md)
- [src-19] Non-deterministic instructions such as prompts, CLAUDE.md, or skills are read by the Claude model, which decides how to act on them with no guarantee that it will follow the instructions. (https://code.claude.com/docs/en/best-practices.md)
- [src-19] If Claude still misses a CLAUDE.md instruction despite added emphasis, that instruction belongs in a hook, whereas hooks for mere preferences should be deleted so Claude can decide. (https://code.claude.com/docs/en/best-practices.md)
- [src-20] In the Codex home directory (which defaults to ~/.codex unless CODEX_HOME is set), Codex reads AGENTS.override.md if it exists and otherwise reads AGENTS.md, using only the first non-empty file at the global level. (https://learn.chatgpt.com/docs/agent-configuration/agents-md)
- [src-20] In each directory along the path from the project root to the current working directory, Codex checks for AGENTS.override.md, then AGENTS.md, then fallback names in project_doc_fallback_filenames, including at most one file per directory. (https://learn.chatgpt.com/docs/agent-configuration/agents-md)
- [src-21] When instructions conflict, the AGENTS.md file closest to the edited file wins, and explicit user chat prompts override everything. (https://agents.md/)
- [src-21] Gemini CLI can be configured to use AGENTS.md in .gemini/settings.json by setting context.fileName to "AGENTS.md". (https://agents.md/)
- [src-23] Prompt caching covers the full prefix in the order of tools, system, and messages, up to and including the block designated with cache_control. (https://platform.claude.com/docs/en/build-with-claude/prompt-caching)
