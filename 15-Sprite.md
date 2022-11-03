## How to use Sprite Object

To use the sprite method you need to
hold it in a variable

### Example :
```javascript
Sprite(x,y,w,h,vx,vy,color,rotation,id)


var player = new Sprite(30,40,32,32,5,5,"red")
```

### code explaination
x = 30 // x position of the player

y = 40 // y position of the player

w = 32 // w stands for width

h = 32 // h stands for height

vx = 5 // vx stands for velocity x. It could be any number it depends on you



vy = 5 // vy stands for velocity y. It could be any number it depends on you


color = "red"

rotation = 0 //rotation is optional only if needed

id = "player" // id is optional



### Important 
rotation has been added in order to perform mele attack , the sword can be create using ctx.fillRect using
drawSprite() method

or you can use image 

If you use an image you have to use the >>  drawSpriteImg() method.

That method is useful if your spritesheet doesn't have sword attack frames.

In an RPG game you can grab different things to fight : 
Axe, sword or a stick, the rotation will be your savior

```javascript
const player = new Sprite(4,100,32,32,8,8,"red")     

var sword = new Sprite(player.x+player.w,player.y+player.h/2,0,2,0,0,"transparent",0)         

var isAttack = false

      // update
    game.update = 
     function(secondPassed){

         //controller
          movement()

         sword.x = 
   player.x+player.w
         sword.y = player.y + 10

          if(isAttack){
            sword.color="blue"
          attack()
          }else{
           
        sword.color="transparent"
            sword.rotation = 0
          }
 
}

    // render
     game.render = function(){
        player.drawSprite()
        sword.drawSprite()
        
 }


 //perform attack
  function attack(){
   sword.rotation -= 10
}


```

### Good to know

If we use that rotation arguments
When flipX is set true there's another collision detection method :  isFlipCollide

##### example :
```javascript
   if(isFlipCollide(sword,enemy) || isCollide(sword,enemy)){
     enemy.w-=0.5
     enemy.h-=0.5
     if(enemy.w < 12 || enemy.h < 12){
       enemy.color="transparent"
     }
   }
``` 

The isFlipCollide is used for the flipping side
and isCollide for non flipping side



### Full example on how rotation is work
```html
<!DOCTYPE html>
<html>
<head>
<title></title>
<style type="text/css">
canvas{
margin: 20px 50px;
}

*{
margin:0;
padding:0;
box-sizing:border-box;
user-select:none;
overflow:hidden;
}
#controllerBox{
margin-left:-10%;

}


button{
width:40px;
height:40px;
position:absolute;
border-radius:20px;
}




#left{
left:25%;
top:480px;
}


#right{
left:65%;
top:480px;
}


#up{
left:45%;
top:60%;

}


#down{
left:43%;
top:80%;

}

#fire{
left:85%;
top: 60%;

}

</style>
</head>
<body>


<script sr="https://cdn.jsdelivr.net/gh/JcerelusDev/canvas00/Js/canvas-game.min.js"></script>
<script type="text/javascript">

const game = new Stage()
   game.add(game.stage)
   game.setSize(290,250)
   



const player = new Sprite(4,100,32,32,8,8,"red",0)     

var sword = new Sprite(player.x+player.w,player.y+player.h/2,0,2,0,0,"transparent",0)     
const enemy = new Sprite(170,100,32,32,8,8,"gold",0)     




  function destroyEnemy(){
   if(isFlipCollide(sword,enemy) || isCollide(sword,enemy)){
     enemy.w-=0.5
     enemy.h-=0.5
     if(enemy.w < 12 || enemy.h < 12){
       enemy.color="transparent" //for the sake of the example
     }
   }

  }
  



    game.update = function(secondPassed){

          movement()

         sword.x = player.x+player.w
sword.y = player.y + player.h/1.5

          if(isAttack){
            sword.color="blue"
          attack()
          }else{
           sword.color="transparent"
           sword.w = 0
          }
            

             
                
     }
     
     
    
     game.render = function(){
        player.drawSprite()
        sword.drawSprite()
        enemy.drawSprite()

      
  
    }






function left(){
player.x-= player.vx
sword.flipX = true
}

function right(){
player.x+= player.vx
sword.flipX = false
}

function up(){
player.y-= player.vy
}

function down(){
player.y+= player.vy
}


function attack(){
sword.rotation +=  10
sword.w = 40 // used to hide the sword
  destroyEnemy()
}

 
 
 
 var controllerBox = document.createElement("div")
 controllerBox.setAttribute("id","controllerBox")
 document.body.appendChild(controllerBox)
 
 var rightB = document.createElement("button")
 rightB.setAttribute("id","right")
 rightB.innerHTML ="&rArr;"
 
 var leftB = document.createElement("button")
 leftB.setAttribute("id","left")
 leftB.innerHTML ="&lArr;"
 
 var downB = document.createElement("button")
 downB.setAttribute("id","down")
 downB.innerHTML ="&dArr;"
 
 var upB = document.createElement("button")
 upB.setAttribute("id","up")
 upB.innerHTML ="&uArr;"
 
 var fireB = document.createElement("button")
 fireB.setAttribute("id","fire")
 fireB.innerHTML ="💥"
 
 
 
 controllerBox.appendChild(leftB)
 controllerBox.appendChild(rightB)
 controllerBox.appendChild(downB)
 controllerBox.appendChild(upB)
 controllerBox.appendChild(fireB)
 
 

 

 
 
 
 let rightPress = false
 let leftPress = false
 let downPress = false
 let upPress = false
 let isAttack = false
 
 rightB.ontouchstart = function(){
 rightPress = true
 
 }
 
 rightB.ontouchend = function(){
 rightPress = false
 
 }
 
 
 
 leftB.ontouchstart = function(){
 leftPress = true
 
 }
 
 leftB.ontouchend = function(){
 leftPress = false
 
 }
 
 
 downB.ontouchstart = function(){
 downPress = true
 
 }
 
 downB.ontouchend = function(){
 downPress = false
  player.speed = 0
 }
 
 
 upB.ontouchstart = function(){
 upPress = true
 
 }
 
 upB.ontouchend = function(){
 upPress = false
 player.speed = 0
 }
 
  fireB.ontouchstart = function(){
  isAttack = true

  }
  
  fireB.ontouchend = function(){
   isAttack = false
  }
   
  
 
 
 
 

 
 
 

 
 

 
 
 function movement(){

 if(leftPress){
 left()
 
 
 
 }
 
 if(rightPress){
 right()
 

 }
 
 if(upPress){
 up()
 
 
 
 }
 
 if(downPress){
 down()
 
 
 }
 
 
 
 }
 
 




</script>
</body>
</html>

```




That was an example with ctx.fillRect
