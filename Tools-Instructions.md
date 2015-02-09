#### getting the front-end running:
1. install nodejs
2. `npm install -g yo`
3. `npm install -g bower`
4. `npm install -g grunt-cli`
5. `npm install --save-dev grunt-wiredep`
if grunt command not found, then try: `export PATH="/usr/local/share/npm/bin:$PATH"`
6. `grunt wiredep`
7. go to the app directory and type `grunt serve`


#### Using Websockets for signalling (using websocket-over-nodejs library):

1. `npm install websocket-over-nodejs`
2. `npm install node-static`
3. `node node_modules/websocket-over-nodejs/signaler.js`
4. check http://localhost:12034/