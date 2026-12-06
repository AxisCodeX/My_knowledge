
### Branches

create new branch and switch to that branch

`git branch newFeature`
`git switch newFeature`

or in a single command

`git switch -c feature`


Do the work in the newly created branch and commit normally
`git add . && git commit -m "message"`
OR
`git commit -am "message"`

Merge it back

`git switch main && git merge feature`

Delete the finished branch

`git branch -d feature`