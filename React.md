|Action|Command
|:-------|:--------|
| Update create-react-app module | `sudo npm explore npm -g -- npm install create-react-app@latest`
Create new Project |`npx create-react-app APP-NAME`
Instal REACT DOM | `npm i react react-dom --save-dev`
Install npm package and save in app | `npm install --save PACKAGE-NAME`
Run the App | Change directory into app folder, and type `npm start`


# Redux
|Action|Command
|:-------|:--------|
Install Redux | `sudo npm install --save react-redux redux`
Make the Actions Folder | `mkdir src/actions`
Make an Action | `touch src/actions/startAction.js`
Create a Reducer | `mkdir src/reducers touch src/reducers/rotateReducer.js`
Create a Store | `touch src/store.js`
Fix path / directory errors | `echo "NODE_PATH=./src" > .env`

# Troubleshooting
| Type of Error| Fix
|:-------|:--------|
node-pre-gyp ERR! | Re-install NPM with `npm install`, and also update node-gyp to latest version `sudo npm explore npm -g -- npm install node-gyp@latest`