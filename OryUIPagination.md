## Available Functions

### OryUICreatePagination(parameters$)
Creates a pagination element and returns a pagination ID. See Available Parameters section below for the options.

### OryUIDeletePagination(paginationID)
Deletes a pagination element.

### OryUIGetPaginationHeight(paginationID)
Returns the height of the pagination element.

### OryUIGetPaginationButtonCount(paginationID)
Returns the number of buttons in the pagination element.

### OryUIGetPaginationButtonHeight(paginationID, buttonID)
Returns the height of a specific button in the pagination element.

### OryUIGetPaginationButtonWidth(paginationID, buttonID)
Returns the width of a specific button in the pagination element.

### OryUIGetPaginationChanged(paginationID)
Returns if the page number has changed.

### OryUIGetPaginationSelectedPage(paginationID)
Returns the page number selected.

### OryUIGetPaginationWidth(paginationID)
Returns the width of the pagination element.

### OryUIGetPaginationX(paginationID)
Returns the X position of the pagination element.

### OryUIGetPaginationY(paginationID)
Returns the Y position of the pagination element.

### OryUIInsertPaginationListener(paginationID)
Required to register pagination element activity.

### OryUISetPaginationButtonCount(paginationID)
Sets the number of buttons in the pagination element. Will remove or add buttons to the required amount.

### OryUISetPaginationSelectedPage(paginationID, pageNumber)
Sets which page number is selected in the pagination element.

### OryUIUpdatePagination(paginationID, parameters$)
Updates a pagination element. See Available Parameters section below for the options.

## Available Parameters (all optional)

### Main
| Parameter | Description |
| :--- |:---|
| buttonMargin | The margin/spacing around each button in the pagination element. Accepts decimals. |
| color	| The colour of the pagination element. Requires RGB values, or RGBA. Comma delimited. |
| colorID | The colour of the pagination element. Requires a MakeColor() value/id. |
| depth | The depth of the pagination element. |
| fixToScreen | Fixes the pagination element to screen. |
| height | The height of the pagination element. Accepts decimals. |
| imageID | Apply an image to the whole pagination element background. Requires a LoadImage() value/id. |
| inactiveColor	| The colour of the inactive buttons. Requires RGB values, or RGBA. Comma delimited. |
| inactiveColorID | The colour of the inactive buttons in the pagination element. Requires a MakeColor() value/id. |
| inactiveTextBold | If the inactive button text is bold. Accepts the values true, false, 0, and 1. |
| inactiveTextColor | The colour of the inactive button text. Requires RGB values, or RGBA. Comma delimited. |
| inactiveTextSize | The size of the inactive button text. Accepts decimals. |
| maxButtonsToDisplay | The maximum number of buttons to show in the pagination element. There can be more pages than buttons. |
| noOfPages | The number of pages in the pagination element. |
| offset | The x and y position where the offset should be placed, comma delimited. Also accepts a single value 'center'. Accepts decimals. |
| position | The x and y position where the template should be placed, comma delimited. |
| selectedColor | The colour of the selected buttons in the pagination element. Requires RGB values, or RGBA. Comma delimited. |
| selectedColorID | The colour of the selected buttons in the pagination element. Requires a MakeColor() value/id. |
| selectedTextBold | If the selected button text is bold. Accepts the values true, false, 0, and 1. |
| selectedTextColor | The colour of the selected button text. Requires RGB values, or RGBA. Comma delimited. |
| selectedTextSize | The size of the selected button text. Accepts decimals. |
| showSkipToEndButtons | Whether or not skip to end buttons should be shown. Requires a minimum of 5 buttons in the pagination element. Accepts the values true, false, 0, and 1. |
| size | The width and height of the template, comma delimited. Also accepts -1 in either one to create a square button. Accepts decimals. |
| unselectedColor | The colour of the unselected buttons in the pagination element. Requires RGB values, or RGBA. Comma delimited. |
| unselectedColorID | The colour of the unselected buttons in the pagination element. Requires a MakeColor() value/id. |
| unselectedTextBold | If the unselected button text is bold. Accepts the values true, false, 0, and 1. |
| unselectedTextColor | The colour of the unselected button text. Requires RGB values, or RGBA. Comma delimited. |
| unselectedTextSize | The size of the unselected button text. Accepts decimals. |
| width | The width of the pagination element. Accepts decimals. |
| x | The x position where the pagination element should be placed. |
| y | The y position where the pagination element should be placed. |

## Example Code

Example
```
pagination = OryUICreatePagination("size:80,5;position:10,50;buttonMargin:0.2;color:52,73,94,255;inactiveTextColor:0,0,0,66;selectedColor:52,73,94,255;selectedTextColor:255,255,255,255;unselectedColor:255,255,255,255;unselectedTextColor:0,0,0,255;noOfPages:30;maxButtonsToDisplay:10;showSkipToEndButtons:false")

do
    OryUIStartTrackingTouch()

    OryUIInsertPaginationListener(pagination)

    OryUIEndTrackingTouch()

    Sync()
loop
```