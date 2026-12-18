# Writing a spec

A spec explains why a change exists, what has been decided and how a contributor can implement one
reviewable slice at a time. Store it in the product's `docs/specs/`. Link the [Feature and Tasks](workflow.md#issues)
to it. Use the local naming convention for decisions and slices and preserve existing identifiers.

## Shape

1. **Status and scope.** Record the status, date, progress, related decisions and whether this spec is the
   decision record. Describe the problem, goals and deliberate exclusions.
2. **Decisions and constraints.** Give each choice a stable identifier and a rationale. Separate verified
   behaviour from assumptions. State what was probed and how. Explain the target structure, interfaces
   and rules each slice must preserve.
3. **Requirements.** Group slices into phases. State acceptance criteria that apply across the phase once
   and check them at its end.
4. **Test contract.** Name the behaviours at risk and which layer checks each. The first slice of a new
   area records the contract in the local testing guide. See [testing](testing.md).
5. **Order and open questions.** Identify prerequisites, parallel work, shared files, regeneration steps,
   blocking decisions and phase boundaries. Keep review questions on the relevant PR.
6. **Rules for implementing agents.** Add only constraints specific to this work. If they conflict with the
   repository's agent guide, ask before proceeding.

## Slice

```markdown
**<id> – <outcome>** (after <prerequisite>)

- _Technique_ — files, symbols and steps, with links to the relevant decisions.
- _Check_ — what to inspect by hand, or “none visible”.
- _Plan_ — link a phase plan only if one is needed.
- _Tests_ — contract rows and layers, or “none” with a reason.
- _Acceptance criteria_
  - [ ] An observable result and the check that demonstrates it.
```

Name existing tests the slice may change when the local guide requires it. Link files and symbols rather than
line numbers. Include any route, state, document or variant needed to reproduce a manual check.

## What makes a spec work for agents

Aim for one PR per slice and roughly 400 lines to review, including tests. Respect the product's exclusions.
Generated output, lock files and mechanical moves usually do not count. Many small files still take time
to review. Split large requirements before implementation. Explain any later split and include tests for
each part. Ask before combining slices.

For an assigned sequence, stack dependent PRs. Use `feat` or `fix` for the slice that changes observable
behaviour. Use the appropriate maintenance type for preparatory work. Mechanical moves can use an evidence
review where permitted. Never downgrade review of money, authentication or data protection.

## Rules

Tick only the acceptance boxes met by the current PR and update the status. Date amendments and explain
changes of plan or location. Preserve historical tracking references and decisions. Follow local ADR rules
for lasting decisions. Keep any necessary phase plan in `docs/plans/` and link it from the slice.
Keep private notes, agent briefs and handoffs out of the repository.

Local examples include [API conventions](https://github.com/knotum/api/blob/main/docs/specs/api-conventions.md),
[Site structure](https://github.com/knotum/site/blob/main/docs/specs/foundation-refactor.md)
and [Sheetsmith](https://github.com/knotum/sheetsmith/blob/main/docs/specs/core.md).
