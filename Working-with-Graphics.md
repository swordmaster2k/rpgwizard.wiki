# Drawing Text
Placing a piece of text on the screen is very straight forward, you simply to need to specify the (x, y) coordinates if you are using the default canvas. The text will not appear at first and is instead wrote to an off screen buffer. You have to tell the engine that it is ready to be rendered, and also when to clear it.

```javascript
/*
 * Example of how to draw text to the screen on the default canvas.
 */

// Move to (270, 300) and draw the text "PRESS SPACE" to the screen
rpgcode.drawText(270, 300, "PRESS SPACE");
rpgcode.renderNow();

// End the program when the spacebar is pressed
rpgcode.registerKeyDown("SPACE", function () {
   rpgcode.clearCanvas();
   rpgcode.endProgram();
}, false); // False here means the keyhandler should not live after this program has ended
```

![](http://rpgwizard.org/tutorials/programming_guide/05_working_with_graphics/images/1.png)

# Drawing an Image
Placing an image on the screen is also very straight forward, you simply to need to specify the (x, y) coordinates and the width and height of the image you want to draw. The image will not appear at first and is instead wrote to an off screen buffer. You have to tell the engine that it is ready to be rendered, and also when to clear it.

```javascript
/*
 * Example of how to set an image on the default canvas and
 * render it to the screen.
 */

// Game assets used in this program
var assets = {
    "images": [
        "startscreen.png"
    ]
};

// Load up the assets we need
rpgcode.loadAssets(assets, function() {
   // Set the image onto the default canvas starting at (0, 0)
   // and extending up to (640, 480)
   rpgcode.setImage("startscreen.png", 0, 0, 640, 480);

   // Show the contents of the default canvas
   rpgcode.renderNow();

   // End the program when the spacebar is pressed
   rpgcode.registerKeyDown("SPACE", function () {
      rpgcode.clearCanvas();
      rpgcode.endProgram();
   }, false); // False here means the keyhandler should not live after this program has ended
});
```

![](http://rpgwizard.org/tutorials/programming_guide/05_working_with_graphics/images/2.png)

# Animating an Image
Drawing static images is all well and good but sometimes we want them to appear more animated. We can achieve this by redrawing the screen at set intervals.

In the example code below we redraw the image every 10 milliseconds at its current (x, y) location. The user can change the x location at which it will be drawn with the left or right arrows keys. This is because we register UP and DOWN key listeners, that when triggered update the x location of the image.

```javascript
/*
 * Example of how to move an image from left and right 
 * on the screen.
 */

// Game assets used in this program
var assets = {
    "images": [
        "cure_orb.png"
    ]
};

// Load up the assets we need
rpgcode.loadAssets(assets, function() {

    // Declare starting position of the image
    var x = 0;
    var y = 0;

    // Store the state of the right and left key
    var rightDown = false;
    var leftDown = false;

    // Run the movement code every 10ms
    rpgcode.delay(10, function() {
        // Update the position of the image, if one of the keys is down
        if (rightDown) {
            x++; // Move right
        } else if (leftDown) {
            x--; // Move left
        }

        // Render the image at its current location
        rpgcode.clearCanvas();
        rpgcode.setImage("cure_orb.png", x, y, 100, 100);
        rpgcode.renderNow();
    }, true);


    // Listen to down and up events for the "RIGHT_ARROW" key
    rpgcode.registerKeyDown("RIGHT_ARROW", function() {
        rightDown = true;
    });
    rpgcode.registerKeyUp("RIGHT_ARROW", function() {
        rightDown = false;
    });

    // Listen to down and up events for the "LEFT_ARROW" key
    rpgcode.registerKeyDown("LEFT_ARROW", function() {
        leftDown = true;
    });
    rpgcode.registerKeyUp("LEFT_ARROW", function() {
        leftDown = false;
    });

});
```

![](http://rpgwizard.org/tutorials/programming_guide/05_working_with_graphics/images/3.gif)