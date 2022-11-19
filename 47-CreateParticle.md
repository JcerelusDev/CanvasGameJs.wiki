### What is CreateParticle

createParticle is used to simulate explosion or destruction of an enemy or an object from the stage.

It requires only one parameter which is the target.

##### What is the target ?
The target is the entity to which you want to attach the particles effect.

```javascript
    new createParticle(target)
```

##### Example :
```javascript
    new createParticle(enemy)
```

#### Fire Particles :

createParticle has 2 parameter
target >> the object to which you attach the particles

name >> there are five possible names :
1.- fire for fire effects

2.- smoke for smoke effects

3.- waterfall for water effects

4 .- rainbow for multicolor effects

5.-  self is used for the object's image ,it will simulate image destruction.

```javascript
new createParticle(target,name)
```

#### Example :
```javascript
const enemy = new Sprite(0,0,32,32,10,10,"blue")

new createParticle(enemy,"fire")
new createParticle(enemy,"waterfall")
new createParticle(block,"smoke")
```

###Important don't abuse particle effects,because they may slow your game down. Use those method wisely.
