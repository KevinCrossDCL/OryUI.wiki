## Available Functions

### OryUICreateList(parameters$)
Creates an empty list and returns a list ID. See Available Parameters section below for the options.

### OryUIDeleteList(listID)
Deletes a list.

### OryUIGetListHeight(listID)
Returns the height of the list.

### OryUIGetListItemCount(listID)
Returns the number of items in the list.

### OryUIInsertListItem(listID, index, parameters$)
Inserts a new item into the list at the chosen location. At the moment -1 is the only accepted index, which will put a new item at the end of the list.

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
| showLeftThumbnail | Shows a thumbnail/avatar image on the left if true. Accepts 0, 1, true, or false. |
| size | The width and height of the list, comma delimited. Accepts decimals. ** Height is currently being ignored ** |
| width | The width of the list. |
| x | The x position where the list should be placed. |
| y | The y position where the list should be placed. |