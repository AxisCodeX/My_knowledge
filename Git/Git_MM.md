## Introduction To Git


***What is git for?***
> [!info] Git is a version control system . It records snapshots of your projects over time so you can review history , undo mistakes and work with others with out overwritting each other changes




[[Installation]]
[[Committing]]
[[Connecting to GitHub]]
[[Branches]]
[[Undoing Mistakes]]
[[Collaboration workflow]]
[[Stashing and Releases]]
[[Inspecting History]]


Git has three main areas:

1. **Working Directory:** Where you modify, create, and delete files.
    
2. **Staging Area:** Where you select changes that should go into your next commit.
    
3. **Repository:** Where Git permanently records commits.
    

The workflow:

`Working Directory → Staging Area → Repository`

Commands:

- `git add` → Moves changes into the staging area.
    
- `git commit` → Records staged changes in the repository.
    
- `git status` → Shows the current state of your files.
    

### **.gitignore**


A `.gitignore` file tells Git which untracked files it should ignore.

For example:

```
node_modules/
.env
__pycache__/
*.pyc
```

Useful for preventing dependencies, environment variables, and generated files from being committed.

### **Remote Repository Commands**


| Command                    | Purpose                                 |
| -------------------------- | --------------------------------------- |
| `git remote -v`            | View configured remotes                 |
| `git fetch`                | Download remote changes without merging |
| `git push`                 | Upload local commits                    |
| `git branch -a`            | View local and remote branches          |
| `git remote remove origin` | Remove a remote                         |


