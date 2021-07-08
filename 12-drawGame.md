## How to use the drawGame method
#### The drawGame is the game loop.
It is responsible to display everything that you draw onto the stage.

You can use it as it is by default it is (30 fps) 
or you can specify your own Fps

### Example 
Considering we use the same game object from the beginning

### Note : if you want to specify your fps
Use game.fps = the number of your choice.

```javascript
game.fps = 15

// this is game loop

game.drawGame = function(){

// draw everything here

}



//If not use it like that



game.drawGame = function(){

// draw everything here

}

```

### Good to know
no need to use to clear the canvas 
and no need to use requestAnimationFrame


