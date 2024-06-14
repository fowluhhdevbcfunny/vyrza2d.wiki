# Graphics

Rendering graphics in FowlJS is easy if you know what you're doing, but if you don't, you're gonna need to learn.

### Shapes

Lets just use a basic example for a simple game state:

```js
import { GameState, colors, setScene } from "./fowljs.js";

class Game extends GameState {
    constructor(bgColor) {
        super(bgColor);
    }

    init() {
        
    }

    update() {
        
    }

    draw() {
        
    }
}

setScene(new Game(colors.blue));
```

To draw a rectangle, you need to import the ```drawRectangle``` function from the FowlJS library, so at the top, add ```drawRectangle``` to the import.

```js
import { GameState, colors, drawRectangle, setScene } from "./fowljs.js";
```

Now to render our rectangle, we need to call the function inside the ```draw()``` method.

The position, size, and color is up to you, but for this example, we'll just be drawing a 32x32 square at (10, 10).

Add this code to the ```draw()``` method to render:
```js
drawRectangle(10, 10, 32, 32, colors.white, this.ctx);
```

You should end up with something like this:

![image](https://github.com/fowluhhdevbcfunny/fowljs/assets/139714827/9c70fbd1-6c3f-447f-8859-2e4227ebd351)

Remember, when you draw anything onto the screen, pass ```this.ctx``` as the context!

Now for the outlined rectangle!

In order to draw an outlined rectangle, we will need to import the ```drawStrokedRectangle``` function.

Your top line should look like this:
```js
import { GameState, colors, drawStrokedRectangle, setScene } from "./fowljs.js";
```

In order to render, we need to do what we did with the rectangle but instead call ```drawStrokedRectangle```.

Your draw method should contain this line:
```js
drawStrokedRectangle(10, 10, 32, 32, colors.white, colors.black, 6, this.ctx);
```

in this function, we are drawing the same exact rectangle as before but only with a 3px outline colored black, the outline width says 6 in the function but the outline size is gonna be 3px because its cut in half in the code.

Once you put in that code and run the page, you should see this:

![image](https://github.com/fowluhhdevbcfunny/fowljs/assets/139714827/fe397988-fa26-4207-8d00-ebf5abaa5022)

Now that you've rendered some rectangles, time to move on to images!

### Images

For this tutorial, we will be using this image:

![image](https://github.com/fowluhhdevbcfunny/fowljs/assets/139714827/4b7ea8de-d145-4681-aa08-06a5a15f1111)

You will need to put the image in the img/ folder in your project directory, and name it ```player.png```.

To render an image, you need to import the function ```drawImage```.

Your top line should look like this:
```js
import { GameState, colors, drawImage, setScene } from "./fowljs.js";
```

Now that you've imported, in the ```drawImage``` method, paste this:

```js
drawImage("./img/player.png", 10, 10, this.ctx);
```

Now when you run the site, you should see this:

![image](https://github.com/fowluhhdevbcfunny/fowljs/assets/139714827/4e39edd7-1c37-48a5-ba88-35c176ea7695)

Now you've got the basics down!