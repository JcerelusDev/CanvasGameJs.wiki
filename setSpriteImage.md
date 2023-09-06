### What is setSpriteImage ?

This method allows us to attach image source to a sprite or a spritesheet, instead of use the 

```javascript
player.image.src="player.png"

```


#### How to use it ?

You can provide a single game object or an array of game objects.

``` javascript
for(let enemy of enemies){
game.setSpriteImage(enemy, "src/monster2.png")
}

```

Or
``` javascript

game.setSpriteImage(enemies, "src/monster2.png")

```
