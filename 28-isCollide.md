## How to use isCollide method

//this is for AABB Collision

That method is used to detect collision
between two rectangle or two square

 

### Example :
```javascript
var myRect1 = new Sprite(30,120,32,32,10,10,"red")


var myRect2 = new Sprite(130,60,32,32,10,10,"blue")


if(isCollide(myRect1,myRect2)){

// do something

}
```