# Git & GitHub Commands Cheat Sheet

A complete beginner-friendly reference for essential Git and GitHub commands.

## 1. Git Configuration Commands

| Command | Description |
|---|---|
| `git --version` | Check Git version |
| `git config --global user.name "Name"` | Set username |
| `git config --global user.email "email"` | Set email |
| `git config --list` | Display all configurations |
| `git config user.name` | Check configured username |
| `git config user.email` | Check configured email |

## 2. Basic Git Commands

| Command | Description |
|---|---|
| `git init` | Initialize a Git repository |
| `git status` | Check repository status |
| `git add filename` | Stage a specific file |
| `git add .` | Stage all changed files |
| `git commit -m "message"` | Commit staged changes |
| `git log` | Display commit history |
| `git log --oneline` | Display compact commit history |
| `git diff` | Show unstaged changes |
| `git show` | Display latest commit details |

## 3. GitHub / Remote Commands

| Command | Description |
|---|---|
| `git clone URL` | Clone a remote repository |
| `git remote add origin URL` | Connect local repository to GitHub |
| `git remote -v` | View remote URLs |
| `git push` | Upload commits to remote |
| `git push origin main` | Push main branch |
| `git push -u origin main` | Push and set upstream branch |
| `git pull` | Fetch and integrate remote changes |
| `git fetch` | Download remote changes |
| `git remote remove origin` | Remove remote connection |

## 4. Branch Commands

| Command | Description |
|---|---|
| `git branch` | List local branches |
| `git branch branch-name` | Create a branch |
| `git checkout branch-name` | Switch branch |
| `git checkout -b branch-name` | Create and switch branch |
| `git switch branch-name` | Switch branch |
| `git switch -c branch-name` | Create and switch branch |
| `git merge branch-name` | Merge another branch |
| `git branch -d branch-name` | Delete a merged branch |
| `git branch -D branch-name` | Force delete a branch |
| `git branch -a` | List all local and remote branches |

## 5. Undo / Reset Commands

| Command | Description |
|---|---|
| `git restore filename` | Discard unstaged file changes |
| `git restore .` | Discard all unstaged changes |
| `git restore --staged filename` | Unstage a file |
| `git reset HEAD~1` | Undo last commit, keep changes |
| `git reset --soft HEAD~1` | Undo commit, keep changes staged |
| `git reset --hard HEAD~1` | Undo commit and discard changes |
| `git revert commit-id` | Reverse a previous commit |
| `git commit --amend` | Modify the latest commit |

**Warning:** `git reset --hard` can permanently delete uncommitted work.

## 6. Stash Commands

| Command | Description |
|---|---|
| `git stash` | Temporarily save changes |
| `git stash list` | Display saved stashes |
| `git stash apply` | Restore latest stash |
| `git stash pop` | Restore and remove latest stash |
| `git stash drop` | Delete latest stash |
| `git stash clear` | Delete all stashes |
| `git stash save "message"` | Save stash with a description (older syntax) |

## 7. File & Tracking Commands

| Command | Description |
|---|---|
| `git rm filename` | Remove tracked file |
| `git rm --cached filename` | Remove file from Git tracking |
| `git mv old new` | Rename or move a tracked file |
| `git ls-files` | List tracked files |
| `git check-ignore filename` | Check whether a file is ignored |
| `git add -u` | Stage modifications and deletions of tracked files |

## 8. Tag Commands

| Command | Description |
|---|---|
| `git tag` | List tags |
| `git tag v1.0` | Create a lightweight tag |
| `git tag -a v1.0 -m "Version 1.0"` | Create an annotated tag |
| `git show v1.0` | View tag details |
| `git push origin v1.0` | Push a specific tag |
| `git push origin --tags` | Push all tags |
| `git tag -d v1.0` | Delete local tag |

## 9. Useful Inspection Commands

| Command | Description |
|---|---|
| `git blame filename` | Show who last changed each line |
| `git shortlog` | Display commit summaries by author |
| `git reflog` | View recent HEAD movements |
| `git diff --staged` | Show staged changes |
| `git diff branch1 branch2` | Compare two branches |
| `git show commit-id` | View a specific commit |

## 10. Complete Git Workflow

| Step | Command | Purpose |
|---|---|---|
| 1 | `git init` | Initialize repository |
| 2 | `git add .` | Stage project files |
| 3 | `git commit -m "Initial commit"` | Save first commit |
| 4 | `git branch -M main` | Rename branch to main |
| 5 | `git remote add origin URL` | Connect GitHub repository |
| 6 | `git push -u origin main` | Upload project to GitHub |

## 11. Daily Git Workflow

| Step | Command | Purpose |
|---|---|---|
| 1 | `git status` | Check changes |
| 2 | `git add .` | Stage changes |
| 3 | `git commit -m "Updated project"` | Save changes |
| 4 | `git push` | Upload changes |

## 12. Important Git Terminology

| Term | Meaning |
|---|---|
| Git | Distributed Version Control System |
| GitHub | Cloud-based Git repository hosting platform |
| Repository | Project tracked by Git |
| Commit | Saved snapshot of changes |
| Branch | Independent development line |
| Merge | Combine changes from branches |
| Staging Area | Area where changes are prepared for commit |
| Remote | Repository hosted on another server |
| Clone | Copy an existing repository |
| Push | Upload local commits |
| Pull | Fetch and integrate remote changes |
| Fetch | Download remote updates |
| Conflict | Changes requiring manual resolution |
| HEAD | Reference to the current checkout/commit |
| `.gitignore` | File specifying untracked files to ignore |

## 13. Git vs GitHub

| Git | GitHub |
|---|---|
| Version control system | Repository hosting platform |
| Works locally | Works online |
| Tracks code changes | Hosts Git repositories |
| Uses Git commands | Provides collaboration features |
| Open-source software | Online development platform |

## 14. Best Practices

| Practice | Reason |
|---|---|
| Check `git status` regularly | Understand current changes |
| Write meaningful commit messages | Maintain readable history |
| Create feature branches | Keep development organized |
| Pull before collaborative work | Reduce integration issues |
| Use `.gitignore` | Avoid tracking unnecessary files |
| Never commit API keys | Protect sensitive information |
| Review changes before committing | Avoid accidental modifications |

---

**Keep Learning. Keep Building. Keep Committing.**
