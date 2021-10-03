## How to use setGravity method
You just pick the object you
wish to apply gravity to it

### Example : 
If you want to set it to the player 
```javascript
player.setGravity(2)
```
 that method is used in case you want to control the gravity manually

 You will have to use it like that
```javascript
player.vy+= player.gravity

player.y+= player.vy
```
But the next method will handle all of this for you (setBody).