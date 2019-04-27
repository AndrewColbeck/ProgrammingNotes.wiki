# MacOS
## Install
First install OSX Developer Tools with Terminal, by entering command `xcode-select –install`<br>

## Compile
Compile from the root directory with Terminal, by entering command `g++ -o program [file name].cpp`<br>

## Run
Run from the root directory with Terminal, by entering command `./program`<br>
<br><br>

# Trouble-Shooting
## Unable to run scripts such as clean.sh or build.sh
Add permission for all users to execute the script, by entering command
`chmod 755 [script name].sh`

# Working with Input and Output Files
## Using XCode
You must set the working Directory to be the path of the project (i.e. where the main.cpp file is located.)<br>
To do this, you must click Product>Scheme>Edit Scheme, then click the Options tab.  You should see a 'Working Directory' with no path set.  Click the little folder icon, and select the directory containing main.cpp, it should already by visible.  Click Choose/Close, and after you drop a file into the directory, it should be able to be read or used as input.