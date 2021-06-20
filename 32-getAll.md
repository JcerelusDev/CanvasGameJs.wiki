# How to use the getAll method

The get method is used 
for dom manipulation


### Example : 

if we have :
```markdown
 &lt;a class="link"&gt;How to play&lt;/a&gt;
 
 &lt;a class="link"&gt;Game Stats&lt;/a&gt;
 
 &lt;a class="link"&gt;Quit&lt;/a&gt;
```
normally you use 
```javascript
var btn = document.getElementById("btn")

//but with the getAll method it is :

var btn = getAll(".btn")
```

then we use a for loop 
to loop through each if them.

