---
type: Reference
description: Checks for this userscript and their healthy output.
tags: [commands, checks]
generated: {by: claude-code, at: 2026-12-07}
---

# Commands

## Syntax check (this repo)

```sh
node --check add-code-copy-buttons.user.js && echo SYNTAX_OK
```

Healthy output (verified 2026-12-07):

```text
SYNTAX_OK
```

## Collection checks (parent repo `userscripts`)

Run from the parent `userscripts` folder. Defined in its `package.json`.

- `pnpm run validate`: checks userscript metadata.
- `pnpm test`: runs `node --test "tests/*.test.mjs"`.
- `pnpm run lint`: validate, tests, and catalog-builder syntax check.

Not run here. Healthy output is a zero exit code [GUESS on exact text].

## Install

Open the raw `@updateURL` in a browser with Tampermonkey, Violentmonkey or ScriptCat. There is no build step.
