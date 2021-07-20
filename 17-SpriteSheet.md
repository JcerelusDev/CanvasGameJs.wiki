## How to use the SpriteSheet object

To use the SpriteSheet method you
hold it in a variable

### Example :
```javascript
SpriteSheet(col,row,sw,sh,x,y,w,h,vx,vy,color,id)


var player = new Sprite(0,3,51,71,30,40,32,32,10,10,"player")

//then 

player.image.src ="playerSpriteSheet.png"
```
### code explaination
col = 0 // first column of the spritesheet image // col value depends on you and your spriteSheet 

row = 3 // third row of the spritesheet image // row value depends on you and your spriteSheet 

sw = 51 // width  of each image from the spritesheet image // col depends on you and your spriteSheet 

sh = 71 // height of each image from the spritesheet image // col depends on you and your spriteSheet 

###### To calculate sw  of a sprite from a spritesheet
 you have to divide the width of the spritesheet by the number of columns.

###### To calculate sh  of a sprite from a spritesheet 
you have to divide the height of the spritesheet by the number of rows.

ex : 480/400 , cloumns = 5 , rows = 5  
sw = 480/5 => 96   and  sh = 400 /5 => 80



row = 0 // 
x = 30 // x position of the player

y = 40 // y position of the player

w = 32 // w stands for width

h = 32 // h stands for height

vx = 10 // vx stands for velocity x


vy = 10 // vy stands for velocity y

