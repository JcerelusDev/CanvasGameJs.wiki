### What is createShadow ?
createShadow as it's name described it , is used to create shadow under the player as it's shadow.

#### How to use it ?
createShadow takes 1 string argument :
which is the type of shadow , there are 2 types of shadows :

1.- circle

2.- rect .


#### Use of createShadow 
```javascript
  
var player = new SpriteSheet(6,6,51,71,100,50,24,24,0,0)
    player.image.src="player.png" 


 game.update = function(delta){
   player.createShadow("circle")

}

```