# Claude Review

- Reviewer: Claude Code CLI
- Date: 2026-03-15
- Target: [product-ux-architecture.md](/Users/virtualmachine/ghq/github.com/g960059/agtmux-terminal/docs/product-ux-architecture.md)
- Verdict: Go with changes

## Findings

### Critical

1. Lines 463, 477, 490
`ExternalTerminalLocatorEnvelope` is undefined.

Reason:

- `BindingRecord.ghosttyLocator` exists, but the locator contract is not defined.
- Managed vs unmanaged distinction and exact `focus/reveal` depend on this type.

Recommended fix:

- Define the locator payload explicitly.
- State what Ghostty identifier is used, how stable it is, and how it maps to tty and restore behavior.

2. Lines 182-186, 365-371
Ghostty `1.3` AppleScript capability gating is undefined.

Reason:

- The design assumes Ghostty `1.3` AppleScript support, but does not define version probe, permission probe, or degraded behavior after denial.

Recommended fix:

- Add a startup or first-use capability probe.
- Define denied, unsupported, and partially supported behavior explicitly.

3. Lines 316-320
`companiond` IPC is undefined.

Reason:

- The diagram only says `local RPC`.
- Protocol, schema, versioning, auth, and crash behavior are unspecified.

Recommended fix:

- Choose and document one IPC mechanism.
- Define startup, absence, timeout, and schema-version behavior.

### High

4. Lines 354-355, 394-397, 466
Heartbeat and stale-detection protocol is undefined.

Recommended fix:

- Define sender, interval, timeout threshold, and state transitions.

5. Lines 389-397
Wrapper failure behavior can create silently unbound sessions.

Recommended fix:

- Make wrapper failure policy explicit.
- Decide whether failed registration becomes retryable pending state or explicit unmanaged state.

6. Lines 507-511
Restore-time locator validation is undefined.

Recommended fix:

- Add a validation matrix for `managedDetached`, `stale`, `missing`, and denied-automation cases.

7. Lines 328-331
Relationship between `agtmux daemon` and `agtmux-companiond` is undefined.

Recommended fix:

- State whether the daemon is existing or new, and document the boundary and dependency rules.

8. Line 460
Binding token delivery path is security-sensitive and unspecified.

Recommended fix:

- Define transport, scope, expiration, and cleanup behavior.

### Medium

9. Lines 146, 569
`bounded restore` is undefined.

10. Lines 37-38, 119-125, 143, 376-379, 568-570
Remote architecture is under-specified.

11. Lines 456-467
`BindingRecord` has no schema version.

12. Lines 188, 530-535
`conflict` is named as a state but never defined operationally.

13. Lines 207-208, 273-275
Spaces and multi-display `focus/reveal` behavior is unspecified.

14. Lines 348-359
`companiond` launch and crash-recovery model is unspecified.

### Low

15. Lines 539-552
MVP complexity may be underestimated because `companiond` is the hardest component.

16. Lines 1-13
Migration strategy from the current repo is not documented.

## Strengths

- Removing embedded terminal hosting is logically justified.
- Managed vs unmanaged separation is a strong guardrail.
- tmux as runtime truth is consistently applied.
- Non-goals are concrete enough to resist scope creep.
- AppleScript is correctly isolated behind one adapter in principle.

## Confidence

High
