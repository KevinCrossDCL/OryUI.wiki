## Available Functions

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