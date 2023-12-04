### setCollider Method :
 As we know the images that we use in our games except for tilesets they come with a transparent background and that transparent background is square that is bigger than the visual image.

For example in platformer game even if the character is not on the edge of a platform it's still not falling down because of the invisible part of the images.

The setCollider method will fux that issue.

### how to use it :
setCollider has 2 arguments

1 the sprite

2 a boolean isVisible for debug so that you may see the part of the character that can collide



setCollider will add .collider object as a child to its parent 
If it is setCollider(player,true)

We Will have player.collider

##### Good to know for that method to work do as follow :

``` javascript
const player = new SpriteSheet(6,6,51,71,100,1,32,32,0,0)

```

Then in your left direction
player.vx = - 10

Then

player.x+= player.vx


Then in your right direction
player.vx =  10

Then

player.x+= player.vx

That allows the system to know if you move to the left or to the right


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

game.setCollider(player,false)
 /* i set isVisible to false for production, but in development you can set it to true

And the last one isTiled  is to true because i used tiled editor
*/

TopTiledCollider(data.layers[3],player)
BottomTiledCollider(data.layers[3],player)
LeftTiledCollider(data.layers[3],player)
RightTiledCollider(data.layers[3],player)


}

game.render = function(){


}


```

#### Important :
For other collision method which are :

isCollide

IsOverlap

You can do as follow :
 Example

```javascript
 if(isCollide(player.collider,enemy)){
 enemy.x++ // push enemy to the right.
}

```

### Important

If collider doesn't fit your sprite.

You can adjust the same way you would do it if it was a graphical game engine.

Do it as follow :

``` javascript

function fixedColliders(){
    boss.collider.h = boss.h / 2.5
    boss.collider.x = boss.x + boss.w / 2.8
}

 game.setCollider(boss, true)
          fixedColliders()
        
 TopTiledCollider(data.layers[3], boss)

 BottomTiledCollider(data.layers[3],player)

 game.setCollider(boss, false)
        fixedColliders()
  LeftTiledCollider(data.layers[3], boss)
        RightTiledCollider(data.layers[3], boss)
     
```

Once you are ok with the collider , in the setCollider replace true by false, because it was for editing purpose.
