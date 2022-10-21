### only 2d array platformer sides collision

There are methods for all 4 sides :

1) LeftCollider(grid,obj,ts,tindex)

2) RightCollider(grid,obj,ts,tindex)

3) TopCollider(grid,obj,ts,tindex)

4) BottomCollider(grid,obj,ts,tindex)


grid >> 2d array collision

obj >> the player or character

ts >> tileSize

tindex >> specific tile index

##### Example :
var lev1 =[
     [0,0,0,0,0],
     [0,1,0,0,0],
     [0,1,1,1,0],
     [0,0,0,0,0],
  ]


var collision =[
     [0,0,0,0,0],
     [0,3,0,0,0],
     [0,3,3,3,0],
     [0,0,0,0,0],

];

```javascript
 game.update = function(secondPassed){
player.setBody()

TopCollider(collision,player,32,3)
}

```

##### Good to know
bottomCollider should be used in the jump function, then we need to set the a built-in boolean which is isJumping to true

``` JAVASCRIPT
 function jump(){
  player.vy -= 20
    isJumping = true
     
Bottom Collider(collision,player,32,3)

}
```

LeftCollider in your left movement && RightCollider in your right movement

