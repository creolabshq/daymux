# GitHub Issues

Use `gh` from this checkout for issues and specs. Before the first issue creation in a session, run `gh repo view --json nameWithOwner`. If the result differs from `creolabshq/daymux`, confirm the target with the user.

**PRs as a request surface: no.** Set this to `yes` to include external pull requests in triage.

## Common operations

- Publish with `gh issue create --title "..." --body-file -` and supply Markdown on stdin.
- Fetch a ticket with `gh issue view <n> --json number,title,body,labels,comments,state`.
- Find open issues with `gh issue list --state open`. Add `--label` to filter.
- Change state with `gh issue edit <n> --remove-label <old> --add-label <new>`. See [triage labels](triage-labels.md).
- Post the explanation with `gh issue comment <n> --body-file -` before running `gh issue close <n>`.

## Sub-issues and blockers

Use `--parent <parent>` and `--blocked-by <n>,<n>` when creating issues. For existing issues, use `gh issue edit <parent> --add-sub-issue <child>` and `gh issue edit <child> --add-blocked-by <blocker>`.

A ticket is unblocked when every blocker is closed. Check the open count with `gh api repos/creolabshq/daymux/issues/<n> --jq .issue_dependencies_summary.blocked_by`.

If native links are unavailable, list children in the parent task list and put `Part of #<parent>` or `Blocked by: #<n>` at the top of the child body as applicable.

## Wayfinding

Use one `wayfinder:map` issue with a sub-issue per ticket. Label each ticket `wayfinder:research`, `wayfinder:prototype`, `wayfinder:grilling`, or `wayfinder:task`. Skip triage labels.

In map order, take the first open, unassigned, unblocked ticket. Claim it with `gh issue edit <n> --add-assignee @me` before starting. Post the answer, close the ticket, and add a summary and link under `## Decisions so far` in the map.
