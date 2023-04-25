### What is overLay ?
As it's name can describe it , it acts as an overlay for the stage.
That means it has the same width and height as the stage, it's goal is to create level transition or door transition to when the character enters in a room .

### How to use ?

```javascript
const game = new Stage();

function MapSwitcher(url){
     game.overLay() 
    
 
      if(mapPath.includes("level1.json")){
         map = new tiledMap(mapPath,"img",16)  
           map.load()
           player.y = 90
           player.x = 30
    }

     
       else if(mapPath.includes("leftRoom.json")){
          map = new tiledMap(mapPath,"img",16)
            map.load()
            player.x = 380;
            player.y = 200

        }
       
       else if(mapPath.includes("rightRoom.json")){
          map = new tiledMap(mapPath,"img",16)
            map.load()
            player.x = 161;
            player.y = 29
       
       }
       
       else if(mapPath.includes("bottomRoom.json")){
          map = new tiledMap(mapPath,"img",16)
            map.load()
            player.x = 49;
            player.y = 119
       
       
       }
       
      };

```