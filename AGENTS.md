# Repository Engineering Instructions

These instructions are mandatory whenever the `intern-skill` is used by Codex
or Claude.

For the detailed workflow, read and apply the
[`branch-first-development.md`](references/branch-first-development.md)
reference.

## Branch-first development

Never implement a new feature, fix, refactor, documentation change, or other
meaningful change directly on `main`.

Before editing files:

1. Check the current branch and working tree with `git status --short --branch`.
2. If the worktree contains unrelated changes, preserve them and do not include
   them in the task branch.
3. Update local `main` only when explicitly requested and when doing so is safe.
4. Create and switch to a dedicated branch from the intended base branch, then
   publish that branch to GitHub before editing files:

   ```powershell
   git switch main
   git pull --ff-only
   git switch -c feature/<short-description>
   git push -u origin feature/<short-description>
   ```

   Use `fix/<short-description>` for bug fixes, `docs/<short-description>` for
   documentation-only changes, and `chore/<short-description>` for maintenance.
5. Implement and verify the change on that branch.
6. Review `git diff` and `git status` before handing the work off.

Do not commit, push additional changes, merge, delete branches, or rewrite
history unless the user explicitly asks for that action. Publishing the empty
task branch is required by the workflow above. If the current branch is `main`, stop before
making implementation edits and create or request a task branch first. If the
user explicitly asks for a change directly on `main`, ask them to confirm that
exception before proceeding.

## Branch completion

When the work is ready, report the branch name, verification performed, and a
concise pull-request summary. Then stop and request the user's explicit
approval to merge. Do not merge, commit, push, open a pull request, or delete
the branch before that approval. After the user explicitly approves, merge the
feature branch into its base branch, verify the merge, and report the result.
