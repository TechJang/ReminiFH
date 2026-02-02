# CLAUDE.md — AI Assistant Guide for ReminiFH

> Last updated: 2026-02-02
> Repository: TechJang/ReminiFH

## Project Overview

**ReminiFH** is a new project under initial development. The repository is currently in its bootstrapping phase with no source code committed yet.

**Status:** Empty repository — awaiting initial codebase setup.

---

## Repository Structure

```
ReminiFH/
├── .git/            # Git version control
└── CLAUDE.md        # This file — AI assistant guidelines
```

> This section should be updated as the project structure takes shape.

---

## Getting Started

### Prerequisites

No dependencies have been defined yet. Update this section when the project's tech stack is established (e.g., `package.json`, `requirements.txt`, `go.mod`, etc.).

### Setup

```bash
git clone <repository-url>
cd ReminiFH
# Install dependencies once defined
```

### Build

No build system configured yet.

### Test

No test framework configured yet.

### Lint / Format

No linting or formatting tools configured yet.

---

## Development Workflow

### Branching Strategy

- Feature branches use the pattern: `claude/<description>-<id>`
- Develop on your assigned branch; do not push directly to `main`
- Create pull requests for review before merging

### Commit Conventions

- Write clear, descriptive commit messages
- Use imperative mood in subject line (e.g., "Add feature" not "Added feature")
- Keep the subject line under 72 characters
- Reference issue numbers when applicable

### Pull Requests

- Summarize changes with bullet points
- Include a test plan
- Link to relevant issues

---

## Key Conventions for AI Assistants

### General Rules

1. **Read before modifying** — Never propose changes to code you haven't read. Always understand existing code before suggesting modifications.
2. **Minimal changes** — Only make changes that are directly requested or clearly necessary. Avoid over-engineering.
3. **No phantom features** — Don't add features, refactor code, or make improvements beyond what was asked.
4. **Security first** — Be careful not to introduce vulnerabilities (command injection, XSS, SQL injection, etc.).
5. **No secrets in commits** — Never commit `.env` files, credentials, API keys, or other sensitive data.

### Code Style

- Follow whatever style is established by existing code and linter configuration
- Do not add comments, docstrings, or type annotations to code you didn't change
- Only add comments where logic is non-obvious
- Prefer simple, direct solutions over abstractions

### File Operations

- Prefer editing existing files over creating new ones
- Do not create documentation files unless explicitly requested
- Clean up unused code — don't leave behind compatibility shims or `// removed` comments

### Testing

- Run the full test suite before committing when a test framework is present
- Verify that new code doesn't break existing tests
- Add tests for new functionality when a test framework exists

---

## Architecture & Design Decisions

> This section should be populated as architectural decisions are made. Use it to document:
> - Choice of framework/language and rationale
> - Key design patterns in use
> - Module boundaries and responsibilities
> - Data flow and state management approach
> - External service integrations

---

## Common Tasks Reference

> Populate this section with frequently used commands as they are established:
>
> | Task | Command |
> |------|---------|
> | Install dependencies | TBD |
> | Run dev server | TBD |
> | Run tests | TBD |
> | Build for production | TBD |
> | Lint code | TBD |
> | Format code | TBD |

---

## Troubleshooting

> Document common issues and their resolutions here as they are encountered.

---

## Notes

- This is a greenfield repository. The CLAUDE.md should be updated incrementally as the project evolves.
- When the tech stack is chosen and initial code is committed, revisit every section of this document to fill in concrete details.
- Keep this file as the single source of truth for AI assistants working on this codebase.
