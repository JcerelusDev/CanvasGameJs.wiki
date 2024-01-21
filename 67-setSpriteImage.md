### What is setSpriteImage ?

This method allows us to attach image source to a sprite or a spritesheet, instead of using : 

```javascript
player.image.src="player.png"

```


#### How to use it ?

You can provide a single game object or an array of game objects.

``` javascript
let player = new SpriteSheet(0,0,48,48,150,140,32,32,0,0,"player")

let playerImage = game.loadImage("player","src/image/player.imsge")
game.setSpriteImage(playerImage, player)


```

Or
``` javascript
let enemies = []
for(let enemyObject of enemyObjects){
 enemies.push(new SpriteSheet(enemyObject.x,enemyObject.y,0,48,48,150,140,32,32,0,0,"enemy"))
}

let enemyImage = game.loadImage("enemy","src/enemy.image.png)

game.setSpriteImage(enemyImage,enemies)

```

#### Good to know :
If your image doesn't have all of it's different frame frome one image, you can load different type of image.

#### Example :
let playerIdleIm = game.loadImage("player","playerIdle.png")

let playerWalkIm = game.loadImage("player","playerwalk.png")

and so on .
Whenever you wish to changefrane in your player state, you can use setSpriteImage and then pico the exact image you need.
