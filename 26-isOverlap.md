## How to use isOverlap method

That method is used to detect collision
between circle and rectangle or
 between circle and square
 

### Example :
```javascript
var myCircle = new Circle(30,120,20,10,10,"red")


var myRect = new Sprite(30,120,32,32,10,10,"red")


if(isOverlap(myCircle,myRect)){

// do something

}
```