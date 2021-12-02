#### TiledMap
##### What is tiledMap
tiledMap is a class that allows us to parse json tiled map
and rendering the map on the stage.

##### How to use tiledMap method ?

1) the tiledMap class has three parameters :

| the path = your map.json url

|| a name for the image

||| the tiledwidth : 16, 32, 64 and so on you can see that
in your json file.


2) You need to use that method :
 
 ```javascript
 new tiledMap(url,"name for the image",size)
```

3) load the map 

4) renderlayers according to your needs

5) Use if(loader){

} 

before you render the map :

loader is a boolean it will set to true once the
map has finished the loading process.

##### Example with code :

```javascript

var level1 = new tiledMap("goodMap.json","tileIm",32)
level1.load()

/*in drawGame method do the following
 imagine we have three layers and we want the
player to be placed behind trees
*/


game.drawGame = function(){
if(loader){
   level1.renderLayer(data.layers[0])
   drawplayer()
   level1.renderLayer(data.layers[1])
   level1.renderLayer(data.layers[2])

}

}


```

##### How to handle collision detection if we use object layer in tiled

You have to use :

tiledCollider()  method to detect
collision between the player and
a tiled object layer.


###### Example with code
```javascript

function checkTiledCollision(){
for(var obj of data.layers[3].objects){
if(tiledCollider(player,obj)){
 //your code here
}

}

}

```

###### Good to know :
data.layers is provided by the tiledMap class.

the example above showed collision with objects layer
where my objects layers is at layers index 3

i loop through it and use if there is a collision between the player and any object
in the map, if true write your collision response

finally you just have to call the checkTiledCollision()
 in your player 
controller function 

left, right,down,up
.

