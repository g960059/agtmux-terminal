# Codex Review

- Reviewer: Codex CLI
- Date: 2026-03-15
- Target: [product-ux-architecture.md](/Users/virtualmachine/ghq/github.com/g960059/agtmux-terminal/docs/product-ux-architecture.md)
- Verdict: Go with changes

## Findings

### High

1. Lines 393-397, 480-482
`managedAttached` transition happens too early.

Reason:

- Reporting `token/tty` is not proof that remote attach or tmux attach succeeded.
- This can falsely mark a broken session as managed and exact.

Recommended fix:

- Split state into `pendingLaunch -> terminalReady -> sessionConfirmed -> managedAttached`.
- Promote only after target host and session attach is confirmed.

2. Lines 176-178, 261-262, 365-370, 505-512
The `exact focus/reveal` promise is too strong for a preview AppleScript driver and best-effort restore.

Recommended fix:

- Limit exactness to `managedAttached + verified live locator + compatible Ghostty capability`.
- Add capability self-test and kill switch to `GhosttyController`.

3. Lines 417-466, 475-482
`WorkspaceID + SessionRef` is too weak for binding identity and duplicate prevention.

Reason:

- It does not fully close ambiguity for multiple terminals, multiple sessions per workspace, or remote alias and bastion cases.

Recommended fix:

- Add `ManagedTerminalID`.
- Define cardinality policy such as one managed terminal per session.
- Store canonical remote identity, not only user-facing labels.

### Medium

4. Lines 245-250, 494-500
Sidebar actions are not fully state-driven.

Recommended fix:

- Make unmanaged rows show `Open as managed` as the primary CTA.
- Hide or disable `Focus/Reveal` for unmanaged sessions with clear explanation.

5. Lines 348-359, 445-452, 518-536
Failure state names exist, but state transitions and operational semantics are not defined.

Recommended fix:

- Add a transition table, allowed actions per state, user copy, and schema-mismatch behavior.

## Additional Notes

- Ghostty capability should be modeled as a matrix per action: `open`, `focus`, and `reveal`.
- Remote identity should be canonicalized early.
- Restore boundaries should be separated for sidebar restart, `companiond` restart, and Ghostty restart.

## Confidence

Medium
