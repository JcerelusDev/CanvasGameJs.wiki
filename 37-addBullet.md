### What is the addBullet method

This method allows us to create player bullet or enemy bullet.

### Example :

Considering we are using the same
player object

That code below will draw rectangular bullets.

player.addBullet(x,y,w,h,color,r,angle)

```javascript
player.addBullet(player.x+player.w/2,player.y+25,2,3,"red")

```
x : player.x+player.w/2 // xPosition of the bullet

y: player.y+25 // yPosition of the bullet

w: 2 // width of the bullet

h: 2 // height of the bullet

color : red // color of the bullet

r : radius of the bullet

angle : angle it is useful for bullet Aim and rotation by angle

The code above is just an example
you can position your bullet , give any color you wish.

That code below will draw circular bullets.
player.addBullet(x,y,w,h,color,r,angle)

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

angle : angle it is useful for bullet Aim and rotation by angle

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


