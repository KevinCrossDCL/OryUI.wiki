## Available Functions

### OryUICreateFloatingActionButton(parameters$)
Creates a floating action button and returns a floating action button ID. See Available Parameters section below for the options.

### OryUIDeleteFloatingActionButton(floatingActionButtonID)
Deletes a floating action button.

### OryUIGetFloatingActionButtonPressed(floatingActionButtonID)
Returns whether or not the floating action button is being pressed.

### OryUIGetFloatingActionButtonReleased(floatingActionButtonID)
Returns whether or not the floating action button was released.

### OryUIHideFloatingActionButton(floatingActionButtonID)
Hides the floating action button off screen.

### OryUIShowFloatingActionButton(floatingActionButtonID)
Shows the floating action button on screen.

### OryUIUpdateFloatingActionButton(floatingActionButtonID, parameters$)
Updates a button. See Available Parameters section below for the options.

## Available Parameters (all optional)

| Parameter | Description |
| :--- |:---|
| attachToSpriteID | The ID of the sprite to attach the floating action button to. |
| color | The colour of the button. Requires RGB values, or RGBA. Comma delimited. |
| depth | The depth of the button. |
| icon | The icon to show on the button. See below for available icons. |
| iconColor | The colour of the icon. Requires RGB values, or RGBA. Comma delimited. |
| mini | If a mini version of the floating action button should be used. Accepts the values true, false, 0, and 1. |
| placement | Where to place on the screen or the sprite attached to. Accepts the values bottomLeft, bottomCenter, and bottomRight. More to come. |
| shadow | If a shadow should be shown below the button. Accepts the values true, false, 0, and 1. |