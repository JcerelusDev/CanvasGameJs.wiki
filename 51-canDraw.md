### canDraw 
Tile based game is powerful for 2d games, but it can also be a headache when you are drawing a large map ,your game will become slower and sometimes non playable. This is why it's important to draw a certain amount of the map when needed.

#### How to do that ?
1.- First of all you don't have to use that method for your map if you used tiled editor you are using (tiledMap)  https://github.com/JcerelusDev/canvas00/wiki/43-TiledMap  
or you are drawing by hand using   the (tileMap)  https://github.com/JcerelusDev/canvas00/wiki/43-TiledMap the library has already taken care of that for you.


2.- If you used tiled editor to spawn enemies or other objects to the stage, this is where you have to use it , it will prevent unnecessary drawing which can slow your game.

It has two parameters :

1.- the object (entity)

2.- the camera (which is the built-in camera) as you used the setCam method

canDraw(obj,camera)

```javascript
 
function drawEnemies(){
for(let enemy of enemies){
if(canDraw(enemy,camera)){
  enemy.drawSpriteSheet()
}

}
}
```

If the enemies or npcs in your game have to follow the player if it is in their range.
The canDraw method will also prevent unnecessary animations.

```javascript
function enemyFollow(){
for(ene of enemies){

if(isFollow(player,ene)&& canDraw(ene,camera)){

if(goLeft){
ene.x -= ene.vx*SPEED
if(ene.col >= 2){
ene.col = 0
}
ene.col++
ene.row = 4
}

if(goRight){
ene.x += ene.vx*SPEED
if(ene.col >= 2){
ene.col = 0
}
ene.col++
ene.row = 1
}



}else{
ene.col =0

}


}
}

```


