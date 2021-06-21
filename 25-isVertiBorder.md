## What is isVertiBorder method

That method is used to detect wether 
any character on the screen is
less than the canvas Top edge
 meaning <= 0
 
 or greather than 
the canvas height

meaning >= canvas.height

in y axis .


### Example :

Considering we use the same player object
we used earlier
```javascript
if(isVertiBorder(player)){

// do something

}
```

It detects if the y position of the
player is <=0
 
 or 
 
 if it is >=canvas.height

