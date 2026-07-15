# qacub-working-folders

Parent directory for git worktrees of [`SMARTeacher/qacub`](https://github.com/SMARTeacher/qacub) used during QA Cub migration work.

Each subdirectory is an independent git worktree checked out on its own branch. They're **NOT tracked** by this repo (see `.gitignore`); this repo only holds the index / notes / meta.

## Layout convention

| Prefix | Purpose |
|---|---|
| `bonfire-q<N>` | Bonfire Spire questline retrofit worktree, one per quest (Q2-Q14) |
| `qacub-<ticket>` | Feature / bugfix / hotfix worktree, keyed by ticket number |
| `qacub-<slug>` | Cross-cutting work (helper conventions, tool sweeps) |

For future zones, mirror the `bonfire-q<N>` pattern with the zone slug — e.g. `firefly-q<N>`, `shiverchill-q<N>`.

## Recreating a worktree

If a worktree here gets removed / lost:

```bash
cd /Users/chris.carpenter/PROJECTS/Skills/qacub
git worktree add /Users/chris.carpenter/PROJECTS/Skills/qacub-working-folders/<name> <branch>
```

Then symlink node_modules to save disk:

```bash
cd /Users/chris.carpenter/PROJECTS/Skills/qacub-working-folders/<name>
ln -snf /Users/chris.carpenter/PROJECTS/Skills/qacub/node_modules node_modules
```

## Current inventory

Run from the main qacub repo to see live worktree list:

```bash
cd /Users/chris.carpenter/PROJECTS/Skills/qacub && git worktree list
```
