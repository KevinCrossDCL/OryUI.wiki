## Available Functions

### OryUICreateTopBar(parameters$)
Creates a top bar and returns a top bar ID. See Available Parameters section below for the options.

### OryUIDeleteTopBar(topBarID)
Deletes a textfield.

### OryUIGetTopBarActionCount(topBarID)
Returns the number of action buttons at the right of the top bar.

### OryUIGetTopBarActionHeightByID(topBarID, actionID)
Returns the height of a specific action button (by index) at the right of the top bar.

### OryUIGetTopBarActionReleasedID(topBarID)
Returns the index/id of the action button at the right of the top bar that was just released.

### OryUIGetTopBarActionWidthByID(topBarID, actionID)
Returns the width of a specific action button (by index) at the right of the top bar.

### OryUIGetTopBarActionXByID(topBarID, actionID)
Returns the x position of a specific action button (by index) at the right of the top bar.

### OryUIGetTopBarActionYByID(topBarID, actionID)
Returns the x position of a specific action button (by index) at the right of the top bar.

### OryUIGetTopBarHeight(topBarID)
Returns the height of the top bar.

### OryUIGetTopBarNavigationReleased(topBarID)
Returns whether or not the navigation button/icon was released.

### OryUIInsertTopBarAction(topBarID, index, parameters$)
Inserts a new action at the right of the top bar. At the moment -1 is the only accepted index, which will put a new action at the end of the list.

### OryUIInsertTopBarListener(topBarID)
Inserts a top bar listener. Required to register top bar activity.

### OryUISetTopBarActionCount(tabsID)
Sets the number of actions at the right of the top bar. Will remove or add actions to the required amount.

### OryUIUpdateTopBar(topBarID, parameters$)
Updates a top bar component. See Available Parameters section below for the options.

### OryUIUpdateTopBar(topBarID, actionID, parameters$)
Updates a specific top bar action. See Available Parameters section below for the options.

## Available Parameters (all optional)

| Parameter | Description |
| :--- |:---|
| color | The colour of the top bar. Requires RGB values, or RGBA. Comma delimited. |
| colorID | The colour of the top bar. Requires a MakeColor() value/id. |
| depth | The depth of the top bar. |
| extended | Will show a larger (height) top bar. Good for showing images in the background. Accepts the values true, false, 0, and 1. |
| icon | The icon to show on the right side of the top bar. See below for available icons. |
| iconID | Apply a custom icon on the right side of the top bar. Requires a LoadImage() value/id. |
| iconColor | The colour of the icons on the top bar (including navigation icon). Requires RGB values, or RGBA. Comma delimited. |
| iconColorID | The colour of the icons on the top bar. Requires a MakeColor() value/id. |
| imageID | Apply an image to the whole top bar background. Requires a LoadImage() value/id. |
| navigationIcon | The icon to show on the left side of the top bar. See below for available icons. |
| navigationIconID | Apply a custom icon on the left side of the top bar. Requires a LoadImage() value/id. |
| position | The x and y position where the top bar should be placed, comma delimited. |
| text | The text shown on the top bar. |
| textAlignment	| The alignment of the text. Accepts left, center, and right. Also accepts the numeric values 0, 1, and 2. |
| textBold | If the text is bold. Accepts the values true, false, 0, and 1. |
| textColor | The colour of the button text. Requires RGB values, or RGBA. Comma delimited. |
| x | The x position where the top bar should be placed. |
| y | The y position where the top bar should be placed. |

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

Example
```
OryUISetScreenScrollLimits(0, 0, 0, 100)

for i = 1 to 200
spr = CreateSprite(0)
    SetSpriteSize(spr, 20, -1)
    SetSpriteOffset(spr, 10, 10)
    SetSpriteColor(spr, random(0, 255), random(0, 255), random(0, 255), random(0, 255))
    SetSpritePositionByOffset(spr, random2(-200, 200), random(0, 200))
next

topBar = OryUICreateTopBar("navigationIcon:menu;text:OryUI;depth:10")
OryUIInsertTopBarAction(topBar, -1, "icon:profile")
OryUIInsertTopBarAction(topBar, -1, "icon:refresh")

do
    OryUIStartTrackingTouch()
	
    OryUIInsertTopBarListener(topBar)
    if (OryUIGetTopBarNavigationReleased(topBar))
    	Message("Navigation Released")
    endif
    if (OryUIGetTopBarActionReleasedID(topBar) = 1)
    	Message("Profile Released")
    endif
    if (OryUIGetTopBarActionReleasedID(topBar) = 2)
        Message("Refresh Released")
    endif

    OryUIEndTrackingTouch()
	
    Sync()
loop
```