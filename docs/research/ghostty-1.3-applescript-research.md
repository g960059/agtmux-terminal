# Ghostty 1.3 AppleScript Research

- Date: 2026-03-15
- Scope: official Ghostty documentation relevant to using Ghostty `1.3` as an externally orchestrated native renderer on macOS

## Summary

Ghostty `1.3.0` is the release that made this architecture credible.

The key finding is that Ghostty on macOS now exposes a native AppleScript dictionary that can inspect and control windows, tabs, splits, and terminals. That is enough to treat Ghostty as the render plane and move AGTMUX into a sidecar control plane.

At the same time, Ghostty explicitly says this AppleScript support is a preview feature in `1.3`, and the project expects breaking API changes in `1.4`. That means the product should depend on it only through a narrow adapter boundary.

## What Was Verified

### 1. Release Timing And Current Official Release Notes

Official Ghostty release notes list:

- `1.3.0` released on March 9, 2026

The Ghostty download page also showed version `1.3.0` in this research pass on March 15, 2026.

Sources:

- https://ghostty.org/docs/install/release-notes
- https://ghostty.org/docs/install/release-notes/1-3-0
- https://ghostty.org/download

### 2. AppleScript Was Introduced In Ghostty 1.3.0

Ghostty's feature docs explicitly state that AppleScript support was introduced in `1.3.0`.

Source:

- https://ghostty.org/docs/features/applescript

### 3. Scope Of The AppleScript Object Model

Ghostty documents a hierarchical AppleScript model:

- application
- windows
- tabs
- terminals

It states that scripts can inspect and control windows, tabs, splits, and individual terminals.

Source:

- https://ghostty.org/docs/features/applescript

### 4. Supported Automation Capabilities

The `1.3.0` release notes state that AppleScript can be used for:

- creation and navigation actions
- sending text input
- sending key input
- sending mouse input

The docs position it for workflows such as:

- automated terminal layouts
- command broadcasting
- jumping to terminals by working directory

Sources:

- https://ghostty.org/docs/install/release-notes/1-3-0
- https://ghostty.org/docs/features/applescript

### 5. Operational Characteristics

Ghostty says AppleScript is:

- enabled by default
- protected by macOS Automation permissions
- disableable with `macos-applescript = false`

This matters because AGTMUX must treat:

- installation absence
- TCC denial
- disabled AppleScript

as explicit user-visible states.

Sources:

- https://ghostty.org/docs/install/release-notes/1-3-0
- https://ghostty.org/docs/features/applescript

### 6. Stability And Compatibility Warning

Ghostty explicitly marks AppleScript as a preview feature in `1.3` and says it expects breaking API changes plus significant additions in `1.4` based on user feedback.

This is the main reason the architecture should not leak AppleScript details across the app.

Source:

- https://ghostty.org/docs/install/release-notes/1-3-0

### 7. Broader 1.3 Signals Relevant To Architecture

The `1.3.0` release notes also matter because they show Ghostty invested heavily in:

- performance improvements
- renderer rearchitecture
- better damage tracking
- lower renderer lock hold time
- stability work

That strengthens the case for keeping Ghostty on the hot path rather than embedding it inside a more complex host shell.

The same release notes also say the project is increasing focus on `libghostty`, but that the GUI app and `libghostty` will have separate release cycles.

Source:

- https://ghostty.org/docs/install/release-notes/1-3-0

## Architectural Implications

### What AppleScript Is Good Enough For

Use AppleScript for:

- `open`
- `focus`
- `reveal`
- native placement selection such as tab or split or window
- low-frequency enumeration of Ghostty terminal containers

### What AppleScript Should Not Be Used For

Do not use AppleScript for:

- hot-path input
- scrolling
- high-frequency polling
- ownership inference by repeated runtime scraping

### Why A Driver Boundary Is Mandatory

Because the feature is explicitly preview-level in `1.3`, the product should isolate it behind a single adapter such as `GhosttyController`.

The rest of the system should deal in:

- logical `SessionRef`
- binding tokens
- explicit degraded states
- driver-local terminal locators

not raw AppleScript strings or assumptions about the scripting dictionary.

## Recommended Product Stance

1. Treat Ghostty as the native renderer, not a view embedded inside AGTMUX.
2. Treat AppleScript as control-plane infrastructure only.
3. Build explicit user-visible states for missing Ghostty, unsupported versions, and denied Automation permissions.
4. Preserve a fallback-free contract: if Ghostty orchestration is unavailable, say so clearly rather than pretending the same guarantees still hold.

## Notes

This research pass intentionally used Ghostty primary sources only.

If implementation work begins, the next concrete step should be to validate the installed app's AppleScript dictionary via:

```sh
sdef /Applications/Ghostty.app | less
```

and a minimal availability probe such as:

```sh
osascript -e 'tell application "Ghostty" to get version'
```
