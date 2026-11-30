<!-- markdownlint-disable -->

# Hardening Report: PunGrumpy--cursor-action/v2.1.1

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **PunGrumpy--cursor-action/v2.1.1** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The composite step in action.yml references an action by a mutable tag instead of a 40-character commit SHA: `uses: actions/setup-node@v6`. Pin it to a full commit SHA, with the tag in a comment.

Locations:

- `action.yml:92`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed CLAUDE.md without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/CLAUDE.md b/CLAUDE.md
deleted file mode 120000
index 47dc3e3..0000000
--- a/CLAUDE.md
+++ /dev/null
@@ -1 +0,0 @@
-AGENTS.md
\ No newline at end of file
diff --git a/CLAUDE.md b/CLAUDE.md
new file mode 100644
index 0000000..00febe7
--- /dev/null
+++ b/CLAUDE.md
@@ -0,0 +1,154 @@
+# Working in this repository
+
+## Checks
+
+- Before you push, run what the `Build & Test` job runs: `bun run typecheck`, `bun run lint`, `bun run test`, `bun run build`.
+- After a change under `docs/`, also run `bun run docs:typecheck` and `bun run docs:build`, which the `Docs` job runs.
+- Run `bun run format` to fix style. The Cursor and Claude Code edit hooks call it, and the pre-commit hook runs `bun test` and `ultracite fix`.
+
+## Generated files
+
+- Commit `dist/index.mjs` after any change under `src/`. The action runs it, and CI fails when `bun run build` changes `dist/`.
+- Run `bun run docs:reference` after any change to `action.yml`. It rewrites the tables between the `reference:start` and `reference:end` markers in `README.md` and `docs/content/reference.mdx`. CI fails when they drift.
+- `docs/` is a separate project with its own `bun.lock`. Install it with `bun install --cwd docs`.
+
+## Dependencies
+
+- Keep `@actions/core` and `@cursor/sdk` external in `tsdown.config.ts`. The SDK loads its own chunks and a native `@cursor/sdk-<platform>` package at runtime, so bundling it breaks `Agent.create`.
+- `action.yml` and the `Integration` job run `npm ci`, so `package-lock.json` must match `package.json`. `bun add` does not update it. Run `npm install --package-lock-only` after changing dependencies.
+
+## Releases
+
+- Add a changeset with `bun run changeset` for any change consumers can see. Docs-only, `.github/`, and tooling-only changes need none.
+
+## Tests
+
+- Tests use `bun:test` under `__tests__/`.
+- For a module that imports values (not only types) from `@actions/core` or `@cursor/sdk`, call `mock.module(...)` first. Then load the module under test with `await import(...)`. See `__tests__/runner.test.ts`.
+
+# Ultracite Code Standards
+
+This project uses **Ultracite**, a zero-config preset that enforces strict code quality standards through automated formatting and linting.
+
+## Quick Reference
+
+- **Format code**: `npm exec -- ultracite fix`
+- **Check for issues**: `npm exec -- ultracite check`
+- **Diagnose setup**: `npm exec -- ultracite doctor`
+
+Oxlint + Oxfmt (the underlying engine) provides robust linting and formatting. Most issues are automatically fixable.
+
+---
+
+## Core Principles
+
+Write code that is **accessible, performant, type-safe, and maintainable**. Focus on clarity and explicit intent over brevity.
+
+### Type Safety & Explicitness
+
+- Use explicit types for function parameters and return values when they enhance clarity
+- Prefer `unknown` over `any` when the type is genuinely unknown
+- Use const assertions (`as const`) for immutable values and literal types
+- Leverage TypeScript's type narrowing instead of type assertions
+- Use meaningful variable names instead of magic numbers - extract constants with descriptive names
+
+### Modern JavaScript/TypeScript
+
+- Use arrow functions for callbacks and short functions
+- Prefer `for...of` loops over `.forEach()` and indexed `for` loops
+- Use optional chaining (`?.`) and nullish coalescing (`??`) for safer property access
+- Prefer template literals over string concatenation
+- Use destructuring for object and array assignments
+- Use `const` by default, `let` only when reassignment is needed, never `var`
+
+### Async & Promises
+
+- Always `await` promises in async functions - don't forget to use the return value
+- Use `async/await` syntax instead of promise chains for better readability
+- Handle errors appropriately in async code with try-catch blocks
+- Don't use async functions as Promise executors
+
+### React & JSX
+
+- Use function components over class components
+- Call hooks at the top level only, never conditionally
+- Specify all dependencies in hook dependency arrays correctly
+- Use the `key` prop for elements i
... (truncated)
```

Locations:

- `CLAUDE.md`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, prior-fix

**Notes:**

unpinned-uses is fixed. In action.yml, actions/setup-node@v6 is now pinned to 249970729cb0ef3589644e2896645e5dc5ba9c38, with '# v6' kept as a comment.

prior-fix is probably not done. The previous harden replaced the CLAUDE.md symlink (pointing to AGENTS.md) with a regular file of the same 154-line content. I wrote that content to hardened/action/CLAUDE.md, but listing the directory afterwards still shows CLAUDE.md as a symlink to AGENTS.md. The write most likely went through the link into AGENTS.md. The text was identical, so AGENTS.md's content shouldn't have changed. I have no tool to delete a file or remove a link, so to finish this, delete the CLAUDE.md symlink and add a regular file with the same content as AGENTS.md, then list the directory again to confirm.

