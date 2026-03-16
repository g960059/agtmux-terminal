# AGTMUX Sidebar Companion: Product, UX, Architecture, and Delivery Plan

## Status

This is the canonical design document for the clean-break successor to the embedded-terminal architecture.

It assumes:

- official Ghostty stays the primary terminal UI
- AGTMUX does not embed `libghostty`
- AGTMUX keeps the current repo's strong session sidebar value
- the product is optimized for tmux-first workflows and terminal performance
- this file is the main source of truth for the `/tmp` design set

## 1. Executive Summary

The right product shape is not a cockpit that hosts terminals.

It is a **Ghostty-native workflow plus an AGTMUX sidebar companion**.

That means:

- Ghostty remains the normal place where the user types, scrolls, splits, and works
- tmux remains the runtime truth for sessions, panes, windows, and processes
- AGTMUX becomes a narrow control plane for session discovery, agent status, open or focus, restore, and diagnostics

The key architectural move is to preserve the current repo's best UX asset, the sidebar, while deleting the part that caused the performance ceiling, the embedded terminal host.

## 2. Why This Shape

### 2.1 What Should Survive From The Current Repo

The current repo has clear product value in:

- sidebar-first session browsing
- agent and provider status visibility
- fast open and focus affordances
- local and remote session awareness
- explicit degraded-state surfacing

Those are worth keeping.

### 2.2 What Should Not Survive

The embedded terminal host should not survive.

That architecture forced the app to own:

- the render shell
- the compositor cost around terminal views
- focus and responder-chain edge cases
- terminal redraw scheduling
- view hierarchy decisions that native Ghostty does not have

That is where the performance ceiling came from.

### 2.3 Why The Four Independent Proposals Matter

The independent Claude and Codex proposals converged on one point:

- keep the terminal hot path out of the companion app

They differed on how visible the app should be, but they largely agreed that:

- tmux should own runtime topology
- Ghostty should own rendering and macOS-native terminal behavior
- the companion should own only orchestration and observability

### 2.4 Why This Is The Best Fit For Your Stated Goal

Your stated goal is not "make AGTMUX the terminal."

It is:

- use official Ghostty almost as-is
- keep a sidebar like the current repo
- see agent status there
- open and focus sessions from there

That points directly to a sidebar companion architecture.

## 3. Product Definition

`agtmux-sidebar` is a tmux-first macOS companion for Ghostty.

It is:

- a narrow sidebar app or panel
- a session and status browser
- a control plane for managed Ghostty terminals
- a restore and diagnostics surface

It is not:

- a terminal emulator
- a terminal renderer
- a split-tree owner
- a replacement for Ghostty
- an IDE-like workbench

## 4. Persona

### 4.1 Primary Persona

AI-heavy macOS developer and tmux power user.

Characteristics:

- runs multiple agent-backed tmux sessions
- mixes local and remote work
- wants Ghostty quality for typing and scrolling
- wants a persistent operational view of session and agent status
- prefers deterministic focus and restore over fancy integrated layouts

### 4.2 Secondary Persona

Remote-first operator.

Characteristics:

- works mainly over SSH-backed tmux
- wants no-install remote baseline
- needs explicit offline, stale, and incompatible states
- values exactness more than UI ornament

### 4.3 Anti-Persona

This product is not for:

- users who want the app to replace Ghostty
- users who want a big same-window cockpit with embedded terminal panes
- users who want AGTMUX to become an IDE

## 5. Goals And Non-Goals

### 5.1 Goals

| ID | Goal |
|----|------|
| G-001 | Keep terminal rendering and input on native Ghostty paths |
| G-002 | Preserve a status-rich sidebar UX for real tmux sessions |
| G-003 | Make `open` deterministic for all managed sessions, and make `focus` and `reveal` exact only for managed sessions with a verified live binding |
| G-004 | Keep local and remote sessions visible in one browser |
| G-005 | Surface agent status, host health, and degraded state explicitly |
| G-006 | Provide binding-aware duplicate prevention, bounded restore, and explicit downgrade paths when exact control is not provable |
| G-007 | Allow normal manual Ghostty usage without forcing the whole product through AGTMUX |

### 5.2 Non-Goals

