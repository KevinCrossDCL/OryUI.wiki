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
| rightIcon | The icon to show on the right side of this list item only. See below for available icons. |
| rightIconColor | The colour of the icon on the right side of this list item only. Requires RGB values, or RGBA. Comma delimited. |
| rightIconID | Apply a custom icon on the right side of this list item only. Requires a LoadImage() value/id. |
| rightLine1Text | The text shown in line 1 on the right. |
| rightLine1TextColor | The colour of the text in line 1 on the right. Requires RGB values, or RGBA. Comma delimited. |
| rightLine1TextColorID | The colour of the text in line 1 on the right. Requires a MakeColor() value/id. |
| rightLine1TextSize | The size of the text in line 1 on the right. Accepts decimals. |
| rightLine2Text | The text shown in line 2 on the right. |
| rightLine2TextColor | The colour of the text in line 2 on the right. Requires RGB values, or RGBA. Comma delimited. |
| rightLine2TextColorID | The colour of the text in line 2 on the right. Requires a MakeColor() value/id. |
| rightLine2TextSize | The size of the text in line 2 on the right. Accepts decimals. |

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