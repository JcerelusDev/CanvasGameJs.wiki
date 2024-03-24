### TinyBar
what is TinyBar ?
It is used to create healthbar to be on top of every single enemies and move with them.
It has an update method and draw method 
The update method an argument which is the obj health, you'll learn more about it below

#### How to use it ?
 ```javascript   
  new TinyBar(h,color,obj,borderColor)  
h = height
```

```javascript
let timer = setInterval(function(){
   for(let enemy of enemies){
    enemy.healthbar = new TinyBar(3,"blue",enemy,"gold")  
   clearInterval(timer)
   }

},16)


game.update = function(){
 for(let enemy of enemies){
     enemy.healthbar.update(enemy.health)
     }
}


game.render = function(){
 for(let enemy of enemies){
    enemy.healthbar.draw(enemy.health)
  }
}
```