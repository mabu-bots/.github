# Contributing Guide

[English](CONTRIBUTING.md) | [日本語](CONTRIBUTING.ja.md)

Issues and pull requests for the mabu-bots repositories are welcome.

## Issues

- For bug reports, include reproduction steps, expected behavior, actual behavior, and your environment.
- For feature proposals, describe the problem you want to solve and how you expect to use it.

## Pull requests

- Keep changes small and give them a title that makes the purpose clear.
- Run the checks and tests described in the target repository's README, and write the results in the pull request.
- If you change a bot's responses or appearance, attach before/after screenshots or similar.
- Code comment headings and separators use a one-line emoji format (e.g. `// 📌 Heading`), and comment text is basically in Japanese.
- Follow each repository's formatting settings (Prettier, etc.).

## Issues and pull requests

- Create one issue per small topic. Split large work into small topics,
  open an issue for each, and link the child issues from the parent issue,
  which keeps only the overall picture.
- As work progresses, add memo comments to the issue at each milestone:
  progress, decisions and their reasons, verification results, and
  remaining work. Before closing an issue, comment the outcome (commits,
  tests/CI, anything unverified) so the issue alone tells the story.
- Use the issue templates (bug report / feature request / task).
  Labels: type `bug` / `enhancement` / `task` / `documentation`,
  priority `priority: high` / `priority: low`,
  state `blocked` / `needs decision`.
- Keep pull requests small and scoped to one issue; link it with
  `Closes #<number>`. Write verification results in the pull request
  and merge only with CI green.
- Commit messages are in English
  [Conventional Commits](https://www.conventionalcommits.org/) format
  and commits are GPG-signed.
- Never write secrets or personal information in issues or pull
  requests; mask them first.
