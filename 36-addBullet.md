### What is the addBullet method

This method allows us to create player bullet or enemy bullet.

### Example :

Considering we are using the same
player object

```javascript
player.addBullet(player.x+player.w/2,player.y+25,2,3,"red")

```
x : player.x+player.w/2 // xPosition of the bullet

y: player.y+25 // yPosition of the bullet

w: 2 // width of the bullet

h: 2 // height of the bullet

color : red // color of the bullet

The code above is just an example
you can position your bullet ,give any color or using images as you wish.


For the bullet to work you need
to loop through it in the update function like that :

```javascript
for(var i = 0; i < player.bullet.length; i++){
var b = bullet[i]
b.x+=5 or b.x-=5 // depending on your player direction
}
```

#### To prevent the bullet from coming back do this everytime you switch direction

```javascript
for(var i = 0; i < player.bullet.length; i++){
player.bullet.splice(i,player.bullet.length)

/*this will empty your bullet array and start over

do it in your left command and right command.
*/

}

```