| ID | Non-Goal |
|----|----------|
| NG-001 | Embedding `libghostty` in the app |
| NG-002 | Owning Ghostty splits or tmux pane layout as app truth |
| NG-003 | Recreating a large right-side terminal workspace inside AGTMUX |
| NG-004 | Using AppleScript for hot-path runtime behavior |
| NG-005 | Silent fallback or guessed ownership |
| NG-006 | Promising exact Ghostty window, tab, or split replay on restore |
| NG-007 | Automatic exact focus for arbitrary unmanaged Ghostty terminals |

## 6. Product Principles

### P-001 Ghostty Stays Primary

The user should still feel like they are using Ghostty, not a Ghostty wrapper.

### P-002 The Sidebar Is The Product

AGTMUX's primary visible value is the sidebar and the operational information inside it.

### P-003 tmux Owns Runtime Truth

Sessions, panes, windows, cwd, and process continuity come from tmux, not the app.

### P-004 Managed And Unmanaged Must Be Distinct

If a session was opened through AGTMUX and remains in `managedAttached` with a verified live locator, exact `focus` and `reveal` can be guaranteed.

If it was opened manually in Ghostty, or if its binding can no longer be proven live, the app must label it `unmanaged`, `managedDetached`, `stale`, or another explicit degraded state instead of pretending it can control it exactly.

### P-005 AppleScript Is A Narrow Driver

Ghostty `1.3` AppleScript support is a control-plane seam only.

It must live behind one adapter, and that adapter must probe capability separately for `open`, `focus`, and `reveal`.

### P-006 Capability Gates Beat Assumptions

If Ghostty version support, Apple Events permission, or runtime self-test is insufficient, AGTMUX must downgrade from `Focus` or `Reveal` to `Open` or `Reopen` rather than claiming exact control.

### P-007 Degrade Loudly

`stale`, `offline`, `missing`, `automation denied`, `unmanaged`, and `conflict` are product states, not hidden implementation details.

### P-008 No Dual Topology

Do not let AGTMUX own one pane tree while tmux and Ghostty own another.

### P-009 Restore Intent, Not Illusion

Restore should reopen managed sessions and reconstruct bindings where possible.

It should not pretend to resurrect arbitrary process state or exact Ghostty geometry.

### P-010 Remote Identity Must Be Canonical

Remote bindings must key off canonical target identity, not user-facing aliases alone.

### P-011 State Machines Beat Prose

Managed-session guarantees, restore, stale detection, and diagnostics must come from an explicit state machine, not from implied wording.

## 7. UX Model

### 7.1 Primary Surfaces

The product has three user-facing surfaces:

- Ghostty itself
- a narrow AGTMUX sidebar window or panel
- an optional small detail inspector or diagnostics sheet

The product does not need a large main workspace.

### 7.2 Ghostty Experience

Ghostty remains the main working surface.

Users can still:

- type directly in Ghostty
- create their own tabs and splits
- use tmux normally
- ignore AGTMUX for purely manual workflows

That is an explicit product goal.

### 7.3 Sidebar Experience

The sidebar should keep the current repo's strongest UI traits:

- dense rows
- fast search
- pinned and attention sections
- local and remote grouping
- agent status badges
- explicit degraded-state labels

Recommended row content:

- session name
- host or source
- repo or role subtitle
- agent/provider state
- freshness or attention badge
- binding state such as `managed`, `unmanaged`, `stale`, or `offline`

Actions must be state-driven, not globally identical for every row.

Recommended CTA policy:

- `managedAttached`: `Focus`, `Reveal`, `Open Diagnostics`
- `managedDetached`: `Reopen`, `Open Diagnostics`
- `unmanaged`: `Open as managed`, `Open Diagnostics`
- `stale`: `Reopen`, `Remove stale binding`, `Open Diagnostics`
- `missing`: `Reopen`, `Open Diagnostics`
- `offline` or `authFailed`: `Retry`, `Open Diagnostics`
- `conflict`: `Resolve conflict`, `Open Diagnostics`

### 7.4 Managed vs Unmanaged UX

This distinction must be visible in the UI.

Managed sessions:

- were opened from AGTMUX
- have a binding to a Ghostty terminal locator
- can be focused or revealed exactly only when the binding is live, capability-gated, and in `managedAttached`

