Create an empty folder that will contain your project. 

Open Terminal and navigate to your folder. Use `cd` to change directory until you are inside the directory you want.

Initialize the Node project:
   
      npm init

You will be asked a series of questions. Hit Enter after each one to accept the defaults.

Install Express:

     npm install --save express

Create a javascript file and save it in your project folder. Call the file whatever you like; `app.js` and `index.js` are common. In your new file, there are a few basics that almost all express projects will need:

```javascript
// bring in the Express module
var express = require('express');
// create a new instance of express
var app = express();

// ** Routes ** //
// routes will go here

// Start the server. Listen for traffic on port 3000
app.listen(3000, function () {
	// Print out a message to the console
  	console.log('Listening on port 3000!');
});

``` 
This code will function, but won't be of use to us until we add in some routes. Under the `// ** Routes ** //` comment, create your first route:

```javascript
// Set up the home page 
app.get('/',function(request,response){
	// respond with "Hello world"
	response.send('Hello world');
});
```
Now customize and create some routes of your own. Another example route:
```javascript
app.get('/blog',function(request,response){
	response.send('This is my blog');
});
```
Save your `app.js` file (or whatever you chose to call it) and go back to Terminal. Navigate to the folder where your file resides. Start the server by typing:

```
node app.js
```
If you have no errors, you should see a message that says `Listening on port 3000!`. Open a browser window and enter `localhost:3000` in the address bar. You should see the message you output for the "/" route. If you're following this example, it will be "Hello World".

If you created additional routes, like the "blog" route in my example above, test those out too. Go to `localhost:3000/blog`.