#### How to use stopAnimation method

stopAnimation is easy to use, the when to use it, is up to you.
That will depend on your logic.
Imagine that we use the same game object
```javascript
const game = new Stage();
```
Down below is the code to use :

```javascript
game.stopAnimation();
```

#### To reactivate animation 
Use that method :
```javascript
reqA = requestAnimationFrame(gameLoop)
```

This is the way you can add pause and resume for your game.