# Contributing to G.U.R.K.E

All engineering standards, Git policies, and changelogs are maintained centrally in [G-U-R-K-E/Documents](https://github.com/G-U-R-K-E/Documents). Read the linked guides there before opening a pull request.

## Local Workspace Setup

Clone the organization repositories side by side in a shared parent directory so cross-repository links and AI agent workflows resolve cleanly:

```text
GURKE/
├── .github/
├── Documents/
└── Gurke-Deploy/
```

Open [`Documents/gurke.code-workspace`](https://github.com/G-U-R-K-E/Documents/blob/main/gurke.code-workspace) in VS Code or Antigravity to load all three repositories in a single multi-root workspace.

## Core Guidelines

- **Project briefs:** Always read both [`Documents/Input/Verbesserte_Angabe.pdf`](https://github.com/G-U-R-K-E/Documents/blob/main/Input/Verbesserte_Angabe.pdf) (primary) and [`Documents/Input/LV_Projektbeschreibung_2026_2027.pdf`](https://github.com/G-U-R-K-E/Documents/blob/main/Input/LV_Projektbeschreibung_2026_2027.pdf) (original). Whenever information overlaps or differs between them, `Verbesserte_Angabe.pdf` takes precedence over `LV_Projektbeschreibung_2026_2027.pdf`.
- **Coding & documentation standards:** [`Documents/guidelines/coding-standards.md`](https://github.com/G-U-R-K-E/Documents/blob/main/guidelines/coding-standards.md)
  - All internal documentation, code identifiers, comments, docstrings, commits, and changelogs are written in English.
  - Python formatting, linting, typing, and Google-style docstrings are enforced via `pyproject.toml` (Ruff) in `Gurke-Deploy`.
- **Git & commit workflow:** [`Documents/guidelines/git-and-commits.md`](https://github.com/G-U-R-K-E/Documents/blob/main/guidelines/git-and-commits.md)
  - Work on topic branches (`feat/...`, `fix/...`, `refactor/...`, `docs/...`) and open pull requests into `main`.
  - Follow Conventional Commits. Make atomic checkpoint commits during larger tasks.
- **Changelogs:** [`Documents/guidelines/changelog-policy.md`](https://github.com/G-U-R-K-E/Documents/blob/main/guidelines/changelog-policy.md)
  - Contributor and AI agent changelogs live exclusively in `Documents/changelogs/`; do not create changelog files in `Gurke-Deploy` or `.github`.
  - Update changelogs once per completed task or session, referencing all relevant commit SHAs.

## Domain & Data Safety

- Use fictional personnel data only. Never commit real personal records, credentials, `.env` files, or generated SQLite databases.
- Treat the seven approved Vienna 2026 cases as binding reference results; never alter expected values without a documented source and explicit review.
- Keep the current desktop baseline clearly distinguished from planned target features (FastAPI, React, historical persistence, EN/DE i18n).
