When you want to create an HTML page once and use it as template for different pieces of data, as in the user profile example above, Express provides the `render()` function. We'll be using a templating language called [Handlebars](http://handlebarsjs.com/). 

The `render()` function takes two parameters: the name of the template, and an object containing the data that will go into the template.

```javascript
var mydata = {
    title: "Things You Never Knew",
    date: "November 24, 2014",
    articleText: "Donec diam nibh, imperdiet ac lacus sit amet, accumsan tincidunt urna."
}
request.render("page",mydata);
```

In the HTML template, create placeholders for the data, using the same names as the properties of the object -- in this example, we have `title`, `date`, and `articleText`. So the HTML template might look like:

```html
<h1>New York Daily News</h1>
<h2>{{title}}</h2>
<h3>{{date}}</h3>
<p>{{articleText}}</p>  

```