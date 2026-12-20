# Repository Engineering Instructions

## Branch-first development

Never implement a new feature, fix, refactor, documentation change, or other
meaningful change directly on `main`.

Before editing files:

1. Check the current branch and working tree with `git status --short --branch`.
2. If the worktree contains unrelated changes, preserve them and do not include
   them in the task branch.
3. Update local `main` only when explicitly requested and when doing so is safe.
4. Create and switch to a dedicated branch from the intended base branch:

   ```powershell
   git switch main
   git pull --ff-only
   git switch -c feature/<short-description>
   ```

   Use `fix/<short-description>` for bug fixes, `docs/<short-description>` for
   documentation-only changes, and `chore/<short-description>` for maintenance.
5. Implement and verify the change on that branch.
6. Review `git diff` and `git status` before handing the work off.

Do not commit, push, merge, delete branches, or rewrite history unless the user
explicitly asks for that action. If the current branch is `main`, stop before
making implementation edits and create or request a task branch first. If the
user explicitly asks for a change directly on `main`, ask them to confirm that
exception before proceeding.

## Branch completion

When the work is ready, report the branch name, verification performed, and a
concise pull-request summary. The user or repository maintainer decides when to
commit, push, open a pull request, merge, and delete the branch.
