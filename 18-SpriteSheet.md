## How to use the SpriteSheet object

To use the SpriteSheet method you
hold it in a variable

### Example :
```javascript
SpriteSheet(col,row,sw,sh,x,y,w,h,vx,vy,id)


var player = new SpriteSheet(0,3,51,71,30,40,32,32,10,10,"player")

//then 

player.image.src ="playerSpriteSheet.png"
```
### code explaination
col = 0 // first column of the spritesheet image // col value depends on you and your spriteSheet 

row = 3 // third row of the spritesheet image // row value depends on you and your spriteSheet 

sw = 51 // width  of each image from the spritesheet image // sw depends on you and your spriteSheet 

sh = 71 // height of each image from the spritesheet image // sh depends on you and your spriteSheet 

#### To calculate sw  of a sprite from a spritesheet
 you have to divide the width of the spritesheet by the number of columns.

#### To calculate sh  of a sprite from a spritesheet 
you have to divide the height of the spritesheet by the number of rows.

ex : 480/400 , cloumns = 5 , rows = 5  
sw = 480/5 => 96   and  sh = 400 /5 => 80


x = 30 // x position of the player

y = 40 // y position of the player

w = 32 // w stands for width

h = 32 // h stands for height

vx = 10 // vx stands for velocity x. It could be any number it depends on you.



vy = 10 // vy stands for velocity y. It could be any number it depends on you.


#### Spritesheet animation

considering we have a spritesheet
with 4 rows and 4 columns by row

the first row and first col in a spritesheet always start by 0.

imagine the first row look down = row 0
imagine the third row look left = row 2
imagine the second row look up = row 1
imagine the fourth row look right = row 3

###### velocities(vx and vy) should start with 0 then update them in control function.

##### Remember in platformer game the vy will be changed in jumping function


```javascript
var player = new SpriteSheet(0,3,80,76,110,300,32,32,0,0)


function moveLeft(){
player.vx = - 30
player.col++
player.row = 2

if(player.col >=3){
player.col = 0
}

player.x+= player.vx*delta
}


function moveRight(){
player.vx = 30
player.col++
player.row = 3

if(player.col >=3){
player.col = 0
}

player.x+= player.vx*delta

}


function moveUp(){
player.vy = -30
player.col++
player.row = 1

if(player.col >=3){
player.col = 0
}


player.y+= player.vy
}

function moveDown(){
player.vx = 30
player.col++
player.row = 0

if(player.col >=3){
player.col = 0
}

player.y+= player.vy*delta
}
```

That code above is an example your rows and columns could be different depending on your spritesheet.
