getObjectLayer is a method that allows us to access a specific object layer . It only works for object layer.

 getObjectLayer(layername)

```javascript
 var blocks = Array.from(game.getObjectLayer("collision"))

for(const block of blocks){
  log(block.x)
}
```