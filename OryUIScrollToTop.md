## Available Functions

### OryUICreateScrollToTop(parameters$)
Creates a scroll to top button and returns a scroll to top button ID. See Available Parameters section below for the options.

### OryUIDeleteScrollToTop(scrollToTopID)
Deletes a scroll to top button.

### OryUIGetScrollToTopReleased(scrollToTopID)
Returns whether or not the scroll to top button was released.

### OryUIGetScrollToTopVisible(scrollToTopID)
Returns whether or not the scroll to top button is visible.

### OryUIHideScrollToTop(scrollToTopID)
Hides the scroll to top button.

### OryUIInsertScrollToTopListener(scrollToTopID)
Required to register activity with the scroll to top button.

### OryUISetScrollToTopStartY(scrollToTopID)
Sets the Y position of the top of the screen/content to scroll to once pressed.

### OryUIShowScrollToTop(scrollToTopID)
Shows the scroll to top button on screen.

### OryUIUpdateScrollToTop(scrollToTopID, parameters$)
Updates a scroll to top button. See Available Parameters section below for the options.

## Available Parameters (all optional)

| Parameter | Description |
| :--- |:---|
| color | The colour of the scroll to top button. Accepts RGB values, and RGBA values (comma delimited) Also accepts MakeColor() value/id, and hex color codes. |
| depth | The depth of the scroll to top button. |
| icon | The icon to show on the scroll to top button. See the list of [Available Icons](https://github.com/KevinCrossDCL/OryUI/wiki/Available-Icons) |
| iconColor | The colour of the icon. Accepts RGB values, and RGBA values (comma delimited) Also accepts MakeColor() value/id, and hex color codes. |
| iconID | Apply a custom icon to the scroll to top button. Requires a LoadImage() value/id. |
| placement | Where to place on the screen. Accepts the values bottomLeft, bottomCenter, and bottomRight. |
| shadow | If a shadow should be shown below the scroll to top button. Accepts the values true, false, 0, and 1. |
| startY | The Y position of the top of the screen/content to scroll to once pressed. |

## Example Code

```
scrollToTop = OryUICreateScrollToTop("")
OryUIUpdateScrollToTop(scrollToTop, "placement:bottomCenter")

do
    OryUIStartTrackingTouch()

    OryUIInsertScrollToTopListener(scrollToTop)

    OryUIEndTrackingTouch()

    Sync()
loop
```