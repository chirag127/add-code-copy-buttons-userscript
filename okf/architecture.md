---
type: Architecture
description: Structure and runtime flow of add-code-copy-buttons.user.js.
tags: [userscript, architecture, clipboard]
generated: {by: claude-code, at: 2026-12-07}
---

# Architecture

The repo is one file, `add-code-copy-buttons.user.js`. It runs at `document-idle` on all URLs (`*://*/*`).

## Flow

1. Read `GM_getValue('enabled', true)`. Register a menu command that flips it and reloads the page.
2. If disabled, stop.
3. `scan(document)` finds `pre code, pre.prettyprint, div.highlight pre`.
4. `inject` picks the host. For `code` inside `pre`, the host is the `pre`.
5. The host gets `data-ccb-injected="1"`. A second inject on the same host is skipped.
6. If the host is `position: static`, it is set to `relative`. A button is appended at top-right.
7. Click calls `GM_setClipboard(codeEl.innerText)`. The label shows "copied" for 1000 ms.
8. A `MutationObserver` on `document.body` (childList, subtree) rescans. Bursts are merged into one scan with `queueMicrotask`.

## Grants

`GM_setClipboard`, `GM_registerMenuCommand`, `GM_getValue`, `GM_setValue`.
