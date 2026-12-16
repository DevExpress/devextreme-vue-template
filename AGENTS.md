## Dependency audit alerts

Notes for the `resolve-audit-alerts` skill: fixing `pnpm audit` alerts with lockfile updates and scoped overrides.

### Conventions
- Commit message and PR title: `security: Fix pnpm audit alerts`, or something more specific for a single change, e.g. `security: Update semver (GHSA-rfgr-cjwv-66j6)`.
- PR: assign it to yourself, with no reviewers or labels. CODEOWNERS requests reviews.
- Same-major bumps of direct dependencies are fine when the lockfile can't fix an advisory: PR #113 bumped `vue` within its major.

### Checks CI runs
- `pnpm run build`. The deploy workflow runs `vite build`; CI doesn't lint.

### Known quirks
- The `lint` script runs `eslint . --fix`. To check without rewriting files, run `pnpm exec eslint .`. As of 2026-12-16 it reports 2 errors on `master` as well (`src/views/tasks-page.vue` preserve-caught-error, `vue.config.js` no-undef), so compare the result with `master`.
