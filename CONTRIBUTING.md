# Contributing

Thanks for taking the time to contribute. These defaults apply to every
repository in this account unless a repository states otherwise.

## Before you start

- Open an issue first for anything beyond a small fix, so the approach can be
  agreed before you write code.
- Check the repository's README for the toolchain. Most projects here use
  [Bun](https://bun.com) and TypeScript, and run in Docker only.

## Setting up

Follow the README's Getting started section. For most repositories that is:

```bash
docker compose up --watch
```

## Before you open a pull request

Run the project's full checks in the dev container and make sure they pass:

```bash
docker compose run --rm dev bun run verify
```

A pull request whose checks fail cannot be reviewed.

## Commits

Use [Conventional Commits](https://www.conventionalcommits.org/):

```
feat(auth): add passwordless sign-in
fix(api): reject requests without a tenant header
chore(deps): bump sharp to 0.35.5
```

Types in use: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`,
`build`, `ci`, `chore`, `revert`.

Write commit messages in English, in the imperative mood. Keep one logical
change per commit.

## Pull requests

- Keep the change focused. Split unrelated work into separate pull requests.
- Add or update tests for behaviour you change. A change without a test that
  would have failed before it is incomplete.
- Explain *why* in the description, not *what* — the diff already says what.
- Update the README or other docs when behaviour the docs describe changes.

## Code style

Formatting is whatever the repository's formatter and linter enforce. Do not
hand-format against them, and do not silence a rule to get to green: if a rule
is wrong, change the rule in its own commit and say why.

Comments explain why something is done, not what the code does. Prefer a clearer
name over a comment that restates the code.

## Security

Do not open a public issue for a vulnerability. See [SECURITY.md](SECURITY.md).
