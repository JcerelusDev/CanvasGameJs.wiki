### What is the setCam method

The setCam is used to center the camera to the player position, so that the camera will follow the player around the game world.

SetCam method should be used before you draw anything in the drawGame function.

Use that method only if needed.

### Example : 

Considering we are using the same player object and game object

```javascript
game.drawGame = function(){
game.setCam(player,game.stage)

// then draw everything after setCam
}
```
