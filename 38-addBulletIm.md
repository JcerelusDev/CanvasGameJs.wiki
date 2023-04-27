##### How to use addBulletIm method ?

player.addBulletIm(x,y,w,h,imSrc,angle)

x: x

y : y

w : w

h : h

imSrc : image url = "yourSprite.png"

angle : angle it is useful for bullet Aim and rotation by angle



##### Example :
```javascript
player.addBulletIm(player.x+player.w/2-5,player.y+player.h/2-7.5,10,10,"bullet.png")
```

That code above show you how to add image as bullet in your game.


##### Shooting Example :

For the bullet to work you need
to loop through it in the update function like that :

```javascript
//shoot from right to left
function Fire(){
	for(var i = 0; i < player.bullet.length; i++){
	var b = player.bullet[i]
	  if(b.direction == 1){
	     b.x+= 5
	     b.flipX = false
	
	  }else{
	    b.x-= 5
	    b.flipX = true
	  }
	  
	   //remove bullet outside of the camera for memory leak
	  if(!canDraw(b,camera)){
	  kill(player.bullet,i)

	  }
	
	  
	}
	

}
```

#### Good to know : 
To prevent the bullet from coming back when the player turn left to right , the bullet direction is used so that the bullet keep it's own direction regardless the player direction.

When bullet direction = 1 : bullet shot to the right

when bullet direction = - 1 :
bullet shot to the left



