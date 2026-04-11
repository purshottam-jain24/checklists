# checklists

A collection of exhaustive, LLM-friendly Markdown checklists for understanding, building, reviewing, and shipping software projects. Designed to be fed to **any** local or cloud AI (Ollama, LM Studio, llama.cpp, Claude, ChatGPT, Gemini) alongside a codebase so the model produces a complete report without missing a single point.

No cloud APIs required. No telemetry. Just Markdown.

## What's inside

| File | Use it when you want to... |
|---|---|
| [CODEBASE-ANALYSIS.md](CODEBASE-ANALYSIS.md) | Understand an unfamiliar codebase from scratch |
| [Documentation.md](Documentation.md) | Generate onboarding docs for a new developer |
| [API-DESIGN.md](API-DESIGN.md) | Design or review an HTTP/GraphQL/RPC API |
| [DATABASE.md](DATABASE.md) | Review schema, indexes, migrations, and data integrity |
| [SECURITY.md](SECURITY.md) | Run a security pass on an application |
| [TESTING.md](TESTING.md) | Audit or build out a testing strategy |
| [PERFORMANCE.md](PERFORMANCE.md) | Profile and optimize an application |
| [ACCESSIBILITY.md](ACCESSIBILITY.md) | Ship accessible UI (WCAG-aligned) |
| [SEO.md](SEO.md) | Audit technical and on-page SEO |
| [CODE-REVIEW.md](CODE-REVIEW.md) | Run a thorough code review |
| [REFACTORING.md](REFACTORING.md) | Plan and execute refactors safely |
| [DEPLOYMENT.md](DEPLOYMENT.md) | Set up or review a deployment pipeline |
| [INCIDENT-RESPONSE.md](INCIDENT-RESPONSE.md) | Handle and post-mortem production incidents |

## How to use with a local LLM

1. Pick the checklist that matches your task.
2. Open your local model (Ollama, LM Studio, llama.cpp, Jan, etc.).
3. Paste the checklist file as context, then attach or paste the relevant code.
4. Use a prompt like the one below.

### Example prompt

> You are a senior engineer. I am giving you a checklist and a codebase.
> Go through **every** section of the checklist in order. For each bullet,
> write the actual answer based on what you find in the code — do not skip
> any item. Use exact file paths and line numbers. If something is not
> present, write `Not found` and say where you looked. Output a single
> Markdown report in the same section order as the checklist.

Each checklist file also includes its own tailored "How to use" block at the top.

## How to use with a cloud AI

Same idea — drop the file into Claude, ChatGPT, or Gemini along with your code (or a GitHub link, if the tool supports it) and use the prompt above. The checklists are written so the model cannot silently drop sections.

## Why these exist

LLMs are great at answering narrow questions about code but tend to miss things when asked open-ended questions like "review this project." These checklists force **coverage**: every section must be addressed, every table must be filled, every `Not found` must be justified. That turns a chat into a complete report.

## Contributing

Issues and PRs welcome. Good contributions:

- New checklists for domains not yet covered (mobile, ML pipelines, game dev, embedded, data engineering, etc.)
- Additional bullets for edge cases a real incident surfaced
- Fixes for unclear or ambiguous wording
- Translations

Please keep the tone neutral, the bullets actionable, and the format consistent with existing files (table of contents, section numbering, `- [ ]` bullets).

## License

Dual-licensed:

- **Code snippets** in the checklists: [MIT License](LICENSE)
- **Prose and checklist content**: [Creative Commons Attribution 4.0 (CC-BY-4.0)](LICENSE-docs)

You may use either license — pick whichever fits your use case. Attribution is appreciated for the docs under CC-BY-4.0.
