## Why setBody ?

That method  can save you 
lots of time ,
because it is a one line method and everything is set

It can have an optional  argument if you don't like the amount of gravity given by the system which by default is (7) .

setBody(gv) : stands for gravity
you can try any number from 0.1 to 9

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
            player.setBody(5)
      }

```
The player will fall to the ground automatically.

