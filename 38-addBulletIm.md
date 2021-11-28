##### How to use addBulletIm method ?

player.addBulletIm(x,y,w,h,imSrc)

x: x

y : y

w : w

h : h

imSrc : image url = "yourSprite.png"


##### Example :
```javascript
player.addBulletIm(player.x+player.w/2-5,player.y+player.h/2-7.5,10,10,"bullet.png")
```

That code above show you how to add image as bullet in your game.


##### Shooting Example :

```javascript
for(var i = 0; i < player.bullet.length; i++){
var b = bullet[i]
b.x+=5 or b.x-=5 or

b.y+= 5 or b.y -= 5 
// depending on your player direction
}
```




