# Design principles: Journal

Draft from `README.md`. This file is thin because the visual rules were not written down anywhere I could read; Jim should add them.

## Feel

Quiet and fast. The app opens to writing, not to a feed or a dashboard.

## Patterns

- Two ways in, **Speak Entry** and **Write Entry**, both available as App Shortcuts.
- Face ID or passcode before any content is shown, and a cover in the app switcher.
- While speaking, live text appears as you talk; the final text replaces it after Stop.
- The daily reminder is a local notification with fixed text that never quotes an entry.
- Private is a clear, per-entry switch.

## Rules

- Never show entry text in a notification, widget, shortcut result or the app switcher.
- Use system components and Dynamic Type.
- Sync state is visible but calm; an unsynced entry is still safe on the phone.
