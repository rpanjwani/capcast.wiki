#### getting the front-end running:

1. install [nodejs](http://nodejs.org/download/) (please don't use homebrew on mac for this).
`sudo yum install nodejs npm --enablerepo=epel` works really well for aws ec2 instances.
1. `git clone https://github.com/rpanjwani/capcast.git`
1. Go to the capcast directory and do the following:
1. `sudo npm install`
1. `sudo npm install -g yo bower grunt`
1. `bower install`
1. `grunt serve`
 - if the above command gives an error, try `sudo npm install -g grunt-cli`
 - `grunt serve` again.

You should now see your browser automatically load http://localhost:9000, which should display our meeting app.

Dear TAs, we will have amazon VMs running for our signalling servers, so you don't need to run the signalling server on your machine. The front-end code will reflect this and connect to our signalling servers. 

#### Using Websockets for signalling (using websocket-over-nodejs library):
1. Install Nodejs (`sudo yum install nodejs npm --enablerepo=epel` works really well for aws ec2 instances.)
1. `npm install websocket-over-nodejs`
1. `npm install node-static`
1. `npm install request-promise`
1. overwrite the signaler.js with the one under capcast/signalingserver/signaler
1. `node node_modules/websocket-over-nodejs/signaler.js`
1. check http://localhost:12034/