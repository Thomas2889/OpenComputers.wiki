## Quick Setup:
Using the library is quick and easy.
```lua
local Gl = require("OpenTGL")

-- Set up the library before using it
Gl.Setup()

-- Will draw a 6x3 red rectangle in the top left of the screen
Gl.DrawRectangle(1, 1, 6, 3, " " 0xff0000, 0x000000)

-- Will draw the white text "Hello World!" underneath the red rectangle
Gl.DrawTextLeft(1, 4, "Hello World!", 0x000000, 0xffffff)

-- Call to render the changes to the screen
Gl.Render()

-- Sleep for 10 seconds to allow the user to admire the amazing graphics
require("os").sleep(10)

-- Shutdown the library to clear up a lot of memory
Gl.Shutdown()
```

## All Functions:
### Core Functions:
* `UpdateResolution()` This is used to update the resolution in the API. This should only be called if the resolution changes. It is automatically ran during setup (see quick setup).
* `Clear(clearColor)` This is used to clear the screen to a given color (It fills the screen with empty spaces and sets both foreground and background to clearColor).
* `Setup()` This should be called when your program is starting up and before you attempt to do anything else with the library. It will automatically clear the screen to black.
* `Shutdown()` This should be called once you are finished using OpenTGL. It will clear up the double buffers and save a lot of memory. If this is not called when a program exits there will be significant memory usage until another program or the user in the lua terminal does.
* `Render()` This is called whenever you want to render changes to the screen.

### Char Functions:
Note that `...` in the args for this section will refer to `char, bg, fg, alpha = 1`, note that `alpha` is optional. `bg` and `fg` are background and foreground colours respectively.
* `GetChar(x, y)` This returns the background, foreground and char data for the given position, in that order.
* `SetChar(x, y, ...)` This will set a single charater in a specific space.
* `DrawLine(x1, y1, x2, y2, ...)` This will render a line between point 1 and 2
* `DrawRectangle(x1, y1, x2, y2, ...)` This will render a rectangle between point 1 and 2
* `DrawBox(x1, y1, x2, y2, ...)` This will render a box (outline of a rectangle) between point 1 and 2
* `DrawEllipse(xc, yc, xr, yr, ...)` This will render an ellipse at the center (xc, yc) with the radii (xr, yr)

### SemiChar Functions:
Note that `...` in the args for this section will refer to `color, alpha = 1`, note that `alpha` is optional.
* `GetSemiChar(x, y)` This returns the color for the specific position.
* `SetSemiChar(x, y, ...)` This will set a colored SemiChar in a specific space.
* `DrawSemiLine(x1, y1, x2, y2, ...)` This will render a line between point 1 and 2
* `DrawSemiRectangle(x1, y1, x2, y2, ...)` This will render a rectangle between point 1 and 2
* `DrawSemiBox(x1, y1, x2, y2, ...)` This will render a box (outline of a rectangle) between point 1 and 2
* `DrawSemiEllipse(xc, yc, xr, yr, ...)` This will render an ellipse at the center (xc, yc) with the radii (xr, yr)

The Y coordinate for the SemiChars are measured in SemiChars (the limit is screen height * 2)

### Text Functions:
Note that `...` in the args for this section will refer to `text, bg, fg, alpha = 1`, note that `alpha` is optional. `bg` and `fg` are background and foreground colours respectively.
* `DrawTextLeft(x, y, ...)` This will draw left-anchored text at the specific position.
* `DrawTextRight(x, y, ...)` This will draw right-anchored text at the specific position.
* `DrawTextCentred(x, y, ...)` This will draw centre-anchored text at the specific position.

Text with newline characters `\n` will draw to a new line however note that with centred text, the first line is at the specified position (adding more lines wont shift the block upwards to remain centred)