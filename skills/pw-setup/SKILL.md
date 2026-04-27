---
name: pw-setup
description: Scaffold a new Playwright test project with pnpm, Biome (lint/format), Husky pre-commit hook, commitlint (conventional commits), and dotenv. Use when a user asks to create a new Playwright project, initialize a test automation setup, or set up a Playwright environment from scratch.
---

# Playwright Project Setup

## Stack

| Tool | Role |
|------|------|
| Playwright | E2E testing framework |
| Biome | Lint + format (replaces ESLint + Prettier) |
| Husky | Git hooks runner |
| commitlint | Enforce conventional commit messages |
| dotenv | `.env` support in tests |

> Templates referenced below live in the skill's `templates/` directory alongside this file.

---

## Setup steps

### 1. Init the project

```bash
mkdir <project-name> && cd <project-name>
pnpm init
pnpm create playwright@latest
```

When prompted by `create playwright`, choose TypeScript and place tests in `tests/`.

### 2. Install all tooling in one shot

```bash
pnpm add -D @biomejs/biome husky @commitlint/cli @commitlint/config-conventional dotenv
```

### 3. Configure Biome

Run init to generate the base file, then overwrite it with `templates/biome.json`:

```bash
pnpm biome init
```

Replace the generated `biome.json` with the contents of `templates/biome.json`.

### 4. Configure Husky

```bash
pnpm exec husky init
```

Copy `templates/pre-commit` to `.husky/pre-commit` (overwrite default content).

Create `.husky/commit-msg`:

```sh
pnpm exec commitlint --edit "$1"
```

Make both hooks executable:

```bash
chmod +x .husky/pre-commit .husky/commit-msg
```

### 5. Configure commitlint

Create `commitlint.config.js`. Use the format that matches your `package.json` `"type"` field:

**ESM** (`"type": "module"` in package.json):
```js
export default { extends: ['@commitlint/config-conventional'] };
```

**CJS** (no `"type"` field, or `"type": "commonjs"`):
```js
module.exports = { extends: ['@commitlint/config-conventional'] };
```

### 6. Add dotenv to Playwright config

At the top of `playwright.config.ts`:

```ts
import dotenv from 'dotenv';
dotenv.config();
```

Create `.env.example` (committed to git):

```
BASE_URL=http://localhost:3000
```

Add to `.gitignore`:

```
.env
.env.local
playwright-report/
test-results/
.auth/
```

### 7. Copy README template

Copy `templates/README.md` to the project root and fill in the `{{placeholders}}`.

### 8. Finalize package.json scripts

```json
"scripts": {
  "prepare": "husky",
  "test": "playwright test",
  "test:ui": "playwright test --ui",
  "test:headed": "playwright test --headed",
  "test:report": "playwright show-report",
  "biome:check": "biome check .",
  "biome:fix": "biome check --apply .",
  "biome:format": "biome format --write ."
}
```

### 9. Install browsers and run prepare

```bash
pnpm exec playwright install
pnpm run prepare
```

---

## GitHub Actions

Copy `templates/playwright.yml` to `.github/workflows/playwright.yml` in the new project.

Read the template file for the full workflow. Key points:
- Uses the official Playwright Docker image — no browser install step needed in CI
- `--ipc=host` is required for Chromium in containers
- `set +e` captures the test exit code so the report upload always runs even on failure
- Update the `image` tag to match your Playwright version: `mcr.microsoft.com/playwright:v<VERSION>-noble`
- Add all secrets from `.env.example` under `env` as `${{ secrets.VAR_NAME }}`

---

## Final checklist

- [ ] `biome.json` ignores `playwright-report/`, `test-results/`
- [ ] `.husky/pre-commit` runs `biome:format` then `biome:check`
- [ ] `.husky/commit-msg` runs `commitlint`
- [ ] `commitlint.config.js` matches `package.json` module type
- [ ] `playwright.config.ts` calls `dotenv.config()` at the top
- [ ] `.env` is in `.gitignore`, `.env.example` is committed
- [ ] `playwright-report/`, `test-results/`, `.auth/` are in `.gitignore`
- [ ] `pnpm exec playwright install` completed successfully
- [ ] `"prepare": "husky"` is in scripts so hooks install on `pnpm install`
- [ ] `README.md` placeholders filled in
- [ ] `.github/workflows/playwright.yml` image tag matches installed Playwright version
- [ ] All `.env` secrets added to GitHub repo secrets

---

## Conventional commit reference

```
feat:     new feature
fix:      bug fix
chore:    tooling / config changes
test:     adding or updating tests
refactor: code change with no feature/fix
docs:     documentation only
ci:       CI/CD changes
```
