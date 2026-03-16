# ADR-0001: Keep Ghostty Native And Redesign AGTMUX As A Sidebar Companion

- Status: Accepted
- Date: 2026-03-15
- Deciders: AGTMUX design review

## Context

The embedded-terminal architecture hit a structural performance ceiling.

The app owned:

- the terminal host view
- the surrounding compositor shell
- redraw and focus behavior around the terminal
- a large same-window cockpit layout

That shape made native Ghostty parity difficult because the app sat between the user and the renderer.

At the same time:

- Ghostty `1.3.0`, released on March 9, 2026, introduced AppleScript automation on macOS
- the user requirement is to keep official Ghostty mostly unchanged
- the highest-value AGTMUX UX from the current repo is the session sidebar with agent status and quick actions

The design question is no longer whether AGTMUX should host terminals.

It is what minimum companion product should exist around native Ghostty.

## Decision

AGTMUX will be redesigned as a **sidebar companion** around official Ghostty.

The accepted split is:

- Ghostty owns rendering, input, IME, tabs, windows, and user terminal interaction
- tmux owns live sessions, panes, windows, and process continuity
- agtmux daemon owns agent, provider, activity, freshness, and health metadata
- AGTMUX owns the sidebar UI, managed-session bindings, restore intent, and diagnostics

The product will not keep:

- embedded `libghostty`
- a large right-side terminal workspace
- an app-owned split graph

The product will keep:

- a dense session sidebar
- local and remote session inventory
- agent status visibility
- `open`, `focus`, `reveal`, and `reopen`
- explicit degraded-state surfacing

The UI model is:

- Ghostty remains the primary work surface
- AGTMUX is a narrow side panel or sidebar app
- any larger panel is diagnostic-only, not a terminal host

The session model is:

- `managed` sessions, which AGTMUX can focus and reveal exactly only while a live binding and Ghostty capability gate are both valid
- `unmanaged` sessions, which remain visible but are not silently claimed or guessed

Ghostty automation must stay behind a narrow driver such as `GhosttyController`.

AppleScript is accepted only for low-frequency control-plane operations:

- open
- focus
- reveal
- best-effort container enumeration

## Alternatives Considered

### 1. Continue The Embedded `libghostty` Architecture

Rejected.

Reason:

- the core performance problem is structural
- same-window purity keeps AGTMUX in the terminal hot path

### 2. Keep A Full Cockpit App But Remove Embedded Terminal Rendering

Rejected as the primary shape.

Reason:

- a large right-side workspace encourages architecture creep back toward a hosted terminal product
- the user explicitly values Ghostty itself as the main UI
- the sidebar alone preserves most product value with much less risk

### 3. Launcher-Only Or Menu-Bar-Only Product

Rejected as the sole primary shape.

Reason:

- it loses the current repo's strongest persistent UX, the sidebar status browser
- the user specifically wants sidebar-based agent visibility

## Consequences

### Positive

- terminal performance ceiling is much higher because AGTMUX is no longer in the render path
- official Ghostty remains the primary user experience
- AGTMUX keeps its highest-value UX, the sidebar
- managed-session focus and reveal can still be exact
- manual Ghostty workflows remain possible

### Negative

- exact focus and reveal guarantees apply only to managed sessions
- the product becomes explicitly multi-window
- same-window terminal workbench parity is intentionally abandoned
- users must understand the difference between managed and unmanaged

### Required Follow-Through

- build `agtmux-companiond` as the long-lived binding owner
- isolate Ghostty automation behind one adapter
- gate exact `focus` and `reveal` behind live binding validation and Ghostty capability self-test
- define the companion protocol explicitly before implementation
- make `managed`, `unmanaged`, `stale`, `missing`, and `offline` visible UI states
- keep restore bounded to logical session intent

## Rationale

This direction keeps:

- the value of the current repo
- the speed of official Ghostty
- the correctness of tmux as runtime truth

while removing the architectural cause of the current performance problem.
