# add-code-copy-buttons

A userscript that adds a small "copy" button to every code block
(`pre code`, `pre.prettyprint`, `div.highlight pre`). One click copies the
block's `innerText` with `GM_setClipboard`. It runs in Tampermonkey,
Violentmonkey and ScriptCat.

The repo is a child of the `chirag127/userscripts` collection
(`scripts/add-code-copy-buttons/` there). It is published as
`chirag127/add-code-copy-buttons-userscript`.

## Layout

- `add-code-copy-buttons.user.js`: the whole script (metadata block plus one IIFE).
- `okf/`: knowledge bundle. Start at `okf/index.md`.
- `README.md`: user docs. `LICENSE`: MIT.

## Commands

There is no build step, no `package.json` and no CI in this repo.

Syntax check (build, test and lint in one):

```sh
node --check add-code-copy-buttons.user.js && echo SYNTAX_OK
```

Healthy output:

```text
SYNTAX_OK
```

Collection checks run from the parent `userscripts` folder (defined in its
`package.json`): `pnpm run validate` (metadata), `pnpm test` (Node tests),
`pnpm run lint` (both plus catalog-builder syntax). Each exits 0 when healthy.

## Constraints

- Keep the script a single `.user.js` file with no dependencies.
- Bump `@version` on every behavior change. `@updateURL` and `@downloadURL`
  point at the raw file on `main`, but managers update users only when
  `@version` increases; a push without a bump reaches no one.
- The per-block copy button is the script's purpose. Add no other on-page
  launchers or panels; settings go in the userscript manager menu
  (`GM_registerMenuCommand`).
- Keep injection idempotent (`data-ccb-injected`) and do not change the
  position of hosts that are not `static`.
- Keep the feature free: no paid service or API key.
- Commit here first, push, then update the gitlink in the parent collection.

## Knowledge

See `okf/index.md` for architecture, commands and design decisions.
