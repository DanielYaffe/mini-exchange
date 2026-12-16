# Git workflow - one branch per stage, main is the latest finished stage

## Branches
- `main` always holds the latest **finished** stage.
- Each stage has its own long-lived branch: `stage/NN-kebab-name` (names listed in the root `CONTEXT.md`).
- Stage branches are **never deleted**. Each stays as a snapshot of the system at that stage. The repo has "Automatically delete head branches" turned off.

## Starting a stage
1. `git switch main && git pull`
2. `git switch -c stage/NN-name && git push -u origin stage/NN-name`
3. Copy `_templates/stage/` to `stages/NN_name/`, fill in its `CONTEXT.md`, and update "Current stage" in the root `CONTEXT.md`.

## During a stage
- Conventional commits: `feat:`, `fix:`, `perf:`, `bench:`, `docs:`, `chore:`.
- Tag `stage-NN-baseline` on the commit used for the "before" numbers, and `stage-NN-done` on the commit used for the "after" numbers (`git tag -a ... && git push --tags`).

## Finishing a stage
1. The stage's `output/check.md` says `pass`, and the README tracker row is filled in.
2. Open a PR `stage/NN-name -> main`; CI must be green (once CI is enabled; until then `task test` must pass).
3. Merge with a merge commit, keep the branch: `gh pr merge --merge` (never `--delete-branch`, never squash or rebase, so the stage's history stays intact).
4. Start the next stage from the updated `main`.

Fixes to an already-merged stage go on `main` (or the current stage branch), not back onto the old stage branch, so old branches stay honest snapshots.
