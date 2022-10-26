#### TiledMap
##### What is tiledMap
tiledMap is a class that allows us to parse json tiled map
and rendering the map on the stage.

### Good to know 
When you are creating your tileset in tiled you need to check the embedded checkbox.


In your json file go to the tilesets[] and remove all of the slashes in image path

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

#### Important 
If your game is a platformer there is a third parameter in tiledCollider method >>> the boolean isBottom 

For bottom side collision do as follow : 
```javascript
function bottomCollision(){
    if(isJumping)

    for(var k in data.layers){
       if(data.layers[k].name =="collision"){
          for(let ob of
            data.layers[k].objects){
     
    if(tiledCollider(player,ob,true)){
   player.y = ob.y +ob.height
   player.vy = 0
   

}

}

}
}


}

```

In your jumping controller function set isJumping to true

```javascript

var JumpTime = 0

var jumpForce = 18
function jump(){
   if(JumpTime < 2){
      JumpTime++
     player.vy -=  jumpForce 
     isJumping = true


     bottomCollision()

}

```

#### JumpTime 
JumpTime has to be set to zero everytime you are touching the top side of a tile ,so that you can jump again.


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
checkTiledCollision is not a special function, this is just an example.

#### How to draw  tiled object Layers ?

There are 2 ways to accomplish that

Example  :
```javascript
var map = new tiledMap("mymap.json","tileIm",16)
```
 
 1.- Inside of (if loader condition) do the following :

```javascript
map.RenderObjectsLayer()
```
You can decide to place the player behind object layers or in front of them
depending on your drawing order.


 2.- Inside of (if loader condition) you can draw them by their (gid value)
 that tiled editor give you in the json file .
 That give you full control, so you can decide when you want  to draw 
 a certain object , depending on your needs by using their gid value.
 
 Example : what if you want a key or an exit box to appear only after a boss die.
 
 ```javascript
 map.RenderObjectsLayer(28)
 ```
 That specific image will be drawn
 
 
### tileAnimation
that method is used to animate (object layer tile) with type of objectgroup

##### How to use it
First you need to use tiled editor animation editor
Then in your javascript code do the following in the drawGame method :

tileAnimation(gidValue,tile objectName)

```javascript
game.drawGame = function(){
if(loader){
tileAnimation(61,"decor");
}
}
```


##### Important 
While creating your animation object layer you need to use the custom properties create a boolean isAnimate and set it to true.
Else you will have a bug in your game.

