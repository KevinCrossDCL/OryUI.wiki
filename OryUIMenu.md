## Available Functions

### OryUICreateMenu(parameters$)
Creates a menu and returns a menu ID. See Available Parameters section below for the options.

### OryUIDeleteMenu(menuID)
Deletes a menu.

### OryUIGetMenuHeight(menuID)
Returns the height of the menu.

### OryUIGetMenuItemCount(menuID)
Returns the number of items in the menu.

### OryUIGetMenuItemReleasedByIndex(menuID, itemID)
Returns whether or not a specific index in the menu was released.

### OryUIGetMenuItemReleasedByName(menuID, itemName$)
Returns whether or not a specific name in the menu was released.

### OryUIGetMenuItemReleasedIndex(menuID)
Returns the index in the menu that was released.

### OryUIGetMenuItemReleasedName(menuID)
Returns the name in the menu that was released.

### OryUIGetMenuVisible(menuID)
Returns whether or not the menu is visible.

### OryUIGetMenuX(menuID)
Returns the X position of the menu.

### OryUIGetMenuY(menuID)
Returns the Y position of the menu.

### OryUIHideMenu(menuID)
Hides the menu.

### OryUIInsertMenuItem(menuID, index, parameters$)
Inserts an item into the menu at the chosen location. At the moment -1 is the only accepted index, which will put a new item at the end of the list.

### OryUIInsertMenuListener(menuID)
Required to register menu activity.

### OryUISetMenuItemCount(menuID)
Sets the number of items in the menu. Will remove or add items to the required amount.

### OryUIShowMenu(menuID, x#, y#)
Shows the menu at positon x and y. It will reposition itself to remain inside the screen.

### OryUIUpdateMenu(menuID, parameters$)
Updates a menu. See Available Parameters section below for the options.

### OryUIUpdateMenuItem(menuID, itemID, parameters$)
Updates a specific item in a menu. See Available Parameters section below for the options.

## Available Parameters (all optional)

| Parameter | Description |
| :--- |:---|
| color | The colour of the menu. Requires RGB values, or RGBA. Comma delimited. |
| colorID | The colour of the menu. Requires a MakeColor() value/id. |
| depth | The depth of the menu. |
| iconColor | The colour of the left and right icons. Requires RGB values, or RGBA. Comma delimited. |
| iconColorID | The colour of the left and right icons. Requires a MakeColor() value/id. |
| itemSize | The width and height of each item in the menu, comma delimited. Accepts decimals. |
| leftIcon | The icon to show on the left side of the menu item. See below for available icons. |
| leftIconColor | The colour of the left icon. Requires RGB values, or RGBA. Comma delimited. |
| leftIconColorID | The colour of the left icon. Requires a MakeColor() value/id. |
| leftIconID | Apply a custom icon to the left side of the menu item. Requires a LoadImage() value/id. |
| name | Assign the menu item a unique name. Used by OryUIGetMenuItemReleasedByName() and OryUIGetMenuItemReleasedName() |
| rightIcon | The icon to show on the right side of the menu item. See below for available icons. |
| rightIconColor | The colour of the right icon. Requires RGB values, or RGBA. Comma delimited. |
| rightIconColorID | The colour of the right icon. Requires a MakeColor() value/id. |
| rightIconID | Apply a custom icon to the right side of the menu item. Requires a LoadImage() value/id. |
| showLeftIcon | Shows a icon on the left if true. Accepts 0, 1, true, or false. |
| showRightIcon | Shows a icon on the right if true. Accepts 0, 1, true, or false. |
| text | The text shown in the menu item. |
| textAlignment | The alignment of the text. Accepts left, center, and right. Also accepts the numeric values 0, 1, and 2. |
| textBold | If the text is bold. Accepts the values true, false, 0, and 1. |
| textColor | The colour of the text. Requires RGB values, or RGBA. Comma delimited. |
| textColorID | The colour of the text. Requires a MakeColor() value/id. |
| textSize | The size of the text. Accepts decimals. |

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
button = OryUICreateButton("size:30,5;text:Show Menu")

menu = OryUICreateMenu("width:60;showRightIcon:true")
OryUIInsertMenuItem(menu, -1, "name:One;text:Option One")
OryUIInsertMenuItem(menu, -1, "name:Two;text:Option Two")
OryUIInsertMenuItem(menu, -1, "name:Three;text:Option Three")
OryUIInsertMenuItem(menu, -1, "name:Four;text:Option Four")

do
    if (OryUIGetButtonReleased(button))
        OryUIShowMenu(menu, OryUIGetButtonX(button), OryUIGetButtonY(button) + OryUIGetButtonHeight(button))
    endif
    OryUIInsertMenuListener(menu)
    if (OryUIGetMenuItemReleasedByIndex(menu, 1))
        Message("Option One Released")
    endif
    if (OryUIGetMenuItemReleasedByName(menu, "Three"))
        Message("Option Three Released")
    endif
    Sync()
loop
```