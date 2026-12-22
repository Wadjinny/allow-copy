# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

A browser extension (WXT, Manifest V3) that unlocks selecting and copying text on pages that block it, switched on per tab from the popup.

## Commands

```bash
npm run dev         # Chrome with the extension loaded; dev:firefox for Firefox
npm run compile     # type check
npm run build       # .output/chrome-mv3
npm run zip
```

There are no tests and no linter. Check changes by hand on a page that blocks copying.

## Architecture

The work is split over two content scripts, because only one of them can use extension APIs and only the other can touch the page's own handlers:

1. `entrypoints/background.ts` stores the on/off state per tab in `storage.session` and sets the badge.
2. `entrypoints/content.ts` (isolated world) asks the background for the state and passes it to the page as a `data-allow-copy` attribute and an event on `<html>`.
3. `entrypoints/unlock.content.ts` (`world: 'MAIN'`) reads those and does the unlocking. It has no `browser` API.

Both content scripts run in all frames at `document_start`, and either may be first. The attribute covers the case where the state was set
before the unlock script was listening, the event covers the rest, so keep both. The names are in `lib/protocol.ts`.

Turning it off removes the style and listeners, but inline handlers that were stripped from the page come back only after a reload.
