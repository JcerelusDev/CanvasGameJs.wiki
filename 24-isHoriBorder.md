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
if(isHoriBorder(player,game.stage)){

// do something

}
```

It detects if the x position of the
player is <=0 or 

if it is  >=canvas.width .

If for some reasons you are using a world bigger than your canvas

Example :
```javascript
var world = new Sprite(0,0,3000,3000,0,0);
world.image.sr="yourImage.jpg";


The code will be
if(game.isHoriBorder(player,world)){

// do something

}
```

