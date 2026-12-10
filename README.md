# Prompting Master Brain

<p align="center">
  <img src="assets/images/cover.svg" alt="Prompting Master Brain: one brain for prompting Claude, Gemini and Codex. The vault's real note graph (60 notes, 526 links) wired to the Claude, OpenAI, Gemini and Obsidian logos." width="100%"/>
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-black" alt="MIT License"/></a>
  <img src="https://img.shields.io/badge/sources-19%20vendor%20sources-black" alt="19 vendor and spec sources"/>
  <img src="https://img.shields.io/badge/works%20with-Claude%20Code%20%C2%B7%20Codex%20%C2%B7%20Gemini%20CLI-black" alt="Works with Claude Code, Codex and Gemini CLI"/>
  <img src="https://img.shields.io/badge/Obsidian-vault-7C3AED" alt="Obsidian vault"/>
</p>

**One brain for prompting Claude, Gemini and ChatGPT / Codex.** Prompting Master Brain is a free, open source prompt engineering knowledge base. It turns the official prompting guides from Anthropic, Google and OpenAI into plain-language playbooks, checklists and ready-to-use prompt templates. Read it yourself, or plug it into your AI agent so it can answer your prompting questions with sources.

- **Write better prompts** for each model, using what each vendor actually recommends.
- **Move prompts between models** without breaking them.
- **Fix prompts that misbehave** with before and after examples.
- **Prove a prompt works** with a simple scoring rubric.

Every claim links to a dated vendor doc or spec. Where the docs say nothing, the brain says "gap" instead of guessing.

## How it works

19 vendor prompting guides and specs go in (12 official docs, 5 vendor practitioner guides, 2 supporting specs). Five plain-language guides come out. Every line below is a real citation from a doc to the guide that uses it.

<p align="center">
  <img src="assets/images/how-it-works.svg" alt="How it works: 19 vendor docs and specs (12 official docs, 5 vendor practitioner guides, 2 supporting specs) from Anthropic, OpenAI, Google and the AGENTS.md spec feed 5 guides (comparison matrix, pattern playbooks, migration checklists, debugging fixes, eval rubric). Each line is a real citation." width="100%"/>
</p>

## What's inside

| Guide | What it helps you do |
|---|---|
| [Cross-Model Prompting Matrix](assets/template-brain/wiki/deliverables/Cross-Model%20Prompting%20Matrix.md) | See how Claude, Gemini and OpenAI differ, side by side, on one page |
| [Prompt Pattern Playbooks](assets/template-brain/wiki/deliverables/Prompt%20Pattern%20Playbooks.md) | Copy six proven prompt templates (system prompts, long documents, coding tasks, JSON output, tools) |
| [Prompt Migration Checklists](assets/template-brain/wiki/deliverables/Prompt%20Migration%20Checklists.md) | Move a prompt from one model to another, step by step |
| [Prompt Debugging and Anti-Patterns](assets/template-brain/wiki/deliverables/Prompt%20Debugging%20and%20Anti-Patterns.md) | Find why a prompt fails and fix it, with 12 before and after rewrites |
| [Prompt Evaluation Rubric](assets/template-brain/wiki/deliverables/Prompt%20Evaluation%20Rubric.md) | Score a prompt out of 20 and decide if it is ready to ship |

Behind these guides sit concept notes for each vendor and a ledger of 19 unique vendor and spec sources (12 official docs, 5 vendor practitioner guides, 2 supporting specs) in [`references/source-ledger.json`](references/source-ledger.json).

## Quick start

Pick the way that fits you. No coding needed for the first two.

### 1. Just read it

Click any guide in the table above. Everything is plain Markdown and reads fine right here on GitHub.

### 2. Open it in Obsidian

