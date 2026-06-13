## Initial Setups

### Initialize npm with package.json file

- If there is not node modules installed already (and no package.json file)

```bash
npm init -y
```

- Change the script 'start' following way:

package.json->

```json
"scripts": {
    "start": "node app.js"
  },
```

- now node server can be run by 'npm start' and node will run the file 'app.js'

### Install nodemone

- keeps running the server and automatically restarts the node application when file changes

```bash
npm install --save-dev nodemon
```

- Now add a script for nodemon:

package.json ->

```json
"scripts": {
    "start": "node app.js",
    "dev": "nodemon app.js"
  },
```

- now use the command 'npm run dev' to run the server
