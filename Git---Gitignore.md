# Create a gitignore File in a Repo
The .gitignore file must be placed in the (hidden) .git directory.  To access this, enable viewing hidden files or open with terminal:<br>
`ls -1d .git*`<br>
`cd .git`<br>
`touch .gitignore && open .gitignore`<br>

### Patterns and OS recommended exclusions
https://www.gitignore.io/<br>
https://help.github.com/articles/ignoring-files/<br>
https://github.com/github/gitignore<br>
<br><br>

### Remove a file (.DS_Store) from local Repo
`git rm --cached .DS_Store`<br>

### Remove a Folder
`git rm -r folder-name`<br>

### Add a File to gitignore
`echo "*.pyc" >> .gitignore`<br>
where "*' represents any character or array of chars.<br>
<br><br>

# Global gitignore Setup
### MacOS
#### Create a Global gitignore file
This will tell Git to add .gitignore_global as the global gitignore file in your global git config.<br>
`git config --global core.excludesfile ~/.gitignore_global`
<br>

#### Add to global gitignore file
Use <kbd>⌃O</kbd>Write Out to save changes, hit <kbd>Enter</kbd>to save changes to the highlighted file path name (as long as it matches).<br>
`sudo nano ~/.gitignore_global`
<br><br><br>

### Windows
#### Create a Global gitignore file
This will tell Git to add .gitignore_global as the global gitignore file in your global git config.<br>
`git config --global core.excludesfile ~/.gitignore_global`
<br>

#### Add to global gitignore file
Open and edit the .gitignore_global in your home directory using cmd <br>
`notepad %USERPROFILE%\.gitignore_global` 
<br><br>