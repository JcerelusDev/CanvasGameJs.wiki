## Why setBody ?

That method  can save you 
lots of time ,
because it is a one line method and everything is set

It can have an optional  argument if you don't like the amount of gravity given by the system which by default is (9.8) .

setBody(gv) : stands for gravity
you can try numbers from 1 to 9.8, but depending on the gravity you must adjust your jumpForce.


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
            player.setBody(7)
      }

```
The player will fall smoothly to the ground automatically.

