### How to use the setBg Method
setBg is used to set the background color or background-image of the canvas.

### Example :
```javascript
const game = new Stage();

game.add(game.stage);

game.stage.setBg("#333");
```
### Important 
you can use any color method that you know :
The color name, Hexadecimal, rbg and hsl.

You can also use image as background (.jpg/.png)
like that : 
```javascript
game.stage.setBg("url(yourimage.jpg)")
```
