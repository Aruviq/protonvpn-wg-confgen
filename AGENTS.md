# Repository instructions

## Pull request workflow

**Branch → Commit → PR → CI → Codex review → Merge**

1. Branch from the current default branch. Commit the change and tests,
   push the branch and open a PR against the default branch.
2. Wait for the public CI workflow and all required checks to pass.
   Use GitHub-hosted runners. Keep live tests and release credentials separate.
   Follow the checks yourself. Inspect a failed step, reproduce the issue,
   fix it on the same branch and rerun the checks before requesting review.
   A queued or cancelled job has not passed.
3. Check for an existing Codex review on the latest head SHA. If needed,
   request one with `@codex review` and wait for a completed, clean review.
   A pending review or a missing response does not count as approval.
   Address findings on the same PR and reply with the fix and test evidence.
4. Before merging, refresh the PR. Verify it is ready, all required checks
   passed and Codex cleared that exact head with no outstanding findings.
   After any new commit, including a conflict resolution, restart at CI.
5. When these conditions hold and you have permission, merge immediately.
   Use admin merge if authorized and needed, without another confirmation.
   Pin the merge to the verified SHA, for example
   `gh pr merge <number> --admin --merge --match-head-commit <sha>` when
   merge commits are enabled. Never override failed or missing CI, review
   findings, conflicts or an explicit hold. If you lack merge access,
   report the PR link and remaining blocker. Never change permissions.

This workflow covers source merges only. Preserve all repository-specific
checks, merge methods, access controls and release or deployment approvals.
