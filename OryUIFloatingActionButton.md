## Available Functions

### OryUICreateFloatingActionButton(parameters$)
Creates a floating action button and returns a floating action button ID. See Available Parameters section below for the options.

### OryUIDeleteFloatingActionButton(floatingActionButtonID)
Deletes a floating action button.

### OryUIGetFloatingActionButtonPressed(floatingActionButtonID)
Returns whether or not the floating action button is being pressed.

### OryUIGetFloatingActionButtonReleased(floatingActionButtonID)
Returns whether or not the floating action button was released.

### OryUIGetFloatingActionButtonVisible(floatingActionButtonID)
Returns whether or not the floating action button is visible.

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
| iconID | Apply a custom icon to the button. Requires a LoadImage() value/id. |
| mini | If a mini version of the floating action button should be used. Accepts the values true, false, 0, and 1. |
| placement | Where to place on the screen or the sprite attached to. Accepts the values bottomLeft, bottomCenter, and bottomRight. More to come. |
| shadow | If a shadow should be shown below the button. Accepts the values true, false, 0, and 1. |

## Available Icons
| Icon | Image |
| :--- |:---|
| Add | ![](https://github.com/KevinCrossDCL/OryUI/blob/master/GitHub%20Wiki%20Images/Icon-Add.png) |
| Back | ![](https://github.com/KevinCrossDCL/OryUI/blob/master/GitHub%20Wiki%20Images/Icon-Back.png) |
| Camera | ![](https://github.com/KevinCrossDCL/OryUI/blob/master/GitHub%20Wiki%20Images/Icon-Camera.png) |
| Delete | ![](https://github.com/KevinCrossDCL/OryUI/blob/master/GitHub%20Wiki%20Images/Icon-Delete.png) |
| Menu | ![](https://github.com/KevinCrossDCL/OryUI/blob/master/GitHub%20Wiki%20Images/Icon-Menu.png) |
| Profile | ![](https://github.com/KevinCrossDCL/OryUI/blob/master/GitHub%20Wiki%20Images/Icon-Profile.png) |
| Refresh | ![](https://github.com/KevinCrossDCL/OryUI/blob/master/GitHub%20Wiki%20Images/Icon-Refresh.png) |
| Save | ![](https://github.com/KevinCrossDCL/OryUI/blob/master/GitHub%20Wiki%20Images/Icon-Save.png) |

## Example Code

To create a floating action button
```
fabAdd = OryUICreateFloatingActionButton("icon:Add;color:26,188,156,255;iconColor:255,255,255,255;shadow:true;placement:bottomCenter;")
```

To make sure it floats in the required position when not hidden you need to show it at least once with
```
OryUIShowFloatingActionButton(fabAdd)
```

To hide it
```
OryUIHideFloatingActionButton(fabAdd)
```

To check if floating action button was released
```
if (OryUIGetFloatingActionButtonReleased(fabAdd))
    print("Floating Action Button Released")
endif
```

Example
```
fabAdd = OryUICreateFloatingActionButton("icon:Add;color:26,188,156,255;iconColor:255,255,255,255;shadow:true;placement:bottomRight")

do
	OryUIShowFloatingActionButton(fabAdd)
	if (OryUIGetFloatingActionButtonReleased(fabAdd))
		Message("Floating Action Button Released")
	endif
    Sync()
loop
```