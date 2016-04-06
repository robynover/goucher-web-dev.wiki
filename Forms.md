### GET
Forms using the `GET` method can be used to create [[query strings | The Query String]]. When a form uses the **method** `GET`, the content will show up in the URL submitted to the server. 

```html
<form method="GET" action="/somescript">
    <input type="text" name="name" value="Your Name">
    <input type="text" name="city" value="Your City">
    <input type="submit" name="submit" value="Submit">
</form>
```
When a form is submitted using the GET method, the browser goes to the URL set in the "action" attribute and tacks on the form values in the query string. The form above, when submitted with the values "Jane" and "Brooklyn", would go to the url `whateversite.com/somescript?name=Jane&city=Brooklyn&submit=Submit`.

Since a GET request to a form creates a query string, the method for accessing the data in Express is exactly the same as with any query string:

```javascript
// url is http://yourdomain/something?name=Jane&city=Brooklyn&submit=Submit (for example)
app.get('/something', function(req, res){
    var message = "Meet " + req.query.name + " from " + req.query.city
    res.send('id: ' + req.query.id);
});
``` 

### POST
If we change the form "method" to "POST" the content is sent in a manner that we can't see in the URL. You would use this method for information that shouldn't be submitted more than once (such as entering a comment) or that shouldn't be visible in the URL, like a password. The POST method is more common than GET for use in forms. 

```html
<form method="POST" action="/process">
    <input type="text" name="name" value="Your Name">
    <input type="text" name="city" value="Your City">
    <input type="submit" name="submit" value="Submit">
</form>
```
In Express, **instead of using app.get(), we'll use app.post()**, because we're now sending data with a different http method.

```javascript
app.post('/process', function(req, res){
    res.send('City: ' + req.body.city); 
});
```