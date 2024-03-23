### useImage
What is useImage method ?
That method is used to retrieve the preloaded image,
then attach it to a sprite object


#### How to use it ?
Consider we use the same game object

```javascript
game.useImage(assetId,sprite)
// sprite can be a single sprite or an array of sprite
```

```javascript

let player = new SpriteSheet(6,6,51,71,30,0,24,24,3,0,"player")

var enemies =[]

new SpawnEntities("enemySpawn","enemy",4,6,51,71,"sheet",enemies,24,10)


game.useImage(plImage,player)
game.useImage(enemyImage,enemies)
```
