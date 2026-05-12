# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

A single-file (`timer.html`) meeting agenda timer that uses the [Document Picture-in-Picture API](https://developer.chrome.com/docs/web-platform/document-picture-in-picture/) to display a floating overlay during screen sharing. No build step, no dependencies.

Open it directly in Chrome 116+ or Edge 116+: `open timer.html`

## Architecture

Everything lives in `timer.html` in three sections: `<style>`, `<body>`, and `<script>`.

**Two rendering contexts share one JS execution context:**

- **Main window** — agenda editor (configure item names and durations). Rendered by `renderAgenda()` which does a full innerHTML wipe and rebuild on every change.
- **PiP window** — compact dark overlay opened via `window.documentPictureInPicture.requestWindow()`. Its DOM is built entirely in `buildPipContent(doc)` by injecting `PIP_CSS` (a JS string) and setting `doc.body.innerHTML`. Element refs are cached in the module-level `pe` object.

Because `buildPipContent` runs in the main window's script context, its event listeners and the `setInterval` callback (`updateDisplays`) close over the same `state` and `pe` variables — no postMessage or cross-window communication needed.

**State** (`state` object):
- `items[]` — `{ name: string, duration: number }` where duration is seconds (0 = no limit)
- `currentIndex` — which item is active
- `itemStartTime` — `Date.now()` ms when current item started
- `running` / `pipWindow` / `interval` — lifecycle flags

**Update loop:** `setInterval(updateDisplays, 200)` drives both `updateStatusBar()` (main window) and `updatePip()` (writes directly to `pe.*` element refs). The interval is started in `openPip()` and cleared in `stopTimer()`. `stopTimer` is also wired to the PiP window's `pagehide` event so closing the floating window cleans up correctly.

**Duration parsing** (`parseDuration`): accepts `15`, `15m`, `1h30m`, `1:30`, `90s`, or decimal minutes. Stored internally as integer seconds.

## Key constraints

- The Document PiP API requires a user gesture to open — it must be called from a click handler, not programmatically.
- `NotAllowedError` is silently swallowed (user dismissed the prompt); all other errors surface via `alert`.
- The PiP window has no access to the opener's stylesheets; all styles must be injected via `PIP_CSS`.
- `renderAgenda()` fully re-renders the list, so index-based closures (`state.items[i]`) in input handlers remain correct after adds/deletes.