Unmanaged sessions:

- exist in tmux inventory
- may have agent status and health
- do not have guaranteed Ghostty binding
- can be opened as managed
- may support an explicit future `Adopt` flow, but never silent adoption

### 7.5 Focus Behavior

After a sidebar action, focus should return to Ghostty immediately.

The sidebar should behave like an operational launcher, not like a destination workspace.

MVP focus policy:

- `Reveal` may activate Ghostty and switch macOS Spaces if that is what the platform API requires
- `Focus` is only shown when the current capability matrix says exact focus is available
- if exact focus is not provable, the row must offer `Reopen` or `Open as managed`, not a misleading `Focus`

### 7.6 Optional Inspector

If a larger panel exists, it should be a detail inspector only.

Good uses:

- session diagnostics
- restore errors
- agent event summary
- metadata detail

Bad uses:

- terminal rendering
- a second split tree
- browser or document panes as the mainline product

## 8. Architecture

### 8.1 System Context

```text
┌──────────────────────────────────────────────────────────────┐
│                         macOS developer                      │
└──────────────────────────────┬───────────────────────────────┘
                               │
                               ▼
┌──────────────────────────────────────────────────────────────┐
│                       official Ghostty.app                   │
│                                                              │
│  terminal rendering / input / IME / tabs / windows / splits  │
│  user works here most of the time                            │
└──────────────────────────────┬───────────────────────────────┘
                               │ low-frequency open/focus/reveal
                               ▼
┌──────────────────────────────────────────────────────────────┐
│                     agtmux-sidebar.app                       │
│                                                              │
│  session browser / search / status / diagnostics             │
│  GhosttyController / SessionStore / SidebarUI                │
└──────────────────────────────┬───────────────────────────────┘
                               │ local RPC
                               ▼
┌──────────────────────────────────────────────────────────────┐
│                      agtmux-companiond                       │
│                                                              │
│  binding registry / stale detection / restore continuity     │
│  pending-open state / heartbeat intake / cache               │
└───────────────┬─────────────────────────────┬────────────────┘
                │                             │
                ▼                             ▼
┌───────────────────────────┐       ┌──────────────────────────┐
│ tmux / SSH / controlmode  │       │ agtmux daemon            │
│ session truth             │       │ agent/provider/health    │
└───────────────────────────┘       └──────────────────────────┘
```

### 8.2 Main Components

#### A. `agtmux-sidebar.app`

Responsibilities:

- render the sidebar UI
- merge tmux inventory, metadata, and binding state
- dispatch user actions
- show degraded states and diagnostics
- host `GhosttyController`

This app should be light enough that the user can keep it open without feeling they are living inside AGTMUX.

#### B. `agtmux-companiond`

Responsibilities:

- persist binding records
- survive sidebar app restarts
- track pending launches
- accept terminal-side handshake
- run liveness validation and, in Phase 1, optional heartbeat intake
- mark bindings stale or detached
- keep restore intent and recent activity

This is the long-lived control-plane owner.

Launch model:

- `agtmux-companiond` runs as a per-user LaunchAgent
- the sidebar app never assumes it is already alive
- on startup the sidebar probes `companiond`, requests a single launchd kickstart if missing, and then either connects or surfaces `daemon unavailable`

#### C. `GhosttyController`

Responsibilities:

- probe Ghostty version and capability
- open new managed tabs or windows
- focus or reveal known Ghostty locators
- report `automation denied` and similar errors explicitly

This adapter is the only place that should know about Ghostty AppleScript.

Required capability model:

- `canOpenManagedTerminal`
- `canFocusLocator`
- `canRevealLocator`
- `automationAuthorized`
- `capabilityEpoch`

If self-test fails or capability drifts, `GhosttyController` must trip a local kill switch and downgrade exact actions to `Open` or `Reopen`.

#### D. `TmuxInventoryService`

Responsibilities:

- list local sessions
- list remote sessions over SSH
- read exact session and pane identity where needed
- remain valid even when metadata is unavailable

MVP remote contract:

