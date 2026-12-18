# TypeScript

This folder holds the repository's TypeScript project, once it has one: its `package.json` and `package-lock.json`, its source under `src/`, and its tests. CI's TypeScript job starts as soon as `typescript/package.json` exists, and runs its `check` script, which must run the compiler, ESLint, Prettier's check, and the Vitest tests.

The rules are in [STYLE.md](../STYLE.md) and [TypeScript style](../docs/style/typescript.md); [CONTRIBUTING.md](../CONTRIBUTING.md#running-the-checks) has the commands CI runs. Replace this file with the project's own README when the project is added.
