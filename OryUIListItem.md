## Available Functions

### OryUIInsertListItem(listID, index, parameters$)
Inserts a new item into the list at the chosen location. At the moment -1 is the only accepted index, which will put a new item at the end of the list.

### OryUIUpdateListItem(listID, listItemID, parameters$)
Updates a specific list item in a list. See Available Parameters section below for the options.

## Available Parameters (all optional)

| Parameter | Description |
| :--- |:---|
| color | The background colour of the list item. Requires RGB values, or RGBA. Comma delimited. |
| colorID | The colour of the list item. Requires a MakeColor() value/id. |
| leftLine1Text | The text shown in line 1 on the left. |
| leftLine1TextColor | The colour of the text in line 1 on the left. Requires RGB values, or RGBA. Comma delimited. |
| leftLine1TextColorID | The colour of the text in line 1 on the left. Requires a MakeColor() value/id. |
| leftLine1TextSize | The size of the text in line 1 on the left. Accepts decimals. |
| leftLine2Text | The text shown in line 2 on the left. |
| leftLine2TextColor | The colour of the text in line 2 on the left. Requires RGB values, or RGBA. Comma delimited. |
| leftLine2TextColorID | The colour of the text in line 2 on the left. Requires a MakeColor() value/id. |
| leftLine2TextSize | The size of the text in line 2 on the left. Accepts decimals. |
| leftThumbnailImageID | Apply an image to the left of the list item. Requires a LoadImage() value/id. |
| noOfLeftLines | The number of lines on the left side of this list item only. Accepts 0, 1, or 2. |
| noOfRightLines | The number of lines on the right side of this list item only. Accepts 0, 1, or 2. |
| rightLine1Text | The text shown in line 1 on the right. |
| rightLine1TextColor | The colour of the text in line 1 on the right. Requires RGB values, or RGBA. Comma delimited. |
| rightLine1TextColorID | The colour of the text in line 1 on the right. Requires a MakeColor() value/id. |
| rightLine1TextSize | The size of the text in line 1 on the right. Accepts decimals. |
| rightLine2Text | The text shown in line 2 on the right. |
| rightLine2TextColor | The colour of the text in line 2 on the right. Requires RGB values, or RGBA. Comma delimited. |
| rightLine2TextColorID | The colour of the text in line 2 on the right. Requires a MakeColor() value/id. |
| rightLine2TextSize | The size of the text in line 2 on the right. Accepts decimals. |