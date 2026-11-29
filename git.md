---
layout: post
title: "Git and GitHub crib sheet"
subtitle: "Putting a .NET project on GitHub from scratch, and the commands I use every day."
description: "Creating a repository for an existing Visual Studio solution, pushing it to GitHub, and the everyday Git commands, all from cmd."
date: 2026-11-29
category: Tooling
---

A quick reference for getting a .NET solution onto GitHub and working with it day to day. Everything here runs in cmd on Windows. Run commands **one at a time**: pasting several lines at once can merge them into one broken command.

## The idea in one picture

```
working folder  --git add-->  staging  --git commit-->  local repo  --git push-->  GitHub
                                                         local repo  <--git pull--  GitHub
```

- **Working folder:** your files as you edit them.
- **Staging:** the changes you've picked for the next commit.
- **Commit:** a saved snapshot with a message, stored in the hidden `.git` folder.
- **Push / pull:** send commits to GitHub, or fetch other people's (or another PC's) commits.

## One-time setup on a new PC

```
git config --global user.name "Your User Name"
git config --global user.email "you@example.com"
git config --global init.defaultBranch main
```

Use the email address on your GitHub account, so commits link to your profile.

## Putting an existing project on GitHub

### 1. Tidy the folder

A layout that keeps code, database scripts and docs apart:

```
VideoStore/
  .gitignore
  README.md
  VideoStore.sln
  Database/            CREATE TABLE, test data and stored procedure scripts
  src/
    VideoStore.ClassLibrary/
    VideoStore.Api/
    VideoStore.Console/
  tests/               xUnit projects, Postman collections
```

### 2. Add a .gitignore first

This stops build output and Visual Studio's own files from going into Git. From the solution folder:

```
cd C:\source\VideoStore
dotnet new gitignore
```

It ignores `bin/`, `obj/`, `.vs/`, `*.user` and the rest of the usual clutter. **Do this before the first commit**: anything committed before it exists stays tracked.

### 3. Check for secrets

Look through every `appsettings.json` before committing. A connection string using Windows login (`Trusted_Connection=True`) contains no password and is fine. One with `Password=` must not go to GitHub: keep it in user secrets (`dotnet user-secrets`) or an `appsettings.Development.json` that's listed in `.gitignore`.

### 4. Add a README

`README.md` is the front page of the repository on GitHub. A few lines is enough to start: what the project is, how to run it, and a link to the write-ups.

### 5. Make the first commit

```
git init
git add .
git status
git commit -m "Initial commit"
```

Read the `git status` output before committing. If you see `bin/`, `obj/` or `.vs/` in the list, the `.gitignore` isn't working: fix that first.

### 6. Create the empty repository on GitHub

On GitHub: **New repository**, give it a name, choose Public or Private, and **leave every "Initialize" box unticked** (no README, no .gitignore, no licence). The local folder already has those, and ticking them creates a clashing first commit on GitHub.

### 7. Connect and push

GitHub shows these commands on the new empty repository's page:

```
git remote add origin https://github.com/ikmcn/VideoStore.git
git push -u origin main
```

`origin` is the nickname for the GitHub copy. `-u` remembers it, so from now on plain `git push` and `git pull` are enough. The first push opens a browser window to sign in to GitHub.

## Cloning an existing repository

To get a copy on another PC:

```
cd C:\source
git clone https://github.com/ikmcn/VideoStore.git
```

## Everyday commands

| I want to | Command |
|---|---|
| See what's changed | `git status` |
| See the actual line changes | `git diff` |
| Stage everything (new, changed, deleted) | `git add -A` |
| Stage one file | `git add path/to/file` |
| Commit | `git commit -m "What changed and why"` |
| Send commits to GitHub | `git push` |
| Get the latest from GitHub | `git pull` |
| See history, one line each | `git log --oneline` |

The everyday loop: `git status`, then `git add -A`, then `git commit -m "..."`, then `git push`.

Commit when something **works**, with a message that says what it does: "API: GET and POST /api/films working" is far more useful later than "updates".

## Undoing things

| Situation | Command |
|---|---|
| Throw away changes to one file (not yet committed) | `git restore path/to/file` |
| Throw away **all** uncommitted changes | `git restore .` then `git clean -fd` (also deletes new untracked files) |
| Unstage a file but keep the changes | `git restore --staged path/to/file` |
| Fix the message of the last commit (not yet pushed) | `git commit --amend -m "Better message"` |
| Undo a commit that's already pushed | `git revert <commit id>` (makes a new commit that reverses it) |

Avoid rewriting history that's already on GitHub (`git reset --hard` followed by `git push --force`). `git revert` is the safe way to undo pushed work.

## Branches (when you're ready)

A branch lets you try something without breaking `main`:

```
git switch -c feature/rentals     create a branch and move onto it
git push -u origin feature/rentals
git switch main                   go back to main
git merge feature/rentals         bring the branch's work into main
```

For a solo project, working straight on `main` is fine to start with. Branches become worth it when you want to try something risky, or when you start using pull requests and CI.

## Common errors

| Message | What it means / fix |
|---|---|
| `'pushbundle' is not a git command` | Two pasted lines ran together. Run each command on its own. |
| `rejected ... fetch first` / `non-fast-forward` | GitHub has commits you don't have. `git pull`, then `git push`. |
| `refusing to merge unrelated histories` | The GitHub repo was created with a README and so has its own first commit. `git pull origin main --allow-unrelated-histories`, then push. Next time, leave the Initialize boxes unticked. |
| `bin/` and `obj/` still tracked after adding `.gitignore` | They were committed before it existed. `git rm -r --cached .` (untracks everything, deletes nothing), then `git add .` (re-adds only what isn't ignored), then commit. |
| `nothing to commit, working tree clean` | Not an error: everything is already committed. |
| `not a git repository` | You're in the wrong folder. `cd` into the project folder (the one containing `.git`). |
