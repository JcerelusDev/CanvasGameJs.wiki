#### setSize
The setSize method is used to set the size of the canvas.

###### How to use it
```javascript
const game = new Stage();
game.add(game.stage);

/* set the width and the height
game.setSize(width,height);
*/
game.setSize(320,180); // it will be scaled
```

##### important for full screen
```javascript
const game = new Stage()
 game.fullScreen = true
```