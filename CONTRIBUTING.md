# Contributing

These repositories document a school project. Keep changes focused,
traceable, and covered by appropriate checks.

## Workflow

1. Read the README and any repository-specific agent instructions that are
   present in the affected repository.
2. Create a branch for the change, for example `docs/readme-update` or
   `fix/calculation-rounding`.
3. Keep the scope small and update documentation and tests with the change.
4. Run the checks documented by that repository. State explicitly which checks
   could not be run.
5. In `Documents` and `Gurke-Deploy`, update both `CHANGELOG.md` and
   `docs/AGENT_CHANGELOG.md` for file changes. Identify the human requester by
   the GitHub account used for committing; never credit the AI. The `.github`
   repository intentionally does not maintain project-specific changelogs;
   do not create them there unless requested.
6. Use a concise commit title in the format
   `type(scope): imperative summary`, for example
   `docs(readme): clarify local setup`.
7. Open a pull request to `main` and describe the purpose, changes, checks,
   and known limitations.

## Domain changes

- Use fictional personnel data only.
- Treat the seven approved Vienna 2026 cases as reference results.
- Do not change calculation rules or reference results merely to make a test
  pass. Support domain changes with tests and documentation.
- Distinguish the existing desktop prototype from planned features. Do not
  describe it as a complete or production payroll system.
- Where a repository maintains an agent log, treat it as public. Check for
  credentials, personal data, and confidential information before adding
  entries.
