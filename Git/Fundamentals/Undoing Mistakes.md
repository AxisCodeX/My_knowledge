### Undoing Mistakes

Discard a file's edits
> This throws away uncommitted changes in a file and restores its last committed version

 `git restore app.js`


Unstage without losing work
>Removes a file from staging but keeps your edits on dist , in case you staged it by mistake.

`git restore --staged app.js`

Fix the last commit 
`git commit --amend`


Safely undo a commit



`git revert <commit>`


`git reset` – Moves the current branch reference and can optionally change the staging area or working directory.
    
`git reset --soft HEAD~1` – Undoes the last commit while keeping its changes staged.
    

Be careful with `git reset --hard`: it can permanently discard uncommitted changes.
