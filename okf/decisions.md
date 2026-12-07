---
type: Reference
description: Design decisions visible in the add-code-copy-buttons source.
tags: [decisions, userscript]
generated: {by: claude-code, at: 2026-12-07}
---

# Decisions

- Position the button against the `pre`, not the inner `code`, so it covers the whole block.
- Only set `position: relative` when the host is static. Do not fight host page layout.
- Mark hosts with `data-ccb-injected` so repeated scans are idempotent.
- Coalesce mutation bursts with a microtask flag, not a timer.
- Use `GM_setClipboard` instead of `navigator.clipboard` [GUESS: avoids secure-context and permission limits].
- Toggle via menu command and reload, instead of live teardown.
- Very high `z-index` (2147483646) so the button stays above page content.
