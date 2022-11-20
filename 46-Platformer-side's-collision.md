### works for 2d array platformer sides collision

If your array is 1d
We have a method to convert your 1d array to 2d array
```javascript
var my1dArr = [
   0,0,0,0,0,
   1,0,0,1,1,
   0,0,0,0,0
]

var my2dArr = my1dArr.parse2D(my1dArr.length/3)

```
##### Important 
Without the division the system can't predefined the amount of rows needed.As you can see above we have three rows (in reality it's just 1 row in multiple columns)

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
     
BottomCollider(collision,player,32,3)

}
```

LeftCollider in your left movement && RightCollider in your right movement


### Special 4 sides collisions for platformer build with tiled editor.

There are 4 collision detection

1 .- TopTiledCollider for top side

2 .- LeftTiledCollider for left side

3 .- BottomTiledCollider for bottom side

4 .- RightTiledCollider for right side.


#### How to use them ?
It has 2 parameters 

1 :  layername

2 : object to be collided

TopTiledCollider(lname,obj)



```javascript

TopTiledCollider("collision",player)

BottomTiledCollider("collision",player)

LeftTiledCollider("collision",player)

RightTiledCollider("collision",player)



```

##### Important 
LeftTiledCollider should be in your right controller 

RightTiledCollider should be in your left controller

BottomTiledCollider should be in your jump controller
and the boolean isJumping should be set to true in your controller before you call

##### BottomTiledCollider

```javascript
function jump(){
isJumping = true
player.vy = - 20

BottomTiledCollider("collision",player)

}

```




