|Action|Command
|:-------|:--------|
| Update create-react-app module | `sudo npm explore npm -g -- npm install create-react-app@latest`
Create new Project |`npx create-react-app APP-NAME`
Instal REACT DOM | `npm i react react-dom --save-dev`
Install npm package and save in app | `npm install --save PACKAGE-NAME`
Run the App | Change directory into app folder, and type `npm start`


# Redux
## First time setup
|Action|Command
|:-------|:--------|
Install Redux | `sudo npm install --save react-redux redux`
Make the Actions Folder | `mkdir src/actions`
Make an Action | `touch src/actions/startAction.js`
Create a Reducer | `mkdir src/reducers touch src/reducers/rotateReducer.js`
Add to All Reducers file | Search for a Reducers combiner file, and make sure you've added the reducer
Create a Store | `touch src/store.js`
Fix path / directory errors | `echo "NODE_PATH=./src" > .env`

## Adding a new action
|Action|Command
|:-------|:--------|
In Actions:
Add an Action export
Add an export function

In Reducer:
Import action
add switch case for action




# Troubleshooting
| Type of Error| Fix
|:-------|:--------|
SUDO permissions errors (node-pre-gyp ERR!) | Follow instructions [here](https://timonweb.com/posts/install-npm-packages-without-sudo/) to reset permissions for Node Package directories

