<!-- Title: a conventional commit subject. It becomes the squash commit on main. -->
<!-- This body records the change for any reader, in neutral wording; it addresses no one. Everything above
     <details> is read in about 30 seconds by someone who has not read the spec:
     - at most about 15 lines of text (headings not counted), one sentence per line or bullet;
     - plain words: no slice or step codes (A3, C2) and no internal terms without a few words saying what they are;
     - no enumerations: never list type names, field names, error codes or test files above <details>; give the
       count or the one that matters, and the full list in <details>.
     Anything a reader must know before merging goes above <details>, never only inside. -->

Fixes #<!-- the task or bug this PR completes. "Part of #n" instead when the PR leaves its issue open: a spec
     PR (its feature), a PR inside a stack. In another repo: knotum/<repo>#n. -->

<!-- One or two sentences, no label: what the change does and what it is for. No status, no file names, no
     unverified claims ("robust", "backward compatible"). -->

## Impact
<!-- What users or developers notice, breaking changes first, at most three bullets; "None." if nothing. -->

## Not done
<!-- What the issue asks for that this PR leaves open, and why, one bullet each; drop the section if none. -->

## Look at
<!-- Review: deep only, at most two bullets, each a file and one sentence; drop the section otherwise. -->

## Depends on
<!-- PRs or steps this needs, merge or release order; drop the section if none. -->

<!-- Open questions stay in this PR, in the three blocks below; drop a block that is empty. While a question is
     open the PR stays a draft with the label needs-answers. Once every answer is worked in, the label goes and a
     comment says "All questions answered and worked in, ready for review". -->

## Decide
<!-- Only money, legal texts and what families see, with genuinely open paths; about five at most. Each item has
     exactly this shape, the options and the reasoning go into a review comment on its spec or code line:
1. **The question in plain words, one line?** Proposal: the answer, because the reason in one clause. [Options](link)
-->

## Proposals
<!-- One line each, checked in advance: unchecking a line means "no". -->
- [x]

## Decided by the agent
<!-- Reversible points the agent decided ("Decide yourself" in AGENTS.md), for information: one line each, the
     decision and its reason, at most five; any further ones go into <details>. -->

<details><summary>Details</summary>

### Why
### What changed
<!-- Only what the diff and the spec do not show. Full lists (types, fields, error codes) go here. -->
### Tests
<!-- Added tests by title, deleted tests and why. -->
### How it was checked

</details>

`Review: deep | evidence` `Tests: +N / −M` `Spec: <file or none>` `Docs: <files or none>`
