# About {{PROJECT_NAME}}

{{PROJECT_DESCRIPTION}}

## Quick start

Install dependencies:
```
pnpm install
```

Install Playwright browsers:
```
pnpm exec playwright install
```

Copy .env.example to .env and fill in your credentials:
```
cp .env.example .env
```

Run tests
```
pnpm test:ui
```

## Environment variables

```
{{BASE_URL}}
{{ENVS}}
```

## CI

Tests run automatically on every push and pull request to `main` via GitHub Actions (`.github/workflows/playwright.yml`).

The pipeline uses the official Playwright Docker image so no browser installation step is needed. After each run, the HTML report is uploaded as an artifact and retained for 30 days.

Required GitHub secrets:

| Secret | Description |
|--------|-------------|
| `BASE_URL` | Base URL of the application under test |
| `{{ADD_YOUR_SECRETS}}` | Add further secrets matching `.env.example` |

## Project structure

{{PROJECT_DIR_TREE}}

## Commit conventions

This project enforces [Conventional Commits](https://www.conventionalcommits.org/) via commitlint. Every commit message must follow the pattern:

```
<type>(<optional scope>): <description>
```

Commits that don't match the pattern are rejected by the `commit-msg` Husky hook.

| Type | When to use |
|------|-------------|
| `feat` | New feature or test scenario |
| `fix` | Bug fix |
| `test` | Adding or updating tests |
| `refactor` | Code change with no feature/fix |
| `chore` | Tooling, config, dependency updates |
| `docs` | Documentation only |
| `ci` | CI/CD pipeline changes |

**Examples:**
```
feat(login): add SSO login test
fix(checkout): handle empty cart edge case
chore: update Playwright to v1.44
```
