If you understand FowlJS you should know there's more than just drawing squares and images, you can render TileMaps and text too, which is what we will be learning.

### Text

To draw text, you need to import ```drawText``` and ```Font```.

Once you've imported you can add this code to your draw method in you game scene:

```js
drawText("Hello, world!", 10, 10, colors.white, new Font(24, "monospace"), this.ctx);
```

Once you run you should see this:

![image](https://github.com/fowluhhdevbcfunny/fowljs/assets/139714827/40b82d10-c59a-41f5-8cd3-a56517ad7ac6)

Now for outlined text!

For outlined text you import ```drawStrokedText``` and ```Font```.

Now to render the text you call in ```draw()``` this code:
```js
drawStrokedText("Hello, world!", 10, 10, colors.white, colors.black, 6, new Font(24, "monospace"), this.ctx);
```

Once you rerun you should see this:

![image](https://github.com/fowluhhdevbcfunny/fowljs/assets/139714827/ffb82a2c-6da2-4450-be4e-9824935dd728)

If you see the outline messed up, don't worry, as it may just be the font.

### Custom Fonts
To use a custom font from Google Fonts, its simple.

Go to Google Fonts and look for a font, in this tutorial we will be using Tiny5, you can find it here: https://fonts.google.com/specimen/Tiny5

When you find your font click on "Get font."

![image](https://github.com/fowluhhdevbcfunny/fowljs/assets/139714827/57b5147c-a350-4965-b5b2-ce730b43e721)

Then click on "Get embed code."

![image](https://github.com/fowluhhdevbcfunny/fowljs/assets/139714827/deab1baa-df9b-461b-8886-d34b3d854402)

After that, click ```@import``` under web and copy the line that starts with ```@import```.

In your stylesheet, or under ```<style>``` in your HTML file, add the code for your font at the top like so:

```css
@import url('https://fonts.googleapis.com/css2?family=Tiny5&display=swap');
```

To test the font out, change ```monospace``` in this line of code:
```js
drawStrokedText("Hello, world!", 10, 10, colors.white, colors.black, 6, new Font(24, "monospace"), this.ctx);
```
to be the name of the font of your choice, and remember to put it exactly as it says on the font page on Google Fonts!

In my case, it would be Tiny5, so if that's the same for you, you would change the code to be like this:
```js
drawStrokedText("Hello, world!", 10, 10, colors.white, colors.black, 6, new Font(24, "Tiny5"), this.ctx);
```

Now if you rerun the page, you should see something like this:

![image](https://github.com/fowluhhdevbcfunny/fowljs/assets/139714827/835a0c63-a9e5-4734-a9f0-e7cd50096141)

But if you didn't choose Tiny5, you should just see your font.

Now for TileMaps!

### TileMaps

To render a TileMap, you need one or more tiles for your TileMap to render. In this case, we'll be using these tiles:


![image](https://github.com/fowluhhdevbcfunny/fowljs/assets/139714827/a40feb4e-ba9a-4c93-b319-565f3590c7a5)
![image](https://github.com/fowluhhdevbcfunny/fowljs/assets/139714827/bf6fa5d9-8f19-4687-a7eb-f2fb525a1dbf)
![image](https://github.com/fowluhhdevbcfunny/fowljs/assets/139714827/4b42b055-343c-40b4-b649-fbe605354cec)

You also need to import ```TileMap```.

To draw our TileMap, you first should have the tile images in a folder, in this case, the tiles are in ```img/```.
Now to actually render our map, add this code to the ```draw()``` method in your game scene:
```js
var data = [
    [0,1,2,1],
    [1,2,1,0],
    [2,1,0,1],
    [1,0,1,2]
]
var tilemap = new TileMap(data, 32, 16, 16);
tilemap.addTile("./img/tile1.png");
tilemap.addTile("./img/tile2.png");
tilemap.addTile("./img/tile3.png");
tilemap.drawMap(this.ctx);
```

Now if you run the project, you should see this:

![image](https://github.com/fowluhhdevbcfunny/fowljs/assets/139714827/85ef7813-2749-4ece-90b4-feca88b310bd)

Now you know how to render text and TileMaps!