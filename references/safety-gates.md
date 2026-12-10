<!-- bscook-generated -->
# Safety Gates

Updated 2026-12-10. V1 is read-only and advisory with no credentials stored in repo artifacts and a required rollback note before any future mutation path.

## Refusal Rules

- Never store API keys, tokens, or credentials in repository files, prompt templates, or transcripts
- Operate in read-only advisory scope in V1 without directly editing production prompts or agent configs
- Require an explicit rollback note before any future mutation to prompt libraries or repository instruction files
- Do not make unsourced claims about model capabilities, undocumented parameters, or provider prompting behavior

## Domain Safety Risks

- Prompt injection and untrusted data overriding system instructions in tool-using agent workflows
- Silent behavioral regressions when porting prompts across Claude, Gemini, and Codex without evaluation coverage
- Sensitive data or API credential leakage through prompt logs, few-shot examples, or shared prompt templates
- Over-permissive coding agent instructions causing unintended file modifications or destructive shell execution

## Provenance and Source Verification Gates

- Keep no credentials, tokens, cookies, or private operator data in repository artifacts.
- Keep V1 strictly read-only; require explicit approval and a rollback plan before any write action.
- Accept external claims only when backed by a fetched source URL, SHA-256 hash, retrieval date, and verbatim quote check.

## Verified Source References Supporting Safety Scope

- Before starting prompt engineering, Anthropic's guide assumes you have a clear definition of success criteria for your use case, ways to empirically test against those criteria, and a first draft prompt to improve. (https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview.md, retrieved 2026-12-10)
- General prompting techniques apply to current Claude models unless a technique explicitly names a specific model. (https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices.md, retrieved 2026-12-10)
- Building a successful LLM-based application starts with clearly defining success criteria and designing evaluations to measure performance against them. (https://platform.claude.com/docs/en/test-and-evaluate/develop-tests.md, retrieved 2026-12-10)
- Providing clear and specific instructions is an effective and efficient way to customize model behavior. (https://aistudio.google.com/docs/prompting-strategies.md, retrieved 2026-12-10)
- Gemini models can be configured to generate responses that adhere to a provided JSON Schema. (https://aistudio.google.com/docs/structured-output.md, retrieved 2026-12-10)
- In the Interactions API, a thought step's required signature field is an encrypted representation of the model's internal reasoning state and is always present, even when the model performs minimal reasoning. (https://aistudio.google.com/docs/thinking.md, retrieved 2026-12-10)
- In Gemini 4 models (gemini-4-carbon, gemini-4-argon, gemini-4-neon, and gemini-4-hydrogen), the 1M-token context window is shared across input, thinking, and output tokens, and the model can generate up to 1M output tokens using long decode. (https://aistudio.google.com/docs/long-context.md, retrieved 2026-12-10)
- It is not safe to assume that the model's text output is present at output[0].content[0].text. (https://developers.openai.com/api/docs/guides/prompt-engineering.md, retrieved 2026-12-10)
- Reasoning models work well for complex problem solving, coding, scientific reasoning, and multi-step agentic workflows, and they are the best models for Codex CLI. (https://developers.openai.com/api/docs/guides/reasoning.md, retrieved 2026-12-10)
- Structured Outputs constrains completed, non-refusal model output to a supplied JSON Schema. (https://developers.openai.com/api/docs/guides/structured-outputs.md, retrieved 2026-12-10)
- Evals are structured tests for measuring a model's performance that help ensure accuracy, performance, and reliability despite the nondeterministic nature of AI systems. (https://developers.openai.com/api/docs/guides/evaluation-best-practices.md, retrieved 2026-12-10)
- Plugins provide ChatGPT and Codex with reusable instructions and connections to tools including Google Drive, Gmail, Slack, and GitHub. (https://learn.chatgpt.com/docs/prompting.md, retrieved 2026-12-10)
- Not every success criterion or failing evaluation is best solved by prompt engineering, as latency and cost can sometimes be improved more easily by choosing a different model. (https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview, retrieved 2026-12-10)
- Tool use, also called function calling, allows Claude to call functions defined by the developer or provided by Anthropic. (https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview, retrieved 2026-12-10)
- Extended thinking in manual mode gives direct control over how much Claude thinks. (https://platform.claude.com/docs/en/build-with-claude/extended-thinking, retrieved 2026-12-10)
- CLAUDE.md and CLAUDE.local.md files in the directory hierarchy above the working directory load at launch, while files in subdirectories load on demand. (https://code.claude.com/docs/en/memory.md, retrieved 2026-12-10)
- Non-deterministic instructions such as prompts, CLAUDE.md, or skills are read by the Claude model, which decides how to act on them with no guarantee that it will follow the instructions. (https://code.claude.com/docs/en/best-practices.md, retrieved 2026-12-10)
- In the Codex home directory (which defaults to ~/.codex unless CODEX_HOME is set), Codex reads AGENTS.override.md if it exists and otherwise reads AGENTS.md, using only the first non-empty file at the global level. (https://learn.chatgpt.com/docs/agent-configuration/agents-md, retrieved 2026-12-10)
- When instructions conflict, the AGENTS.md file closest to the edited file wins, and explicit user chat prompts override everything. (https://agents.md/, retrieved 2026-12-10)
- Prompt caching covers the full prefix in the order of tools, system, and messages, up to and including the block designated with cache_control. (https://platform.claude.com/docs/en/build-with-claude/prompt-caching, retrieved 2026-12-10)
