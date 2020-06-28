```diff
- Please note that OryUIList will only create an empty list. It has to also be used with OryUIListItem 
- to populate that list with items.
```

## Available Functions

### OryUICreateList(parameters$)
Creates an empty list and returns a list ID. See Available Parameters section below for the options.

### OryUIDeleteList(listID)
Deletes a list.

### OryUIGetListHeight(listID)
Returns the height of the list.

### OryUIGetListItemCount(listID)
Returns the number of items in the list.

### OryUIGetListX(listID)
Returns the x position of the list.

### OryUIGetListY(listID)
Returns the y position of the list.

### OryUIInsertListListener(listID)
Required to react to icon and button presses.

### OryUISetListItemCount(listID, count)
Sets the number of items in the list. Will remove or add items to the required amount.

### OryUIUpdateList(listID, parameters$)
Updates a list. See Available Parameters section below for the options.

## Available Parameters (all optional)

| Parameter | Description |
| :--- |:---|
| depth | The depth of the list. |
| itemSize | The width and height of each list item, comma delimited. Accepts decimals. |
| noOfLeftLines | The number of lines on the left side of each list item. Accepts 0, 1, or 2. |
| noOfRightLines | The number of lines on the right side of each list item. Accepts 0, 1, or 2. |
| position | The x and y position where the list should be placed, comma delimited. |
| showItemDivider | Shows a line between each list item. Accepts 0, 1, true, or false. |
| showLeftThumbnail | Shows a thumbnail/avatar image on the left if true. Accepts 0, 1, true, or false. |
| showRightButton | Shows a button on the right if true. Accepts 0, 1, true, or false. |
| showRightIcon | Shows a icon on the right if true. Accepts 0, 1, true, or false. |
| size | The width and height of the list, comma delimited. Accepts decimals. ** Height is currently being ignored ** |
| width | The width of the list. |
| wrapList | Whether or not the list should be wrapped. If wrapped any list items that go off screen will be placed at the opposite end of the list and reused. Wrapping long lists is recommended to improve scroll and sync() speeds. Accepts 0, 1, true, or false. |
| wrapListBottomY# | The bottom y position where the list will wrap. It uses AGK scissor functions to hide any list item below that position, and once the item is below that position it will be moved to the top and reused for another item from the full list. Accepts decimals. |
| wrapListTopY# | The top y position where the list will wrap. It uses AGK scissor functions to hide any list item above that position, and once the item is above that position it will be moved to the bottom and reused for another item from the full list. Accepts decimals. |
| x | The x position where the list should be placed. |
| y | The y position where the list should be placed. |

## Example Code

To create an empty list
```
listLog = OryUICreateList("")
```

To update an existing list
```
OryUIUpdateList(listLog, "OryUIUpdateList(listLockLog, "noOfLeftLines:2;showLeftThumbnail:true;noOfRightLines:1;itemSize:100,8")
```

You can also create an empty list with the required settings with the OryUICreateList function
```
listLog = OryUICreateList("noOfLeftLines:2;showLeftThumbnail:true;noOfRightLines:1;itemSize:100,8")
```

You can set the number of items in the list before hand or insert them one at a time. See [OryUIListItem](https://github.com/KevinCrossDCL/OryUI/wiki/OryUIListItem) for inserting items
```
OryUISetListItemCount(listLog, 12)
```

Example
```
listLog = OryUICreateList("noOfLeftLines:2;showLeftThumbnail:true;noOfRightLines:1;itemSize:100,8")
OryUISetListItemCount(listLog, 5)

do

    Sync()
loop
```