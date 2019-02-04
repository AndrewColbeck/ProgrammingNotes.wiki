## Adding an existing project to a Github Repo
Command | Description|
|:-------|-----------|
`git init`|Initialise the Folder as a Github Repo|
`git add .`|Stage All Files ready for commit|
`git commit -m "First commit"`|Commit the staged files ready for pushing to remote branch|
`git remote add origin` *remote repo URL*|Add the repo's URL as the origin for the branch|
`git remote -v`|Verifies the URL with a fetch packet|
`git push -u origin master`|Pushes the commited files|


## Working locally
Command | Description|
|:-------|-----------|
`git clone` *remote repo URL* | Create a local copy of a Repo
`git status`|Show which locally stored files have changed since last commit 
`git diff`|Show the actual lines of code per file that are different from the remote
`git add -a` |Stages all local files that are different ready to be committed 
`git checkout` *filename* | Restore the file, deleting locally saved changes
`git commit -m` *"Message"* | Adds a message to the staged commit
`git log`| Show a log of Commits
`git log --stat` | Show each Commit in detail (additions, removed files etc.)
`git commit --amend -m` *"Updated Message"* | Amends the previous commit message, and adds any new files/changes
`git commit --amend` | Adds new files/changes to the previous commit
`git touch .gitignore`| Creates a local .gitignore file in the directory

## Nano Editor Commands
Command | Description|
|:-------|-----------|
<kbd>Esc</kbd> | Exit Edit Mode
`:wq` | 'Write' changes, and 'Quit'

