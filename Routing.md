### Routing
In Express, we can set up the URLs our application will use. This is called _routing_. Set the name of the URL, or _route_, and then the name of a function to run when that URL is visited.

```javascript
route('/one',function(request,response){
    response.type('text/plain');
    response.send('One');
});
route('/two',function(request,response){
    response.type('text/plain');
    response.send('This is two.');
});
route('/buckle/my/shoe',function(request,response){
    response.type('text/plain');
    response.send('Buckle my shoe!');
});

```