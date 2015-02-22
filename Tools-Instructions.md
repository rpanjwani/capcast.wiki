#### getting the front-end running:

1. install [nodejs](http://nodejs.org/download/) (please don't use homebrew on mac for this).
`sudo yum install nodejs npm --enablerepo=epel` works really well for aws ec2 instances.
1. `git clone https://github.com/rpanjwani/capcast.git`
1. Go to the capcast directory and do the following:
1. `sudo npm install`
1. `sudo npm install -g yo bower grunt`
1. `bower install`
1. `grunt serve`

You should now see your browser automatically load http://localhost:9000, which should display our meeting app.

#### Using Websockets for signalling (using websocket-over-nodejs library):
1. Install Nodejs
1. `npm install websocket-over-nodejs`
1. `npm install node-static`
1. `node node_modules/websocket-over-nodejs/signaler.js`
1. check http://localhost:12034/