1. Download this repo (green **Code** button, then **Download ZIP**) and unzip it.
2. In [Obsidian](https://obsidian.md), choose **Open folder as vault** and pick `assets/template-brain`.
3. Start at **Start Here** or **Cross-Model Prompting Matrix**, and use the graph view to explore.

### 3. Plug it into your AI agent

**Claude Code** (plugin):

```text
/plugin marketplace add AgriciDaniel/prompting-master-brain
/plugin install prompting-master-brain@prompting-master-brain
```

**Claude Code, Codex, Gemini CLI and others** (installer):

```bash
git clone https://github.com/AgriciDaniel/prompting-master-brain.git
cd prompting-master-brain
./install.sh --target claude    # or: codex, gemini, all
```

Prefer not to install anything? Open the downloaded folder in your agent and start asking. The `AGENTS.md`, `CLAUDE.md` and `GEMINI.md` files tell it how to use the brain.

## Prompts to use with your agent

Copy one of these into Claude Code, Codex, Gemini CLI or any agent that can read the folder.

**Learn the differences**

```text
Use the Prompting Master Brain. What are the 3 biggest differences between
prompting Claude and Gemini? Cite the notes and official sources you used.
```

**Fix a prompt**

```text
Use the Prompting Master Brain's "Prompt Debugging and Anti-Patterns" guide.
Here is my prompt: <paste your prompt>
Tell me which anti-patterns it has, then rewrite it.
```

**Move a prompt to another model**

```text
I'm moving this prompt from ChatGPT to Claude: <paste your prompt>
Walk me through the Prompting Master Brain's migration checklist one item at a
time, and give me the finished Claude version at the end.
```

**Check if a prompt is ready**

```text
Score my prompt with the Prompting Master Brain's "Prompt Evaluation Rubric".
Show the score for each of the 10 criteria and tell me if it's ready to ship.
<paste your prompt>
```

**Write a coding task for an agent**

```text
Turn this request into a Codex task brief using Pattern 3 from the Prompting
Master Brain playbooks: <describe what you want built or fixed>
```

**Fix agent instruction files**

```text
My CLAUDE.md (or AGENTS.md) rules keep getting ignored. What does the
Prompting Master Brain recommend? Review my file: <paste it>
```

The agent answers from the brain first, cites the note and official link, and tells you plainly when the brain has no data.

Here is what that looks like with a real question and the brain's real answer:

<p align="center">
  <img src="assets/images/example-answer.svg" alt="Example: you ask what the 3 biggest differences are between prompting Claude and Gemini. The brain answers with 3 points (long documents, reasoning, level of detail), each citing its official source." width="100%"/>
</p>

## Prompt examples from the brain

A taste of the 12 fixes in the debugging guide:

**Ask for the extra effort (Claude)**

```text
Before: Build a pricing page.
After:  Build a pricing page with three tiers, a monthly and yearly toggle,
        an FAQ, and hover states. Go beyond a basic layout.
```

Why: Claude does what you ask. If you want more than the minimum, say so.

**Say why, not just what (Claude)**

```text
Before: Never use tables.
After:  Avoid tables: this text is read aloud by a screen reader, so use short
        paragraphs instead.
```

Why: a reason helps the model apply the rule in the right situations.

**Put the question last (Gemini)**

```text
Before: Summarize the risks in the contract below. <80 pages of contract>
After:  <80 pages of contract> Summarize the risks in the contract above.
```

Why: Google recommends giving long context first and the instruction at the end.

**Give Codex what it needs (Codex)**

```text
Goal:        Login returns 500 after a password reset. Make it succeed.
Where:       src/auth/
Repro:       Run the password reset test in tests/auth.
Constraints: Do not change the session schema.
Verify:      The auth test suite passes.
```

Why: OpenAI's Codex guide says repro steps and constraints matter more than a vague description.

## Can I trust it?

- **Primary vendor sources only.** 19 dated vendor docs and specs (12 official docs, 5 vendor practitioner guides, 2 supporting specs) from Anthropic, Google, OpenAI and AGENTS.md, each with a retrieval date and SHA-256 checksum.
- **Gaps are marked.** If no official doc covers something, the matrix says "Gap" rather than inventing an answer.
- **Dated.** Sources were retrieved on 2026-12-10. AI models change fast, so the brain is meant to be refreshed monthly and after major model releases.
- **Read-only.** It gives advice. It never changes your accounts, files or prompts on its own.

## FAQ

**Do I need to know how to code?**
No. You can read the guides on GitHub or in Obsidian, or ask your AI agent to use them for you.

**Which models does it cover?**
Anthropic Claude (including Claude Code), Google Gemini (including Gemini CLI) and OpenAI GPT models (including ChatGPT and Codex).

**Is it free?**
Yes. MIT license. Use it, change it, share it.

**What is a "brain"?**
An [Obsidian](https://obsidian.md) vault of linked Markdown notes, plus instructions that let AI agents read it and answer with citations.

<details>
<summary><b>For developers: CLI, building your own vault, and release checks</b></summary>

### Install the CLI

```bash
python3 -m pip install -e .
prompting-master-brain demo
```

### Build a vault from your own material

```bash
prompting-master-brain new acme --client-name "Acme Co" --owner "Your Name" --out-dir ~/prompting-master-brain-vaults
prompting-master-brain ingest --vault ~/prompting-master-brain-vaults/acme --file my-system-prompt.md
prompting-master-brain synthesize --vault ~/prompting-master-brain-vaults/acme
prompting-master-brain visuals --vault ~/prompting-master-brain-vaults/acme
prompting-master-brain report --vault ~/prompting-master-brain-vaults/acme --html-only
prompting-master-brain next --vault ~/prompting-master-brain-vaults/acme
```

### Repository layout

- `assets/template-brain/`: the Obsidian vault (guides, concept notes, workflows).
- `SKILL.md`, `agents/`, `scripts/`: the agent skill and its tools.
- `references/`: source ledger, claim ledger, adapter manifest.
- `examples/sample-vault/`: a demo vault rebuilt from fixtures on every CI run.

### Verify

```bash
python3 -m compileall scripts prompting_master_brain tests
python3 tests/test_pipeline.py
python3 scripts/audit_brain.py --require market-ready
python3 scripts/package_release.py --version 0.2.0
```

Release packaging scans for secrets, local paths, symlinks and unsafe ZIP entries before writing `dist/RELEASE_MANIFEST.json` and `dist/SHA256SUMS`. See [`docs/OPERATOR_KIT.md`](docs/OPERATOR_KIT.md) and [`docs/PRODUCT_BOUNDARIES.md`](docs/PRODUCT_BOUNDARIES.md) for the full operating model.

</details>

## Contributing

Found a newer official doc, or a claim that changed? Open an issue or pull request with the source link. See [CONTRIBUTING.md](CONTRIBUTING.md).

## Maturity and MCP Access

- **Maturity**: `market-ready` (100/100 `brainstein audit`, 51/51 `SSS+` `brainstein audit-brain`, 19 vendor and spec sources (12 official docs, 5 vendor practitioner guides, 2 supporting specs) retrieved 2026-12-10, 119 claim-ledger rows, 0 open blockers; the 12 domain declarative evals in `tests/eval_suite.json` are currently `automated` and pending human review).
- **Read-only MCP 2.0 server**: Connect any MCP client (Claude Code, Codex, Antigravity) to `scripts/brain_mcp_server.py` (5 read-only tools plus skills and resources). Setup snippets live in [`references/mcp-connect.md`](references/mcp-connect.md).

## License

[MIT](LICENSE) © 2026 Daniel Agrici. Built with Brainstein.

Claude, Gemini, ChatGPT, Codex and Obsidian are trademarks of their owners. This project is independent and not affiliated with Anthropic, Google, OpenAI or Obsidian. See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
