### What is frame ?
Frame is a built-in counter that is incremented by frame per second in the main game loop.

### What can i do with frame ?
At 60 fps it's obvious that animations will be very fast, in this case we can use it to reduce the speed of animations.

### How to use it ?
```javascript

function left(){
  player.vx = - 60

  player.x += player.vx*SPEED

  player.flipX = true

  if(frame % 2 == 0){
      player.col++
      if(player.col > 8 ){
         player.col= 6
       }
   }

}

function right(){
    player.vx = 60

    player.flipX = false

    player.x += player.vx*SPEED    

    if(frame % 2 == 0 ){
       player.col++
       if(player.col > 8){
       player.col= 6
     }

   }

}


```

### Good to know :
   The above was an example .
   You can reduce any animation with that technique by using the frame counter variable
