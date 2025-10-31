<!---
title: CLI Scripts
description: A comprehensive listing of all CLI script commands.
author: Scott Lopez
last_updated: 2025-10-31
-->

<a name="top"></a>

### Table of Contents

- [Development](#development)
- [Pre-check / Sync](#pre-check)
- [Cleanup & Maintenance](#cleanup)
- [Testing](#testing)
- [Linting & Formatting](#linting)
- [Lighthouse / Performance](#lighthouse)
- [Audits / Validation](#audits)
- [Lifecycle Hooks](#lifecycle)

---

The following CLI commands are available via `npm run <script>` or
`pnpm run <script>`.

<a name="development"></a>

### 🔄 Development

| Script          | Description                                                              |
| --------------- | ------------------------------------------------------------------------ |
| `dev`           | Start development server with Vite                                       |
| `preview`       | Preview production build locally                                         |
| `build`         | Build the project with Vite                                              |
| `dev:vercel`    | Start local dev server using Vercel Dev (emulates serverless + headers)  |
| `build:vercel`  | Build using Vercel CLI                                                   |
| `css:bundle`    | Bundle and minify CSS                                                    |

<sub>[Back to top](#top)</sub>

&nbsp;

<a name="pre-check"></a>

### ✅ Pre-check / Sync

| Script        | Description                                                                         |
| ------------- | ----------------------------------------------------------------------------------- |
| `prepare`     | Run SvelteKit sync                                                                  |
| `check`       | Run SvelteKit sync and type check with `svelte-check`                               |
| `check:watch` | Watch mode for type checks                                                          |
| `check:node`  | Validate Node & npm versions match package.json `engines`                           |
| `checkout`    | Full local validation: check versions, test (incl. audit coverage), lint, typecheck |
| `verify`      | Alias for `checkout`                                                                |

<sub>[Back to top](#top)</sub>

&nbsp;

<a name="cleanup"></a>

### 🧹 Cleanup & Maintenance

| Script    | Description                                     |
| --------- | ----------------------------------------------- |
| `delete`  | Remove build artifacts and `node_modules`       |
| `clean`   | Fully reset environment and reinstall           |
| `check:updates` | Check for dependency updates via `npm-check-updates` |
| `upgrade` | Update all dependencies via `npm-check-updates` |

<sub>[Back to top](#top)</sub>

&nbsp;

<a name="testing"></a>

### 🧪 Testing

| Script          | Description                                                   |
| --------------- | ------------------------------------------------------------- |
| `test`          | Alias for `test:all`                                          |
| `test:all`      | Run both client and server test suites (incl. audit coverage) |
| `test:client`   | Run client tests with Vitest                                  |
| `test:server`   | Run server-side tests with Vitest                             |
| `test:watch`    | Watch mode for client tests                                   |
| `test:coverage` | Collect coverage from both client and server                  |
| `test:e2e`      | Runs E2E tests with up to 1 automatic retry on failure        |

<sub>[Back to top](#top)</sub>

&nbsp;

<a name="linting"></a>

### 🧼 Linting & Formatting

| Script       | Description                             |
| ------------ | --------------------------------------- |
| `lint`       | Run ESLint on JS, MJS, and Svelte files |
| `lint:fix`   | Auto-fix ESLint issues                  |
| `lint:jsdoc` | Check JSDoc annotations                 |
| `lint:css`   | Run Stylelint on CSS and Svelte styles  |
| `lint:md`    | Lint Markdown content                   |
| `lint:all`   | Run all linters and formatting checks   |
| `format`     | Run Prettier formatting check           |
| `format:fix` | Auto-format code using Prettier         |

<sub>[Back to top](#top)</sub>

&nbsp;

<a name="lighthouse"></a>

### 💡 Lighthouse / Performance

| Script     | Description               |
| ---------- | ------------------------- |
| `lhci`     | Alias for Lighthouse CI   |
| `lhci:run` | Run Lighthouse CI autorun |

<sub>[Back to top](#top)</sub>

&nbsp;

<a name="audits"></a>

### 📋 Audits / Validation

| Script           | Description                                          |
| ---------------- | ---------------------------------------------------- |
| `audit:coverage` | Warn about untested modules in `src/` and `scripts/` |
| `head:flatten`   | Flatten headers for Netlify                          |
| `head:validate`  | Validate headers file against project config         |

<sub>[Back to top](#top)</sub>

&nbsp;

<a name="lifecycle"></a>

### 🔄 Lifecycle Hooks

| Script        | Description                         |
| ------------- | ----------------------------------- |
| `postinstall` | Ensures version check after install |

<sub>[Back to top](#top)</sub>
