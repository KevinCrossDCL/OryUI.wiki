## Available Functions

### OryUIGetDraggingHorizontally()
Returns whether or not the screen is being dragged horizontally.

### OryUIGetDraggingVertically()
Returns whether or not the screen is being dragged vertically.

## Example Code

Example
```
do
    OryUIStartTrackingTouch()
	
    if (OryUIGetDraggingVertically())
        print("Dragging vertically")
    endif

    OryUIEndTrackingTouch()
	
    Sync()
loop
```