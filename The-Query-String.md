```javascript
app.get('/', function(req, res){
  res.send('id: ' + req.query.id);
});
```