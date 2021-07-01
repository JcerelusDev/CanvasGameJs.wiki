### What is the kill method ?

The kill method is used to remove
one item from an array of items.

For example if a bullet touch a specific enemy you can remove that enemy & the bullet in the scene by using
The kill method.

### Example :

```javascript
for(var i = 0; i < enemies.length; i++){

for(var j = 0; j < player.bullet.length; j++){

if(isCollide(enemies[i],player.bullet[j])){
kill(enemies);
kill(player.bullet);

}


}
```

That code above is an example you can use it as you wish once you follow the correct rule.

Kill(your array of object);

