# Instructions for coding assistants

## Working in this repository

- Read the relevant code and documentation before making changes. Follow existing conventions and keep changes focused on the requested task.
- Preserve unrelated work. Do not rewrite shared history, force-push, or delete branches without the user's approval.
- Ask when a product decision, missing information, or an irreversible action cannot be inferred safely. Otherwise, make reasonable choices and explain them.
- Run checks appropriate to the change and report what passed, what was not run, and any remaining limitations. Do not claim a behavior was verified without checking it.
- Keep secrets, credentials, and private data out of commits and logs.

## Commit messages

Use [Conventional Commits](https://www.conventionalcommits.org/) for every new commit:

```text
<type>[optional scope][!]: <short description>
```

- Use a lowercase type such as `feat`, `fix`, `docs`, `test`, `refactor`, `perf`, `build`, `ci`, `chore`, or `revert`.
- Use an optional scope to identify the affected area, for example `fix(search): handle missing model numbers`.
- Write a concise, imperative description without a final period, for example `docs: add investigation plan`.
- Mark breaking changes with `!` and explain them in the commit body using a `BREAKING CHANGE:` footer.
- Commit only when requested or otherwise authorized. Check the staged changes and message before committing.

These rules apply to new commits; do not change existing shared commits without explicit approval.
