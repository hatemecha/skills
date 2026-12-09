# Branch cleanup after integration

Close the loop after a successful integration, not after merely closing a PR. Apply only to temporary branches created for the task and authorized for cleanup (explicit request or standing project policy). Do not prune arbitrary branches across a repository.

1. Confirm the intended target and actual merge result. Fetch current refs if available. Check that the current topic tip matches the merged PR head or is contained in the target, and that no new work was added. For squash/rebase merges, a verified merged PR with its exact head and target is valid integration evidence even if commit ancestry differs. A closed PR or stale local branch list is insufficient.
2. Retain default, protected, permanent, release/maintenance, shared or still-used branches. Check worktrees, active dependent branches/PRs and local staged, unstaged or untracked work where accessible. If another collaborator might need the branch or its current tip cannot be verified, retain it and report the reason.
3. Delete only the verified task branch on the authorized remote. Prefer hosting-provider automatic deletion when configured; otherwise use a safe ref deletion with an expected tip/lease where supported. Do not override protection or delete a branch that advanced. If no safe deletion is available, report it.
4. For local cleanup, switch to the intended base only when safe, remove a task-owned clean worktree only if no longer needed, and prefer `git branch -d <topic>`. After squash/rebase, this can refuse because ancestry differs. Do not force-delete by default; retain the branch unless explicitly authorized to remove that exact verified tip despite the ancestry check. Never discard dirty work or reset the base to perform cleanup.
5. When safe, fetch/prune stale remote-tracking refs and update the base without overwriting local changes (e.g. fast-forward only). Report actual local and remote cleanup separately; remote success does not prove local cleanup happened.

This is a post-merge action, not permission to merge, delete other branches, alter hosting settings or clean an unavailable local machine. If a merge was not authorized or did not occur, leave the branch in place.

References: [Git branch](https://git-scm.com/docs/git-branch), [GitHub automatic deletion](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/managing-the-automatic-deletion-of-branches).
