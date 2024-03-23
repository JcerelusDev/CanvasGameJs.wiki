### preload
What is preload method ?
That method is created to replace the loadImage method,
it is used to preload image and audio assets in advance in other to avoid asset delay,
all of those assets will be loaded on page load.

#### How to use it ?
Consider we use the same game object

```javascript
game.preload(assetId,assetPath)
//assetId as a string
//assetPath ."/path-to/image.png"
//assetPath ."/path-to/sound.mp3"
```


```javascript
let plImage =  game.preload("plImage","allsprite.png")
let enemyImage = game.preload("enemyImage","allsprite.png")
let tickSound = game.preload("tick","klink.m4a")

```