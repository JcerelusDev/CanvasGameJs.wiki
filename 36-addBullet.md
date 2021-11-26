### What is the addBullet method

This method allows us to create player bullet or enemy bullet.

### Example :

Considering we are using the same
player object

That code below will draw rectangular bullets.

player.addBullet(x,y,w,h,color)

```javascript
player.addBullet(player.x+player.w/2,player.y+25,2,3,"red")

```
x : player.x+player.w/2 // xPosition of the bullet

y: player.y+25 // yPosition of the bullet

w: 2 // width of the bullet

h: 2 // height of the bullet

color : red // color of the bullet

The code above is just an example
you can position your bullet , give any color you wish.

That code below will draw circular bullets.
player.addBullet(x,y,w,h,color,r)

```javascript
/*if you want circular bullets set w and h to 0 and add your desired radius at the end.*/

player.addBullet(player.x+player.w/2,player.y+25,0,0,"red",4)

```
x : player.x+player.w/2 // xPosition of the bullet

y: player.y+25 // yPosition of the bullet

w: 0 // width of the bullet

h: 0 // height of the bullet

color : red // color of the bullet

r : 4 radius you can choose any numbers.


For the bullet to work you need
to loop through it in the update function like that :

```javascript
for(var i = 0; i < player.bullet.length; i++){
var b = bullet[i]
b.x+=5 or b.x-=5 or

b.y+= 5 or b.y -= 5 
// depending on your player direction
}
```

#### To prevent the bullet from coming back do this everytime you switch direction

```javascript
for(var i = 0; i < player.bullet.length; i++){
player.bullet.splice(player.bullet.length,i)

/*this will empty your bullet array and start over

do it in your left command and right command.
*/

}

```

#### How To change bullet direction?

###### Example :
We want the the player to shoot to the (left or right) depending on the player direction

Ex : you can declare a boolean variable

``` javascript
var faceLeft = false
/*In your left controller function do as follow : */

function left(){
faceLeft = true
}

function right(){
faceLeft = false
}


/*In your update function do the following : */

for(var i = 0; i < player.bullet.length; i++){
var b = bullet[i]

if(faceLeft){
b.x-=5;
}else{ // that means player facing right
b.x+=5
}

}

```


