### setCollider Method :
 As we know the images that we use in our games except for tilesets they come with a transparent background and that transparent background is square that is bigger than the visual image.

For example in platformer game even if the character is not on the edge of a platform it's still not falling down because of the invisible part of the images.

The setCollider method will fux that issue.

### how to use it :
setCollider has 3 arguments

1 the sprite

2 a boolean isVisible for debug so that you may see the part of the character that can collide

3 a boolean isTiled if you using tiled editor and object layer for collision blocks

##### Example for platformer game :

```javascript
 const game = new Stage
------
-----
------

game.update = function(){
player.setBody()

player.oldX = player.x
player.oldY = player.y

movement() //  game controllers function to move the character 

game.setCollider(player,false,true)
 /* i set isVisible to false for production, but in development you can set it to true

And the last one isTiled  is because i used tiled editor
*/

TopTiledCollider("collision",player)
BottomTiledCollider("collision",player)
LeftTiledCollider("collision",player)
RightTiledCollider("collision",player)


}

game.render = function(){


}


```
