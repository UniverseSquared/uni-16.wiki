# UNI-16 Wiki

UNI-16 is a side-project fantasy computer by @UniverseSquared made in [LÖVE](https://love2d.org/).

## Function Documentation

### rect

Usage: `rect(x, y, width, height, [color = 2], [fill = true])`

Draws a rectangle.

### circle

Usage: `circle(x, y, radius, [color = 2], [fill = true])`

Draws a circle. The xradius and yradius are the same.

### ellipse

Usage: `ellipse(x, y, xradius, yradius, [color = 2], [fill = true])`

Draws an ellipse. The xradius and yradius can be different.

### btn

Usage: `btn(id)`

Returns true if the button specified is pressed down, otherwise false.

### floor

Usage: `floor(x)`

Returns the floor of x.

### sin

Usage: `sin(x)`

Returns the sine of x.

### cos

Usage: `cos(x)`

Returns the cosine of x.

### tan

Usage: `tan(x)`

Returns the tangent of x.

### rand

Usage: `rand([min = 0], [max = 1])`

Generates a random number between min and max. If max is not present, the number will be between 0 and min.

### PI

Usage: `PI`

Stores pi.

### add

Usage: `add(array, elem)`

Appends `elem` to `array`.

### foreach

Usage: `foreach(array, callback)`

For each key `k` and value `v` in the array, calls `callback(v, k, array)`.

### size

Usage: `size()`

Returns the width and height of the screen.