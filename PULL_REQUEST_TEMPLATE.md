<!-- Title: a conventional commit subject, at most 72 characters. It becomes the squash commit on main. -->
<!-- This body records the change for any reader, in neutral wording; it addresses no one. Everything above
     <details> must be readable in under a minute by someone who has not read the spec, and anything a reader
     must know before merging goes there, never only inside. -->

Fixes #<!-- the task or bug this PR completes. "Part of #n" instead when the PR leaves its issue open: a spec
     PR (its feature), a PR inside a stack. In another repo: knotum/<repo>#n. -->

<!-- Opening sentence, no label: what the change is for and where it fits. It does not retell the diff and
     makes no unverified claims ("robust", "backward compatible"). -->

**Impact:** <!-- what users or developers notice, breaking changes first; "none" if nothing -->
**New tests:** <!-- the title of every added test; drop the line if none -->
**Look at:** <!-- Review: deep only, the one or two places that need attention; drop the line otherwise -->
**Depends on:** <!-- PRs or steps this needs, merge or release order; drop the line if none -->

<!-- Open questions stay in this PR, in the three blocks below; drop a block that is empty. While a question is
     open the PR stays a draft with the label needs-answers. Once every answer is worked in, the label goes and a
     comment says "All questions answered and worked in, ready for review". -->

## Decide
<!-- Only money, legal texts and what families see, with genuinely open paths; about five at most. Each question
     is a review comment on its spec or code line, with the options and a proposal; link them here, numbered. -->

## Proposals
<!-- One line each, checked in advance: unchecking a line means "no". -->
- [x]

## Decided by the agent
<!-- Reversible points the agent decided ("Decide yourself" in AGENTS.md), each with its reason, for information. -->

<details><summary>Details</summary>

### Why
### What changed
<!-- Only what the diff and the spec do not show. -->
### How it was checked
### Deleted tests

</details>

`Review: deep | evidence` `Tests: +N / −M` `Spec: <file or none>` `Docs: <files or none>`
