### What is the Fake3D background?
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
gameFrame--
```



###### Good to know :
<< gameFrame is a bult in variable.>>

We are not limited to 1 layer,
we can have many layers.


```javascript
var bg1 = new Image()
bg1.src ="bg1.png"
var bg2 = new Image()
bg2.src ="bg2.png"
var bg3 = new Image()
bg3.src ="bg3.png"

var layer1 = new layerB(bg1,0,0,1200,500,0.8)

var layer2 = new layerB(bg1,0,0,1200,300,0.3)

var layer3 = new layerB(bg1,0,400,1200,100,1)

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
gameFrame--

```
By default it's horizontal (x axis), but depending on the game, you can set the vertical Boolean in the constructor to true for the vertical (y axis).


##### How to pass the vertical boolean

```javascript
var layer1 = new layerB(image,x,y,width,height,speed,vertical)

var layer1 = new layerB(bg1,0,0,1200,500,0.8,true)


```


