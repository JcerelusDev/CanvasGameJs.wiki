### What is isClosest ?
isClosest is method that allows you to make the player perform a certain attack to the closest enemy. When your player should aim at the enemy angle , this where it is useful, that gives you the ability to target the closest one.

#### How to use it ?
To use isClosest you need two object :

1.- obj1

2.- obj2

It will return a distance variable which you can play with , in order to apply a certain gap , then you need to check if obj1.x < obj2.x.

##### Code Example

```javascript
function playerAim(){
    for(var i=0;i<Enemies.length;i++){
      var enemy = Enemies[i]
   
     if(game.isClosest(enemy,player) && enemy.x > player.x)
          if(distance < 300)
          var angle = game.getAngle(player,enemy)
      player.angle =  angle-90*Deg2Rad
 
   }

}





function createBullet(){
    var angle =  player.angle
    var x = player.canon.x+player.canon.w/2
    var y = player.canon.y+player.canon.h/4 
 
  player.addBullet(x,y,2,6,"cyan",0,player.angle)


}


```