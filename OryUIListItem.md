## Available Functions

### OryUIGetListItemRightButtonReleased(listID)
Returns the index of the list item where the right button was released.

### OryUIGetListItemRightIconReleased(listID)
Returns the index of the list item where the right icon was released.

### OryUIGetListItemRightIconReleasedType(listID)
Returns the type of right icon released.

### OryUIInsertListItem(listID, index, parameters$)
Inserts a new item into the list at the chosen location. At the moment -1 is the only accepted index, which will put a new item at the end of the list.

### OryUIUpdateListItem(listID, listItemID, parameters$)
Updates a specific list item in a list. See Available Parameters section below for the options.

### OryUIUpdateListItemRightButton(listID, listItemID, parameters$)
Updates the button on a specific list item in a list. See [OryUIButton Available Parameters](https://github.com/KevinCrossDCL/OryUI/wiki/OryUIButton#available-parameters-all-optional) for the options.

## Available Parameters (all optional)

| Parameter | Description |
| :--- |:---|
| color | The background colour of the list item. Accepts RGB values, and RGBA values (comma delimited) Also accepts MakeColor() value/id, and hex color codes. |
| leftLine1Text | The text shown in line 1 on the left. |
| leftLine1TextColor | The colour of the text in line 1 on the left. Accepts RGB values, and RGBA values (comma delimited) Also accepts MakeColor() value/id, and hex color codes. |
| leftLine1TextSize | The size of the text in line 1 on the left. Accepts decimals. |
| leftLine2Text | The text shown in line 2 on the left. |
| leftLine2TextColor | The colour of the text in line 2 on the left. Accepts RGB values, and RGBA values (comma delimited) Also accepts MakeColor() value/id, and hex color codes. |
| leftLine2TextSize | The size of the text in line 2 on the left. Accepts decimals. |
| leftThumbnailImageID | Apply an image to the left of the list item. Requires a LoadImage() value/id. |
| noOfLeftLines | The number of lines on the left side of this list item only. Accepts 0, 1, or 2. |
| noOfRightLines | The number of lines on the right side of this list item only. Accepts 0, 1, or 2. |
| rightIcon | The icon to show on the right side of this list item only. See the list of [Available Icons](https://github.com/KevinCrossDCL/OryUI/wiki/Available-Icons) |
| rightIconColor | The colour of the icon on the right side of this list item only. Accepts RGB values, and RGBA values (comma delimited) Also accepts MakeColor() value/id, and hex color codes. |
| rightIconID | Apply a custom icon on the right side of this list item only. Requires a LoadImage() value/id. |
| rightLine1Text | The text shown in line 1 on the right. |
| rightLine1TextColor | The colour of the text in line 1 on the right. Accepts RGB values, and RGBA values (comma delimited) Also accepts MakeColor() value/id, and hex color codes. |
| rightLine1TextSize | The size of the text in line 1 on the right. Accepts decimals. |
| rightLine2Text | The text shown in line 2 on the right. |
| rightLine2TextColor | The colour of the text in line 2 on the right. Accepts RGB values, and RGBA values (comma delimited) Also accepts MakeColor() value/id, and hex color codes. |
| rightLine2TextSize | The size of the text in line 2 on the right. Accepts decimals. |

## Example Code

To create an empty list
```
listLog = OryUICreateList("")
```

To update an existing list
```
OryUIUpdateList(listLog, "noOfLeftLines:2;showLeftThumbnail:true;noOfRightLines:1;itemSize:100,8")
```

You can also create an empty list with the required settings with the OryUICreateList function
```
listLog = OryUICreateList("noOfLeftLines:2;showLeftThumbnail:true;noOfRightLines:1;itemSize:100,8")
```

To insert a new item at the end of the list
```
OryUIInsertListItem(listLog, -1, "leftLine1Text:Mum;leftLine2Text:Mobile;rightLine1Text:1d")
```

Example
```
listLog = OryUICreateList("noOfLeftLines:2;showLeftThumbnail:true;noOfRightLines:1;itemSize:100,8")
OryUIInsertListItem(listLog, -1, "leftLine1Text:Mum;leftLine2Text:Mobile;rightLine1Text:1d")
OryUIInsertListItem(listLog, -1, "leftLine1Text:George;leftLine2Text:Home;rightLine1Text:4d")
OryUIInsertListItem(listLog, -1, "leftLine1Text:Sis;leftLine2Text:Mobile;rightLine1Text:4d")

do

    Sync()
loop
```