# From an issue to a merge

A spec records the decisions. An issue tracks the work. A pull request shows the result and the evidence
for it. Link between them so a change of plan has one place to update.

## Issues

Use the [issue forms](../.github/ISSUE_TEMPLATE/). A **Feature** describes an outcome that can stand on its own.
The maintainer opens and closes it. An agent may open one at the maintainer's request.

For a larger change, start with a [spec](spec-pattern.md) PR linked to the Feature. Once it lands, open one
**Task** per slice as a sub-issue, for example `gh issue create --type Task --parent <feature>`.
Name the slice and link its acceptance criteria. A **Bug** records a deviation from a contract and how to
reproduce it. Anyone may report one.

## Status

The status of the issue is authoritative. The [project](https://github.com/orgs/knotum/projects/1) mirrors it
and adds module and iteration. The maintainer sets priority and assigns a task, a set of issues or
a phase in the session. A status, assignee, issue comment or merged spec alone grants no permission to start.

| Status | When to use it |
| --- | --- |
| Backlog | The default for a new issue. It is not planned yet. |
| Todo | The maintainer planned it as upcoming work. Leave unrelated tasks alone. Assigning a person also moves an issue here from _Backlog_. |
| In progress | Work has started. Set it on the issue when starting an assigned task. A linked draft PR should set it too, but check it after opening the PR. |
| In review | A linked PR is ready for review. GitHub sets it. |
| Done | GitHub sets it when the issue closes as completed. Check that the task is actually complete. |

GitHub changes the status through a linked PR only if the PR closes the issue with `Fixes #n` or is linked under
_Development_. A PR with `Part of #n` leaves it unchanged. Moving an item in the project changes the issue too
and can close or reopen it.

There is no intermediate approval step. In repositories with project intake, the shared
[triage action](https://github.com/knotum/workflows#calling-triageyml) adds items and sets project metadata.
It does not decide which work to start.

## Flow

1. Read the issue, the local agent instructions and the linked slice. Check dependencies, existing work
   and phase limits before claiming a task. Within the assignment, continue with unblocked slices.
2. Create the branch from current `origin/main` with
   `gh issue develop <n> --base main --name <type>/<slug> --checkout`. For a dependent PR, use the
   preceding branch as the base. Use `gh stack` for stacks and restack after merges.
3. Run the repository's checks. Update affected docs and tick only the criteria this PR meets.
   Push the branch and open a draft using the [shared template](../PULL_REQUEST_TEMPLATE.md).
4. Use a Conventional Commit title and a separate `Fixes #n` line when the PR completes the issue.
   Otherwise use `Part of #n`, including for a spec or an intermediate PR. Include the
   [review level and evidence](testing.md#review-and-evidence). The shared PR check also applies to reverts.
5. Keep a draft with open questions labelled `needs-answers`. Continue work that does not depend on them.
   After incorporating all answers, remove the label and comment “All questions answered and worked in,
   ready for review” with the agent marker below.
6. The maintainer marks the PR **Ready for review**, reviews and squash-merges it. This is separate from task
   status. Confirm the closing issue link after merge, especially for a stack.
7. For unfinished work that changes hands, follow the [handoff rule](agent-work.md#handoff).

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
