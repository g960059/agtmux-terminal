# Project Rules — Codex

## All Agents


### Code Quality Policy

- Fail loudly. Silent fallback is forbidden.
- Backward compatibility is not required unless the user explicitly asks for it.
- Prefer clean breaks over patches when the architecture becomes simpler and more correct.
- Do not hide failure with guessed recovery.
- If a design feels hacky, stop and look for a more elegant boundary.

### Verification Before Done

- Do not mark work complete without proof.
- Run the relevant build, test, or verification flow and report what actually passed.
- Always ask whether a staff-level reviewer would approve the change.


## Orchestrator

### Responsibilities

Do directly:

- update `docs/*`
- delegate and evaluate analysis or review work
- make the final Go or Stop decision

Do not skip:

- design updates before non-trivial implementation
- review before merge-worthy changes
- explicit tracking of unresolved architectural risks

### Docs Update Policy

For this repository, use this tiering:

| Tier | Files | When to Update |
|------|-------|----------------|
| Stable | `AGENTS.md`, `docs/product-ux-architecture.md` | before or alongside any architecture change |
| Decisions | `docs/decisions/*` | when a design choice is accepted, reversed, or narrowed |
| Research | `docs/research/*` | when new external facts materially affect the design |
| Reviews | `docs/reviews/*` | when external review changes confidence or scope |

If implementation starts and tracking docs do not exist yet, create them first instead of keeping progress in chat only.

### Hard Gates

1. Docs first for non-trivial work.
If a task changes behavior, contracts, state machines, rollout, or architecture, update the relevant doc or ADR before code.

2. No fake exactness.
Do not describe or implement `exact focus` or `exact reveal` outside the capability-gated managed path.

3. No guessed ownership.
Do not infer managed ownership from cwd, title, prompt text, or visual coincidence.

4. Review before landing.
For significant design or implementation work, collect review findings and resolve or explicitly track the remaining conditions before treating the work as merge-ready.

### Task Management

1. For non-trivial work, summarize the plan in docs before coding.
2. Identify the root architectural constraint before proposing fixes.
3. Track unresolved risks explicitly instead of hand-waving them.
4. Keep the user informed with concise, high-signal progress updates.
5. When a repeated mistake or strong correction appears, capture it in `docs/lessons.md` once that file exists.



