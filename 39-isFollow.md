##### What is isFollow ?
isFollow is a method that allows enemies and boss 
to follow the player if the player is in their range.

#### How to use isFollow
 there are 2 ways possible to use
 that method .
 
 The first one is to allow each enemy to follow
 the player if he is close to them.

And the second is to let a boss following the player if he is close to him.

#### There are two special variables :

###### goLeft and goRight 
You are going to check each of them,then write your logic inside of each of them.



 

#### considering we have an array of enemies
 we need to loop for each enemy
 
 range is not a key word but,
as we are talking about enemies range 
we use range.
You can define multiple range, like range,range2 ...
depending on different type of enemy


 ```javascript
/* in the update method do 
the following or you can use 
another function in order 
to keep your code clean 
and then call that function 
in the update method.

*/

game.update = function(){

 for(var ene of enemies){

 var range = new Sprite(ene.x-45,ene.y,125,ene.h,0,0)
 
 // width : 125 is special don't change it
 
// the value -45 is special don't change it.
 
if(isFollow(player,range,ene)){
if(goLeft){
ene.x-=3
// in case of a spritesheet
ene.row = //to the index that looks to the left 

}

if(goRight){
ene.x+=3
// in case of a spritesheet
ene.row = //to the index that looks to the right. 


}

}
 
 }
 
 }
 
 ```


 ##### considering we want to apply it for a boss
 
 ```javascript

/* in the update method do 
the following or you can use 
another function in order 
to keep your code clean 
and then call that function 
in the update method.

*/
 
game.update = function(){

 var range2 = new Sprite(yourBoss.x,yourBoss.y,125,yourBoss.h,0,0)
 /* yourBoss is not a special keyword
 it means you should use your boss variable name.
 */
 
 // width : 125 is special don't change it
 
  // the value -45 is special don't change it.

 if(isFollow(player,range2,box)){
if(goLeft){
box.x-=3

// in case of a spritesheet
ene.row = //to the index that looks to the left 

}

if(goRight){
box.x+=3

// in case of a spritesheet
ene.row = //to the index that looks to the right 

}

}
 
}

 ```
 
 For the time being isFollow only works on X axis.
Meaning the enemy can only follow you from left to right and from right to left.
