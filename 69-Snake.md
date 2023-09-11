#### Snake class. && Food class
They are useful if ever you want to create old snake game with no effort at all.

``` javascript
Snake(x,y,cellSize,color)
Food(cellSize,color )

let snake= new Snake(20,200,10,"green")
let food = new Food(10,"red") // 10 is the size of the food

```

If you want to use image for food
it has boolean (useImage) set to false by default , but you can set it to true as follow :
```javascript
let food = new Food(10)
food.useImage = true
food.image.src="apple.png"
```
