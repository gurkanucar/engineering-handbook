# Code Quality and CI

🇬🇧 English | [🇹🇷 Türkçe](code-quality-and-ci.tr.md)

A rule that nobody checks is a suggestion. Format, lint, types, tests, build and bundle size are checked on every pull request, with the same commands a developer runs locally.

```bash
pnpm add -D prettier size-limit @size-limit/file
```

## Lint

The Vite template enables `rules-of-hooks` but not `exhaustive-deps`, so an effect with a missing dependency passes. Extend `.oxlintrc.json`:

```json
{
  "$schema": "./node_modules/oxlint/configuration_schema.json",
  "plugins": ["react", "typescript", "oxc", "jsx-a11y"],
  "rules": {
    "react/rules-of-hooks": "error",
    "react/exhaustive-deps": "error",
    "react/no-array-index-key": "error",
    "react/only-export-components": ["warn", { "allowConstantExport": true }]
  }
}
```

- `exhaustive-deps` finds effects that read stale values.
- `no-array-index-key` finds unstable list keys.
- `jsx-a11y` finds missing `alt` texts, unlabeled controls and similar problems.

A disabled rule needs a comment with the reason on the same line. The reasons behind these rules are in [Component and Effect Rules](component-rules.md).

## Format

Prettier formats everything, and nobody discusses style in a review. `.prettierrc`:

```json
{
  "semi": false,
  "singleQuote": true,
  "printWidth": 100
}
```

List generated files and the lockfile in `.prettierignore`. Turn on format-on-save in the editor.

## Bundle size

A single import can double what every visitor downloads, and nobody notices in a review. Set a limit in `.size-limit.json`:

```json
[
  {
    "name": "Initial JavaScript",
    "path": "dist/assets/index-*.js",
    "limit": "80 kB"
  }
]
```

Set the limit slightly above the current size. When it fails, either load the new code lazily or raise the limit in the same pull request, so the reviewer sees the decision.

## Scripts

```json
{
  "scripts": {
    "format": "prettier --write .",
    "format:check": "prettier --check .",
    "size": "size-limit",
    "check": "pnpm format:check && pnpm lint && pnpm typecheck && pnpm test"
  }
}
```

These replace the `check` script from [Testing](testing.md).

## Workflow

```yaml
# .github/workflows/ci.yml
name: CI

on:
  pull_request:
  push:
    branches: [main]

permissions:
  contents: read

concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: true

jobs:
  check:
    runs-on: ubuntu-latest
    timeout-minutes: 15
    steps:
      - uses: actions/checkout@v5
      - uses: pnpm/action-setup@<full-40-char-commit-sha> # v4
      - uses: actions/setup-node@v5
        with:
          node-version-file: .nvmrc
          cache: pnpm
      - run: pnpm install --frozen-lockfile
      - run: pnpm check
      - run: pnpm build
      - run: pnpm size
```

- `--frozen-lockfile` fails when `package.json` and the lockfile do not match.
- The `packageManager` field in `package.json` sets the pnpm version.
- Third-party actions are pinned to a commit SHA; see [Dependencies and Supply Chain](../../security/dependencies-and-supply-chain.md).
- Make the `check` job a required status check for `main`. Without that setting, a red pull request can still be merged.

Pull request titles and commit messages are covered in [Versioning and Commits](../../git/versioning-and-commits.md).

## Git hooks

Hooks are optional. Keep a pre-commit hook to formatting the staged files; a slow hook gets skipped with `--no-verify`. CI is the check that counts.

## References

- [Oxlint: Rules](https://oxc.rs/docs/guide/usage/linter/rules)
- [Prettier: Install](https://prettier.io/docs/install)
- [Size Limit](https://github.com/ai/size-limit)
- [pnpm: Continuous Integration](https://pnpm.io/continuous-integration)
