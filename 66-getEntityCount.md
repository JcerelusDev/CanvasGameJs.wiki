### getEntityCount

It is used to manage entities,
whether they are npcs or enemies or anythings that are spawnable.

#### `getEntityCount`

The `getEntityCount` function lets you retrieve the number of entities in a given layer of your game world.  
It waits until the game loader is ready, then calls your callback with the entity count.

---

## Usage

``` javascript
getEntityCount(layerName, checkEntityLength, callback);
```


Parameters

layerName (string)
The name of the object layer you want to check.

checkEntityLength (boolean)

false: Returns the current number of entities in the layer.

true: Tracks the highest entity count seen so far and returns that maximum.


callback (function)
Function that will receive the entity count once available.


#### Important 
It works hand to hand with ###### SpawnEntities

#### How to use ?


```javascript
let maxEnemy =null

getEntityCount("EnemyLayer", true, function(count) {
     maxEnemy = count;

});

```