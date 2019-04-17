## Available Functions

### OryUICreateNavigationDrawer(parameters$)
Creates a navigation drawer and returns a navigation drawer ID. See Available Parameters section below for the options.

### OryUIDeleteNavigationDrawer(navigationDrawerID)
Deletes a navigation drawer.

### OryUIGetNavigationDrawerHeight(navigationDrawerID)
Returns the height of the navigation drawer.

### OryUIGetNavigationDrawerItemCount(navigationDrawerID)
Returns the number of items in the navigation drawer.

### OryUIGetNavigationDrawerItemReleasedByIndex(navigationDrawerID, itemID)
Returns whether or not a specific item in the navigation drawer was released.

### OryUIGetNavigationDrawerItemReleasedByName(navigationDrawerID, itemName$)
Returns whether or not a specific item in the navigation drawer was released.

### OryUIGetNavigationDrawerItemReleasedIndex(navigationDrawerID)
Returns the item number (itemID) that was released.

### OryUIGetNavigationDrawerItemReleasedName(navigationDrawerID)
Returns the item name (itemID) that was released.

### OryUIGetNavigationDrawerVisible(navigationDrawerID)
Returns whether or not the navigation drawer is visible.

### OryUIGetNavigationDrawerX(navigationDrawerID)
Returns the X position of the navigation drawer.

### OryUIGetNavigationDrawerY(navigationDrawerID)
Returns the Y position of the navigation drawer.

### OryUIHideNavigationDrawer(navigationDrawerID)
Hides the navigation drawer.

### OryUIInsertNavigationDrawerItem(navigationDrawerID, index, parameters$)
Inserts an item into the navigation drawer at the chosen location. At the moment -1 is the only accepted index, which will put a new item at the end of the list.

### OryUIInsertNavigationDrawerListener(navigationDrawerID)
Required to register navigation drawer activity.

### OryUISetNavigationDrawerItemCount(navigationDrawerID)
Sets the number of items in the navigation drawer. Will remove or add items to the required amount.

### OryUISetNavigationDrawerItemSelectedByIndex(navigationDrawerID, itemID)
Sets which item is selected in the navigation drawer i.e. setting one as selected by default.

### OryUISetNavigationDrawerItemSelectedByName(navigationDrawerID, itemName$)
Sets which item is selected in the navigation drawer i.e. setting one as selected by default.

### OryUIShowNavigationDrawer(navigationDrawerID)
Shows the navigation drawer.

### OryUIUpdateNavigationDrawer(navigationDrawerID, parameters$)
Updates a navigation drawer. See Available Parameters section below for the options.

### OryUIUpdateNavigationDrawerItem(navigationDrawerID, itemID, parameters$)
Updates a specific item in a navigation drawer. See Available Parameters section below for the options.

## Available Parameters (all optional)

### Main
| Parameter | Description |
| :--- |:---|
| color	| The colour of the navigation drawer. Requires RGB values, or RGBA. Comma delimited. |
| colorID | The colour of the navigation drawer. Requires a MakeColor() value/id. |
| depth | The depth of the navigation drawer. |
| drawerLocation | The location of the navigation drawer. Accepts the values left and right. |
| position | The x and y position where the navigation drawer should be placed, comma delimited. |
| showIcon | Whether or not icons should be shown on the left side of each item. Accepts the values true, false, 1, and 0. |
| showRightText | Whether or not text should be shown on the right side of each item. Accepts the values true, false, 1, and 0. |
| showShadow | Whether or not a shadow should be shown at the edge of the navigation drawer. Accepts the values true, false, 1, and 0. |
| x | The x position where the navigation drawer should be placed. |
| y | The y position where the navigation drawer should be placed. |

