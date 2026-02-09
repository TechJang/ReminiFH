# CLAUDE.md — AI Assistant Guide for ReminiFH

> Last updated: 2026-02-09
> Repository: TechJang/ReminiFH

## Project Overview

**ReminiFH** is a greenfield project under initial development by the TechJang organization. No source code has been committed yet — the repository is in its bootstrapping phase awaiting tech stack selection and initial codebase setup.

**Status:** Bootstrapping — no source code, build system, or dependencies defined.

---

## Repository Structure

```
ReminiFH/
├── .git/            # Git version control
└── CLAUDE.md        # This file — AI assistant guidelines
```

The repository currently contains only this documentation file. Update this section as the project structure takes shape (e.g., `src/`, `tests/`, config files).

---

## Getting Started

### Prerequisites

No dependencies or tech stack have been defined yet. When the project's stack is established, update this section with:
- Required runtime (e.g., Node.js 20+, Python 3.12+, Go 1.22+)
- Package manager (e.g., npm, pip, cargo)
- Any system-level dependencies

### Setup

```bash
git clone https://github.com/TechJang/ReminiFH.git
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
- Current active branch: `claude/add-claude-documentation-bT94z`

### Commit Conventions

- Write clear, descriptive commit messages
- Use imperative mood in subject line (e.g., "Add feature" not "Added feature")
- Keep the subject line under 72 characters
- Reference issue numbers when applicable
- Commits are signed using SSH keys (GPG format set to SSH)

### Pull Requests

- Summarize changes with bullet points
- Include a test plan
- Link to relevant issues

### Git Configuration

- Signed commits are enforced via SSH key signing
- Remote: `origin` points to the TechJang/ReminiFH repository
- Always push with: `git push -u origin <branch-name>`

---

## Key Conventions for AI Assistants

### General Rules

1. **Read before modifying** — Never propose changes to code you haven't read. Always understand existing code before suggesting modifications.
2. **Minimal changes** — Only make changes that are directly requested or clearly necessary. Avoid over-engineering.
3. **No phantom features** — Don't add features, refactor code, or make improvements beyond what was asked.
4. **Security first** — Be careful not to introduce vulnerabilities (command injection, XSS, SQL injection, etc.).
5. **No secrets in commits** — Never commit `.env` files, credentials, API keys, or other sensitive data.
6. **Update this file** — When the tech stack is chosen or significant architectural decisions are made, update the relevant sections of this document.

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

### Dependency Management

- Do not add dependencies without clear justification
- Prefer standard library solutions when they are sufficient
- When adding a dependency, verify it is actively maintained and widely used

---

## Architecture & Design Decisions

No architectural decisions have been made yet. When the tech stack is selected, document:
- Choice of framework/language and rationale
- Key design patterns in use
- Module boundaries and responsibilities
- Data flow and state management approach
- External service integrations

---

## Common Tasks Reference

No commands are available yet. Populate this table as tooling is configured:

| Task | Command |
|------|---------|
| Install dependencies | TBD |
| Run dev server | TBD |
| Run tests | TBD |
| Build for production | TBD |
| Lint code | TBD |
| Format code | TBD |

---

## Troubleshooting

No known issues yet. Document common problems and their resolutions here as they are encountered.

---

## Notes

- This is a greenfield repository. Update CLAUDE.md incrementally as the project evolves.
- When the tech stack is chosen and initial code is committed, revisit every section of this document to fill in concrete details.
- Keep this file as the single source of truth for AI assistants working on this codebase.
