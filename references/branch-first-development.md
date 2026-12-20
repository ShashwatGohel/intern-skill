# Branch-First Development

This workflow is mandatory whenever the `intern-skill` is used by Codex or
Claude for a feature, bug fix, refactor, documentation change, or other
meaningful repository edit.

## Workflow

1. Inspect the current branch and worktree with `git status --short --branch`.
2. Preserve unrelated existing changes; do not include them in the task branch.
3. Start from the intended base branch, normally `main`, create a dedicated
   branch, and publish it to GitHub before editing. Use `feature/`, `fix/`,
   `docs/`, or `chore/` as appropriate.
4. Make and verify all changes only on the published dedicated branch.
5. Review `git diff`, `git status`, and relevant test results.
6. Report the branch, changes, verification, and merge plan, then stop for the
   user's explicit approval.
7. Only after explicit approval, merge the task branch into its base branch,
   verify the merge, and report the result.

## Guardrails

- Never edit directly on `main` for meaningful work.
- Always publish the new task branch to GitHub before making edits so the work
  has a visible remote record.
- Never commit, push additional changes, merge, delete branches, or rewrite
  history without the user's explicit approval for that action.
- If the worktree is already on a task branch, continue using it only after
  confirming it is the intended branch for the current request.
- If the user requests direct work on `main`, ask for explicit confirmation of
  that exception before editing.
