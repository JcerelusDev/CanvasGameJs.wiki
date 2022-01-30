### What is the Fake3D or para llax background?
Fake3D background is a method that allows us to add
a fake 3d depth in our 2d game, by adding different background
layers and each with different speed
depending on our needs.


##### How to use it ?
It is simple to use :

1) create layer like below :

```javascript
var layer1 = new layerB(image,x,y,width,height,speed)

var bg1 = new Image
bg1.src="yourImage.png"

var layer1 = new layerB(bg1,0,0,1200,300,0.8)

```

2) Now it's time to update and draw the layer

In the drawGame function do the following :

```javascript
layer1.update()
layer1.draw()

```



###### Good to know :

We are not limited to 1 layer,
we can have many layers.

You should have images with the same width else it won't work.

```javascript
var bg1 = new Image()
bg1.src ="bg1.png"
var bg2 = new Image()
bg2.src ="bg2.png"
var bg3 = new Image()
bg3.src ="bg3.png"

var layer1 = new layerB(bg1,0,0,1200,500,0.8)

var layer2 = new layerB(bg1,0,0,1200,300,0.3)

var layer3 = new layerB(bg1,0,0,1200,100,1)

```

To draw multiple layers we need
to save them in an array like below

In the drawGame function do the following :

```javascript
var BgLayers = [layer1,layer2,layer3]



for(BgLayer of BgLayers){
BgLayer.update()
BgLayer.draw()
}


```

#### Good to know 
<< gameFrame is a bult in variable.>>

for the parallax to work you need to use tha gameFrame variable in
your left controller and right controller movement.

````javascript
function moveLeft(){
player.x -=player.vx
gameFrame--
}

function moveLeft(){
player.x +=player.vx
gameFrame--
}


```


