 ## What is isHoriBorder method

That method is used to detect wether 
any character on the screen is
less than the canvas 
Left edge meaning  <= 0
 
or greather than 
the canvas width
meaning  >= canvas.width 

in x axis


### Example :

Considering we use the same player object
we used earlier
```javascript
if(isHoriBorder(player)){

// do something

}
```

It detects if the x position of the
player is <=0 or 

if it is  >=canvas.width 
.
