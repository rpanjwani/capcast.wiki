#### getting the front-end running:

1. install [nodejs](http://nodejs.org/download/) (please don't use homebrew on mac for this).
1. Go to the capcast directory and do the following (you should NOT need to sudo):
1. `npm install -g yo`
1. `npm install -g bower`
1. `npm install -g grunt-cli`
1. `bower install`
1. `grunt serve`

You should now see your browser automatically load http://localhost:9000, which should display our meeting app.

if grunt command not found, then try: 

1. `export PATH="/usr/local/share/npm/bin:$PATH"` then try
2. `npm install grunt --save-dev`
3. `grunt wiredep`
4. `grunt serve`


#### Using Websockets for signalling (using websocket-over-nodejs library):
1. Install Nodejs
1. `npm install websocket-over-nodejs`
2. `npm install node-static`
3. `node node_modules/websocket-over-nodejs/signaler.js`
4. check http://localhost:12034/