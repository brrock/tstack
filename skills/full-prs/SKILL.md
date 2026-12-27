---
name: full-prs
description: Trigger this if the user says 'full prs' or 'full-prs'.
---

# Full PRs

Sweep up to 30 open PRs in the repository (or upstream PRs into a fork):
review every one, get the user's check before any merges happen, then execute
the approved batch.

## Permissions and guardrails

- Cap each run at **30 open PRs** unless the user names another limit. Report
  how many remain if there are more.
- **Check before mutating:** never merge, close, block, comment, or push until
  the user reviews and approves the triage plan.
- Run direct proof and checks in a disposable worktree without asking first
  (overriding ask-first test rules, not repo testing rules).
- Once approved: merge via the repo's normal method (never `--admin`), finish
  slightly unmergeable PRs (`--force-with-lease` or `takeover` preserving
  credit), and close rejected PRs with a direct reason (`leaving-pr-comments`).
- **Blocking contributors is opt-in:** only block an account the user
  explicitly approves during the check (clear spam, repeat slop, or abuse).
- **Fork mode:** when sweeping upstream PRs into a fork, never comment on,
  close, or block contributors on the upstream repo.

## 1. Inventory (up to 30 PRs)

Fetch `origin` (and upstream in fork mode) and list open PRs (fall back to REST
`gh api repos/<owner>/<repo>/pulls?state=open` if GraphQL rate limits are low).
Select up to 30 PRs for this pass and note any remaining count. Flag
duplicates, overlapping PRs, and recent default-branch commits before acting.

If the repo is a fork (`gh repo view --json isFork,parent`) and the user asks
to pull from upstream, inventory the parent repo's open PRs and skip any
already merged, cherry-picked, or superseded in the fork.

## 2. Review each PR

Inspect each PR's description, full diff, commits, CI checks, and comments in a
disposable worktree. Check correctness, conceptual drift (`modernize`), and
these red flags:

- **Too much code:** unnecessary abstractions, boilerplate, or drive-by churn.
- **Too many tests:** low-value, mocked-out, or padded test suites that fail
  the repo's testing bar.
- **Pure slop:** unverified AI dumps, hallucinated APIs, or raw copy-paste.
- **Not needed:** already fixed, superseded, or solves a non-problem.
- **Too big / out of scope:** unrequested rewrites or unrelated bundled changes.

For non-trivial or risky diffs, run a quick second-model review (`sol-loop`).
Assign each PR one disposition: **MERGE**, **FINISH**, **BLOCKED**, or
**CLOSE** (plus any recommended contributor block).

## 3. User check (before any merge)

Before merging, closing, pushing, or blocking anything, show the user the full
batch grouped by disposition (clickable PR link, author, one-line verdict):

- **MERGE:** why it is ready.
- **FINISH:** what needs rebasing, fixing, or trimming before merge.
- **BLOCKED:** what or who it is waiting on, and why it needs a human look.
- **CLOSE:** concrete rejection reason and any recommended contributor block.

Wait for the user to approve or override calls before executing.

## 4. Execute approved batch

Run the approved plan, re-fetching the default branch after each merge so later
PRs are checked and rebased against the latest head:

- **MERGE (ready as-is):** Clean review, not a draft, in scope, no bloat, up to
  date with base, required checks green, no open human change requests. Merge
  normally (wait for merge queue/auto-merge if used) and leave a brief, genuine
  thank-you comment (`leaving-pr-comments`).
- **FINISH (slightly unmergeable):** Worth landing, but behind base, has small
  conflicts, minor bugs, failing CI, review nits, or excess code/tests to trim.
  Rebase, fix, trim bloat, and prove the change in a disposable worktree. Push
  to the PR branch if allowed, or open a replacement PR via `takeover` +
  `file-pr` (keeping original Git authorship and co-authors). Watch checks with
  `babysit-pr`, merge when green, thank the author, and close the superseded PR
  with a link. If finishing turns into a rewrite, stop and leave it **BLOCKED**
  for the user.
- **BLOCKED (leave open):** Waiting on a team member or external dependency, a
  half-baked feature with real potential that needs the author to finish, or
  needs a proper human look (security, auth, migrations, breaking APIs, or a
  product/architecture call). Leave untouched.
- **CLOSE (reject):** Close with a concise, factual reason citing concrete
  evidence (`leaving-pr-comments`). For user-approved blocks (repeat slop,
  automated spam, or abuse), block via `gh api -X PUT /user/blocks/<login>`
  (or `/orgs/<org>/blocks/<login>`).

## Fork mode (upstream PRs)

After user approval, import each approved **MERGE** or **FINISH** upstream PR
onto a branch from the fork's default branch (`git fetch <upstream>
pull/<n>/head`), preserve original authorship and co-author trailers, open it
as its own PR on the fork linking the upstream PR (`takeover` + `file-pr`),
verify and trim as needed, watch checks (`babysit-pr`), and merge into the
fork. Skip **CLOSE** and **BLOCKED** upstream PRs in the report without
touching upstream.

## 5. Report

Summarize the executed batch with clickable links, author, and outcome:

- **Merged:** PR link, merge commit, brief note.
- **Finished & merged:** PR link (and replacement/fork PR if any), what was
  fixed or trimmed, proof.
- **Blocked:** PR link, blocker, and recommended next step.
- **Closed:** PR link, reason, and any blocked accounts (or skipped upstream
  PRs in fork mode).
- **Remaining:** count of open PRs left if the repo had more than 30.
