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

### Bullet direction 

Every bullet has a built-in function method called direction.
It is responsible for bullet direction, allows player to shoot in any direction.

The directions are identified as numbers :

left  = -1

right  = 1

up  = - 2


down  =  2



#### To shoot from left to right (Sidescroller games) 

For sidescroller only left and right is needed 

For the bullet to work you need
to loop through it in the update function like that :


```javascript
//shoot from right to left
function Fire(){
	for(var i = 0; i < player.bullet.length; i++){
	var b = player.bullet[i]
	  if(b.direction == 1){
	     b.x+= 5
	  }else{
	    b.x-= 5
	  }
	  
	   //remove bullet outside of the camera for memory leak
	  if(!canDraw(b,camera)){
	  kill(player.bullet,i)

	  }
	
	  
	}
	

}
```


#### How To shoot in any direction  (Top down games) ?

For topdown games all of the four directions must be used .

For the bullet to work you need
to loop through it in the update function like that :


```javascript
//shoot from right to left
function Fire(){
	for(var i = 0; i < player.bullet.length; i++){
	var b = player.bullet[i]
	  if(b.direction == 1){
	     b.x+= 5
	  }
           else if(b.direction == -1){
	     b.x-= 5
	     
	  }
          
          else if(b.direction == 2){
	     b.y+= 5
	  }
           else if(b.direction == -2){
	     b.y-= 5
	     
	  }
	    
	  
	   //remove bullet outside of the camera for memory leak
	  if(!canDraw(b,camera)){
	  kill(player.bullet,i)

	  }
	
	  
	}
	

}
```


#### Good to know : 
To prevent the bullet from coming back when the player turn left to right or up to down, the bullet direction is used so that the bullet keep it's own direction regardless the player direction.

When bullet direction = 1 : bullet goes to the right

when bullet direction = - 1 :
bullet goes to the left


When bullet direction = 2 : bullet goes to the bottom

when bullet direction = - 2 :
bullet goes to the top

##### Important 
when using adBulletIm ,depending on the image each bullet has flip method : 
flipX and flipY

#### Example

```javascript
for(pb of player.bullet){
  if(pb.direction == - 1){
     pb.flipX = true
     pb.x-= 5
 }
  if(pb.direction ==  1){
     pb.flipX = true
     pb.x+= 5
   }
}

```

Remember all of the above are examples, it depends on your image direction.

