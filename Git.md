
# 🧾 Git Scenario-Based Interview Questions (Fresher → Intermediate DevOps Level)
**Prepared by:** Sohel Mohammed  
**Focus:** Practical Git usage + Real-world DevOps Scenarios  

---

## 🔹 Section 1: Basics & Repository Management

### Q1. How do you check which files were modified, staged, or untracked?
```bash
git status
```
**Explanation:**  
`git status` displays which files are in the working directory, which are staged for commit, and which are untracked.  
- Red = modified/untracked files  
- Green = staged files ready for commit  

---

### Q2. You committed the wrong message. How do you edit the last commit message before pushing?
```bash
git commit --amend -m "Corrected commit message"
```
**Explanation:**  
The `--amend` option allows editing the most recent commit’s message (and content if needed).  
If already pushed, use `git push --force` cautiously to update remote.

---

### Q3. You forgot to add a file before committing. How can you include that file into the last commit without creating a new one?
```bash
git add <filename>
git commit --amend --no-edit
```
**Explanation:**  
Adds the missed file and updates the last commit without changing its message.

---

### Q4. How do you remove a file from Git tracking (repository) but keep it locally?
```bash
git rm --cached <filename>
```
**Explanation:**  
Removes the file from the repository (stops tracking) but keeps it in your working directory.  
Useful for `.env` or local configuration files.

---

### Q5. How do you see the list of all commits made by you in a repository?
```bash
git log --author="Sohel"
```
**Explanation:**  
Filters commits by author. You can also use `--oneline` for a compact view.

---

## 🌿 Section 2: Branching & Merging

### Q6. What’s the difference between `git merge` and `git rebase`?
**Answer:**
- `git merge` → Combines histories by creating a new merge commit.  
- `git rebase` → Moves (replays) your branch commits on top of another branch for a linear history.  

**Usage:**
- Use **merge** for shared branches (like `main`, `develop`).  
- Use **rebase** for private/feature branches before merging.

---

### Q7. Create a new branch from `develop` called `feature/login`.
```bash
git checkout develop
git pull origin develop
git checkout -b feature/login
```
**Explanation:**  
`checkout -b` creates and switches to a new branch. Always pull latest changes from `develop` first.

---

### Q8. Merge a feature branch into `main` and handle conflicts.
```bash
git checkout main
git pull origin main
git merge feature/login
# If conflict occurs:
git status
# Edit conflicting files manually
git add <resolved-files>
git commit
git push origin main
```
**Explanation:**  
Conflicts occur when two branches modify the same part of a file. Resolve manually, add, and commit.

---

### Q9. How do you view all branches (local + remote) and switch between them?
```bash
git branch -a           # View all branches
git checkout <branch>   # Switch branch
```
**Explanation:**  
`-a` lists both local and remote branches.  
`checkout` (or `switch`) is used to move between branches.

---

### Q10. You accidentally deleted a branch — can you recover it?
```bash
git reflog
git checkout -b <branch_name> <commit_id>
```
**Explanation:**  
`git reflog` records all branch movements and can help recover deleted branches using their commit ID.

---

## 🔄 Section 3: Undoing, Reverting & Resetting

### Q11. What’s the difference between `git reset`, `git restore`, and `git revert`?
**Answer:**
- `git reset` → Moves HEAD to another commit (can modify history).  
- `git restore` → Restores files to a previous state (working directory only).  
- `git revert` → Creates a new commit that undoes changes from a specific commit (safe for shared repos).

---

### Q12. Undo the last commit without losing your changes.
```bash
git reset --soft HEAD~1
```
**Explanation:**  
Moves HEAD to previous commit but keeps changes staged. You can edit or recommit them.

---

### Q13. Undo the last commit and discard all changes completely.
```bash
git reset --hard HEAD~1
```
**Explanation:**  
Removes the commit and discards all uncommitted changes. **Use with caution!**

---

### Q14. Your code broke after several commits. How do you identify which commit introduced the bug?
```bash
git bisect start
git bisect bad
git bisect good <commit_id>
# Git will checkout commits one by one for testing
git bisect reset
```
**Explanation:**  
`git bisect` performs binary search through commit history to find the bad commit efficiently.

---

## 📦 Section 4: Remote Repositories & Collaboration

### Q15. How do you link your local repository to a remote GitHub repository?
```bash
git remote add origin git@github.com:username/repo.git
git push -u origin main
```
**Explanation:**  
`remote add origin` links your local repo to GitHub.  
`-u` sets default upstream for future pushes/pulls.

---

### Q16. What’s the difference between `git fetch` and `git pull`?
**Answer:**
- `git fetch` → Downloads changes from remote but doesn’t merge them.  
- `git pull` → Fetches and merges remote changes automatically.  

**Tip:** Always use `git fetch` + `git diff` to review before merging.

---

### Q17. Your teammate pushed new commits to `main` but you already made local commits. How do you update safely?
```bash
git fetch origin
git rebase origin/main
# Resolve conflicts if any, then
git push origin main --force-with-lease
```
**Explanation:**  
Rebase rewrites your commits on top of the updated `main`.  
`--force-with-lease` ensures you don’t overwrite others’ work accidentally.

---

### Q18. How do you handle authentication using SSH instead of HTTPS for GitHub?
```bash
ssh-keygen -t ed25519 -C "your_email@example.com"
cat ~/.ssh/id_ed25519.pub
# Add key to GitHub > Settings > SSH and GPG keys
git remote set-url origin git@github.com:username/repo.git
```
**Explanation:**  
SSH keys provide secure, passwordless authentication for Git operations.

---

## ⚙️ Section 5: Real-World DevOps Scenarios

### Q19. You need to automate Git commits in a CI/CD pipeline (e.g., GitHub Actions).
**Example snippet (GitHub Actions):**
```yaml
- name: Commit changes
  run: |
    git config user.name "github-actions"
    git config user.email "actions@github.com"
    git add .
    git commit -m "Automated update [skip ci]" || echo "No changes"
    git push
```
**Explanation:**  
Used to automatically commit build artifacts or version bumps during pipelines.

---

### Q20. How do you enforce code review before merging in production repositories?
**Answer:**
Use **branch protection rules** in GitHub/GitLab:  
- Require pull request reviews before merge  
- Restrict direct pushes to `main` or `production`  
- Require CI checks to pass before merging  

**Explanation:**  
Ensures quality, security, and prevents direct pushes in production.

---

## 🧠 Final Tips for Git Interviews
- Be confident explaining **why** each command is used.  
- Emphasize teamwork and safe collaboration practices (`pull`, `rebase`, PR reviews).  
- Demonstrate knowledge of **real-world workflows**: feature branching, code reviews, and CI/CD integration.  

---
