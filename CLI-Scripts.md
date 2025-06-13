<section id="top">

### Table of Contents

- [Development](#development)
- [Pre-check / Sync](#pre-check)
- [Cleanup & Maintenance](#cleanup)
- [Testing](#testing)
- [Linting & Formatting](#linting)
- [Lighthouse / Performance](#lighthouse)
- [Audits / Validation](#audits)
- [Lifecycle Hooks](#lifecycle)

</section>

---

The following CLI commands are available via `npm run <script>` or
`pnpm run <script>`.

<section id="development">

### 🔄 Development

| Script          | Description                                                              |
| --------------- | ------------------------------------------------------------------------ |
| `dev`           | Start development server with Vite                                       |
| `preview`       | Preview production build locally                                         |
| `build`         | Build the project with Vite                                              |
| `dev:netlify`   | Start local dev server using Netlify Dev (emulates serverless + headers) |
| `build:netlify` | Build using Netlify CLI                                                  |
| `css:bundle`    | Bundle and minify CSS                                                    |

</section>

<sub>[Back to top](#top)</sub>

&nbsp;

<section id="pre-check">

### ✅ Pre-check / Sync

| Script        | Description                                                                         |
| ------------- | ----------------------------------------------------------------------------------- |
| `prepare`     | Run SvelteKit sync                                                                  |
| `check`       | Run SvelteKit sync and type check with `svelte-check`                               |
| `check:watch` | Watch mode for type checks                                                          |
| `check:node`  | Validate Node & npm versions match package.json `engines`                           |
| `checkout`    | Full local validation: check versions, test (incl. audit coverage), lint, typecheck |
| `verify`      | Alias for `checkout`                                                                |

</section>

<sub>[Back to top](#top)</sub>

&nbsp;

<section id="cleanup">

### 🧹 Cleanup & Maintenance

| Script    | Description                                     |
| --------- | ----------------------------------------------- |
| `delete`  | Remove build artifacts and `node_modules`       |
| `clean`   | Fully reset environment and reinstall           |
| `upgrade` | Update all dependencies via `npm-check-updates` |

</section>

<sub>[Back to top](#top)</sub>

&nbsp;

<section id="testing">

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

</section>

<sub>[Back to top](#top)</sub>

&nbsp;

<section id="linting">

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

</section>

<sub>[Back to top](#top)</sub>

&nbsp;

<section id="lighthouse">

### 💡 Lighthouse / Performance

| Script     | Description               |
| ---------- | ------------------------- |
| `lhci`     | Alias for Lighthouse CI   |
| `lhci:run` | Run Lighthouse CI autorun |

</section>

<sub>[Back to top](#top)</sub>

&nbsp;

<section id="audits">

### 📋 Audits / Validation

| Script           | Description                                          |
| ---------------- | ---------------------------------------------------- |
| `audit:coverage` | Warn about untested modules in `src/` and `scripts/` |
| `head:flatten`   | Flatten headers for Netlify                          |
| `head:validate`  | Validate headers file against project config         |

</section>

<sub>[Back to top](#top)</sub>

&nbsp;

<section id="lifecycle">

### 🔄 Lifecycle Hooks

| Script        | Description                         |
| ------------- | ----------------------------------- |
| `postinstall` | Ensures version check after install |

</section>

<sub>[Back to top](#top)</sub>
