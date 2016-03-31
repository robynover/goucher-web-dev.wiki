## Keep it running 
The default behavior of Node is to kill the script when you quit Terminal. That's fine for short-term use, but to keep your web site up and persistent, install [Forever](https://github.com/nodejitsu/forever). You can use `npm` to install forever. Log into your Digital Ocean server in Terminal, and type:

    npm install forever -g


When you're ready to use `forever`, you'll run your script using the `forever` command instead of `node`. Forever runs the node script for you. So, instead of: 

    node server.js

use:

    forever start server.js


When you need to stop a script, use `stop` instead of `start`. If you're not sure if forever is running any scripts, you can ask for a list of currently running scripts:

    forever list

More info on how the forever program works: http://www.hacksparrow.com/keep-node-js-script-running-after-logging-out-from-shell.html