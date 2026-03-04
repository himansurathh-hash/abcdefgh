# Repository Overview

This repository (`abcdefgh`) currently contains almost no source code. The only file in the working tree is `README.md` with a one‑line title. There are no directories such as `src/`, no build scripts, dependencies, or test suites. AI agents should treat the project as a seed or skeleton where the first task is normally to scaffold new code.

## Big Picture & Architecture

- **Nothing to inspect**: since there are no modules or services, there is no existing architecture to reverse engineer.  Any architecture decisions will be driven by new requirements and should be documented when the first components are added.
- **Typical starting point**: agents may be asked to initialize a language-specific project (e.g. `npm init`, `python -m venv`, etc.) or create an initial `src/` folder with an entrypoint.

## Developer Workflows

Because the repo is empty, there are no project-specific build/test commands. Use the following general guidance:

1. **Initialization**: install language/tooling prerequisites when a language is chosen (e.g. `npm install`, `pip install -r requirements.txt`, etc.).
2. **Adding tests**: create a testing framework of your choice; there are no existing conventions.
3. **Debugging**: rely on language defaults. No special launch configurations exist.

> ⚠️ There are no `Makefile`, `package.json`, `pyproject.toml` or other manifest files yet. Agents creating them should include basic scripts and document the new workflow in this instructions file.

## Conventions & Patterns

- **None yet**: there are no code conventions to follow. Adhere to standard practices for the chosen language.
- **File paths**: try using a `src/` directory, tests in `tests/` or `__tests__/`, and put configuration files in the repo root or `.github/` as appropriate.

## Integration Points & Dependencies

- No external services or dependencies are currently referenced.
- When adding integrations (databases, APIs, CI/CD) document them in this file and update `README.md` accordingly.

## Updating This Guidance

Whenever new domains, components, or workflows appear, immediately revise this document to capture:

- Directory layouts and their purposes
- Build/test/format commands
- Any opinionated tooling or style rules (e.g. Prettier, ESLint, flake8)

use examples from real files once they exist (e.g. "see `src/server.js` where we initialize Express").

---

This `.github/copilot-instructions.md` is intentionally sparse because the codebase is currently empty.  AI agents should ask clarifying questions if they are unsure what the user's next goals are (e.g. ``"What kind of application should I generate?"``) and treat new content as the authoritative source of truth.