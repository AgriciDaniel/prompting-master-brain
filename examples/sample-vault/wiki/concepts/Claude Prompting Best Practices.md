---
type: "concept"
title: "Claude Prompting Best Practices"
domain: "Prompting Master Brain"
status: "active"
created: "2026-12-10"
updated: "2026-12-10"
tags:
  - "domain/cross-model-prompt-engineering-system-instructions-structured-ou"
  - "type/concept"
  - "confidence/evidence-based"
confidence: "evidence-based"
related:
  - "[[wiki/concepts/_index|Concepts Hub]]"
  - "[[Index]]"
  - "[[Claim Verification Flow]]"
  - "[[CONVENTIONS]]"
source_urls:
  - "https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices.md"
---

# Claude Prompting Best Practices

Verified claims extracted from https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices.md (src-02).

## Verified Claims

- General prompting techniques apply to current Claude models unless a technique explicitly names a specific model. (src-02, https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices.md)
- Techniques that name a specific model should be treated as measured on that model and tested against your own evaluations before applying them to another model. (src-02, https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices.md)
- When you want Claude to do more than a task strictly requires, you should explicitly request it instead of relying on the model to infer it from vague prompts. (src-02, https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices.md)
- When the order or completeness of steps matters, provide instructions as sequential steps using numbered lists or bullet points. (src-02, https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices.md)
- Explaining the context or motivation behind instructions gives Claude more information about your goals and helps it deliver more targeted responses. (src-02, https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices.md)
- For very long conversations, reminders that were previously placed in prefilled assistant messages should be injected into the user turn. (src-02, https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices.md)
- Claude Opus 4.5 and Claude Opus 4.6 are more responsive to the system prompt than previous models, so prompts designed to reduce undertriggering on tools or skills may now cause overtriggering. (src-02, https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices.md)
- On Claude Fable 5.1 in long agent loops, you should send the parallel-calls instruction as a turn-scoped system message after each round of tool results. (src-02, https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices.md)

## Sources

- `src-02` (official): https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices.md (https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices.md, retrieved 2026-12-10, sha256 `ac9ff0ed1a3c`)

## Related

- [[wiki/concepts/_index|Concepts Hub]]
- [[Index]]
- [[Claim Verification Flow]]
- [[CONVENTIONS]]
