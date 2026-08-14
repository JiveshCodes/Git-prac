# Git Commands – Simple README

A quick, plain-English guide to the most common Git commands and what they do.

---

## 1. Setup Commands

| Command | Purpose |
|---|---|
| `git init` | Turns your current folder into a Git repository (starts tracking it). |
| `git clone <url>` | Copies (downloads) an existing repository from GitHub/GitLab etc. to your computer. |
| `git config --global user.name "Your Name"` | Sets your name for commits. |
| `git config --global user.email "you@example.com"` | Sets your email for commits. |

---

## 2. Basic Workflow Commands

| Command | Purpose |
|---|---|
| `git status` | Shows what's changed — which files are modified, staged, or untracked. |
| `git add <file>` | Stages a file (marks it ready to be committed). |
| `git add .` | Stages **all** changed files at once. |
| `git commit -m "message"` | Saves the staged changes as a new snapshot (commit) with a message. |
| `git commit -am "message"` | Stages **and** commits all tracked/modified files in one step. |
| `git log` | Shows the history of commits. |
| `git log --oneline` | Shows commit history in a short, one-line-per-commit format. |
| `git diff` | Shows the exact line-by-line changes you've made but not yet staged. |
| `git diff --staged` | Shows changes that are staged but not yet committed. |

---

## 3. Branching Commands

| Command | Purpose |
|---|---|
| `git branch` | Lists all branches in your repo. |
| `git branch <name>` | Creates a new branch. |
| `git checkout <branch>` | Switches to another branch. |
| `git checkout -b <branch>` | Creates a new branch **and** switches to it in one step. |
| `git switch <branch>` | Newer/simpler way to switch branches (same as checkout). |
| `git switch -c <branch>` | Newer way to create + switch to a branch. |
| `git branch -d <branch>` | Deletes a branch (only if merged). |
| `git branch -D <branch>` | Force-deletes a branch (even if not merged). |
| `git merge <branch>` | Combines changes from another branch into your current branch. |

---

## 4. Remote (GitHub/GitLab) Commands

| Command | Purpose |
|---|---|
| `git remote -v` | Shows the remote repository URLs linked to your project. |
| `git remote add origin <url>` | Connects your local repo to a remote repo (e.g., on GitHub). |
| `git push` | Uploads your commits to the remote repository. |
| `git push -u origin <branch>` | Pushes a branch to remote for the first time and links it. |
| `git pull` | Downloads and merges changes from the remote repo into your local branch. |
| `git fetch` | Downloads changes from remote but does **not** merge them (lets you review first). |

---

## 5. Undoing Things

| Command | Purpose |
|---|---|
| `git restore <file>` | Discards uncommitted changes in a file (reverts to last commit). |
| `git restore --staged <file>` | Unstages a file (removes it from staging, keeps changes). |
| `git reset <file>` | Older way to unstage a file. |
| `git reset --hard <commit>` | Resets everything (staged + working files) back to a specific commit. ⚠️ Destroys changes. |
| `git reset --soft <commit>` | Moves back to a commit but keeps your changes staged. |
| `git revert <commit>` | Creates a **new** commit that undoes a previous commit (safe for shared branches). |
| `git commit --amend` | Edits your most recent commit (message or added files). |

---

## 6. Comparing & Inspecting

| Command | Purpose |
|---|---|
| `git show <commit>` | Shows details/changes of a specific commit. |
| `git blame <file>` | Shows who last changed each line of a file and when. |
| `git diff <branch1> <branch2>` | Compares differences between two branches. |

---

## 7. Stashing (Save Work Temporarily)

| Command | Purpose |
|---|---|
| `git stash` | Temporarily saves uncommitted changes so you can switch branches cleanly. |
| `git stash list` | Shows all stashed changes. |
| `git stash pop` | Restores the most recent stashed changes and removes it from the stash list. |
| `git stash apply` | Restores stashed changes but keeps them in the stash list too. |
| `git stash drop` | Deletes a stash without restoring it. |

---

## 8. Tags (Marking Versions/Releases)

| Command | Purpose |
|---|---|
| `git tag` | Lists all tags. |
| `git tag <name>` | Creates a tag (often used for version releases like v1.0). |
| `git push origin <tag>` | Pushes a specific tag to remote. |
| `git push --tags` | Pushes all tags to remote. |

---

## Quick Everyday Cheat Sheet 🚀

```bash
git status              # what changed?
git add .                # stage everything
git commit -m "message"  # save changes
git push                 # upload to GitHub
git pull                 # download latest changes
git checkout -b new-feature   # start new branch
git merge new-feature         # merge branch back
```

---

### Tip
Think of Git like a **save-game system**:
- `add` = select what you want to save
- `commit` = actually save the game
- `push` = upload your save to the cloud
- `pull` = download someone else's latest save
- `branch` = create a separate save-file to experiment without affecting the main one