### Items
| Parameter | Description |
| :--- |:---|
| color	| The colour of the item in the navigation drawer. Requires RGB values, or RGBA. Comma delimited. |
| colorID | The colour of the item in the navigation drawer. Requires a MakeColor() value/id. |
| height | The height of the item in the navigation drawer. Accepts decimals. |
| icon | The icon to show on the item. See the list of [Available Icons](https://github.com/KevinCrossDCL/OryUI/wiki/Available-Icons) |
| iconColor | The colour of the icon on the item. Requires RGB values, or RGBA. Comma delimited. |
| iconColorID | The colour of the icon on the item. Requires a MakeColor() value/id. |
| iconID | Apply a custom icon to the button. Requires a LoadImage() value/id. |
| imageID | Apply an image to the background of the item in the navigation drawer. Requires a LoadImage() value/id. |
| itemType | The type of item to add to the menu. Accepts the values: divider, header, option, and subtitle. |
| name | The name/id to give to the item in the navigation drawer. |
| text | The text shown on the item. |
| textBold | If the item text is bold. Accepts the values true, false, 0, and 1. |
| textColor | The colour of the item text. Requires RGB values, or RGBA. Comma delimited. |
| textColorID | The colour of the item text. Requires a MakeColor() value/id. |
| textSize | The size of the item text. Accepts decimals. |
| rightText | The right text shown on the item. |
| rightTextBold | If the right text is bold. Accepts the values true, false, 0, and 1. |
| rightTextColor | The colour of the right text. Requires RGB values, or RGBA. Comma delimited. |
| rightTextColorID | The colour of the right text. Requires a MakeColor() value/id. |
| rightTextSize | The size of the right text. Accepts decimals. |
| subtitleText | The subtitle text shown on the item. |
| subtitleTextBold | If the subtitle text is bold. Accepts the values true, false, 0, and 1. |
| subtitleTextColor | The colour of the subtitle text. Requires RGB values, or RGBA. Comma delimited. |
| subtitleTextColorID | The colour of the subtitle text. Requires a MakeColor() value/id. |
| subtitleTextSize | The size of the subtitle text. Accepts decimals. |

## Example Code

This example shows the same icon on the left because OryUI at the moment doesn't have many icons, but it should show clearly that any icons can be used.
```
topBar = OryUICreateTopBar("navigationIcon:menu;text:OryUI Framework Demo;position:0,0;title:OryUI;depth:10")
 
navigationDrawer = OryUICreateNavigationDrawer("drawerLocation:left;showIcon:true;showRightText:true")
OryUIInsertNavigationDrawerItem(navigationDrawer, -1, "itemType:option;iconID:" + str(oryUIIconCameraImage) + ";text:All inboxes;rightText:43")
OryUIInsertNavigationDrawerItem(navigationDrawer, -1, "itemType:divider")
OryUIInsertNavigationDrawerItem(navigationDrawer, -1, "itemType:option;iconID:" + str(oryUIIconCameraImage) + ";text:Inbox;rightText:26")
OryUIInsertNavigationDrawerItem(navigationDrawer, -1, "itemType:subtitle;subtitleText:RECENT LABELS")
OryUIInsertNavigationDrawerItem(navigationDrawer, -1, "itemType:option;iconID:" + str(oryUIIconCameraImage) + ";text:Notes")
OryUIInsertNavigationDrawerItem(navigationDrawer, -1, "itemType:subtitle;subtitleText:ALL LABELS")
OryUIInsertNavigationDrawerItem(navigationDrawer, -1, "itemType:option;iconID:" + str(oryUIIconCameraImage) + ";text:Starred;rightText:23")
OryUIInsertNavigationDrawerItem(navigationDrawer, -1, "itemType:option;iconID:" + str(oryUIIconCameraImage) + ";text:Unread;rightText:99+")
OryUIInsertNavigationDrawerItem(navigationDrawer, -1, "itemType:option;iconID:" + str(oryUIIconCameraImage) + ";text:Drafts")
OryUIInsertNavigationDrawerItem(navigationDrawer, -1, "itemType:option;iconID:" + str(oryUIIconCameraImage) + ";text:Outbox")
OryUIInsertNavigationDrawerItem(navigationDrawer, -1, "itemType:option;iconID:" + str(oryUIIconCameraImage) + ";text:Sent")
OryUIInsertNavigationDrawerItem(navigationDrawer, -1, "itemType:option;iconID:" + str(oryUIIconCameraImage) + ";text:Bin;rightText:99+")
OryUIInsertNavigationDrawerItem(navigationDrawer, -1, "itemType:option;iconID:" + str(oryUIIconCameraImage) + ";text:Spam;rightText:99+")
OryUIInsertNavigationDrawerItem(navigationDrawer, -1, "itemType:option;iconID:" + str(oryUIIconCameraImage) + ";text:Archive")
OryUIInsertNavigationDrawerItem(navigationDrawer, -1, "itemType:option;iconID:" + str(oryUIIconCameraImage) + ";text:Notes")
OryUIInsertNavigationDrawerItem(navigationDrawer, -1, "itemType:subtitle;subtitleText:OTHER APPS")
OryUIInsertNavigationDrawerItem(navigationDrawer, -1, "itemType:option;iconID:" + str(oryUIIconCameraImage) + ";text:Calendar")
OryUIInsertNavigationDrawerItem(navigationDrawer, -1, "itemType:option;iconID:" + str(oryUIIconCameraImage) + ";text:Contacts")
OryUIInsertNavigationDrawerItem(navigationDrawer, -1, "itemType:divider")
OryUIInsertNavigationDrawerItem(navigationDrawer, -1, "itemType:option;iconID:" + str(oryUIIconCameraImage) + ";text:Settings")
OryUIInsertNavigationDrawerItem(navigationDrawer, -1, "itemType:option;iconID:" + str(oryUIIconCameraImage) + ";text:Help")
 
do
    OryUIStartTrackingTouch()
     
    OryUIInsertTopBarListener(topBar)
    OryUIInsertNavigationDrawerListener(navigationDrawer)
    if (OryUIGetTopBarNavigationReleased(topBar))
        OryUIShowNavigationDrawer(navigationDrawer)
    endif
 
    OryUIEndTrackingTouch()
     
    Sync()
loop
```