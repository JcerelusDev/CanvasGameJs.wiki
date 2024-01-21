### What is loadImage ?

The method loadImage :
is an instance of the game object, it is used to preload image assets in advanced.

#### How to use it ?
To be able tp use it , you need to use an id for each sprite.
The unique id will identify which object it is related to.

#### Example for Sprite object
As you already knew the Sprite object expect one single frame of image ( non- spriteSheet).

```javascript
new Sprite =(x, y, w, h, vx, vy, color, rotation, id) 

  let background = new Sprite(0,0,500,500,0,0,"null",0,"background")

// loadImage

var backgroundIm = game.loadImage("background","background.png")

```

#### Example for SpriteSheet object
As you already knew the SpriteSheet object expect a big image with multiple frames of images .

```javascript
new SpriteSheet =(col, row, sw, sh, x, y, w, h, vx, vy, id) {

  var player = new SpriteSheet(6,6,51,71,30,0,24,24,3,0,"player")

// loadImage

var playerIm = game.loadImage("player","allsprite.png")

```

You are gonna need to refer to those images when using setSpriteImage