# diff
`diff -qr dirA dirB | grep -v -e 'DS_Store' -e 'Thumbs' | 
sort > diffs.txt` <br/>
_diff flags used:_<br>
  -q  --brief  Output only whether files differ.<br>
 -r  --recursive  Recursively compare any subdirectories found.<br>
_grep (POSIX) flags used:_<br>
 -e  --regexp=PATTERN Use PATTERN as the pattern; useful to protect patterns beginning with - <br>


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

