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
const player = new Sprite(4,100,32,32,8,8,"red",0)     

var sword = new Sprite(player.x,player.y+10,40,8,0,0,"transparent",0)    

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
That was an example with ctx.fillRect
