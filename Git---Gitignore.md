## Patterns and OS recommended exclusions
https://www.gitignore.io/<br>
https://help.github.com/articles/ignoring-files/
<br><br><br>

## MacOS
#### Create a Global gitignore file
This will tell Git to add .gitignore_global as the global gitignore file in your global git config.<br>
`git config --global core.excludesfile ~/.gitignore_global`
<br>

#### Add to global gitignore file
Use <kbd>⌃O</kbd>Write Out to save changes, hit <kbd>Enter</kbd>to save changes to the highlighted file path name (as long as it matches).<br>
`sudo nano ~/.gitignore_global`
<br><br><br>

## Windows
#### Create a Global gitignore file
This will tell Git to add .gitignore_global as the global gitignore file in your global git config.<br>
`git config --global core.excludesfile ~/.gitignore_global`
<br>

#### Add to global gitignore file
Open and edit the .gitignore_global in your home directory using cmd <br>
`notepad %USERPROFILE%\.gitignore_global` 
<br><br>