# Operations

<!-- TODO: describe deployment and environment variables for this web app. -->

## Environment variables

## CI/CD

There are no local git hooks. All checks run in GitHub Actions on pull requests:

- `ci.yml`: `lint` (`pnpm lint && pnpm fmt:check`), `typecheck`, `test` (`pnpm test:coverage`) and `build`. It also runs on pushes to `main`.

To make these checks blocking, mark them as required status checks in the `main` branch ruleset, and allow squash merge only, with the PR title as the default commit message.
