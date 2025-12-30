## Welcome to the canvasGameJS wiki!

CanvasGameJs is a simple canvas 2d game library and tiled editor json map support.

It's been created to help developer  developping game as fast as possible.

If you follow all of the steps you will find this library very useful.

## Important
Even if your game won't have a world to explore,you need to set Camera at least else you might have no rendering.

```javascript
let world = camera
game.render =()=>{
game.setCam(player,world)
game.renderBatch(player)

}

```
