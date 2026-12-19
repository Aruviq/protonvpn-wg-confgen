# Repository instructions

## GitHub Actions naming

- In new or edited workflows, give each job a `name` that describes the component and purpose, such as `API unit tests`. Give each step a `name` that states the action and target, such as `Run API unit tests` or `Lint web sources`. Name the check even when a script wraps it.
- Label setup, uploads, deployments and maintenance by what they do, such as `Install dependencies`, `Upload test results` and `Deploy API`. Reserve test labels for actual checks.
- Preserve required check names, job and step IDs, and labels consumed by automation. Keep existing CI entrypoints and avoid duplicate jobs.

## Pull request workflow

**Branch → Commit → PR → CI → Codex review → Merge**

The owner authorizes this entire workflow for assigned repository edits,
including fixes, documentation and follow-up commits. Do not ask whether
to commit, push, open a PR, request review or merge. Honor narrower requests
such as analysis only, local edits, draft only, an explicit stop or a hold.
A host-only task does not authorize repository edits. Keep release, deployment,
security and repository-specific controls. Check automatic effects before
publishing or merging and reuse any applicable authorization already given.

1. **Prepare.** Fetch the current default branch. Check local changes, the
   remote branch and existing PRs. Reuse this task's existing branch and PR, or
   create a task branch from the default branch. Isolate unrelated work in
   a clean worktree when needed. Never discard, stash or commit others' work.
   If the intended change is already delivered, verify it and finish.
2. **Publish.** Run applicable tests and inspect the scoped diff. Commit only
   task files, push the branch and open or update its PR. Use repo conventions
   for names and the PR description. No empty commits or duplicate PRs.
   Mark your own working draft ready when its prerequisites pass. Preserve
   intentional holds. If publication or merge returns an uncertain result,
   inspect GitHub before retrying. Never force-push or push to the default branch.
3. **CI.** Require the public CI workflow on GitHub-hosted runners and all required checks on the
   latest head. Keep live tests and release credentials separate.
   Queued, missing, skipped, cancelled and failed required checks
   block merge. Inspect the failed step, reproduce and fix branch failures on
   the same PR. For transient runner faults, retry affected jobs once after
   recovery. Diagnose repeat failures or a broken base without weakening tests.
4. **Review.** After CI passes, reuse a trusted Codex review for this exact SHA.
   Follow an active request. If none exists, post `@codex review` once and
   verify it was posted. Require a completed clean bot result for this head.
   Address findings, test, push and reply with evidence on the same PR.
   Every new head invalidates previous checks and review. Restart at CI.
5. **Merge.** Refresh the head, base, checks, review, threads and mergeability.
   If behind and an update is required, sync the base into the task branch.
   Resolve clear conflicts, retest and restart at CI. Preserve others' intent.
   When all gates pass with no unresolved findings or hold, merge immediately
   using the repository's method and `--match-head-commit <sha>`. Use the
   required merge queue if present and follow it to completion. If only human
   review is outstanding and the account has review-only bypass rights,
   use admin merge without asking again. Verify GitHub reports the expected PR
   merged and report its link and merge commit. Never change permissions or
   bypass checks, Codex review, conflicts, a required queue or a hold.

### Waiting and exceptions

- Use a session timer or PR monitor. Check the head, CI and review every
  2 minutes. Track CI from submission and review from its first request on
  this SHA. At 30 minutes for either, report the PR link, elapsed time,
  blocker and next check once. Continue every 5 minutes while overdue.
  Resume from GitHub timestamps after interruption. Never ask the owner to poll.
- On a GitHub, runner or Codex outage, check service status and back off reads.
  After recovery reconcile the PR first. Retry a confirmed failed or lost
  review request once per SHA. Never duplicate active or uncertain requests.
  A timeout, silence or local test result cannot satisfy a missing gate.
- Fix routine issues yourself. If access, a conflicting intent or a separate
  approval truly blocks progress, finish independent work and report the
  exact blocked action and evidence. Ask only for the missing decision or
  access, once. Do not ask the owner to choose a Git stopping point.
