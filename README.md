# GitHub Copilot Agentic Workflow Scaffold

This repository is a scaffold for a GitHub Copilot agentic workflow to build software projects. The intent is to provide a lightweight, documented foundation an agent (or developer) can use to create, manage, and document software projects using agentic patterns and repository-level instructions.

**Files in this repository**

- [README.md](README.md): This file — explains the project's intent and lists repository files.
- [docs/code_explained.md](docs/code_explained.md): Canonical developer-facing explanation of the codebase. Describes major modules, key functions, data flow, and important assumptions.
- [.github/copilot-instructions.md](.github/copilot-instructions.md): Repository-wide Copilot/agent instructions. Contains rules, coding guidelines, and policies the agent should follow when making changes.

If you make changes that affect application logic, update `docs/code_explained.md` to keep developer documentation in sync with code changes.

## Agent & prompt files

The repository includes agent and prompt definitions used by the agentic workflow:

- [.github/agents/explainer.agent.md](.github/agents/explainer.agent.md) — Explainer agent: keep `docs/CODE_EXPLAINED.md` accurate and readable; update explanations for changed modules.
- [.github/agents/planner.agent.md](.github/agents/planner.agent.md) — Planner agent: create/update `docs/plan.md` with architecture, decisions, repo shape, milestones, and progress.
- [.github/agents/writer.agent.md](.github/agents/writer.agent.md) — Writer agent: implement the next incomplete milestone from `docs/plan.md`; run tests and update docs.
- [.github/agents/reviewer.agent.md](.github/agents/reviewer.agent.md) — Reviewer agent: review changes against the plan and repo instructions; list required fixes and optional improvements.
- [.github/agents/summarizer.agent.md](.github/agents/summarizer.agent.md) — Summarizer agent: maintain `docs/CHANGELOG.md` entries summarizing completed work.
- [.github/prompts/synthesizer.prompt.md](.github/prompts/synthesizer.prompt.md) — Synthesizer prompt: drives the planner agent by turning a project request into a planning run.

If you change application logic, remember to update `docs/CODE_EXPLAINED.md` to keep developer documentation in sync with code changes.
