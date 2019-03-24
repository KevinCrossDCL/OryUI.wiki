## Available Functions

### OryUIGetSpritePressed()
Returns the last sprite pressed.

### OryUIGetSpriteReleased()
Returns the last sprite released.

### OryUIGetSwipingHorizontally()
Returns whether or not the user is swiping horizontally.

### OryUIGetSwipingVertically()
Returns whether or not the user is swiping vertically.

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