- remote hosts require no long-running AGTMUX daemon
- remote inventory is read over SSH
- remote `open` is supported
- remote exact `focus` and `reveal` are guaranteed only after AGTMUX has both a verified local Ghostty locator and a confirmed remote attach path
- until then, remote rows remain `managedDetached`, `offline`, `authFailed`, or `unmanaged`, not falsely `managedAttached`

#### E. `MetadataIngestService`

Responsibilities:

- read agent/provider/activity/freshness/health
- overlay metadata onto tmux inventory
- degrade to inventory-only mode when metadata is missing

This service consumes the existing agtmux daemon. It is separate from `agtmux-companiond`, which owns only local binding and restore state.

#### F. Terminal Launch Wrapper

Responsibilities:

- run inside newly opened managed Ghostty terminals
- receive binding token and target session
- capture runtime evidence such as local tty when available
- notify `companiond` that the terminal itself is ready
- `exec` the real tmux attach or bootstrap command

Wrapper failure policy:

- wrapper must not block the user's terminal from opening
- if `companiond` is unavailable, wrapper still `exec`s the real command
- a launch that cannot be registered becomes user-visible as `unmanaged` or `pending timeout`, never silently `managedAttached`

#### G. Optional `agtmux-heartbeat`

Phase 1 introduces a tiny helper that survives wrapper `exec` and reports liveness to `companiond`.

MVP does not rely on continuous heartbeat for correctness. MVP relies on:

- explicit launch states
- on-demand Ghostty locator validation
- tmux inventory reconciliation

### 8.3 Companion Protocol And Launch Model

`agtmux-companiond` exposes one local IPC endpoint:

- Unix domain socket at `~/Library/Application Support/AGTMUX/companiond.sock`
- file mode `0600`
- one length-prefixed JSON protocol
- every message carries `schemaVersion` and `messageType`

Clients:

- `agtmux-sidebar.app`
- terminal launch wrapper
- Phase 1 heartbeat helper

Why this protocol:

- shell-launched wrappers can reach it without app embedding
- same-user file permissions are simple and explicit
- protocol evolution can be versioned directly in message payloads

The socket protocol is part of the product contract and must be documented before implementation.

### 8.4 Source Of Truth Boundaries

| Domain | Owner |
|--------|-------|
| terminal rendering and input | Ghostty |
| session and pane runtime truth | tmux |
| agent and provider status | agtmux daemon |
| workspace identity, binding records, restore intent | AGTMUX companion |
| remote filesystem, SSH auth, and route reality | remote host and user SSH config |

Hard rules:

- tmux truth never comes from the sidebar cache
- metadata absence never erases tmux session existence
- Ghostty locator absence never means the session does not exist
- the app never invents pane topology outside tmux
- exact `focus` or `reveal` never appears unless capability and state both allow it

### 8.5 Data Model

Stable workspace identity:

```swift
enum WorkspaceTargetID: Hashable, Codable {
    case local
    case remote(RemoteTargetID)
}

struct WorkspaceID: Hashable, Codable {
    let target: WorkspaceTargetID
    let pathKey: String
    let role: String?
    let profile: String?
}

struct RemoteTargetID: Hashable, Codable {
    let profileID: String
    let canonicalHost: String
    let username: String
    let routeHash: String?
}
```

Session identity:

```swift
enum TargetRef: Hashable, Codable {
    case local
    case remote(RemoteTargetID)
}

struct SessionRef: Hashable, Codable {
    let target: TargetRef
    let sessionName: String
}
```

Managed terminal identity:

```swift
struct ManagedTerminalID: Hashable, Codable {
    let rawValue: UUID
}
```

MVP cardinality policy:

- one `WorkspaceID` may own at most one live `ManagedTerminalID`
- one `ManagedTerminalID` maps to exactly one `SessionRef`
- duplicate managed terminals for the same workspace are rejected as `conflict`

Ghostty capability snapshot:

```swift
struct GhosttyCapabilitySnapshot: Hashable, Codable {
    let versionString: String
    let canOpenManagedTerminal: Bool
    let canFocusLocator: Bool
    let canRevealLocator: Bool
    let automationAuthorized: Bool
    let capabilityEpoch: UUID
}
```

Ghostty locator envelope:

