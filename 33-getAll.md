## How to use the getAll method

The get method is used 
for dom manipulation


### Example : 

if we have :

<pre><code>

 &lt;a class="link"&gt;How to play&lt;/a&gt;
 
 &lt;a class="link"&gt;Game Stats&lt;/a&gt;
 
 &lt;a class="link"&gt;Quit&lt;/a&gt;

</code></pre>

normally you use 
```javascript
var links = document.querySelectorAll(".link")

// but with the getAll Method it is :

var links = getAll(".link")
```

then we use a for loop 
to loop through each of them.

