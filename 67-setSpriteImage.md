### What is setSpriteImage ?

This method allows us to attach image source to a sprite or a spritesheet, instead of using : 

```javascript
player.image.src="player.png"

```


#### How to use it ?

You can provide a single game object or an array of game objects.

``` javascript
let enemyImage = new SpriteSheet(0,0,48,48,150,140,32,32,0,0,"enemy")
for(let enemy of enemies){
game.setSpriteImage(enemyImage, enemy)
}

```

Or
``` javascript
let enemyImage = new SpriteSheet(0,0,48,48,150,140,32,32,0,0,"enemy")
game.setSpriteImage(enemyImage,enemies)

```
