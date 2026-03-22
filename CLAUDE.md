# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This is a fresh project repository currently in its initialization phase. It contains no source code yet — only this guidance file. As the project evolves, update this file to reflect the actual structure, conventions, and workflows.

**Repository:** `processautomationconsultant-arch/my-project`
**Remote:** `http://local_proxy@127.0.0.1:36475/git/processautomationconsultant-arch/my-project`

---

## Git Workflow

### Branching

- The default branch is `master`.
- Feature branches follow the pattern `claude/<short-description>-<SESSION_ID>`.
- Always develop on the designated feature branch; never push directly to `master` without explicit permission.

### Commits

- Write clear, descriptive commit messages in the imperative mood (e.g., "Add user authentication module").
- Keep commits focused — one logical change per commit.
- Do not amend published commits; create new ones instead.

### Pushing

```bash
git push -u origin <branch-name>
```

If a push fails due to a network error, retry up to 4 times with exponential backoff (2s, 4s, 8s, 16s).

---

## Development Guidelines

### General Principles

- Prefer editing existing files over creating new ones.
- Do not add features, refactors, or improvements beyond what was explicitly requested.
- Avoid over-engineering: the minimum complexity needed for the current task is the right amount.
- Do not introduce security vulnerabilities (SQL injection, XSS, command injection, etc.).
- Only add comments where the logic is not self-evident.

### Adding New Code

When source code, dependencies, or tooling are added to this repository:

1. Update the **Repository Overview** section with the language/framework being used.
2. Add a **Project Structure** section describing top-level directories.
3. Add a **Setup & Installation** section with steps to install dependencies and run the project.
4. Add a **Testing** section with the test command and any conventions.
5. Add a **Code Style** section documenting linters, formatters, and naming conventions.

---

## File Structure (Current)

```
my-project/
└── CLAUDE.md       # This guidance file
```

Update this tree as files are added.

---

## Setup & Installation

No dependencies or build steps exist yet. Update this section when a package manager or build system is introduced.

---

## Testing

No tests exist yet. When tests are added, document:

- The test runner and command (e.g., `npm test`, `pytest`, `cargo test`).
- Where test files live relative to source files.
- Any required environment variables or fixtures.

---

## Code Style

No linter or formatter is configured yet. When one is added, document:

- The tool (ESLint, Prettier, Black, rustfmt, etc.) and its config file location.
- How to run it (`npm run lint`, `make fmt`, etc.).
- Any naming conventions (camelCase, snake_case, etc.).

---

## Environment Variables

No environment variables are required yet. When added, document them here and provide a `.env.example` file in the repository root.

---

## CI/CD

No CI/CD pipeline is configured yet. When one is added (GitHub Actions, GitLab CI, etc.), document the workflows and any required secrets.
