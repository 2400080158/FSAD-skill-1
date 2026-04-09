# Git Version Control — Skill 1

**Student ID:** 2400080158  
**GitHub:** https://github.com/2400080158/FSAD-skill-1

## What This Project Demonstrates
- `git init` — Initializing a local repository
- `git add` / `git commit` — Staging and committing files
- `git remote` / `git push` — Connecting to GitHub and pushing
- `git checkout -b` — Creating branches (`feature-update`, `bug-fix`)
- `git merge` — Merging branches into main
- Merge conflict resolution

## Files
- `main.java` — Main Java class (modified in feature-update branch)
- `notes.txt` — Project notes (modified in bug-fix branch)

## Git Commands to Push to GitHub

```bash
git init
git config user.name "Your Name"
git config user.email "your@email.com"

git add main.java notes.txt
git commit -m "Initial commit: Add main.java and notes.txt"

git remote add origin https://github.com/2400080158/FSAD-skill-1.git
git push -u origin main

# Branch: feature-update
git checkout -b feature-update
# edit main.java
git add main.java
git commit -m "feature-update: Added greet method to Main class"

# Branch: bug-fix
git checkout main
git checkout -b bug-fix
# edit notes.txt
git add notes.txt
git commit -m "bug-fix: Fixed null pointer and added input validation"

# Merge both branches
git checkout main
git merge feature-update --no-ff
git merge bug-fix --no-ff
git push origin main
```
