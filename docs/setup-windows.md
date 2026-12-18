# Windows Setup Guide

Reproducible setup for working on this repository from a Windows machine.
Written from the machine that was set up on 2026-12-10 — following it
end-to-end takes about 20 minutes.

## 1. Git and identity

```powershell
winget install Git.Git
git config --global user.name "Your Name"
git config --global user.email "crispinngande@gmail.com"
```

Use the same email as the existing commits so GitHub attributes the work
to the profile.

## 2. GitHub CLI and authentication (before cloning)

```powershell
winget install --id GitHub.cli
gh auth login
```

Prompts: **GitHub.com** → **HTTPS** → **Yes** (authenticate Git) →
**Login with a web browser** → copy the one-time code → authorize.

Verify:

```powershell
gh auth status    # Logged in to github.com as Pipinn-boob
```

> **Windows PATH rule:** a terminal opened *before* an install cannot see
> the new program. If a command is "not recognized" right after installing
> something, close PowerShell completely and open a new one. This quirk
> explains most "it's not recognized" errors on Windows.

## 3. Clone the repository

```powershell
cd ~\Documents
git clone https://github.com/Pipinn-boob/Engineering_Journey.git
cd Engineering_Journey
git log --oneline -5
```

## 4. VS Code

```powershell
winget install Microsoft.VisualStudioCode
code .
```

Sign in: **Accounts icon** (bottom-left) → *Sign in with GitHub*.

Extensions (Ctrl+Shift+X):

- **GitHub Pull Requests and Issues** — review and merge PRs in-editor
- **markdownlint** (DavidAnson) — live linting of notes
- **Python** + **Pylance** — for the projects

## 5. Python and the repository toolchain

```powershell
winget install Python.Python.3.12
# reopen the terminal, then:
py --version
cd ~\Documents\Engineering_Journey
py -m venv .venv
Set-ExecutionPolicy RemoteSigned -Scope CurrentUser   # one-time, enables scripts
.venv\Scripts\Activate.ps1
pip install pytest codespell mkdocs-material
```

After installing, select the venv interpreter once: **Ctrl+Shift+P →
Python: Select Interpreter → `('.venv': venv)`**. New terminals then
auto-activate it, and the Testing panel discovers the test suite. A
`ModuleNotFoundError: No module named 'pytest'` from the debugger almost
always means the system interpreter is selected instead of the venv.

If `winget` is awkward, download Python from python.org and tick
**"Add python.exe to PATH"** on the first installer screen.

> **No winget at all?** Older or LTSC Windows builds lack App Installer.
> Restore it from the Microsoft Store ("App Installer", then reopen the
> terminal), or skip winget entirely and install each tool from its
> vendor page: git-scm.com, cli.github.com, code.visualstudio.com,
> python.org (with the PATH tick), wireshark.org. The rest of this guide
> is unchanged — only the downloads differ.

### Verify — must match CI exactly

```powershell
pytest projects/subnet-calculator
# expect: 22 passed

python -m codespell_lib --check-filenames --check-hidden --skip=./.git/* .
# expect: no output (clean)

mkdocs serve -f .github/mkdocs.yml
# local site preview → http://localhost:8000
```

## 6. Lab tools (Wireshark / Packet Tracer)

```powershell
winget install Wireshark.Wireshark
```

Packet Tracer: sign in at netacad.com → Resources → *Download Packet
Tracer* (free with the NetAcad account).

## 7. The daily loop (two buttons)

| When | Action |
| ---- | ------ |
| Before editing | **Pull** (Source Control `⇩`, or `git pull`) |
| After editing | **Stage** (`+`) → commit message → **Sync Changes** |

- Small edits (typos, study-log ticks): work on `main`, sync directly.
- Larger work (new notes section, project): create a branch, push, open a
  pull request, merge when CI is green.

### Emergency cheat sheet

```powershell
git pull                      # get latest / clear the "behind" banner
git status                    # what changed? which branch?
git checkout main             # back to main
git restore <file>            # discard uncommitted edits to a file
git log --oneline -5          # recent history
```

Nothing is ever lost once it is pushed — recovery always starts from
GitHub.
