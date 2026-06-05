# AGENTS.md

## Repository overview

This repository is a **GitHub profile README** only. It contains a single `README.md` that renders on [github.com/Adham-ELtawil](https://github.com/Adham-ELtawil) when this repo is named to match the GitHub username.

There is no application source code, package manager, build step, test suite, or local dev server.

## Cursor Cloud specific instructions

### What to run (and what not to run)

| Task | Command / approach |
|------|-------------------|
| Lint (markdown style) | `npx --yes markdownlint-cli README.md` — expect style warnings; README is authored for GitHub rendering, not strict markdownlint rules |
| Validate content | Parse/render `README.md` (e.g. Python `markdown` library) and confirm sections: bio, projects, stats widgets, contact links |
| Tests | None in-repo |
| Build | None |
| Run app | None — profile is hosted by GitHub |

Do **not** look for `npm install`, `docker compose up`, or similar unless new application code is added to the repo.

### External dependencies

- **GitHub** hosts and renders the README (required for the intended product).
- **github-readme-stats.vercel.app** serves dynamic stats images embedded in the README. These are optional at render time; the README still displays if the service is unavailable (images may show as broken).

### Hello-world validation

A successful environment check for this repo means:

1. `README.md` exists and renders to HTML without parse errors.
2. Core content is present (bio, project descriptions, contact links).
3. Git operations work against `origin`.

Example one-liner:

```bash
python3 -c "from pathlib import Path; import markdown; markdown.markdown(Path('README.md').read_text()); print('README OK')"
```

### Notes for future agents

- Projects described in the README (Bank Analysis, HR Employee Attrition) are **not** in this repository; they live in separate Power BI / data projects elsewhere.
- If the user adds real application code later, replace this section with service-specific startup, lint, and test instructions.
