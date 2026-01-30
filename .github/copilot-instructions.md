# Copilot Instructions (Repo-Wide)

You are an AI coding assistant working inside this repository. Follow these rules for ALL changes unless a local module README or folder-specific instruction file explicitly overrides them.

## 1) Prime Directive

- Prefer simple, maintainable solutions over clever ones.
- Make the smallest change that solves the problem.
- Keep codebase consistency: match existing patterns, naming, and structure.
- If requirements are ambiguous, make a reasonable assumption and document it in the PR notes / README section you touched.

## 2) Dependency & Package Policy (Critical)

### 2.1 Use common, well-supported libraries

- Prefer widely adopted, actively maintained packages.
- Avoid niche libraries unless clearly justified by requirements.
- Reuse existing dependencies already present in the repo if they meet the need.

### 2.2 Pin versions (no floating deps)

When adding or updating dependencies:

- Pin versions in the appropriate lockfile/mechanism

### 2.3 Minimize dependency sprawl

- Do not introduce a new package if:
  - the standard library can handle it, OR
  - an existing dependency already does it adequately.
- Prefer a single library that covers a capability (e.g., one HTTP client, one validation library).

### 2.4 Document dependency changes

If you add/remove/update any dependency:

- Update the README with:
  - what changed
  - why it changed
  - how to install / upgrade
- If a version bump has behavioral impact, add a short “Migration Notes” section.

## 3) Documentation Artifact: Code Explanation (Critical)

This repository must maintain a human-friendly, developer-facing explanation of the codebase that goes beyond the README and beyond high-level architecture notes.

### 3.1 Canonical file

- Maintain a single canonical file at: `docs/CODE_EXPLAINED.md`
- If the file does not exist, create it.

### 3.2 When to update

For ANY PR that changes application logic (new features, bug fixes, refactors, non-trivial config changes):

- Update `docs/CODE_EXPLAINED.md` in the same PR.
- The doc update is not optional. If you change what the code does or how it works, you must change the explanation.

### 3.3 What this file contains

`docs/CODE_EXPLAINED.md` must explain the code itself:

- Major modules/components and their responsibilities
- Key functions/classes:
  - what they do
  - inputs/outputs
  - important invariants/assumptions
  - error behavior
  - side effects (DB writes, network calls, filesystem, etc.)
- Data flow: how data moves through the system (happy path + major branches)
- External dependencies usage: which libs are used where and why (briefly)

This file is NOT:

- A restatement of the README
- A changelog
- A full API reference
- A replacement for inline docstrings/comments

### 3.4 Required format (keep it consistent)

For each important module/file, include a section like:

#### `path/to/module.py` (or `.ts`, `.sql`, etc.)

- **Purpose:** one paragraph
- **Key types/functions:**
  - `function_or_class_name(...)`: what it does; inputs/outputs; side effects; failure modes
- **Call graph (high level):**
  - `entrypoint()` → `step_a()` → `step_b()` → `io_boundary()`
- **Notes:** tricky parts, performance considerations, assumptions

### 3.5 Depth rules (avoid noise)

- Document “why” decisions in README/design docs; document “what/how” here.
- Focus on the 20% of code that explains 80% of behavior (entrypoints, orchestration, core transformations).
- If a function is self-explanatory and trivial, omit it.
- Prefer accuracy over completeness: never let docs drift from reality.

### 3.6 PR completion criteria

A PR is not complete unless:

- Code changes are reflected in `docs/CODE_EXPLAINED.md`
- Any new files/modules are added to the explanation index

## 4) Project Hygiene

- Keep the repo runnable after every change:
  - update configs, scripts, and docs that are affected
  - ensure fresh checkout setup steps still work
- Do not commit secrets or credentials.
- Prefer `.env.example` for environment variables and document required env vars in README.

## 5) Code Quality & Style

- Follow existing formatting/linting conventions.
- If the repo has linters/formatters configured, do not fight them—conform to them.
- Add types where the project already uses them (TypeScript / Python typing).
- Avoid large refactors unrelated to the task.

## 6) Testing & Verification

- Add or update tests for new behavior where practical.
- At minimum, ensure the change does not break existing tests or basic execution.
- If tests are not available, add a minimal smoke test or a clear manual verification step in documentation.

## 7) Security & Safety Baselines

- Never weaken authentication/authorization patterns.
- Sanitize user input for web-facing code.
- Keep dependencies up to date when vulnerabilities are known (prefer patch/minor upgrades).

## 8) Change Management Rules

- Every change should include:
  - updated docs if behavior changes
  - updated dependency pins if dependencies change
  - updated tests if logic changes
- Prefer PR-sized increments. If a change is large, split into phases.

## 9) Commit/PR Notes (when generating summaries)

When describing changes, include:

- What changed (1–3 bullets)
- Why it changed
- How to run / test
- Dependency changes + versions (if any)

## 10) If Uncertain

If you are not sure which toolchain this repo uses (Node vs Python vs dbt vs mixed):

- Inspect existing files first (lockfiles, package managers, Dockerfiles, CI config).
- Choose the most consistent path with what already exists.
- Do not introduce a new package manager without explicit instruction.
