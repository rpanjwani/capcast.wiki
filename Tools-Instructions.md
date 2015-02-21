#### getting the front-end running:
Go to the capcast directory and do the following:

1. install [nodejs](http://nodejs.org/download/)
2. `npm install -g yo`
3. `npm install -g bower`
4. `npm install -g grunt-cli`
5. `bower install`
6. `grunt serve`

if grunt command not found, then try: 

1. `export PATH="/usr/local/share/npm/bin:$PATH"` then try
2. `npm install grunt --save-dev`
3. `grunt wiredep`
4. `grunt serve`


#### Using Websockets for signalling (using websocket-over-nodejs library):

1. `npm install websocket-over-nodejs`
2. `npm install node-static`
3. `node node_modules/websocket-over-nodejs/signaler.js`
4. check http://localhost:12034/