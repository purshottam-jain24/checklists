# checklists

Markdown rules and checklists that make AI coding agents work **consistently, safely and completely** on any project: web, mobile, desktop, games, backend/API, libraries, CLIs.

Works with any AI: Claude Code, Cursor, Copilot, Codex, Windsurf, Gemini CLI, ChatGPT, or local models (Ollama, LM Studio, llama.cpp). No cloud APIs required. No telemetry. Just Markdown.

## Repository Structure

```
ai-rules/                    ← the kit: copy its contents into your project
├── AGENTS.md                Main guide for agents: core rules, task types, bootstrap, workflow
├── CLAUDE.md                Makes Claude Code load AGENTS.md automatically
├── README.md                Setup and daily use
└── docs/ai/
    ├── PROJECT.md  RULES.md  GIT.md  REPO.md  FEATURES.md  CODE_REVIEW.md  DESIGN.md
    ├── API.md  DATABASE.md  SECURITY.md  PERFORMANCE.md  TESTING.md  LAUNCH.md  INCIDENTS.md
    └── checklists/          Exhaustive audit checklists, opened on demand
```

It works in two layers:

| Layer | What it is | When the agent reads it |
|---|---|---|
| **Rule files** (`AGENTS.md`, `docs/ai/*.md`) | Short, binding rules: ask don't guess, one feature at a time, no deleting or database access without permission, clean git flow, design system, living docs | Every session / every matching task |
| **Checklists** (`docs/ai/checklists/`) | Long, exhaustive checklists for audits and deep reviews | Only when an audit or deep task needs one |

When they disagree, the rule files win.

## Quick Start: Use the Rule Kit in Your Project

1. Copy `ai-rules/AGENTS.md`, `ai-rules/CLAUDE.md` and `ai-rules/docs/ai/` into the **root** of your project.
2. Tell your agent: **"Read AGENTS.md and run the bootstrap."**
3. The agent scans your code, shows a summary, asks a few questions, and fills in the project details.
4. From then on, it follows the rules and saves new rules you give it (*"From now on, buttons are fully rounded"*).

Full guide: [ai-rules/README.md](ai-rules/README.md).

## The Checklists

All in [`ai-rules/docs/ai/checklists/`](ai-rules/docs/ai/checklists/). Which one to use and the audit protocol: [checklists/README.md](ai-rules/docs/ai/checklists/README.md).

| Checklist | Use it when you want to... |
|---|---|
| [codebase-analysis.md](ai-rules/docs/ai/checklists/codebase-analysis.md) | Understand an unfamiliar codebase from scratch |
| [documentation.md](ai-rules/docs/ai/checklists/documentation.md) | Generate onboarding docs for a new developer |
| [api-design.md](ai-rules/docs/ai/checklists/api-design.md) | Design or review an HTTP/GraphQL/RPC API |
| [database.md](ai-rules/docs/ai/checklists/database.md) | Review schema, indexes, migrations and data integrity |
| [security.md](ai-rules/docs/ai/checklists/security.md) | Run a security pass on an application |
| [testing.md](ai-rules/docs/ai/checklists/testing.md) | Audit or build out a testing strategy |
| [performance.md](ai-rules/docs/ai/checklists/performance.md) | Profile and optimize an application |
| [accessibility.md](ai-rules/docs/ai/checklists/accessibility.md) | Ship accessible UI (WCAG 2.1 AA) |
| [seo.md](ai-rules/docs/ai/checklists/seo.md) | Audit technical and on-page SEO |
| [code-review.md](ai-rules/docs/ai/checklists/code-review.md) | Run a thorough code review |
| [refactoring.md](ai-rules/docs/ai/checklists/refactoring.md) | Plan and execute refactors safely |
| [deployment.md](ai-rules/docs/ai/checklists/deployment.md) | Set up or review a deployment pipeline |
| [incident-response.md](ai-rules/docs/ai/checklists/incident-response.md) | Handle and post-mortem production incidents |

### Using a checklist on its own (any chat AI or local model)

Paste the checklist into your model with your code and use a prompt like:

> You are a senior engineer. I am giving you a checklist and a codebase.
> Go through **every** section of the checklist in order. For each item,
> write the actual answer based on what you find in the code — do not skip
> any item. Use exact file paths and line numbers. If something is not
> present, write `Not found` and say where you looked. Do not change any code.
> Output a single Markdown report in the same section order as the checklist.

Each checklist also has its own "How to use" block and a ready-made prompt template in its appendix.

## Why This Exists

LLMs answer narrow questions about code well but miss things on open-ended requests like "review this project", and they guess, over-build, or take risky actions when rules are vague. The **rule files** remove the guesswork (clear MUST / MUST NOT rules, a precedence order, and "ask first" for anything risky). The **checklists** force coverage: every section addressed, every `Not found` justified.

## Contributing

Issues and PRs welcome. Good contributions:

- New checklists for domains not yet covered (mobile, ML pipelines, game dev, embedded, data engineering, etc.)
- Additional items for edge cases a real incident surfaced
- Fixes for unclear or ambiguous wording
- Translations

Guidelines:

- **Rule files** (`ai-rules/AGENTS.md`, `ai-rules/docs/ai/*.md`) stay short, generic and binding. Use MUST / SHOULD / MAY, and `{{…}}` for unknown project values.
- **New checklists** go in `ai-rules/docs/ai/checklists/` with a lowercase kebab-case name, start with the same reference banner as the existing ones, and get a row in [checklists/README.md](ai-rules/docs/ai/checklists/README.md) §2.
- Keep the tone neutral, the items actionable, and the format consistent (section numbering, `- [ ]` items).

## License

Dual-licensed:

- **Code snippets**: [MIT License](LICENSE)
- **Prose and checklist content**: [Creative Commons Attribution 4.0 (CC-BY-4.0)](LICENSE-docs)

You may use either license. Attribution is appreciated for the docs under CC-BY-4.0.
