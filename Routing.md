### Routing
In Express, we can set up the URLs our application will use. This is called _routing_. Set the name of the URL, or _route_, and then the name of a function to run when that URL is visited.

```javascript
route('/one',function(request,response){
    response.type('text/plain');
    response.send('One');
});
route('/two',function(request,response){
    response.type('text/plain');
    var sum = 1 + 1;
    response.send('One plus one is ' + sum);
});

```

The content we output is dynamic, as you can see in the route for "/two", where first we do a calculation, and then use the result in the output text.

Sometimes we may need to send a static file, for example, an HTML file that we don't expect to change.
```javascript
route('/about',function(request,response){
    response.sendFile('./about.html');
}
```