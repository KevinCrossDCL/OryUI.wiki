## Available Functions

### OryUICreateButton(oryUIComponentParameters$ as string)
Creates a button and returns a button ID. See Available Parameters section below for the options.

### OryUIDeleteButton(oryUIButtonID as integer)
Deletes a button.

### OryUIDeleteButton(oryUIButtonID as integer)
Returns the height of the button.

### OryUIGetButtonPressed(oryUIButtonID as integer)
Returns whether or not the button is being pressed.

### OryUIGetButtonReleased(oryUIButtonID as integer)
Returns whether or not the button was released.

### OryUIGetButtonWidth(oryUIButtonID as integer)
Returns the width of the button.

### OryUICreateButton(oryUIButtonID as integer, oryUIComponentParameters$ as string)
Updates a button. See Available Parameters section below for the options.

## Available parameters (all optional)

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