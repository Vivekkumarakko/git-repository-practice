# Git Repository Practice

This small project demonstrates initializing a Git repository, tracking a file, committing changes, and publishing the repository to GitHub.

## Workflow

```bash
mkdir git-repository-practice
cd git-repository-practice
git init -b main
git add README.md notes.txt
git commit -m "Add repository practice notes"
git remote add origin https://github.com/Vivekkumarakko/git-repository-practice.git
git push -u origin main
```

The remote repository must exist on GitHub before the push. Use `git status` to check the working tree and `git log --oneline` to review commits.
