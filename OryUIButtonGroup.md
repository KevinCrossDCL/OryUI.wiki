## Available Functions

### OryUICreateButtonGroup(parameters$)
Creates a button group and returns a button group ID. See Available Parameters section below for the options.

### OryUIDeleteButtonGroup(buttonGroupID)
Deletes a button group.

### OryUIGetButtonGroupHeight(buttonGroupID)
Returns the height of the button group.

### OryUIGetButtonGroupItemCount(buttonGroupID)
Returns the number of buttons in the group.

### OryUIGetButtonGroupItemPressed(buttonGroupID, itemID)
Returns whether or not a specific button in the button group is being pressed.

### OryUIGetButtonGroupItemReleased(buttonGroupID, itemID)
Returns whether or not a specific button in the button group was released.

### OryUIGetButtonGroupItemSelected(buttonGroupID)
Returns the button number (itemID) that is selected.

### OryUIInsertButtonGroupItem(buttonGroupID, index, parameters$)
Inserts a button into the button group at the chosen location. At the moment -1 is the only accepted index, which will put a new button at the end of the list.

### OryUIInsertButtonGroupListener(buttonGroupID)
Required to update the selected and unselected styling to each button in the group.

### OryUISetButtonGroupItemSelected(buttonGroupID, itemID)
Sets which button is selected in the button group i.e. setting one as selected by default.

### OryUIUpdateButtonGroup(buttonGroupID, parameters$)
Updates a button group. See Available Parameters section below for the options.

## Available Parameters (all optional)

| Parameter | Description |
| :--- |:---|
| depth | The depth of the button group. |
| height | The height of the button group. Accepts decimals. |
| offset | The x and y position where the offset should be placed, comma delimited. Also accepts a single value 'center'. Accepts decimals. |
| position | The x and y position where the button group should be placed, comma delimited. |
| selectedText | The text shown on the button if selected. |
| selectedTextBold | If the text is bold when button selected. Accepts the values true, false, 0, and 1. |
| selectedTextColor | The colour of the button text if selected. Requires RGB values, or RGBA. Comma delimited. |
| selectedTextSize | The size of the button text if selected. Accepts decimals. |
| size | The width and height of the button group, comma delimited. Also accepts -1 in either one to create a square button. Accepts decimals. |
| unselectedText | The text shown on the button if unselected. |
| unselectedTextBold | If the text is bold when button unselected. Accepts the values true, false, 0, and 1. |
| unselectedTextColor | The colour of the button text if unselected. Requires RGB values, or RGBA. Comma delimited. |
| unselectedTextSize | The size of the button text if unselected. Accepts decimals. |
| width | The width of the button group. Accepts decimals. |
| x | The x position where the button group should be placed. |
| y | The y position where the button group should be placed. |
