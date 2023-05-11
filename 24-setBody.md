## Why setBody ?

That method  can save you 
lots of time ,
because it is a one line method and everything is set

It can have an optional  argument if you don't like the amount of gravity given by the system which by default is (35) .

setBody(gv) : stands for gravity
you can try numbers from 15 to 50, but depending on the gravity you must adjust your jumpForce.


### Example :
```javascript
const game = new Stage()
      -------------
      -------------
      -------------

      game.update = function(){
            player.setBody()
      }


Or

      game.update = function(){
            player.setBody(25)
      }

```
The player will fall smoothly to the ground automatically.

