The setDetector method is used for Enemy , Npcsand boss  patrolling phase in a platformer game ,so they may detect where there's no platform to walk on.

```javascript
  game.setDetector(character,show)

/*  show is a boolean set to false by default,
but you can set it to true for debugging

*/
```

In your patrolling function do as follow :
```javascript
          if(!isCollide(enemy.detector,block)){
          enemy.vx *= - 1
          if(enemy.flipX){
          enemy.flipX = false
          }else{
          enemy.flipX = true
          }
          }
```


patrolling function

```javascript
function patrolling(){
  if (!loader) return
    for (let enemy of enemies) {
         game.setDetector(enemy,true)
         enemy.detector.y = enemy.detector.y
  
                enemy.x += enemy.vx
                
          var blocks = game.getObjectLayer("collision")
          for(let block of blocks){
          if(!isCollide(enemy.detector,block)){
          enemy.vx *= - 1
          if(enemy.flipX){
          enemy.flipX = false
          }else{
          enemy.flipX = true
          }
          }
          

          
          }
                
            game.setSpriteImage(enemies, "src/enemy/run.png")
            if (frame % 4 == 0) {
                enemy.col++
                if (enemy.col > 4) {
                    enemy.col = 0
                }
            
            
            }
            
          }
}

```
you should call that function if enemy.patrolling = true
which must be the initial state of your enemy .

For that i assume you have a state managenent fir each entity of your game.