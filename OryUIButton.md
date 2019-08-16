## Available Functions

### OryUICreateButton(parameters$)
Creates a button and returns a button ID. See Available Parameters section below for the options.

### OryUIDeleteButton(buttonID)
Deletes a button.

### OryUIDisableButton(buttonID)
Disables a button.

### OryUIEnableButton(buttonID)
Enables a button.

### OryUIGetButtonHeld(buttonID)
Returns whether or not the button is being held.

### OryUIGetButtonHeight(buttonID)
Returns the height of the button.

### OryUIGetButtonPressed(buttonID)
Returns whether or not the button is being pressed.

### OryUIGetButtonReleased(buttonID)
Returns whether or not the button was released.

### OryUIGetButtonWidth(buttonID)
Returns the width of the button.

### OryUIGetButtonX(buttonID)
Returns the x position of the button.

### OryUIGetButtonY(buttonID)
Returns the y position of the button.

### OryUIUpdateButton(buttonID, parameters$)
Updates a button. See Available Parameters section below for the options.

## Available Parameters (all optional)

| Parameter | Description |
| :--- |:---|
| color | The colour of the button. Requires RGB values, or RGBA. Comma delimited. |
| colorID | The colour of the button. Requires a MakeColor() value/id. |
| depth | The depth of the button. |
| fixToScreen | Fixes the button to screen. |
| height | The height of the button. Accepts decimals. |
| imageID | Apply an image to the whole button background. Requires a LoadImage() value/id. |
| offset | The x and y position where the offset should be placed, comma delimited. Also accepts a single value 'center'. Accepts decimals. |
| position | The x and y position where the button should be placed, comma delimited. |
| size | The width and height of the button, comma delimited. Also accepts -1 in either one to create a square button. Accepts decimals. |
| text | The text shown on the button. |
| textAlignment | The alignment of the text. Accepts left, center, and right. Also accepts the numeric values 0, 1, and 2. |
| textBold | If the text is bold. Accepts the values true, false, 0, and 1. |
| textColor | The colour of the button text. Requires RGB values, or RGBA. Comma delimited. |
| textSize | The size of the button text. Accepts decimals. |
| width | The width of the button. Accepts decimals. |
| x | The x position where the button should be placed. |
| y | The y position where the button should be placed. |

## Example Code

To create a default button with no styling
```
btnNext = OryUICreateButton("")
```

To update an existing button
```
OryUIUpdateButton(btnNext, "size:30,8;text:Next;textColor:255,255,255,255;textSize:5;color:41,128,185;offset:center;position:50,50")
```

You can also create a button with the required settings with the OryUICreateButton function
```
btnNext = OryUICreateButton("size:30,8;text:Next;textColor:255,255,255,255;textSize:5;color:41,128,185;offset:center;position:50,50")
```

To check if button released
```
if (OryUIGetButtonReleased(btnNext))
    Message("Button Released")
endif
```

Example
```
btnNext = OryUICreateButton("size:30,8;text:Next;textColor:255,255,255,255;textSize:5;color:41,128,185;offset:center;position:50,50")

do
    if (OryUIGetButtonReleased(btnNext))
        Message("Button Released")
    endif
    Sync()
loop
```