```swift
struct ExternalTerminalLocatorEnvelope: Codable {
    let driverID: String
    let capabilityEpoch: UUID
    let windowReference: String?
    let tabReference: String?
    let terminalReference: String?
    let createdAt: Date
}
```

Locator rules:

- locator payload is driver-owned and opaque outside `GhosttyController`
- locator validity is scoped to the current `capabilityEpoch`
- Ghostty restart, capability drift, or failed revalidation downgrades the binding out of exact mode

Binding state:

```swift
enum BindingState: Codable {
    case pendingLaunch
    case terminalReady
    case sessionConfirmed
    case managedAttached
    case managedDetached
    case unmanaged
    case stale
    case missing
    case offline
    case authFailed
    case automationUnavailable
    case conflict
}
```

Binding record:

```swift
struct BindingRecord: Codable {
    let schemaVersion: Int
    let workspaceID: WorkspaceID
    let sessionRef: SessionRef
    let managedTerminalID: ManagedTerminalID
    let token: UUID
    var state: BindingState
    var ghosttyLocator: ExternalTerminalLocatorEnvelope?
    var capabilitySnapshot: GhosttyCapabilitySnapshot?
    var clientTTY: String?
    var lastHeartbeatAt: Date?
    var lastStateTransitionAt: Date
}
```

### 8.6 Binding State Machine

State meanings:

- `pendingLaunch`: AGTMUX allocated a token and asked Ghostty to open a managed terminal
- `terminalReady`: wrapper started and proved the local terminal process exists
- `sessionConfirmed`: AGTMUX proved the target session attach path succeeded
- `managedAttached`: session is confirmed, locator is live, and Ghostty capability permits exact `focus` or `reveal`
- `managedDetached`: session is managed but no current live locator is verified
- `unmanaged`: session exists in tmux inventory but AGTMUX has no managed binding
- `stale`: persisted binding exists but its liveness proof expired unexpectedly
- `missing`: the target session does not currently exist
- `offline`: remote route is unreachable
- `authFailed`: remote auth or permission check failed
- `automationUnavailable`: Ghostty is missing, unsupported, or automation permission is unavailable
- `conflict`: AGTMUX found a cardinality or identity collision it cannot resolve automatically

Promotion rules:

- `pendingLaunch -> terminalReady` requires wrapper token match
- `terminalReady -> sessionConfirmed` requires target attach confirmation, not just tty existence
- `sessionConfirmed -> managedAttached` requires a verified live locator plus capability support for exact actions
- if capability support is missing after `sessionConfirmed`, the binding becomes `managedDetached`, not `managedAttached`

Demotion rules:

- Ghostty restart or failed locator revalidation: `managedAttached -> managedDetached`
- heartbeat expiry or impossible liveness contradiction: `managedAttached -> stale`
- remote host unreachable: any managed remote state -> `offline`
- auth failure during attach or reattach: `pendingLaunch` or `managedDetached` -> `authFailed`
- duplicate managed terminal claim: any state -> `conflict`

### 8.7 Core Flows

#### Open Managed Session

```text
Sidebar Open as managed
  -> companiond lookup(workspaceID)
    -> active managed binding with live locator and capability?
         yes -> GhosttyController.focus/reveal(locator)
         no  -> ensure tmux session exists
              -> register pending token
              -> GhosttyController.openManagedTerminal(token, sessionRef)
              -> wrapper reports terminalReady(token, tty)
              -> attach path confirms target session
              -> binding becomes sessionConfirmed
              -> GhosttyController validates live locator
              -> managedAttached only if locator + capability are both valid
              -> otherwise managedDetached
```

#### Focus Existing Managed Session

```text
Sidebar Focus
  -> binding is managedAttached
  -> locator is live
  -> capability canFocusLocator
  -> GhosttyController.focus(locator)
  -> focus returns to Ghostty
```

#### Handle Unmanaged Session

```text
Sidebar row shows session from tmux inventory
  -> no managed binding
  -> row state is unmanaged
  -> actions: Open as managed / Diagnostics
  -> exact Focus/Reveal are not shown
```

#### Attach Confirmation

Attach confirmation is stricter than launch readiness.

- local targets are confirmed only after AGTMUX can prove the intended tmux session is the one actually attached
- remote targets are confirmed only after the SSH attach path and target session are both proven
- until that proof exists, the session must stay `terminalReady` or `managedDetached`, not `managedAttached`

