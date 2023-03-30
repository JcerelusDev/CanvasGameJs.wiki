### What is getAngle

getAngle is a method built to get the correct
angle between two objects (player,enemy) or (player.bullet, enemy)
 and so on .
 
 with that pre-built method you anly have to pass two arguments inside the method
 and all the job will be dine for you
 .
 
 As i said above that method must have 2 arguments
 
 1.- object 1
 
 2.- object 2
 
 #### Example :
 
 ```javascript
   
   for(enemy of enemies){
   angle = game.getAngle(player,enemy)
   log(angle)
   
   }
 
 ```