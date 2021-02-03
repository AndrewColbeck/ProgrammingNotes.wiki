# grep & find commands
Task | Command | Notes
|:-------|:-----------|:----|
Find all files with extensions either .png or .jpg in working directory recursively | `find . \| grep -v "\.png\|.jpg"` | -v inverts the command.  Use backslash to escape regex ORing



# Folders
Task | Command |
|:-------|:-----------|
Create a new Folder |`mkdir <FOLDER-NAME>`
Create a new File | `touch <FILENAME.JS>`
Reset Sudo Permissions | `sudo chown -R <USERNAME> <DIRECTORY>`