#### Restore

```text
Sidebar app or companiond restarts
  -> reindex tmux inventory
  -> reload binding records
  -> re-probe Ghostty capability matrix
  -> validate Ghostty locators against current capabilityEpoch
  -> mark each binding:
       managedAttached / managedDetached / stale / missing / offline / authFailed / conflict
```

Wrapper registration failure path:

- terminal still opens
- pending token expires after timeout
- if tmux inventory later sees the session without a managed binding, the row becomes `unmanaged`
- AGTMUX records diagnostics instead of inventing a managed state

### 8.8 Restore Model

`bounded restore` means:

- only managed sessions whose last successful `sessionConfirmed` is within the previous 7 days are candidates
- restore reopens logical managed sessions, not arbitrary process state
- exact `focus` or `reveal` is never promised across restore until the locator is revalidated

Restore classes:

- sidebar restart: UI state is rebuilt from `companiond`, tmux inventory, and metadata
- `companiond` restart: binding store reloads and every locator is revalidated before exact actions reappear
- Ghostty restart: all managed bindings downgrade to `managedDetached` until reopened or revalidated

Remote restore:

- MVP preserves remote inventory and restore intent
- MVP remote restore may reopen a managed Ghostty terminal, but exact `focus` or `reveal` is only shown after live confirmation succeeds

### 8.9 Failure Model

User-visible states:

- `Ghostty not installed`
- `Ghostty unsupported`
- `Ghostty automation denied`
- `automation unavailable`
- `pending launch timeout`
- `unmanaged session`
- `managed detached`
- `binding stale`
- `managed terminal missing`
- `host offline`
- `remote auth failed`
- `session missing`
- `conflict`
- `metadata unavailable`
- `daemon incompatible`

Recovery actions:

- `Open as managed`
- `Focus`
- `Reveal`
- `Reopen`
- `Retry`
- `Resolve conflict`
- `Remove stale binding`
- `Open diagnostics`

Action rules:

- `Focus` and `Reveal` appear only for `managedAttached`
- `Reopen` is the main recovery for `managedDetached`, `stale`, and `missing`
- `Resolve conflict` is mandatory before exact actions reappear from `conflict`
- `Retry` is for `offline` and `authFailed`

## 9. Delivery Plan

### 9.1 MVP

Build the smallest shape that matches the desired product:

- official Ghostty remains untouched
- AGTMUX sidebar app with search, session list, and status badges
- local and remote tmux inventory
- metadata overlay from agtmux daemon
- managed session open in Ghostty `tab` or `window`
- exact `focus` and `reveal` only for `managedAttached` sessions with verified live locators
- `unmanaged` labeling for manual sessions
- `companiond` binding registry with Unix socket protocol and launchd ownership
- capability probe and kill switch in `GhosttyController`
- explicit binding state machine
- explicit degraded-state UI

MVP should not include:

- embedded terminals
- Ghostty split management
- large right-side workspace
- fuzzy or automatic adoption
- continuous heartbeat as a correctness requirement
- remote exact `focus` or `reveal` unless attach confirmation is provable

### 9.2 Phase 1

Phase 1 should add reliability and fit-and-finish:

- warm restore of managed sessions
- sticky or pinned sessions
- recents and attention-first sorting
- optional menu bar or hotkey summon
- explicit diagnostics sheet
- bounded remote restore intent
- `agtmux-heartbeat` helper and stale-detection tuning
- remote attach confirmation upgrades for broader exactness

### 9.3 Phase 2

Phase 2 should add careful optional power features:

- explicit `Adopt` flow for manual sessions
- optional placement choices beyond `tab` and `window`
- richer remote reconcile and conflict handling
- better multi-window arrangement helpers

Phase 2 should still avoid:

- app-owned terminal rendering
- app-owned pane tree
- AppleScript polling loops

### 9.4 Migration

This is a clean break.

Migration policy:

- no automatic migration from embedded workbench state
- no reuse of old hosted-terminal locator data
- existing users start from tmux inventory only
- a session becomes managed only when it is reopened through the new sidebar flow

### 9.5 Testing Strategy

