#### avoidSameOverlapping method
It is used to avoid enemies to overlap each other while following or attacking.

In The game.update

```javascript
let game = new Stage()

game.update = function(){
//other code
for(let enemy of enemies){
game.avoidSameOverlapping(enemy)
}

//other code

}
```