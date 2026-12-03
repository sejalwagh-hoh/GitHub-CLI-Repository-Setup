# Create a GitHub Repo from a Local Project using GitHub CLI

Steps to turn a local folder into a private GitHub repo and push it, using `git` + `gh` on Windows (PowerShell / VS Code terminal).

## Prerequisites

- Git installed (`git --version`)
- GitHub account
- Windows with `winget`

## 1. Install GitHub CLI

Check if `gh` is installed:

```powershell
gh --version
```

If you get `gh : The term 'gh' is not recognized`, install it:

```powershell
winget install --id GitHub.cli
```

> Restart VS Code (or your terminal) so the updated `PATH` is picked up.

## 2. Authenticate

```powershell
gh auth login
gh auth status
```

Recommended choices: `GitHub.com` → `HTTPS` → authenticate Git with GitHub credentials → `Login with a web browser`.

## 3. Initialise the local repo

From the project root:

```powershell
Get-Location        # confirm you are in the project folder
git init
git status
```

> Add a `.gitignore` before staging so secrets (`.env`, credentials) and build artifacts are not committed.

## 4. Commit

```powershell
git add .
git commit -m "Initial commit"
git branch -M main
```

## 5. Create the remote repo and push

```powershell
gh repo create <repo-name> --private --source=. --remote=origin --push
```

| Flag | Purpose |
|---|---|
| `--private` | Private repo (`--public` for public) |
| `--source=.` | Use the current folder as the source |
| `--remote=origin` | Add the new repo as remote `origin` |
| `--push` | Push the local commits right away |

## 6. Verify

```powershell
git remote -v
git status
gh repo view --web   # open the repo in your browser
```

## Subsequent changes

```powershell
git add .
git commit -m "<message>"
git push
```

## Troubleshooting

| Issue | Fix |
|---|---|
| `gh` not recognized after install | Restart VS Code / terminal |
| `Author identity unknown` on commit | `git config --global user.name "<name>"` and `git config --global user.email "<email>"` |
| `Name already exists on this account` | Pick another `<repo-name>` or delete/rename the existing repo |
| Push rejected | Run `gh auth status`, then `gh auth login` again |
