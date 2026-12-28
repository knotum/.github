# From an issue to a merge

A spec records the decisions. An issue tracks the work. A pull request shows the result and the evidence
for it. Link between them so a change of plan has one place to update.

## Issues

Use the [issue forms](../.github/ISSUE_TEMPLATE/). A **Feature** describes an outcome that can stand on its own.
The maintainer opens and closes it. An agent may open one at the maintainer's request.

One issue can cover several PRs across repositories. For a larger change, link a [spec](spec-pattern.md)
PR to the Feature first. Keep implementation steps in the working session. A merged spec never triggers
automatic task creation. Reuse existing issues when they cover the work.

Open a **Task** when the work needs its own priority, decision, handoff or later check. A **Bug** records
a deviation from a contract and how to reproduce it. Anyone may report one. Fix defects within the
assignment in the relevant PR. Follow local permissions for issue and PR writes.

## Status

The status of the issue is authoritative. The [project](https://github.com/orgs/knotum/projects/1) mirrors it
and adds module and iteration. The maintainer sets priority and assigns an outcome, a phase or selected
issues in the session. A status, assignee, issue comment or merged spec alone grants no permission to start.

| Status | When to use it |
| --- | --- |
| Backlog | The default for a new issue. It is not planned yet. |
| Todo | The maintainer planned it as upcoming work. Leave unrelated tasks alone. Assigning a person also moves an issue here from _Backlog_. |
| In progress | When assigned work starts, check the issue status. Update it if authorised, otherwise flag any mismatch to the owner. |
| In review | A linked PR is ready for review. GitHub sets it. |
| Done | GitHub sets it when the issue closes as completed. The maintainer closes a Feature after checking the whole outcome. |

GitHub changes the status through a linked PR only if the PR closes the issue with `Fixes #n` or is linked under
_Development_. A PR with `Part of #n` leaves it unchanged. Moving an item in the project changes the issue too
and can close or reopen it.

There is no intermediate approval step. In repositories with project intake, the shared
[triage action](https://github.com/knotum/workflows#calling-triageyml) adds items and sets project metadata.
It does not decide which work to start.

## Flow

1. Read the local instructions and the relevant issue and spec. Check existing branches and PRs, including
   drafts and references in PR bodies. Choose the steps within the assignment. Respect prerequisites
   and stopping points. Pause work that depends on an unanswered question and continue independent work.
2. Branch from current `origin/main`. Use `gh issue develop` when the PR should close a local Task or Bug.
   For partial or cross-repository work, use a regular branch. Group or split changes for review.
   If a change requires an unmerged PR, wait for it or use `gh stack` and restack after merges.
3. Run the repository's checks. Update affected docs and tick only the criteria this PR meets.
   Push the branch and open a draft using the [shared template](../PULL_REQUEST_TEMPLATE.md).
4. Use a Conventional Commit title. On its own line, use `Fixes #n` only to complete a Task or Bug.
   Use `Part of #n` or `Part of owner/repo#n` for Features, specs or partial work. Include the
   [review level and evidence](testing.md#review-and-evidence). The shared PR check also applies to reverts.
5. Where authorised, label drafts with questions `needs-answers`. Once the answers are applied, remove
   the label and confirm in a comment with the marker below. Otherwise report the question or result
   in the session.
6. The maintainer marks the PR **Ready for review**, reviews and squash-merges it. After a merge,
   verify that `Fixes` closed the intended issue and that shared Features stayed open.
7. For unfinished work that changes hands, follow the [handoff rule](agent-work.md#handoff).

## Review overview

When asked what needs attention, read the [open product PRs including drafts](https://github.com/pulls?q=is%3Apr%20is%3Aopen%20repo%3Aknotum%2Fapi%20repo%3Aknotum%2Fsite%20repo%3Aknotum%2Fsheetsmith%20sort%3Aupdated-desc)
or the requested repositories. Check current descriptions, comments, linked decisions and checks on the
latest commit. Look beyond labels. A maintainer action may have no `needs-answers` label.

Group by outcome, link the relevant PRs and report only what needs attention:

- **Decide.** Ask a shared question once. Give the consequence, recommendation and what it unblocks.
- **Review.** Say what changed, how to try it, what remains unverified and which PR comes first.
- **Later.** Separate release or live checks from decisions needed to continue development.

Call out a missed goal even when CI passes. Flag unavailable evidence and omit routine updates unless
they require action. Return the overview in the session without posting, editing or starting work.

## Open questions in a PR

Use _Decisions_ directly after _Why_. Omit it when empty. Keep each question in the PR where it
arises and link to it from other PRs. Never put questions in commits or a separate file.

- List questions under **Open**. Give a recommendation and link to the relevant line with the options
  when useful. Do not submit a formal review to ask a question. Follow the repository's decision
  boundaries. For example, API and Site reserve choices about money, legal text and family-facing
  changes for the maintainer.
- List actions only the maintainer can take under **Open** too, such as a repository setting.
  An action alone needs no `needs-answers` label.
- List settled choices under **Decided** with the reason for each. Include any dependencies and
  required merge order. Update the section as answers are worked in.

Prefix every agent comment with `<!-- agent -->`. Under a shared login only unmarked replies from the
maintainer count as their answers. A design answer settles what to build. Only the maintainer in the
session can authorize an action.

## Writing the PR

Keep each section proportionate to the change. Explain the outcome in everyday language under _ELI5_.
Make any unmet goal visible here and give a concrete case the maintainer can check.
Everything from _ELI5_ to _Decisions_ is at most about 15 lines in total, one plain sentence per line
without internal codes, and long lists and logs in any section go into a `<details>` block with the
conclusion visible. Before opening the PR, check whether the change leaves any docs, spec or `AGENTS.md`
outdated or missing, fix that in the PR and mention docs under _What Changed_ only if something is
deliberately left open. For visible changes, show the before and after using synthetic data. Report
actual checks under _Testing_ and findings under _Review_. The risk level describes potential harm.
The review level follows the repository's review rules.

When AI contributed, record roles, models and concrete work under _AI Contributions_ in the PR body.
Use “Unknown” when the model cannot be verified. Name no person. Keep attribution and co-author
trailers out of commits. Omit the section when no AI contributed.

## Why

Assigning the work once keeps the status accurate without a second approval. The PR holds decisions next to
the change. Another contributor should be able to resume from those links without reconstructing a chat.
