## How to use canvasGameJs
you don't need the canvas (Element) in your html file.


&lt;!DOCTYPE html&gt;

&lt;html &gt;

  &lt;head &gt;

   &lt;title &gt; &lt;/title &gt;

 &lt;/head &gt;

 &lt;body &gt;

   &lt;script src="https://cdnjsdelivr.net/gh/JcerelusDev/canvas00/Js/canvas-game.min.js" &gt; &lt;/script &gt;

&lt;/body &gt;

&lt;/html &gt;



### How to use Stage()
### you need to declare a variable to hold the game object.

## Example :
```javaScript
 const game = new Stage();
```

This allows you to initialize the main game
object.

### Important :
After you initialize the game object. You have to set those two important functions  :
```javascript
game.update = function(){
//learn that method later on
}


game.drawGame = function(){
//learn that method later on
}

// game.drawGame == game.render 

game.render = function(){
//learn that method later on
}


```

And also use the setAnimation method 

https://github.com/JcerelusDev/canvas00/wiki/42-setAnimation

Put them in the bottom of your js file not close to the game object.
If you dont declare them ,they will be undefined and break your game.

 Like that
```javascript
const game = new Stage()
/* other lines of code 
--------------------
---------------------
----------------------

Then 
*/
game.update = function(){
//learn those method later on
}

game.drawGame = function(){
//learn those method later on
}

game.render = function(){
//learn those method later on
}

```

You can use either render or drawGame they are the same .
