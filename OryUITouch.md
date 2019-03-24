## Available Functions

### OryUIGetSpritePressed()
Returns the last sprite pressed.

### OryUIGetSpriteReleased()
Returns the last sprite released.

### OryUIGetSwipingHorizontally()
Returns whether or not the user is swiping horizontally.

### OryUIGetSwipingVertically()
Returns whether or not the user is swiping vertically.

### OryUISetScreenScrollLimits(minX, maxX, minY, maxY)
Will restrict screen scrolling between the min and max x and y parameters.

### OryUISetScreenZoomLimits(minZoom, maxZoom)
Will restrict screen zooming between the min and max zoom parameters.

## Example Code

Example
```
do
    OryUIStartTrackingTouch()

	print("Swiping Horizontally:" + str(OryUIGetSwipingHorizontally()))
	print("Swiping Vertically:" + str(OryUIGetSwipingVertically()))

    OryUIEndTrackingTouch()
	
    Sync()
loop
```