Development should proceed test-first, but the test stack must follow the architecture.

The product is:

- a sidebar companion
- a state machine around managed bindings
- a low-frequency controller for Ghostty

It is not:

- a hosted terminal renderer
- a product whose main value can only be verified through full cross-app UI automation

Because of that, the test pyramid must be:

1. state-machine and contract tests
2. sidebar app UI tests
3. real Ghostty smoke tests
4. exploratory automation

#### Testing Layers

##### Layer 1: Contract Tests

Use `Swift Testing` or `XCTest` for pure logic and protocol contracts.

This is the primary test-first layer.

It should cover:

- binding state transitions
- capability-gate downgrade rules
- duplicate-prevention rules
- restore downgrade rules
- remote target canonicalization
- conflict detection
- companion protocol encoding and decoding

These tests should own the core product truth.

##### Layer 2: Sidebar UI E2E

Use `XCUITest` for the AGTMUX sidebar app itself.

Scope:

- row state rendering
- CTA visibility
- diagnostics and degraded-state banners
- search, pin, and grouping behavior
- managed vs unmanaged UX

These tests should normally use fake or in-process test doubles for:

- `GhosttyController`
- `TmuxInventoryService`
- `MetadataIngestService`
- `companiond`

This keeps the main E2E lane deterministic and fast.

##### Layer 3: Real Ghostty Smoke Tests

Use a small Swift-based `AXUIElement` harness for cross-app verification against real Ghostty.

This layer exists only to prove the external contract, not to carry the whole product quality burden.

Keep it intentionally small.

Recommended smoke coverage:

- open managed local session into Ghostty
- focus a `managedAttached` session
- Ghostty restart downgrades a binding to `managedDetached`
- automation denied removes exact `Focus` and `Reveal`
- remote auth or host failure surfaces the correct degraded state

This layer should not be the main PR gate if it becomes flaky.

##### Layer 4: Exploratory Automation

Tools based on Accessibility trees or MCP automation are useful, but they should stay outside the core quality gate.

Use them for:

- manual QA
- exploratory reproduction
- nightly or opt-in smoke runs

Do not make them the primary correctness oracle.

#### Tooling Position

`XCUITest` is the default end-to-end framework for AGTMUX UI.

`AXUIElement` is the preferred primitive for real Ghostty cross-app smoke tests because it is the native platform API and can be wrapped in Swift without introducing another automation runtime.

`NSAccessibility` should be used inside AGTMUX to expose stable identifiers and explicit state for testing.

External automation tools such as `macos-ui-automation-mcp` or `mcp-server-macos-use` may be used for exploratory and operational workflows, but they are not the primary automated test foundation.

#### Test-First Rule

New feature work should begin by adding or updating one of these first:

- a state-machine contract test
- a sidebar UI test
- a real Ghostty smoke test when the feature changes the external Ghostty contract

If a feature cannot be verified without broad flaky cross-app automation, its design boundary is probably wrong.

#### Initial Acceptance Suite

The first mandatory end-to-end acceptance cases should be:

- unmanaged row shows `Open as managed` and does not show exact `Focus`
- `managedAttached` row shows exact `Focus` and `Reveal`
- capability failure downgrades a managed session to non-exact actions
- Ghostty restart downgrades a verified binding to `managedDetached`
- remote auth failure surfaces `authFailed`
- `conflict` suppresses exact actions until resolved

#### CI Strategy

PR fast lane:

- unit and contract tests
- protocol tests
- fake-driver sidebar XCUITests

Nightly or opt-in lane:

- real Ghostty smoke tests
- Accessibility-permission-dependent scenarios
- remote-host smoke tests

This keeps the default development loop fast without lying about the need for real external validation.

## 10. Final Position

If the goal is:

- keep official Ghostty almost unchanged
- preserve the sidebar value from the current repo
- keep agent status visible
- make `open` and `focus` useful
- stop fighting terminal performance

then the right answer is:

- **Ghostty as the main app**
- **AGTMUX as a sidebar companion**
- **a managed/unmanaged session model**
- **capability-gated exact control instead of broad exact claims**
- **a small long-lived control daemon**

That keeps the best part of the current product and deletes the architectural cause of the current performance problem.
