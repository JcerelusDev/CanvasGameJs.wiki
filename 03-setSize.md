#### setSize
The setSize method is used to set the size of the canvas takes a wudth a height and a full has a boolean set to false by default .

###### How to use it
```javascript
const game = new Stage();
game.add(game.stage);

/* set the width and the height
game.setSize(width,height,full);
*/
game.setSize(320,180); // it will be scaled,but not full
```

##### important for full screen
```javascript
const game = new Stage()
game.add(stage)
game.setSize(320,180,true) // it will be scaled and full screen
```