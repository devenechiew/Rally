# Issue tracker: GitHub

Issues and specs for this repo live as GitHub issues. Use the `gh` CLI for all operations.

## Conventions

- **Create an issue**: `gh issue create --title "..." --body "..."`. Use a heredoc for multi-line bodies.
- **Read an issue**: `gh issue view <number> --comments`, filtering comments by `jq` and also fetching labels.
- **List issues**: `gh issue list --state open --json number,title,body,labels,comments --jq '[.[] | {number, title, body, labels: [.labels[].name], comments: [.comments[].body]}]'` with appropriate `--label` and `--state` filters.
- **Comment on an issue**: `gh issue comment <number> --body "..."`
- **Apply / remove labels**: `gh issue edit <number> --add-label "..."` / `--remove-label "..."`
- **Close**: `gh issue close <number> --comment "..."`

Infer the repo from `git remote -v`; `gh` does this automatically when run inside a clone.

## When `gh issue` is unavailable: REST via `gh api`

Some environments (Claude Code cloud sessions, for one) refuse `gh issue` and `gh pr` and allow only `gh api` against the REST API. When a `gh issue` command is refused, use these equivalents instead. Run them inside the clone: `gh api` fills in `{owner}` and `{repo}` from the git remote. Keep the single quotes around paths so the shell leaves the braces alone.

- **Create an issue**: pass the body through a quoted heredoc so it can span lines. Add `-f 'labels[]=<label>'` once per label.

  ```bash
  gh api 'repos/{owner}/{repo}/issues' -f title="..." -f body="$(cat <<'EOF'
  ...
  EOF
  )" --jq '{number, html_url}'
  ```

- **Read an issue**: `gh api 'repos/{owner}/{repo}/issues/<number>' --jq '{number, title, state, body, labels: [.labels[].name], assignees: [.assignees[].login]}'`, then its comments: `gh api 'repos/{owner}/{repo}/issues/<number>/comments?per_page=100' --jq '[.[] | {author: .user.login, body}]'`.
- **List issues**: `gh api -X GET 'repos/{owner}/{repo}/issues' -f state=open -f labels=<label> -f per_page=100 -f page=1 --jq '[.[] | select(.pull_request | not) | {number, title, body, labels: [.labels[].name]}]'`. The endpoint returns pull requests too; the `select` drops them. `labels` takes a comma-separated list and matches issues that have all of them. Page with `page=2`, `page=3`, … until a page comes back short; don't rely on `--paginate`, which can stop after the first page. Comments aren't included: fetch them per issue as above.
- **Comment on an issue**: `gh api 'repos/{owner}/{repo}/issues/<number>/comments' -f body="..."`
- **Apply a label**: `gh api 'repos/{owner}/{repo}/issues/<number>/labels' -f 'labels[]=<label>'`. Applying a label that doesn't exist yet creates it with a default colour.
- **Remove a label**: `gh api -X DELETE 'repos/{owner}/{repo}/issues/<number>/labels/<label>'`. URL-encode the label name if it contains a space (`%20`).
- **Create a label up front**: `gh api 'repos/{owner}/{repo}/labels' -f name=<label> -f color=<6-hex, no #> -f description="..."`. List the existing ones with `gh api 'repos/{owner}/{repo}/labels?per_page=100' --jq '[.[].name]'`.
- **Close**: comment first (as above), then `gh api -X PATCH 'repos/{owner}/{repo}/issues/<number>' -f state=closed -f state_reason=completed`. Use `state_reason=not_planned` for `wontfix`.
- **Assign yourself**: `gh api 'repos/{owner}/{repo}/issues/<number>/assignees' -f "assignees[]=$(gh api user --jq .login)"`
- **Attach a sub-issue** (wayfinding): `gh api 'repos/{owner}/{repo}/issues/<map>/sub_issues' -F sub_issue_id=<child-db-id>`, where `<child-db-id>` is `gh api 'repos/{owner}/{repo}/issues/<child>' --jq .id` (the database id, not the `#number`). Use `-F` here, not `-f`, so the id is sent as a number.
- **Pull requests** (only if the flag below is `yes`): read with `gh api 'repos/{owner}/{repo}/pulls/<number>'` and get the diff with `gh api -H 'Accept: application/vnd.github.diff' 'repos/{owner}/{repo}/pulls/<number>'`. Comments, labels and closing go through the same `issues/<number>/…` endpoints as above, because GitHub treats every PR as an issue too.

## Pull requests as a triage surface

**PRs as a request surface: no.** _(Set to `yes` if this repo treats external PRs as feature requests; `/triage` reads this flag.)_

When set to `yes`, PRs run through the same labels and states as issues, using the `gh pr` equivalents:

- **Read a PR**: `gh pr view <number> --comments` and `gh pr diff <number>` for the diff.
- **List external PRs for triage**: `gh pr list --state open --json number,title,body,labels,author,authorAssociation,comments` then keep only `authorAssociation` of `CONTRIBUTOR`, `FIRST_TIME_CONTRIBUTOR`, or `NONE` (drop `OWNER`/`MEMBER`/`COLLABORATOR`).
- **Comment / label / close**: `gh pr comment`, `gh pr edit --add-label`/`--remove-label`, `gh pr close`.

GitHub shares one number space across issues and PRs, so a bare `#42` may be either: resolve with `gh pr view 42` and fall back to `gh issue view 42`.

## When a skill says "publish to the issue tracker"

Create a GitHub issue (`gh issue create`, or the `gh api` equivalent above).

## When a skill says "fetch the relevant ticket"

Run `gh issue view <number> --comments`, or the `gh api` read commands above.

## Wayfinding operations

Used by `/wayfinder`. The **map** is a single issue with **child** issues as tickets.

- **Map**: a single issue labelled `wayfinder:map`, holding the Notes / Decisions-so-far / Fog body. `gh issue create --label wayfinder:map`.
- **Child ticket**: an issue linked to the map as a GitHub sub-issue (`gh api` on the sub-issues endpoint). Where sub-issues aren't enabled, add the child to a task list in the map body and put `Part of #<map>` at the top of the child body. Labels: `wayfinder:<type>` (`research`/`prototype`/`grilling`/`task`). Once claimed, the ticket is assigned to the driving dev.
- **Blocking**: GitHub's **native issue dependencies**, the canonical, UI-visible representation. Add an edge with `gh api --method POST repos/<owner>/<repo>/issues/<child>/dependencies/blocked_by -F issue_id=<blocker-db-id>`, where `<blocker-db-id>` is the blocker's numeric **database id** (`gh api repos/<owner>/<repo>/issues/<n> --jq .id`, _not_ the `#number` or `node_id`). GitHub reports `issue_dependencies_summary.blocked_by` (open blockers only, the live gate). Where dependencies aren't available, fall back to a `Blocked by: #<n>, #<n>` line at the top of the child body. A ticket is unblocked when every blocker is closed.
- **Frontier query**: list the map's open children (`gh issue list --state open`, scoped to the map's sub-issues / task list), drop any with an open blocker (`issue_dependencies_summary.blocked_by > 0`, or an open issue in the `Blocked by` line) or an assignee; first in map order wins.
- **Claim**: `gh issue edit <n> --add-assignee @me`, the session's first write.
- **Resolve**: `gh issue comment <n> --body "<answer>"`, then `gh issue close <n>`, then append a context pointer (gist + link) to the map's Decisions-so-far.
