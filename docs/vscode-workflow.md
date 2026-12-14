# VS Code Workflow

How this repository is edited day to day from VS Code — the loop that keeps
the site and CI in sync with what is on disk.

## The two-button loop

| When | Action | Where |
| ---- | ------ | ----- |
| **Before** editing | **Pull** — grabs everything merged on GitHub | Source Control panel (`⇩`) or `git pull` |
| **After** editing | **Stage** (`+`) → write the commit message → **Sync Changes** | Source Control panel |

Sync = commit + push. Once pushed, CI runs automatically and the
documentation site republishes.

## Choosing the branch

- **Small edits** — typos, study-log ticks, résumé tweaks: work on `main`
  and sync directly. Fast and fine.
- **Larger work** — a new notes section, a project:
  1. Click the branch name (bottom-left status bar) → create a branch,
      e.g. `notes/module-12`
  2. Edit, stage, commit, sync (the first sync publishes the branch)
  3. The **GitHub Pull Requests** extension offers *Create Pull Request*
  4. Merge when CI is green — the same habit the repo's CI history shows

## Golden rule

**Pull before you start.** The most common conflict is two machines editing
the same file; a pull first makes that nearly impossible.

**One clone per machine.** A second copy of the repository (an old clone
left in another folder, for instance) invites divergent edits and
mysterious "where did my change go" moments. Keep exactly one working
copy, open it in VS Code from its real location, and delete any strays.

If git ever reports a **merge conflict**: do not panic, do not force
anything — tell the agent, and it will be reconciled from the GitHub side
(this has happened before; recovery took one command).

## Emergency cheat sheet

```powershell
git pull                      # get latest / clear the "behind" banner
git status                    # what changed? which branch?
git checkout main             # back to main
git restore <file>            # discard uncommitted edits to a file
git log --oneline -5          # recent history
gh pr checks                  # CI status from the terminal
gh pr list --state open       # what is awaiting merge
```

## Why nothing is ever lost

Every pushed commit lives on GitHub, full history included. Worst case on
any machine: re-clone and pull — recovery always starts from GitHub, not
from disk. (This was proven in practice: a section written locally but
never committed was reconstructed from the conversation and re-landed
through a PR.)
