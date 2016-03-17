## Important Files
####[package.json][1]
Find the available npm commands in the "scripts" section. "npm start" and "npm test" can be run directly. The remaining commands must be executed using "npm run myCommand".

####[nodemon][2]
nodemon is used to automatically restart the server whenever relevant files are changed. Here you can see what is actually started when you run "npm start".

####[/server/index.js][3]
express server with db connection.

###Commands
####npm run build:dev
Creates public/assets/server.js
####node server/index.js
Starts the express / API server which connects to the mongodb.

[1]: https://github.com/sebkouba/react-webpack-node/blob/master/package.json
[2]: https://github.com/sebkouba/react-webpack-node/blob/master/nodemon.json
[3]: https://github.com/sebkouba/react-webpack-node/blob/master/server/index.js